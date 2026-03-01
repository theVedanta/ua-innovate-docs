# API — Forecast (`/forecast`)

ML-powered resource exhaustion predictions using linear regression on stock level history. Snap events (sudden ~50% drops) are detected and handled separately to produce a more accurate post-event forecast.

---

## How It Works

1. Fetches up to `window` most-recent readings for the given sector + resource.
2. Detects Snap events — any reading where stock drops ≥ 40% from the prior reading, or where `snap_event_detected` is `true` in the raw data.
3. Runs **two** linear regressions:
   - **Full-series** — all data points (uses the last `tail` points for slope fitting).
   - **Post-snap** — only data from the last Snap event onward (more accurate when a snap occurred).
4. The forecast line is *anchored* to the actual last stock value so the dashed projection connects seamlessly to the historical chart line.
5. Returns both regressions plus a `recommended_*` convenience field that automatically picks the better one.

---

## Endpoints

### `GET /forecast`

Run a forecast for a single sector + resource combination.

**Query Parameters**

| Parameter | Type | Required | Default | Constraints | Description |
|---|---|---|---|---|---|
| `sector` | string | Yes | — | — | Sector ID, e.g. `Wakanda` |
| `resource_type` | string | Yes | — | — | Resource, e.g. `Arc Reactor Cores` |
| `window` | integer | No | `200` | 3 – 1000 | Number of most-recent DB readings to fetch |
| `tail` | integer | No | `48` | 3 – 500 | Number of readings (from the tail) to regress on |

**Response `200`**

```json
{
  "sector": "Wakanda",
  "resource_type": "Arc Reactor Cores",
  "data_points_used": 200,
  "current_stock": 523.16,
  "avg_usage_rate_hourly": 4.8517,
  "naive_exhaustion_date": "2026-01-22T10:00:00",
  "snap_events_detected": [
    {
      "timestamp": "2026-01-09T06:00:00",
      "stock_before": 652.4,
      "stock_after": 326.2,
      "drop_pct": -50.0
    }
  ],
  "full_series_forecast": {
    "slope_per_hour": -2.14,
    "r2_score": 0.91,
    "predicted_exhaustion_date": "2026-01-24T08:00:00",
    "forecast_points": [
      { "timestamp": "2026-01-17T15:00:00", "predicted_stock": 523.16 },
      { "timestamp": "2026-01-17T21:00:00", "predicted_stock": 510.3 }
    ]
  },
  "post_snap_forecast": {
    "slope_per_hour": -3.81,
    "r2_score": 0.95,
    "predicted_exhaustion_date": "2026-01-20T14:00:00",
    "forecast_points": [
      { "timestamp": "2026-01-17T15:00:00", "predicted_stock": 523.16 },
      { "timestamp": "2026-01-17T21:00:00", "predicted_stock": 500.22 }
    ]
  },
  "recommended_exhaustion_date": "2026-01-20T14:00:00",
  "recommended_forecast_points": [
    { "timestamp": "2026-01-17T15:00:00", "predicted_stock": 523.16 },
    { "timestamp": "2026-01-17T21:00:00", "predicted_stock": 500.22 }
  ]
}
```

**Field Reference**

| Field | Description |
|---|---|
| `naive_exhaustion_date` | Simple estimate: `current_stock / avg_usage_rate`. No regression. |
| `full_series_forecast` | Regression over all fetched data points. |
| `post_snap_forecast` | Regression over data from the last Snap onward. `null` if no snap detected or insufficient post-snap data. |
| `recommended_exhaustion_date` | Use this. Picks `post_snap_forecast` if available, otherwise `full_series_forecast`. |
| `recommended_forecast_points` | Matching forecast points array for the recommended forecast. |
| `slope_per_hour` | Rate of stock change per hour (negative = depleting). |
| `r2_score` | Regression fit quality (0–1, higher is better). |
| `forecast_points` | 30-day projection at 6-hour intervals, stopping at zero. |

**Errors**

| Status | Reason |
|---|---|
| `404` | No data found for the given `sector` + `resource_type` |
| `422` | Fewer than 3 data points — cannot run regression |

---

### `GET /forecast/summary`

Return an urgency-ranked summary across **all** sector + resource combinations. Use this for dashboard overview cards.

Urgency is computed relative to the **last data timestamp** in the DB (not wall-clock time), since the dataset is fictional future data.

**Response `200`**

```json
{
  "count": 5,
  "summaries": [
    {
      "sector": "Avengers Compound",
      "resource_type": "Medical Kits",
      "current_stock": 580.79,
      "avg_usage_rate_hourly": 5.09,
      "predicted_exhaustion_date": "2026-01-20T10:00:00",
      "days_remaining": 3,
      "urgency": "critical"
    },
    {
      "sector": "Sokovia",
      "resource_type": "Pym Particles",
      "current_stock": 1240.0,
      "avg_usage_rate_hourly": 3.2,
      "predicted_exhaustion_date": "2026-01-24T06:00:00",
      "days_remaining": 7,
      "urgency": "warning"
    }
  ]
}
```

Results are sorted by urgency: `critical` → `warning` → `stable` → `unknown`.

**Urgency Thresholds**

| Value | Condition |
|---|---|
| `critical` | ≤ 3 days remaining |
| `warning` | ≤ 7 days remaining |
| `stable` | > 7 days remaining |
| `unknown` | Could not compute an exhaustion date |

---

## Frontend Usage Notes

### Charting a forecast

- Plot historical `stock_level` values from `GET /resources/` as a **solid line**.
- Extend the chart with `recommended_forecast_points` as a **dashed line** — it starts anchored exactly at the last real data point.
- Mark each `snap_events_detected[].timestamp` as a **vertical red annotation** on the chart.
- Show `recommended_exhaustion_date` as a labelled vertical marker (e.g. orange dashed line).

### Dashboard cards

Use `GET /forecast/summary` — one request gives urgency status for all sectors. Colour-code by `urgency`:

| `urgency` | Suggested colour |
|---|---|
| `critical` | Red |
| `warning` | Amber |
| `stable` | Green |
| `unknown` | Grey |
