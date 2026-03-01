# API — Admin & Retell Webhook

Administrative endpoints for database management and voice call integration via Retell AI.

---

## Admin (`/admin`)

### `POST /admin/reset-and-seed`

Truncate both database tables and re-populate them from the challenger package datasets. Broadcasts SSE events so all connected dashboards know to refresh.

> **Warning:** This is a destructive operation. All existing data — including any processed intel reports — is permanently deleted.

**Steps performed**

1. Truncate `resource_logs` and `intel_reports` (identity sequences restarted).
2. Read `historical_avengers_data.csv` → insert `ResourceLog` rows.
3. Read `field_intel_reports.json` → insert `IntelReport` rows (all `status: "pending"`).
4. Commit atomically.
5. Broadcast `db.reset` and `db.seeded` SSE events.

**Response `200`**

```json
{
  "status": "ok",
  "resource_logs_inserted": 10000,
  "intel_reports_inserted": 200
}
```

**Errors**

| Status | Reason |
|---|---|
| `500` | CSV or JSON dataset file not found on disk |
| `500` | Truncate, seed, or commit failure — check server logs |

**SSE events emitted**

| Event | When |
|---|---|
| `db.reset` | Immediately after tables are cleared |
| `db.seeded` | After all data is committed |

See [api-sse.md](./api-sse.md) for payload shapes.

**Dataset paths**

The seeder looks for the challenger package relative to the project root:

```
challenger_package/
├── historical_avengers_data.csv   → resource_logs
└── field_intel_reports.json       → intel_reports
```

---

## Retell Webhook (`/webhooks/retell`)

### `POST /webhooks/retell/`

Receives all webhook events from the Retell AI platform after a call ends. Inbound `call_analyzed` events are processed through the full intel report pipeline. All other event types (outbound calls, non-analyzed events) are silently ignored with `204`.

**Configure this URL in your Retell dashboard as the post-call webhook.**

---

### Inbound Call Flow

```
Retell platform
    │
    └─ POST /webhooks/retell/  { event: "call_analyzed", call: { direction: "inbound", ... } }
            │
            ├─ 1. Parse call_analysis variables
            ├─ 2. Dedup check (report_id = "retell-{call_id}")
            ├─ 3. Save IntelReport → status: "pending"
            ├─ 4. SSE push → report.received  (source: "retell_call")
            ├─ 5. Redact PII + LLM extraction (same pipeline as POST /reports/)
            ├─ 6. Save extracted fields → status: "processed"
            ├─ 7. SSE push → report.processed (source: "retell_call")
            └─ 8. If critical priority/urgency → trigger outbound admin alert call
```

---

### Expected Retell Post-Call Analysis Variables

Configure these custom variables in your Retell agent's post-call analysis settings:

| Variable | Type | Description |
|---|---|---|
| `hero_alias` | Text | Agent's name or codename |
| `priority` | Text | `Routine` \| `High` \| `Avengers Level Threat` |
| `sector` | Text | Location mentioned during the call |
| `resource` | Text | Resource or supply mentioned |
| `action` | Text | Recommended action from the call |

Built-in Retell fields also consumed:

| Field | Description |
|---|---|
| `call_summary` | Retell-generated overall call summary |
| `user_sentiment` | `Positive` \| `Negative` \| `Neutral` \| `Unknown` |
| `call_successful` | Boolean — whether the call completed normally |
| `call.from_number` | Used as `secure_contact` for PII redaction context |
| `call.end_timestamp` | Used as the report timestamp (milliseconds epoch) |

---

### Priority Mapping

The raw `priority` variable from the call is normalised before saving:

| Raw value contains | Mapped to |
|---|---|
| `avengers`, `level`, `threat`, `critical`, `dire`, `urgent` | `Avengers Level Threat` |
| `high`, `important`, `serious` | `High` |
| anything else | `Routine` |

---

### Outbound Admin Alert

When a processed inbound report is classified as critical, the backend automatically triggers an outbound phone call to the admin number via the Retell API.

**Trigger conditions** (either is sufficient):

- `priority` is `High` or `Avengers Level Threat`
- `extracted_urgency` is `critical` or `high`

**Required configuration** (all four must be set — alert is silently skipped otherwise):

| Variable | Description |
|---|---|
| `RETELL_API_KEY` | Retell API key |
| `RETELL_OUTBOUND_AGENT_ID` | Alert agent ID from the Retell dashboard |
| `RETELL_OUTBOUND_FROM_NUMBER` | E.164 number to call from (e.g. `+14157774444`) |
| `RETELL_ADMIN_PHONE_NUMBER` | E.164 number to call (the admin) |

**Dynamic variables injected into the outbound agent's prompt:**

| Variable | Value |
|---|---|
| `sector` | Extracted sector (or `"Unknown location"`) |
| `resource` | Extracted resource (or `"Unknown resource"`) |
| `summary` | LLM-generated situation summary |
| `action` | Recommended action |
| `priority` | Mapped priority string |
| `urgency` | Extracted urgency level |

---

### Webhook Request Shape

Retell sends a POST with a JSON body. The handler reads the following fields:

```json
{
  "event": "call_analyzed",
  "call": {
    "call_id": "abc123",
    "direction": "inbound",
    "from_number": "+15550101",
    "end_timestamp": 1737000000000,
    "call_analysis": {
      "call_summary": "Agent reported critical shortage of Arc Reactor Cores at Avengers Compound.",
      "user_sentiment": "Negative",
      "call_successful": true,
      "hero_alias": "Tony Stark",
      "priority": "Avengers Level Threat",
      "sector": "Avengers Compound",
      "resource": "Arc Reactor Cores",
      "action": "Dispatch emergency resupply immediately."
    }
  }
}
```

> Custom analysis variables may appear at the top level of `call_analysis` or nested under `custom_analysis_data`, depending on the Retell SDK version. Both locations are checked automatically.

---

### Webhook Responses

| Condition | Status returned |
|---|---|
| Outbound call (ignored) | `204` |
| Non-`call_analyzed` event (ignored) | `204` |
| Duplicate `call_id` (already processed) | `204` |
| LLM processing failed | `204` (failure logged + SSE `report.failed` broadcast) |
| Successful processing | `204` |

The webhook always returns `204` to Retell (even on processing errors) to prevent Retell from retrying and creating duplicate reports. Errors are surfaced via SSE and the database `status` field.

---

### SSE Events Emitted

| Event | When | Extra fields vs. REST |
|---|---|---|
| `report.received` | Report saved as `pending` | `"source": "retell_call"`, `"call_id"` |
| `report.processed` | LLM extraction complete | `"source": "retell_call"`, `"call_id"`, `"call_successful"`, `"user_sentiment"` |
| `report.failed` | LLM error | `"source": "retell_call"` |

See [api-sse.md](./api-sse.md) for base payload shapes.
