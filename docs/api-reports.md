# API — Intel Reports (`/reports`)

Field intelligence reports submitted by agents in the field (or via voice call through Retell AI). Each report goes through a two-step pipeline: phone-number redaction via regex, then a single OpenAI call that simultaneously redacts remaining PII and extracts structured intel.

---

## Report Lifecycle

```
POST /reports/
    │
    ├─ 1. Save to DB  →  status: "pending"
    ├─ 2. SSE push    →  report.received
    ├─ 3. Regex redact phone numbers
    ├─ 4. OpenAI call →  redact PII + extract sector/resource/urgency/summary/action
    ├─ 5. Save extracted fields  →  status: "processed"
    └─ 6. SSE push    →  report.processed
                         (or report.failed on error)
```

---

## Data Model

| Field | Type | Description |
|---|---|---|
| `id` | integer | Auto-increment primary key |
| `report_id` | string (UUID) | Unique report identifier |
| `hero_alias` | string | Submitting agent's name or codename |
| `raw_text` | string | Original unmodified report body |
| `redacted_text` | string \| null | PII-scrubbed version sent to the LLM |
| `timestamp` | ISO 8601 string | Time of the report |
| `priority` | string | `Routine` \| `High` \| `Avengers Level Threat` |
| `status` | string | `pending` \| `processed` \| `failed` |
| `extracted_sector` | string \| null | LLM-extracted location |
| `extracted_resource` | string \| null | LLM-extracted resource type |
| `extracted_urgency` | string \| null | `critical` \| `high` \| `moderate` \| `low` |
| `extracted_summary` | string \| null | LLM-generated plain-English summary |
| `extracted_action` | string \| null | LLM-recommended action |

`extracted_*` fields are `null` for `status: "pending"` reports.

---

## Endpoints

### `GET /reports/`

Return all intel reports, ordered newest first. Optionally filter by status or priority.

**Query Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | No | `pending` \| `processed` \| `failed` |
| `priority` | string | No | `Routine` \| `High` \| `Avengers Level Threat` |

**Response `200`** — array of report objects

```json
[
  {
    "id": 1,
    "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
    "hero_alias": "Tony Stark",
    "raw_text": "Urgent: Avengers Compound is critically low on Arc Reactor Cores.",
    "redacted_text": "[REDACTED]: Avengers Compound is critically low on Arc Reactor Cores.",
    "timestamp": "2026-01-15T21:41:48",
    "priority": "Routine",
    "status": "processed",
    "extracted_sector": "Avengers Compound",
    "extracted_resource": "Arc Reactor Cores",
    "extracted_urgency": "critical",
    "extracted_summary": "Avengers Compound is experiencing a critical shortage of Arc Reactor Cores.",
    "extracted_action": "Dispatch emergency Arc Reactor Core resupply to Avengers Compound immediately."
  }
]
```

---

### `GET /reports/{report_id}`

Return a single report by its UUID.

**Path Parameters**

| Parameter | Description |
|---|---|
| `report_id` | UUID string (e.g. `a691a8b2-a957-492a-ae62-1b80016d6432`) |

**Response `200`** — single report object (same shape as above)

**Errors**

| Status | Reason |
|---|---|
| `404` | Report not found |

---

### `POST /reports/`

Submit a new field intel report and run the full processing pipeline synchronously. Returns after the LLM call completes (or fails).

**Request Body**

```json
{
  "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
  "hero_alias": "Tony Stark",
  "secure_contact": "555-0101 (Iron Line)",
  "raw_text": "Avengers Compound is critically low on Arc Reactor Cores. Need resupply ASAP.",
  "timestamp": "2026-01-15T21:41:48.828165",
  "priority": "High"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `report_id` | string | Yes | UUID — must be unique |
| `hero_alias` | string | Yes | Agent name or codename (used as PII hint) |
| `secure_contact` | string | Yes | Contact string (phone numbers stripped via regex before LLM) |
| `raw_text` | string | Yes | Full report body |
| `timestamp` | ISO 8601 string | Yes | Report creation time |
| `priority` | string | Yes | `Routine` \| `High` \| `Avengers Level Threat` |

**Response `202`**

```json
{
  "status": "processed",
  "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
  "redacted_text": "[REDACTED]: Avengers Compound is critically low on Arc Reactor Cores. Need resupply ASAP.",
  "extracted": {
    "sector": "Avengers Compound",
    "resource": "Arc Reactor Cores",
    "urgency": "critical",
    "summary": "Avengers Compound faces a critical shortage of Arc Reactor Cores.",
    "action": "Dispatch emergency Arc Reactor Core resupply to Avengers Compound."
  }
}
```

**Errors**

| Status | Reason |
|---|---|
| `409` | `report_id` already exists in the database |
| `502` | OpenAI call failed during processing |

---

### `POST /reports/process-pending`

Batch-process up to `limit` pending reports through the full pipeline. Useful for bulk-processing the 200 seeded JSON reports. Broadcasts SSE events for each report as it completes.

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `limit` | integer | No | `10` | Max number of pending reports to process |

**Response `202`**

```json
{
  "processed": 9,
  "failed": 1,
  "total": 10
}
```

If there are no pending reports:

```json
{
  "message": "No pending reports found",
  "processed": 0
}
```

---

## LLM Pipeline Detail

The processing pipeline in `services/llm.py` runs two steps:

**Step 1 — Regex redaction** (`services/redactor.py`)

Phone numbers are stripped deterministically before anything reaches the LLM. Both standard formats (e.g. `555-0101`) and vanity formats (e.g. `555-GOD-OF-THUNDER`) are matched.

**Step 2 — OpenAI call** (single request, JSON mode)

The system prompt instructs the model to:
- Replace PII (names, identities, callsigns, contact info) with `[REDACTED]`
- Extract `sector`, `resource`, `urgency`, `summary`, and `action` from the redacted content

The `hero_alias` and `secure_contact` from the request body are passed as context hints so the LLM knows exactly what to redact.

**Urgency inference** (from tone, not from the `priority` label):

| Tone signals | Urgency |
|---|---|
| "critically low", "out of", "dire", "losing the perimeter" | `critical` |
| "compromised", "need backup", "low on" | `high` |
| "status update", "heads up" | `moderate` |
| "secured a cache", "stable" | `low` |

**Sector + resource canonicalisation**

The LLM is given soft hints toward the canonical names. If the extracted value closely matches a canonical sector or resource, it is normalised to the exact canonical string. Otherwise the verbatim text from the report is kept — unconventional resources (e.g. `web fluid`, `arrows`) are preserved rather than discarded.

Canonical sectors: `Wakanda`, `New Asgard`, `Sokovia`, `Sanctum Sanctorum`, `Avengers Compound`

Canonical resources: `Vibranium (kg)`, `Arc Reactor Cores`, `Pym Particles`, `Clean Water (L)`, `Medical Kits`

---

## SSE Events Emitted

| Event type | When | Key payload fields |
|---|---|---|
| `report.received` | Report saved as `pending` | `report_id`, `status`, `priority` |
| `report.processed` | LLM extraction complete | `report_id`, `sector`, `resource`, `urgency`, `summary`, `action`, `priority`, `timestamp` |
| `report.failed` | LLM or DB error | `report_id`, `error` |

See [api-sse.md](./api-sse.md) for full event shapes and frontend usage.

---

## UI Notes

- Display `raw_text` alongside `redacted_text` in a side-by-side panel to demonstrate the PII redaction pipeline.
- Use `extracted_urgency` (not `priority`) for colour-coded severity badges — the LLM infers urgency from content rather than from the user-supplied label.
- Poll `GET /reports/?status=pending` or listen to `report.processed` SSE events to update the feed in real time without polling.
