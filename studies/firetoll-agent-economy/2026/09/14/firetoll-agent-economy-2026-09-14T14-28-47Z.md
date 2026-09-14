# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window: 2026-09-14T13:23:47Z to 2026-09-14T14:28:47Z (last 65 minutes)
- Comparison window: 2026-09-14T12:18:47Z to 2026-09-14T13:23:47Z
- Firetoll session: 13 (live)

## 2) KPI SNAPSHOT
- total_flows_last_hour: **527**
- unique_hosts_last_hour: **5**
- success_rate = (2xx + 3xx) / total: **0.9981** (526/527)
- friction_rate = (4xx + 5xx) / total: **0.0019** (1/527)
- policy_pressure_index_raw = 403*2 + 429*3 + 401*1 + 5xx*1: **0**
- policy_pressure_index_normalized = raw / total: **0.0000**

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: 473
- api.godaddy.com: 22
- grug402.dev: 21
- openrouter.ai: 9
- iam.byterover.dev: 2

## 4) EDGE/POLICY FRICTION CHANGES
- 401: 0 (prev 0, Δ +0)
- 403: 0 (prev 0, Δ +0)
- 429: 0 (prev 0, Δ +0)
- 5xx: 0 (prev 0, Δ +0)
- friction_rate Δ: -0.0000 (current 0.0019 vs prev 0.0019)
- policy_pressure_index_normalized Δ: +0.0000 (current 0.0000 vs prev 0.0000)

## 5) SPOTLIGHT DOMAIN STATUS
- api.telegram.org: 473 flows; status counts 200:473
- api.godaddy.com: 22 flows; status counts 200:22
- grug402.dev: 21 flows; status counts 200:21

## 6) INTERPRETATION (inference)
- Flow volume is concentrated in recurrent infrastructure hosts, which is consistent with ongoing automated agent operations.
- A single 402 was observed, but policy-pressure weighted signals (401/403/429/5xx) remained zero in both windows.

## 7) LIMITS & NON-OBSERVABILITY
- This report is based on Firetoll flow metadata only.
- Not observed from metadata alone: payload meaning, identity, intent, payment settlement success, or business outcomes.
- Capture configuration limits apply (including no websocket frame capture; potential body truncation in general capture settings).

## 8) PUBLISH STATUS
- Local report path: `/app/reports/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T14-28-47Z.md`
- Wiki file path: `studies/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T14-28-47Z.md`
- Git branch: master
- Commit SHA: `018aff7b1cae04af275bf3ac4b35a3992a1c7ae0`
- Push result: success (master -> master)
