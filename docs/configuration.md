# Configuration — Environment Variables

All settings are loaded from a `.env` file in the `backend/` directory via `pydantic-settings`. Every variable has a default so the server starts without a `.env` file, but LLM, vision, and voice features require their respective API keys to function.

---

## `.env` Template

```
# ── Database ────────────────────────────────────────────────────────────────
DATABASE_URL=postgresql+asyncpg://sentinel:sentinel@localhost:5432/sentinel

# ── OpenAI ──────────────────────────────────────────────────────────────────
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini

# ── Retell AI ────────────────────────────────────────────────────────────────
RETELL_API_KEY=
RETELL_OUTBOUND_AGENT_ID=
RETELL_OUTBOUND_FROM_NUMBER=+14157774444
RETELL_ADMIN_PHONE_NUMBER=+14157775555

# ── Vision — Gemini (preferred for video) ────────────────────────────────────
GEMINI_API_KEY=
GEMINI_VIDEO_MODEL=gemini-2.5-flash

# ── Vision — LLaVA via Ollama (fallback / images) ────────────────────────────
OLLAMA_BASE_URL=http://localhost:11434
VLM_MODEL=llava
VLM_MAX_FRAMES_PER_VIDEO=16

# ── App ──────────────────────────────────────────────────────────────────────
CORS_ORIGINS=["http://localhost:3000"]
DEBUG=true
```

---

## Variable Reference

### Database

| Variable | Default | Required | Description |
|---|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://sentinel:sentinel@localhost:5432/sentinel` | Yes | Full async SQLAlchemy connection string. Must use the `asyncpg` driver. |

The database and user can be created with:

```sql
CREATE USER sentinel WITH PASSWORD 'sentinel';
CREATE DATABASE sentinel OWNER sentinel;
```

---

### OpenAI

| Variable | Default | Required | Description |
|---|---|---|---|
| `OPENAI_API_KEY` | `""` | Yes (for report processing) | OpenAI secret key. Without this, `POST /reports/` and `POST /reports/process-pending` will fail with a 502. |
| `OPENAI_MODEL` | `gpt-4o-mini` | No | Model used for PII redaction and intel extraction. Must support JSON mode (`response_format: { type: "json_object" }`). |

The LLM call runs at `temperature=0.1` with a `max_tokens=600` cap. Any OpenAI chat model with JSON mode support works — `gpt-4o-mini` is the default for cost efficiency.

---

### Retell AI

All four variables must be set for outbound admin alert calls to fire. If any are missing, the outbound trigger is silently skipped (inbound webhook processing continues normally).

| Variable | Default | Required | Description |
|---|---|---|---|
| `RETELL_API_KEY` | `""` | For outbound calls | Retell platform API key. |
| `RETELL_OUTBOUND_AGENT_ID` | `""` | For outbound calls | ID of the alert agent configured in the Retell dashboard. |
| `RETELL_OUTBOUND_FROM_NUMBER` | `""` | For outbound calls | E.164 number to call from (e.g. `+14157774444`). Must be a number registered in Retell. |
| `RETELL_ADMIN_PHONE_NUMBER` | `""` | For outbound calls | E.164 number to call when a critical report is received (e.g. `+14157775555`). |

Inbound webhook processing (`POST /webhooks/retell/`) works without any Retell config — it only needs `OPENAI_API_KEY` to run the LLM pipeline.

---

### Vision — Gemini

| Variable | Default | Required | Description |
|---|---|---|---|
| `GEMINI_API_KEY` | `""` | For Gemini video analysis | Google AI API key. When set, `POST /vision/video` uses Gemini instead of Ollama. |
| `GEMINI_VIDEO_MODEL` | `gemini-2.5-flash` | No | Gemini model for video understanding. |

Gemini is the preferred backend for video — it processes the full video in a single API call without frame sampling. When `GEMINI_API_KEY` is not set, the system falls back to LLaVA via Ollama.

---

### Vision — Ollama / LLaVA

| Variable | Default | Required | Description |
|---|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | For Ollama video/image | Base URL of the running Ollama instance. |
| `VLM_MODEL` | `llava` | No | LLaVA model name as registered in Ollama. |
| `VLM_MAX_FRAMES_PER_VIDEO` | `16` | No | Maximum number of frames sampled from a video (1 fps, capped at this value). Lower values are faster but less detailed. |

LLaVA is used for:
- **All image analysis** (`POST /vision/image`) — regardless of whether Gemini is configured.
- **Video analysis** (`POST /vision/video`) — only when `GEMINI_API_KEY` is not set.

Start Ollama with the LLaVA model before using either vision endpoint:

```bash
ollama run llava
```

---

### App

| Variable | Default | Required | Description |
|---|---|---|---|
| `CORS_ORIGINS` | `["http://localhost:3000"]` | No | JSON array of allowed origins for CORS. Add your production frontend URL here. |
| `DEBUG` | `true` | No | When `true`, SQLAlchemy echoes all SQL statements to stdout. Set to `false` in production. |

`CORS_ORIGINS` accepts any valid JSON array string:

```
CORS_ORIGINS=["http://localhost:3000","https://sentinel.example.com"]
```

---

## Feature Availability by Config

| Feature | Variables needed |
|---|---|
| Resource data (`/resources`, `/forecast`) | `DATABASE_URL` |
| Intel report processing (`/reports`) | `DATABASE_URL`, `OPENAI_API_KEY` |
| Real-time SSE (`/stream`) | None |
| Video analysis — Gemini | `GEMINI_API_KEY` |
| Video analysis — Ollama | Ollama running with `llava` |
| Image analysis | Ollama running with `llava` |
| Retell inbound webhook | `DATABASE_URL`, `OPENAI_API_KEY` |
| Retell outbound admin alert | All four `RETELL_*` variables |

---

## Security Notes

- Never commit `.env` to version control. It is listed in `.gitignore`.
- `OPENAI_API_KEY` and `RETELL_API_KEY` are credentials — treat them as secrets.
- `DEBUG=true` logs all SQL queries. Disable in any environment where logs are externally visible.
- `CORS_ORIGINS` should be restricted to your actual frontend origins in production — avoid `["*"]`.
