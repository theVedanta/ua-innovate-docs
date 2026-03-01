# API — Vision (`/vision`)

Visual analysis endpoints for uploaded images and videos. Supports two backends depending on configuration:

- **Gemini 2.5 Flash** (preferred) — full-video upload, single summary, no frame sampling. Requires `GEMINI_API_KEY`.
- **LLaVA via Ollama** (fallback) — local VLM, samples frames from video or processes images directly. Requires `ollama run llava`.

---

## Endpoints

### `POST /vision/video`

Upload a video file and receive a text description of its content.

**Backend selection** — automatic:

| Condition | Backend used |
|---|---|
| `GEMINI_API_KEY` is set | Gemini 2.5 Flash |
| `GEMINI_API_KEY` is not set | LLaVA via Ollama |

**Request** — `multipart/form-data`

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | binary | Yes | Video file (MP4, WebM, or MOV) |

**Response `200` — Gemini backend**

```json
{
  "filename": "incident_footage.mp4",
  "description": "The video shows a warehouse facility with rapidly depleting shelf inventory. Personnel are seen evacuating the premises. An energy pulse consistent with a Snap event is visible at 0:23."
}
```

**Response `200` — Ollama/LLaVA backend**

When Gemini is not configured, the video is sampled at 1 frame per second (capped at `VLM_MAX_FRAMES_PER_VIDEO`, default `16`). Each frame is described individually.

```json
{
  "filename": "incident_footage.mp4",
  "frames": [
    {
      "frame_index": 0,
      "timestamp_sec": 0,
      "description": "A warehouse interior with full shelving units."
    },
    {
      "frame_index": 1,
      "timestamp_sec": 1,
      "description": "Shelving units appear partially empty. Workers are moving quickly."
    }
  ]
}
```

**Errors**

| Status | Reason |
|---|---|
| `400` | Unsupported file type (not MP4, WebM, or MOV) |
| `400` | Empty file uploaded |
| `502` | Gemini API error |
| `502` | Ollama/LLaVA error (check that Ollama is running with `llava`) |

---

### `POST /vision/image`

Upload an image file and receive a text description via LLaVA.

> Image analysis always uses LLaVA via Ollama regardless of `GEMINI_API_KEY`.

**Request** — `multipart/form-data`

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | binary | Yes | Image file (JPEG, PNG, or WebP) |

**Response `200`**

```json
{
  "filename": "sector_damage.jpg",
  "description": "The image depicts a heavily damaged urban environment. Several structures have collapsed and a purple energy residue is visible on the ground, consistent with an Infinity Stone discharge."
}
```

**Errors**

| Status | Reason |
|---|---|
| `400` | Unsupported file type (not JPEG, PNG, or WebP) |
| `400` | Empty file uploaded |
| `502` | Ollama/LLaVA error (check that Ollama is running with `llava`) |

---

## Supported File Types

### Video

| Format | MIME Type |
|---|---|
| MP4 | `video/mp4` |
| WebM | `video/webm` |
| MOV | `video/quicktime` |

### Image

| Format | MIME Type |
|---|---|
| JPEG | `image/jpeg` |
| PNG | `image/png` |
| WebP | `image/webp` |

---

## Configuration

All vision settings are controlled via environment variables (see [configuration.md](./configuration.md)):

| Variable | Description | Default |
|---|---|---|
| `GEMINI_API_KEY` | Enables Gemini backend for video analysis | `""` (disabled) |
| `GEMINI_VIDEO_MODEL` | Gemini model to use | `gemini-2.5-flash` |
| `OLLAMA_BASE_URL` | Base URL for local Ollama instance | `http://localhost:11434` |
| `VLM_MODEL` | LLaVA model name in Ollama | `llava` |
| `VLM_MAX_FRAMES_PER_VIDEO` | Max frames sampled per video (Ollama only) | `16` |

---

## Backend Details

### Gemini 2.5 Flash (`vision/gemini.py`)

- The entire video file is uploaded as raw bytes in a single API call.
- No frame sampling — Gemini receives and processes the full video natively.
- The synchronous `google-genai` SDK call is run in a thread (`asyncio.to_thread`) to avoid blocking the event loop.
- MIME type is inferred from the filename extension if not provided by the upload.

### LLaVA via Ollama (`vision/ollama.py`)

- **Video**: frames are extracted using OpenCV at 1 fps, capped by `VLM_MAX_FRAMES_PER_VIDEO`. Each frame is base64-encoded and sent to the LLaVA model individually.
- **Image**: the image bytes are base64-encoded and sent to LLaVA in a single request.
- Requires a running Ollama instance with the `llava` model pulled:

  ```
  ollama run llava
  ```

---

## Frontend Usage

### Uploading a video (fetch)

```js
const form = new FormData();
form.append("file", videoFile);

const res = await fetch("http://localhost:8000/vision/video", {
  method: "POST",
  body: form,
});

const { description, frames } = await res.json();

// Gemini response — single string
if (description) console.log(description);

// Ollama response — per-frame array
if (frames) frames.forEach(f => console.log(`[${f.timestamp_sec}s] ${f.description}`));
```

### Uploading an image (fetch)

```js
const form = new FormData();
form.append("file", imageFile);

const res = await fetch("http://localhost:8000/vision/image", {
  method: "POST",
  body: form,
});

const { description } = await res.json();
console.log(description);
```
