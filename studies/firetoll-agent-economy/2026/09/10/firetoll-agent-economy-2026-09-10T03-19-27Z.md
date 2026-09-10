# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window analyzed (UTC): **2026-09-10T02:13:42Z → 2026-09-10T03:18:42Z** (last 65 minutes)
- Comparison window (UTC): **2026-09-10T01:08:42Z → 2026-09-10T02:13:42Z** (preceding 65 minutes)
- Query scope: `mcp__firetoll__query_flows(since=1789002522, limit=20000)`; filtered to explicit windows by `created_at`.

## 2) KPI SNAPSHOT
- total_flows_last_hour: **553**
- unique_hosts_last_hour: **8**
- success_rate = (2xx+3xx)/total: **0.9982** (552 2xx, 0 3xx)
- friction_rate = (4xx+5xx)/total: **0.0018** (1 4xx, 0 5xx)
- policy_pressure_index_raw = 403*2 + 429*3 + 401*1 + 5xx*1: **1**
- policy_pressure_index_normalized = raw/total: **0.0018**

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: **471** flows
- api.godaddy.com: **22** flows
- grug402.dev: **22** flows
- openrouter.ai: **17** flows
- rpc.testnet.radiustech.xyz: **10** flows
- github.com: **7** flows
- iam.byterover.dev: **2** flows
- rpc.radiustech.xyz: **2** flows

## 4) EDGE/POLICY FRICTION CHANGES
- Friction rate: **0.0036 → 0.0018** (Δ -0.0018)
- Success rate: **0.9964 → 0.9982** (Δ 0.0018)
- 401 count: **2 → 1**
- 403 count: **0 → 0**
- 429 count: **0 → 0**
- 5xx count: **0 → 0**
- Policy pressure index (raw): **2 → 1**; normalized: **0.0036 → 0.0018**

## 5) SPOTLIGHT DOMAIN STATUS
- Spotlight host: **github.com**
- Flow count in observed window: **7**
- Observed status distribution: 200: 6, 401: 1

## 6) INTERPRETATION (inference)
- Inference: Traffic remains high-volume and automation-heavy, dominated by Telegram polling plus smaller control-plane/API interactions.
- Inference: Policy/edge friction is currently low and improved versus the prior window, driven by fewer 401 responses and no observed 403/429/5xx in-window.
- Inference: This is a transport-layer health signal only; it does not establish application success, user intent, or economic conversion.

## 7) LIMITS & NON-OBSERVABILITY
- Observations are from Firetoll flow metadata only (method/host/path/status/app attribution).
- Not observed under this capture configuration: payload semantics, identity certainty, user intent, payment settlement finality, and business outcomes.
- Query was bounded by time filter (`since`) plus local `created_at` windowing; sample size from pull: **1111** flows across two windows.

## 8) PUBLISH STATUS
- Local report path: `/app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T03-19-27Z.md`
- Wiki file path: `studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T03-19-27Z.md`
- Git branch: `master`
- Commit SHA: `7127e660f6e356ce6973bcb8b46e312b8d01961a`
- Push result: success (origin master updated)
