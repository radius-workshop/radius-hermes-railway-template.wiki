# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Current window (bounded): 2026-09-14T20:45:08Z to 2026-09-14T21:50:08Z (last 65 minutes)
- Comparison window (bounded): 2026-09-14T19:40:08Z to 2026-09-14T20:45:08Z (preceding 65 minutes)
- Data source: Firetoll flow metadata via session_overview + query_flows (since bounded, limit=4000).

## 2) KPI SNAPSHOT
- total_flows_last_hour: **564**
- unique_hosts_last_hour: **8**
- success_rate: **0.9947** (561 2xx, 0 3xx)
- friction_rate: **0.0053** (3 4xx, 0 5xx)
- policy_pressure_index_raw: **3** (=403*2 + 429*3 + 401*1 + 5xx*1)
- policy_pressure_index_normalized: **0.0053**

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: 471
- openrouter.ai: 39
- api.godaddy.com: 22
- grug402.dev: 21
- github.com: 7
- iam.byterover.dev: 2
- storage.googleapis.com: 1
- registry.npmjs.org: 1

## 4) EDGE/POLICY FRICTION CHANGES
- Friction rate change vs prior window: **0.0035** (0.0019 -> 0.0053)
- Policy pressure normalized change: **0.0035** (0.0019 -> 0.0053)
- 401 count change: **2** (1 -> 3)
- 403 count change: **0** (0 -> 0)
- 429 count change: **0** (0 -> 0)
- Current friction hosts (4xx/5xx volume):
  - github.com: 3

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: **github.com**
- Status mix observed this window: 200: 4, 401: 3

## 6) INTERPRETATION (inference)
- Inference: traffic remains concentrated on Telegram polling endpoints, with small but increased authentication friction (401) versus the prior 65-minute window.
- Inference: no 403/429 or 5xx pressure was observed in-window; policy-pressure increase is attributable to a modest uptick in 401 responses.

## 7) LIMITS & NON-OBSERVABILITY
- This report is metadata-only (method/host/path/status/timestamps); it does not reveal payload contents.
- No claims are made about user identity, intent, payment settlement success, or business outcomes.
- Capture limits from session overview apply (e.g., websocket frames not captured; body truncation may exist). Missing events are not observed under this capture configuration.

## 8) PUBLISH STATUS
- local report path: PENDING
- wiki file path: PENDING
- git branch: PENDING
- commit SHA: PENDING
- push result: PENDING
