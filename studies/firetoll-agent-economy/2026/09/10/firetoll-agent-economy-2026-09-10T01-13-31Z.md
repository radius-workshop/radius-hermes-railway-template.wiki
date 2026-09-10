# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Current bounded window (65m): **2026-09-10 00:07:24Z -> 2026-09-10 01:12:24Z**
- Previous comparison window (65m): **2026-09-09 23:02:24Z -> 2026-09-10 00:07:24Z**
- Scope method: `query_flows(since=1788998844, limit=5000)` plus comparison pull `since=1788994944, limit=10000`, filtered locally by `created_at`.

## KPI SNAPSHOT
- total_flows_last_hour: **538**
- unique_hosts_last_hour: **6**
- success_rate ((2xx+3xx)/total): **99.81%**
- friction_rate ((4xx+5xx)/total): **0.19%**
- policy_pressure_index_raw (403*2 + 429*3 + 401 + 5xx): **1**
- policy_pressure_index_normalized (raw/total): **0.001859**

## TOP HOSTS BY VOLUME
| host | flows | 2xx | 3xx | 4xx | 5xx | 401 | 403 | 429 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| api.telegram.org | 471 | 471 | 0 | 0 | 0 | 0 | 0 | 0 |
| grug402.dev | 22 | 22 | 0 | 0 | 0 | 0 | 0 | 0 |
| api.godaddy.com | 21 | 21 | 0 | 0 | 0 | 0 | 0 | 0 |
| openrouter.ai | 17 | 17 | 0 | 0 | 0 | 0 | 0 | 0 |
| github.com | 6 | 5 | 0 | 1 | 0 | 1 | 0 | 0 |
| iam.byterover.dev | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

## EDGE/POLICY FRICTION CHANGES
- 401: **1** (prev 3, d -2)
- 403: **0** (prev 0, d +0)
- 429: **0** (prev 0, d +0)
- 5xx: **0** (prev 1, d -1)
- Total friction events (4xx+5xx): **1** (prev 4, d -3)

## SPOTLIGHT DOMAIN STATUS
- **api.telegram.org**: high-volume baseline, 471/471 successful (2xx only observed).
- **api.godaddy.com**: 21/21 successful (2xx only observed).
- **github.com**: 6 flows; one 401 observed (5 successful, 1 friction).

## INTERPRETATION (inference)
- Inference: policy/edge pressure eased versus the prior 65-minute window, with fewer authentication/server-side friction events and lower normalized pressure.
- Inference: observed traffic remains concentrated in a small set of infrastructure/API hosts, with Telegram dominating request volume in this slice.

## LIMITS & NON-OBSERVABILITY
- This report is based on HTTP metadata only (method/host/path/status/timestamps/app attribution).
- No payload semantics are used here: no inference of user intent, identity, payment settlement success, or business outcomes from metadata alone.
- Firetoll session limits reported: websocket frame capture disabled; bodies >64KiB can be truncated; audit_scope covers MCP reads only.
- Observations are limited to traffic visible under the current capture configuration.

## PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T01-13-31Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T01-13-31Z.md
- git branch: master
- commit SHA: 2cab33ca3b187f6ea65d2b1fad8d0c2b4ff5d7cd
- push result: success (master -> origin/master)
