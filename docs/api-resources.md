# API — Resources (`/resources`)

Historical stock level data sourced from `historical_avengers_data.csv`. Use these endpoints for charting time-series data and populating dashboard summary cards.

---

## Endpoints

### `GET /resources/`

Return historical resource readings, ordered oldest → newest.

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `sector` | string | No | — | Filter by sector ID (e.g. `New Asgard`) |
| `resource_type` | string | No | — | Filter by resource (e.g. `Vibranium (kg)`) |
| `limit` | integer | No | `1000` | Max rows to return (max `10000`) |

**Response `200`**

```json
{
  "sector": "New Asgard",
  "resource_type": "Vibranium (kg)",
  "count": 1000,
  "data": [
    {
      "id": 1,
      "timestamp": "2026-01-01T00:00:00",
      "sector_id": "New Asgard",
      "resource_type": "Vibranium (kg)",
      "stock_level": 2500.0,
      "usage_rate_hourly": 6.43,
      "snap_event_detected": false
    }
  ]
}
```

> `snap_event_detected: true` marks a "Thanos Snap" anomaly — a ~50% sudden stock drop. Use this flag to annotate charts with a vertical red marker.

---

### `GET /resources/sectors`

Return all unique sector IDs present in the database.

**Response `200`**

```json
{
  "sectors": [
    "Avengers Compound",
    "New Asgard",
    "Sanctum Sanctorum",
    "Sokovia",
    "Wakanda"
  ]
}
```

---

### `GET /resources/resource-types`

Return all unique resource types, optionally scoped to a specific sector.

**Query Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sector` | string | No | Scope results to a single sector |

**Response `200`**

```json
{
  "resource_types": [
    "Arc Reactor Cores",
    "Clean Water (L)",
    "Medical Kits",
    "Pym Particles",
    "Vibranium (kg)"
  ]
}
```

---

### `GET /resources/latest`

Return the single most-recent reading for every sector + resource combination. Use this for dashboard summary cards.

**Response `200`**

```json
{
  "count": 5,
  "data": [
    {
      "sector_id": "Wakanda",
      "resource_type": "Arc Reactor Cores",
      "stock_level": 523.16,
      "usage_rate_hourly": 4.85,
      "snap_event_detected": false,
      "timestamp": "2026-01-17T15:00:00"
    }
  ]
}
```

---

### `POST /resources/`

Add a single new resource reading. Broadcasts a `resource.created` SSE event to all connected clients.

**Request Body**

```json
{
  "timestamp": "2026-01-18T00:00:00",
  "sector_id": "Wakanda",
  "resource_type": "Arc Reactor Cores",
  "stock_level": 510.0,
  "usage_rate_hourly": 4.85,
  "snap_event_detected": false
}
```

**Response `201`**

```json
{
  "status": "created",
  "id": 10001,
  "sector": "Wakanda",
  "resource_type": "Arc Reactor Cores",
  "stock_level": 510.0,
  "timestamp": "2026-01-18T00:00:00"
}
```

---

### `POST /resources/bulk`

Add multiple resource readings in one request. Broadcasts a single `resource.bulk_created` SSE event when complete.

**Request Body** — array of resource objects (same shape as `POST /resources/`)

**Response `201`**

```json
{
  "status": "created",
  "count": 3,
  "sectors": ["Wakanda", "Sokovia"]
}
```

**Errors**

| Status | Reason |
|---|---|
| `400` | Empty payload array |

---

### `DELETE /resources/`

Delete resource readings matching the given filters. At least one of `sector` or `resource_type` must be provided to prevent accidental full table wipes.

If `percentage` is specified, only that fraction of matching rows is deleted (oldest first). Without `percentage`, **all** matching rows are deleted.

Broadcasts a `resource.deleted` SSE event.

**Query Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sector` | string | No* | Filter by sector |
| `resource_type` | string | No* | Filter by resource type |
| `percentage` | float (0–100) | No | Delete only this % of rows (oldest first) |

\* At least one of `sector` or `resource_type` is required.

**Response `200`**

```json
{
  "status": "deleted",
  "deleted": 500,
  "remaining": 500,
  "sector": "Wakanda",
  "resource_type": "Arc Reactor Cores",
  "percentage": 50.0
}
```

**Errors**

| Status | Reason |
|---|---|
| `400` | Neither `sector` nor `resource_type` provided |

---

### `DELETE /resources/by-sector/{sector}`

Convenience endpoint — delete a percentage of rows for a given sector (oldest first). Default is 50%.

Broadcasts a `resource.deleted` SSE event.

**Path Parameters**

| Parameter | Description |
|---|---|
| `sector` | Sector ID (URL-encoded) |

**Query Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `percentage` | float (0–100) | `50` | Fraction of rows to delete |

**Response `200`**

```json
{
  "status": "deleted",
  "sector": "Wakanda",
  "deleted": 1000,
  "remaining": 1000,
  "percentage": 50.0
}
```

**Errors**

| Status | Reason |
|---|---|
| `404` | No data found for the given sector |

---

### `DELETE /resources/all-sectors`

Delete a percentage of rows from **every** sector simultaneously (oldest first). Default is 50%. Useful for live-demo scenarios.

Broadcasts a single `resource.bulk_deleted` SSE event.

**Query Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `percentage` | float (0–100) | `50` | Fraction to delete from each sector |

**Response `200`**

```json
{
  "status": "deleted",
  "total_deleted": 5000,
  "percentage": 50.0,
  "per_sector": {
    "Wakanda":             { "deleted": 1000, "remaining": 1000 },
    "New Asgard":          { "deleted": 1000, "remaining": 1000 },
    "Sokovia":             { "deleted": 1000, "remaining": 1000 },
    "Sanctum Sanctorum":   { "deleted": 1000, "remaining": 1000 },
    "Avengers Compound":   { "deleted": 1000, "remaining": 1000 }
  }
}
```

---

## SSE Events Emitted

| Event type | Trigger |
|---|---|
| `resource.created` | `POST /resources/` |
| `resource.bulk_created` | `POST /resources/bulk` |
| `resource.deleted` | `DELETE /resources/` or `DELETE /resources/by-sector/{sector}` |
| `resource.bulk_deleted` | `DELETE /resources/all-sectors` |

See [api-sse.md](./api-sse.md) for the full event payload shapes.
