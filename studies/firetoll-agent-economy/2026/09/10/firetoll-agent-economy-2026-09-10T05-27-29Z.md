# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Analysis timestamp (UTC): 2026-09-10T05:27:29Z
- Bounded current window: 2026-09-10T04:20:52Z → 2026-09-10T05:25:52Z (last 65 minutes)
- Comparison window: 2026-09-10T03:15:52Z → 2026-09-10T04:20:52Z (prior 65 minutes)
- Data source: Firetoll flow metadata (`query_flows` with explicit `since` and `limit=20000`; upper bounds enforced in local filtering)

## 2) KPI SNAPSHOT
- total_flows_last_hour: **568**
- unique_hosts_last_hour: **8**
- success_rate = (2xx + 3xx) / total: **99.30%** (564 + 0) / 568
- friction_rate = (4xx + 5xx) / total: **0.70%** (4 + 0) / 568
- policy_pressure_index_raw = 403*2 + 429*3 + 401*1 + 5xx*1: **4**
- policy_pressure_index_normalized = raw / total: **0.007042**
- Status mix (current): `200:564, 401:4`

## 3) TOP HOSTS BY VOLUME
- `api.telegram.org` — 471
- `openrouter.ai` — 33
- `api.godaddy.com` — 22
- `grug402.dev` — 22
- `github.com` — 12
- `rpc.testnet.radiustech.xyz` — 5
- `iam.byterover.dev` — 2
- `rpc.radiustech.xyz` — 1

## 4) EDGE/POLICY FRICTION CHANGES
- Friction rate: **0.36% → 0.70%** (2 → 4 friction responses)
- Policy pressure index (raw): **2 → 4**
- Policy pressure index (normalized): **0.003617 → 0.007042**
- Status mix change: previous `200:551, 401:2` vs current `200:564, 401:4`

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: **github.com**
- Previous window: 8 flows, status mix `{200: 6, 401: 2}`
- Current window: 12 flows, status mix `{200: 8, 401: 4}`
- Observed change: +4 flow volume; 401 responses increased from 2 to 4.

## 6) INTERPRETATION (inference)
- Traffic stayed high and success-dominant, but policy-friction intensity ticked up modestly (driven by additional 401s).
- Concentration remains on infrastructure/API hosts (`api.telegram.org`, `openrouter.ai`), while `github.com` showed the clearest authentication/edge pressure increase this hour.
- This is an operational signal only; it does **not** establish user intent, payload semantics, transaction/payment outcomes, or business conversion impact.

## 7) LIMITS & NON-OBSERVABILITY
- Firetoll here provides HTTP metadata, not full outcome semantics; no inference is made about payload content, identity, or settlement success.
- Query API is lower-bound scoped (`since`); explicit end bounds were applied during local analysis to keep windows strict.
- Observations are limited to captured traffic under this proxy/session configuration; anything outside capture is **not observed under this capture configuration**.

## 8) PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T05-27-29Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T05-27-29Z.md`
- git branch: `TBD`
- commit SHA (if committed): `TBD`
- push result: `TBD`
