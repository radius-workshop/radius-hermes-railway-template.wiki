## OBSERVED WINDOW
- Current window: 2026-09-14T15:30:13Z to 2026-09-14T16:35:13Z (last 65 minutes)
- Baseline window: 2026-09-14T14:25:13Z to 2026-09-14T15:30:13Z (preceding 65 minutes)
- Flow query bounds: since=1789395913.4787998 limit=20000 (returned 1120 flows)

## KPI SNAPSHOT
- total_flows_last_hour: **559**
- unique_hosts_last_hour: **8**
- success_rate: **0.9982**
- friction_rate: **0.0018**
- policy_pressure_index_raw: **1**
- policy_pressure_index_normalized: **0.0018**
- Status counts: 2xx=558, 3xx=0, 4xx=1, 5xx=0, 401=1, 403=0, 429=0

## TOP HOSTS BY VOLUME
- api.telegram.org: 472
- api.godaddy.com: 22
- grug402.dev: 21
- openrouter.ai: 17
- rpc.testnet.radiustech.xyz: 16
- github.com: 5
- rpc.radiustech.xyz: 4
- iam.byterover.dev: 2

## EDGE/POLICY FRICTION CHANGES
- 4xx: 2 -> 1 (Δ -1)
- 5xx: 0 -> 0 (Δ +0)
- 401: 2 -> 1 (Δ -1)
- 403: 0 -> 0 (Δ +0)
- 429: 0 -> 0 (Δ +0)
- Policy pressure index: 2 (0.0036) -> 1 (0.0018)

## SPOTLIGHT DOMAIN STATUS
- Host: **github.com**
- Volume in current window: 5 flows
- Observed status breakdown: {'200': 4, '401': 1}

## INTERPRETATION (inference)
- Traffic volume appears stable hour-over-hour with marginally lower policy friction (one fewer 401 and one fewer 4xx).
- Most observed activity remains concentrated on api.telegram.org; policy friction is currently low and isolated.

## LIMITS & NON-OBSERVABILITY
- This study uses flow metadata only (method/host/path/status/app); it does not establish payload content, user identity, intent, payment settlement success, or business outcomes.
- Capture limits from session overview apply (e.g., WebSocket frame capture disabled by default; body truncation may occur).
- Findings were not queried this run because the findings endpoint does not expose a time-bound filter; only bounded flow windows were used.

## PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T16-36-14Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T16-36-14Z.md
- git branch: pending
- commit SHA: pending
- push result: pending
