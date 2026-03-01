# Project Sentinel — Backend Overview

**FastAPI** backend for Project Sentinel, a crisis resource management command & control system. Tracks resource stock levels across 5 global sectors, processes field intelligence reports through an LLM pipeline, and pushes live updates to connected dashboards via Server-Sent Events.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI + Uvicorn |
| Database | PostgreSQL (async via SQLAlchemy + asyncpg) |
| ML | scikit-learn (LinearRegression) |
| LLM | OpenAI (`gpt-4o-mini`) |
| Vision | Gemini 2.5 Flash / LLaVA via Ollama |
| Voice | Retell AI (inbound + outbound calls) |
| Real-time | Server-Sent Events (SSE) |

---

## Project Structure

```
backend/
├── main.py              # App entry point, CORS, SSE stream, router wiring
├── config.py            # Settings (env vars via pydantic-settings)
├── sse.py               # In-memory SSE client registry + broadcast
├── seed.py              # One-shot DB seeder (CSV + JSON → Postgres)
├── db/
│   ├── database.py      # Async engine, session factory, init_db
│   └── models.py        # SQLAlchemy ORM models (ResourceLog, IntelReport)
├── routers/
│   ├── resources.py     # GET/POST/DELETE /resources — stock level data
│   ├── forecast.py      # GET /forecast — ML exhaustion predictions
│   ├── reports.py       # GET/POST /reports — field intel pipeline
│   ├── admin.py         # POST /admin/reset-and-seed
│   └── retell_webhook.py# POST /webhooks/retell — voice call integration
├── services/
│   ├── llm.py           # Combined PII redaction + intel extraction (OpenAI)
│   └── redactor.py      # Regex phone-number redaction (pre-LLM step)
└── vision/
    ├── router.py        # POST /vision/video and /vision/image
    ├── gemini.py        # Gemini 2.5 Flash video analysis
    ├── ollama.py        # LLaVA/Ollama image + video (frame sampling)
    └── constants.py     # MIME types, prompts
```

---

## Sectors & Resources

Each sector tracks exactly one canonical resource in the historical dataset:

| Sector | Resource |
|---|---|
| `New Asgard` | `Vibranium (kg)` |
| `Wakanda` | `Arc Reactor Cores` |
| `Sokovia` | `Pym Particles` |
| `Sanctum Sanctorum` | `Clean Water (L)` |
| `Avengers Compound` | `Medical Kits` |

These names are exact — URL-encode spaces and parentheses when used as query parameters.

---

## Base URL

```
http://localhost:8000
```

Interactive Swagger UI: `http://localhost:8000/docs`

---

## Docs Index

| Document | Coverage |
|---|---|
| [api-resources.md](./api-resources.md) | `/resources` — stock level data |
| [api-forecast.md](./api-forecast.md) | `/forecast` — ML predictions |
| [api-reports.md](./api-reports.md) | `/reports` — intel report pipeline |
| [api-sse.md](./api-sse.md) | `/stream` — real-time SSE events |
| [api-vision.md](./api-vision.md) | `/vision` — video/image analysis |
| [api-admin.md](./api-admin.md) | `/admin` + `/webhooks/retell` |
| [architecture.md](./architecture.md) | Data flow, services, DB schema |
| [configuration.md](./configuration.md) | Environment variables |

---

## Quick Start

```bash
# 1. Install dependencies
uv sync

# 2. Copy and fill in environment variables
cp .env.example .env

# 3. Start Postgres (default: sentinel:sentinel@localhost:5432/sentinel)

# 4. Seed the database
uv run seed.py

# 5. Run the server
uv run uvicorn main:app --reload --port 8000
```

Tables are created automatically on startup via `init_db()`. Re-seed at any time with `POST /admin/reset-and-seed`.
