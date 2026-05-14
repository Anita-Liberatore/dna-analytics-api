# DnA Analytics API — Mock Newspaper Analytics

Static JSON dataset simulating an analytics backend for the **DnA** online newspaper.
30 days of daily data (April 2025) — subscriptions, impressions, clicks and average time on site.

## Endpoint

```
GET https://raw.githubusercontent.com/Anita-Liberatore/dna-analytics-api/master/analytics.json
```

## Usage with Axios

```js
import axios from 'axios'

const API = 'https://raw.githubusercontent.com/Anita-Liberatore/dna-analytics-api/master/analytics.json'

const { data } = await axios.get(API)
// data.subscriptions.total  → 4821
// data.subscriptions.data   → [{ date: "2025-04-01", value: 142 }, …]
// data.impressions.total    → 344820
// data.clicks.total         → 22418
// data.avgTime.total        → 196
```

---

## Response schema

The root object has one key per metric. Each metric follows the same shape:

```json
{
  "subscriptions": {
    "total": 4821,
    "data": [
      { "date": "2025-04-01", "value": 142 },
      { "date": "2025-04-02", "value": 138 }
    ]
  },
  "impressions": { "total": 344820, "data": [ … ] },
  "clicks":      { "total": 22418,  "data": [ … ] },
  "avgTime":     { "total": 196,    "data": [ … ] }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `total` | number | Overall aggregate for the period |
| `data` | array | 30 daily data points |
| `data[].date` | string | ISO date `YYYY-MM-DD` |
| `data[].value` | number | Metric value for that day |

> `avgTime.total` is the overall average session duration in **seconds**.

---

## App requirements

Build a **Vue.js dashboard** with:

| Feature | Description |
|---------|-------------|
| **Metric tiles** | 4 clickable cards — Subscriptions, Impressions, Clicks, Avg Time |
| **Line chart** | Updates to show the selected metric's 30-day trend (use Chart.js or similar) |
| **Totals** | Each tile displays the metric's `total` value |

**Recommended charting library:** [Chart.js](https://www.chartjs.org/) via `vue-chartjs`

```bash
npm install chart.js vue-chartjs
```

**Bonus:** Make impressions live — increment the displayed total by 5 every 2 seconds:

```js
import { onMounted, onUnmounted } from 'vue'

let timer
onMounted(() => {
  timer = setInterval(() => { liveImpressions.value += 5 }, 2000)
})
onUnmounted(() => clearInterval(timer))
```

---

## Metrics overview — April 2025

| Metric | Total | Range (daily) |
|--------|-------|---------------|
| Subscriptions | 4,821 | 74 – 238 |
| Impressions | 344,820 | 4,900 – 18,200 |
| Clicks | 22,418 | 265 – 1,032 |
| Avg Time | 196 s | 148 s – 238 s |
