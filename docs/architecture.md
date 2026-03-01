# Architecture — Project Sentinel Backend

High-level map of how data flows through the system, how components relate, and what lives in the database.

---

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Clients                                  │
│  Next.js Dashboard  │  Retell AI Platform  │  Admin / Scripts   │
└────────┬────────────┴──────────┬───────────┴────────┬───────────┘
         │ REST + SSE            │ Webhook             │ REST
         ▼                       ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     FastAPI Application                         │
│                         (main.py)                               │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │  /resources │  │  /forecast   │  │       /reports        │  │
│  │  /resources │  │  /forecast   │  │  /reports/process-    │  │
│  │  /bulk      │  │  /summary    │  │  pending              │  │
│  └──────┬──────┘  └──────┬───────┘  └──────────┬────────────┘  │
│         │                │                      │               │
│  ┌──────┴────────────────┘          ┌───────────┘               │
│  │                                  │                           │
│  ▼                                  ▼                           │
│  PostgreSQL                  services/llm.py                    │
│  (via SQLAlchemy             ┌──────────────────┐               │
│   async)                     │ 1. regex redact  │               │
│                              │    (redactor.py) │               │
│  ┌──────────────┐            │ 2. OpenAI call   │               │
│  │ resource_logs│            │    (gpt-4o-mini) │               │
│  │ intel_reports│            └──────────────────┘               │
│  └──────────────┘                                               │
│                                                                 │
│  ┌─────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │   /vision   │  │ /webhooks/retell │  │     /admin       │   │
│  │  /video     │  │  (webhook.py)    │  │  /reset-and-seed │   │
│  │  /image     │  └──────────────────┘  └──────────────────┘   │
│  └──────┬──────┘                                                │
│         │                                                       │
│  ┌──────┴──────────────────────────┐                            │
│  │  Gemini 2.5 Flash  │  LLaVA     │                            │
│  │  (gemini.py)       │  (Ollama)  │                            │
│  └─────────────────────────────────┘                            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   sse.py                                 │   │
│  │   In-memory queue per client → GET /stream broadcasts   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Request Routing

All routers are registered in `main.py`. Each router owns its own URL prefix:

| Router file | Prefix | Tags |
|---|---|---|
| `routers/resources.py` | `/resources` | Resources |
| `routers/forecast.py` | `/forecast` | Forecast |
| `routers/reports.py` | `/reports` | Intel Reports |
| `routers/retell_webhook.py` | `/webhooks/retell` | Retell Webhook |
| `routers/admin.py` | `/admin` | Admin |
| `vision/router.py` | `/vision` | Vision |

Health endpoints (`GET /`, `GET /health`) and the SSE stream (`GET /stream`) are defined directly in `main.py`.

---

## Database Schema

Two tables. Both are created automatically on startup via `init_db()` → `Base.metadata.create_all`.

### `resource_logs`

Mirrors rows from `historical_avengers_data.csv`. One row = one sensor reading.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PK, autoincrement | Row identifier |
| `timestamp` | DATETIME | NOT NULL, indexed | Reading time |
| `sector_id` | VARCHAR(100) | NOT NULL, indexed | Sector name (e.g. `Wakanda`) |
| `resource_type` | VARCHAR(100) | NOT NULL, indexed | Resource name (e.g. `Arc Reactor Cores`) |
| `stock_level` | FLOAT | NOT NULL | Current stock quantity |
| `usage_rate_hourly` | FLOAT | NOT NULL | Consumption rate (units/hour) |
| `snap_event_detected` | BOOLEAN | default `false` | Marks a Thanos Snap anomaly row |

Indexes on `timestamp`, `sector_id`, and `resource_type` cover the filtered queries used by `/resources` and `/forecast`.

### `intel_reports`

Field intelligence reports — both seeded and live-submitted.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PK, autoincrement | Row identifier |
| `report_id` | VARCHAR(100) | UNIQUE, NOT NULL, indexed | UUID from submitter |
| `hero_alias` | VARCHAR(100) | NOT NULL | Agent name or codename |
| `secure_contact` | VARCHAR(100) | NOT NULL | Contact string (phone-redacted before storage) |
| `raw_text` | TEXT | NOT NULL | Original report body |
| `redacted_text` | TEXT | nullable | PII-scrubbed version |
| `timestamp` | DATETIME | NOT NULL, indexed | Report creation time |
| `priority` | VARCHAR(50) | NOT NULL | `Routine` \| `High` \| `Avengers Level Threat` |
| `status` | VARCHAR(20) | default `pending` | `pending` \| `processed` \| `failed` |
| `extracted_sector` | VARCHAR(100) | nullable | LLM output |
| `extracted_resource` | VARCHAR(100) | nullable | LLM output |
| `extracted_urgency` | VARCHAR(50) | nullable | `critical` \| `high` \| `moderate` \| `low` |
| `extracted_summary` | TEXT | nullable | LLM output |
| `extracted_action` | TEXT | nullable | LLM output |

`report_id` uniqueness enforces deduplication — re-submitting the same UUID returns `409`.

---

## Data Flow: Intel Report Pipeline

This is the most complex flow in the system. It is shared between `POST /reports/`, `POST /reports/process-pending`, and `POST /webhooks/retell/`.

```
Raw input (REST body or Retell webhook payload)
    │
    ▼
services/redactor.py — redact_phones()
    Regex strips phone numbers (standard + vanity formats)
    → pre_redacted text
    │
    ▼
services/llm.py — redact_and_extract()
    Single OpenAI chat completion (JSON mode, temp=0.1)
    System prompt: JARVIS analyst persona
    Task 1: Replace all PII with [REDACTED]
    Task 2: Extract sector, resource, urgency, summary, action
    Context hints: hero_alias + secure_contact passed as known PII targets
    │
    ▼
_parse_and_validate()
    Parse JSON response
    Canonicalise sector → exact match to 5 canonical names if close
    Canonicalise resource → exact match to 5 canonical names if close
    Canonicalise urgency → {critical, high, moderate, low}
    │
    ▼
IntelReport row updated:
    redacted_text, extracted_sector, extracted_resource,
    extracted_urgency, extracted_summary, extracted_action
    status → "processed"  (or "failed" on exception)
    │
    ▼
SSE broadcast → report.processed  (or report.failed)
```

**Audit trail** — `redact_and_extract()` also returns a `_audit` dict containing the original text, post-regex text, the exact LLM request, model used, and raw LLM response. This is available in the service return value but is not persisted to the DB or returned by the REST API (available for debugging).

---

## Data Flow: Forecast

```
GET /forecast?sector=Wakanda&resource_type=Arc+Reactor+Cores
    │
    ▼
SELECT resource_logs WHERE sector_id=... AND resource_type=...
ORDER BY timestamp ASC LIMIT window
    │
    ▼
Snap detection
    pct_change = (stock[n] - stock[n-1]) / stock[n-1]
    Snap if pct_change <= -0.40 OR snap_event_detected == true
    │
    ├─ Full-series regression
    │   LinearRegression on last `tail` points
    │   Slope anchored to actual last stock value
    │   Projects 30 days forward at 6-hour intervals
    │
    └─ Post-snap regression (if snap found)
        Same regression but only on data from last snap onward
        More accurate for current depletion trajectory
    │
    ▼
recommended_* fields pick post-snap if available
```

The `_run_regression` helper always anchors the forecast to the **actual** last stock level (not the regression's predicted value at that point), so the dashed forecast line connects seamlessly to the solid historical line in charts.

---

## Data Flow: Vision

```
POST /vision/video  (multipart upload)
    │
    ├─ GEMINI_API_KEY set?
    │   YES → vision/gemini.py
    │           Full video bytes → Gemini 2.5 Flash API
    │           asyncio.to_thread (non-blocking)
    │           → single text description
    │
    └─ NO  → vision/ollama.py
              OpenCV: extract frames at 1 fps, cap at VLM_MAX_FRAMES_PER_VIDEO
              Each frame base64-encoded → LLaVA via Ollama HTTP API
              → list of per-frame descriptions
```

---

## SSE Architecture

The SSE system (`sse.py`) is intentionally simple — no external message broker.

```
_sse_clients: list[asyncio.Queue]   # one Queue per connected browser tab

broadcast(event_type, payload)
    → serialise to JSON
    → put into every Queue in _sse_clients

GET /stream (one per client)
    → add_client(queue)
    → loop:
        wait for queue.get() with 15s timeout
        if timeout → yield ": keepalive\n\n"
        else       → yield f"data: {message}\n\n"
    → on disconnect: remove_client(queue)
```

**Limitation:** events are not persisted and not replayed on reconnect. Clients that disconnect and reconnect miss any events that fired while they were offline. To recover state, clients should refetch the relevant REST endpoints (e.g. `GET /resources/latest`, `GET /reports/`) after reconnecting.

---

## Configuration & Secrets

Settings are loaded from `.env` via `pydantic-settings` (`config.py`). All settings have defaults, so the app starts without a `.env` file — but LLM, voice, and vision features will be non-functional without the relevant API keys.

See [configuration.md](./configuration.md) for the full variable reference.

---

## Startup Sequence

```
uvicorn starts main:app
    │
    ├─ Middleware registered (CORS)
    ├─ Routers mounted
    │
    └─ @app.on_event("startup") → on_startup()
            └─ init_db()
                    └─ engine.begin() → Base.metadata.create_all
                       (creates tables if they don't exist — no-op if already present)
```

No migration framework is used. Schema changes require manual `ALTER TABLE` or a `reset-and-seed`.
