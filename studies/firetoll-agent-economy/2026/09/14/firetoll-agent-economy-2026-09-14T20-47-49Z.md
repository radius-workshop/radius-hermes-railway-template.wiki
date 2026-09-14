# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Window: 2026-09-14T19:42:13Z to 2026-09-14T20:47:13Z (last 65 minutes)
- Source: Firetoll flow metadata (session 13, live)

## KPI SNAPSHOT
- total_flows_last_hour: **551**
- unique_hosts_last_hour: **8**
- success_rate: **0.9982** (550/551)
- friction_rate: **0.0018** (1/551)
- policy_pressure_index_raw: **1**
- policy_pressure_index_normalized: **0.001815**

## TOP HOSTS BY VOLUME
- api.telegram.org: 472
- openrouter.ai: 27
- api.godaddy.com: 22
- grug402.dev: 21
- github.com: 5
- iam.byterover.dev: 2
- storage.googleapis.com: 1
- registry.npmjs.org: 1

## EDGE/POLICY FRICTION CHANGES
- Current window policy/friction statuses: 401=1, 403=0, 429=0, 5xx=0.
- Prior 65-minute baseline (2026-09-14T18:37:13Z to 2026-09-14T19:42:13Z): 401=0, 403=0, 429=0, 5xx=0.
- Net change: +1 on 401, no observed increase in 403/429/5xx.

## SPOTLIGHT DOMAIN STATUS
- Domain: **api.godaddy.com**
- Observed flow volume: 22
- Observed status mix: 200=22.
- Observed in this window as steady 200-only traffic; no policy-error codes on this host in-window.

## INTERPRETATION (inference)
- The hourly surface shows high transport reliability with very low policy pressure concentrated in a single 401 event.
- Traffic concentration remains heavily skewed to Telegram polling, with smaller but consistent model/API and domain API activity.

## LIMITS & NON-OBSERVABILITY
- This report uses network metadata only (method/host/path/status/timestamps/app attribution).
- Not observed under this capture configuration: request/response intent, payload semantics, user identity, payment settlement success, and business outcomes.
- Firetoll session limits noted by overview: websocket frames not captured; large bodies may be truncated; findings are metadata-level signals.

## PUBLISH STATUS
- local report path: PENDING
- wiki file path: PENDING
- git branch: PENDING
- commit SHA: PENDING
- push result: PENDING
