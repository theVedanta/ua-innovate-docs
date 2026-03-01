# API — Server-Sent Events (`/stream`)

Real-time push updates from the server to all connected dashboard clients. Uses the browser-native `EventSource` API — no library required.

---

## Connection

### `GET /stream`

Open a persistent SSE connection. The server immediately sends a `connected` handshake, then pushes events as they occur.

A keepalive comment (`: keepalive`) is sent every **15 seconds** to prevent proxies and load balancers from closing idle connections. `EventSource` ignores these automatically.

**Response headers**

```
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no
```

---

## Event Shape

Every message is a JSON object with two top-level keys:

```json
{
  "type": "report.processed",
  "data": { ... }
}
```

| Key | Type | Description |
|---|---|---|
| `type` | string | Dot-namespaced event identifier |
| `data` | object | Event-specific payload (see tables below) |

---

## Event Reference

### `connected`

Sent immediately on connection as a handshake confirmation.

**Payload**

```json
{
  "type": "connected",
  "data": {}
}
```

---

### `report.received`

Fired the moment a new intel report hits `POST /reports/` or the Retell webhook, before any LLM processing begins.

**Payload**

```json
{
  "type": "report.received",
  "data": {
    "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
    "status": "pending",
    "priority": "High"
  }
}
```

| Field | Description |
|---|---|
| `report_id` | UUID of the newly created report |
| `status` | Always `"pending"` at this stage |
| `priority` | `Routine` \| `High` \| `Avengers Level Threat` |

> Reports originating from a Retell voice call also include `"source": "retell_call"` and `"call_id"`.

---

### `report.processed`

Fired after the LLM pipeline completes successfully and structured intel has been extracted.

**Payload**

```json
{
  "type": "report.processed",
  "data": {
    "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
    "status": "processed",
    "sector": "Avengers Compound",
    "resource": "Arc Reactor Cores",
    "urgency": "critical",
    "summary": "Avengers Compound faces a critical shortage of Arc Reactor Cores.",
    "action": "Dispatch emergency Arc Reactor Core resupply to Avengers Compound.",
    "priority": "High",
    "timestamp": "2026-01-15T21:41:48"
  }
}
```

| Field | Description |
|---|---|
| `report_id` | UUID of the processed report |
| `status` | Always `"processed"` |
| `sector` | LLM-extracted sector (may be `null`) |
| `resource` | LLM-extracted resource type (may be `null`) |
| `urgency` | `critical` \| `high` \| `moderate` \| `low` |
| `summary` | Plain-English situation summary (no PII) |
| `action` | Concrete recommended action |
| `priority` | Original priority label from the submission |
| `timestamp` | ISO 8601 report timestamp |

> Retell-sourced events also include `"source": "retell_call"`, `"call_id"`, `"call_successful"`, and `"user_sentiment"`.

---

### `report.failed`

Fired when the LLM call or database write fails during report processing.

**Payload**

```json
{
  "type": "report.failed",
  "data": {
    "report_id": "a691a8b2-a957-492a-ae62-1b80016d6432",
    "error": "OpenAI timeout after 30s"
  }
}
```

| Field | Description |
|---|---|
| `report_id` | UUID of the report that failed |
| `error` | Human-readable error string |

---

### `resource.created`

Fired after a single new resource reading is inserted via `POST /resources/`.

**Payload**

```json
{
  "type": "resource.created",
  "data": {
    "id": 10001,
    "sector": "Wakanda",
    "resource_type": "Arc Reactor Cores",
    "stock_level": 510.0,
    "timestamp": "2026-01-18T00:00:00"
  }
}
```

---

### `resource.bulk_created`

Fired after multiple readings are inserted via `POST /resources/bulk`.

**Payload**

```json
{
  "type": "resource.bulk_created",
  "data": {
    "count": 3,
    "sectors": ["Wakanda", "Sokovia"]
  }
}
```

---

### `resource.deleted`

Fired after readings are removed via `DELETE /resources/` or `DELETE /resources/by-sector/{sector}`.

**Payload**

```json
{
  "type": "resource.deleted",
  "data": {
    "sector": "Wakanda",
    "resource_type": "Arc Reactor Cores",
    "deleted": 500,
    "remaining": 500,
    "percentage": 50.0
  }
}
```

---

### `resource.bulk_deleted`

Fired after `DELETE /resources/all-sectors` completes.

**Payload**

```json
{
  "type": "resource.bulk_deleted",
  "data": {
    "total_deleted": 5000,
    "percentage": 50.0,
    "per_sector": {
      "Wakanda":           { "deleted": 1000, "remaining": 1000 },
      "New Asgard":        { "deleted": 1000, "remaining": 1000 },
      "Sokovia":           { "deleted": 1000, "remaining": 1000 },
      "Sanctum Sanctorum": { "deleted": 1000, "remaining": 1000 },
      "Avengers Compound": { "deleted": 1000, "remaining": 1000 }
    }
  }
}
```

---

### `db.reset`

Fired by `POST /admin/reset-and-seed` immediately after both tables are truncated, before re-seeding begins.

**Payload**

```json
{
  "type": "db.reset",
  "data": {
    "message": "Tables cleared — reseeding now…"
  }
}
```

---

### `db.seeded`

Fired by `POST /admin/reset-and-seed` after all data has been successfully committed.

**Payload**

```json
{
  "type": "db.seeded",
  "data": {
    "resource_logs": 10000,
    "intel_reports": 200,
    "message": "Reseed complete — 10,000 resource readings and 200 intel reports loaded"
  }
}
```

---

## Frontend Usage

### Vanilla JavaScript / React

```js
useEffect(() => {
  const es = new EventSource("http://localhost:8000/stream");

  es.onmessage = (e) => {
    const { type, data } = JSON.parse(e.data);

    switch (type) {
      case "report.received":
        // Show a "processing…" spinner for this report_id
        break;
      case "report.processed":
        // Prepend to intel feed table, trigger chart refresh
        break;
      case "report.failed":
        // Show error badge on the report card
        break;
      case "resource.deleted":
      case "resource.bulk_deleted":
        // Refetch /resources/ and /forecast/summary
        break;
      case "db.seeded":
        // Full page refresh or refetch all data
        break;
    }
  };

  es.onerror = () => {
    // EventSource auto-reconnects — optionally show a reconnecting indicator
  };

  return () => es.close();
}, []);
```

### Next.js App Router (route handler)

For server-side SSE forwarding, use `ReadableStream` and forward the upstream `EventSource` events through a `Response`. For client components, the `useEffect` pattern above works directly.

---

## Notes

- **One connection per client** is sufficient. All event types share the single `/stream` endpoint.
- **Auto-reconnect** is built into `EventSource` — the browser retries on disconnect automatically.
- The server tracks connected clients in memory (`sse.py`). Client count is visible on `GET /`.
- Events are fire-and-forget — there is no replay of missed events after a reconnect. Refetch the relevant REST endpoint if you need current state after a reconnection.
