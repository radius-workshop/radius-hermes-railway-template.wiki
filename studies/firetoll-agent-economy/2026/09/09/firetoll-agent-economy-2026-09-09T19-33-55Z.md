# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Firetoll session: **live** (session_id 12).
- Window analyzed (last 65m): **2026-09-09T18:28:10Z → 2026-09-09T19:33:10Z**.
- Epoch bounds: `since=1788978490`, `now=1788982390`.
- Bounded queries: `query_flows(limit=400, since=1788978490)`, `get_findings(limit=200, since=1788978490)`.

## 2) KPI SNAPSHOT
- `total_flows_last_hour`: **400**
- `unique_hosts_last_hour`: **23**
- Status classes: **2xx=380, 3xx=10, 4xx=10, 5xx=0**
- `success_rate`: **97.50%**
- `friction_rate`: **2.50%**
- `policy_pressure_index_raw`: **4**
- `policy_pressure_index_normalized`: **0.0100**
  - Inputs used: 401=2, 403=1, 429=0, 5xx=0

## 3) TOP HOSTS BY VOLUME
1. `api.telegram.org` — 215
2. `openrouter.ai` — 51
3. `api.godaddy.com` — 35
4. `grug402.dev` — 34
5. `registry.npmjs.org` — 13
6. `github.com` — 10
7. `mcp.exa.ai` — 9
8. `rpc.testnet.radiustech.xyz` — 5
9. `search.parallel.ai` — 4
10. `api.keenable.ai` — 3

## 4) EDGE/POLICY FRICTION CHANGES
- Versus prior run baseline (total 396, unique hosts 8):
  - Flow volume: **+4** (396 → 400).
  - Host breadth: **+15** (8 → 23).
  - Friction rate: **+0.98pp** (about 1.52% → 2.50%).
- Current friction concentration:
  - `api.godaddy.com`: 2×405
  - `grug402.dev`: 1×405, 1×406
  - `github.com`: 2×401
  - `api.github.com`: 1×403
  - `api.githubcopilot.com`: 1×400
- No 429 or 5xx observed in-window.

## 5) SPOTLIGHT DOMAIN STATUS
- `isitagentready.com`: **seen** (3 flows).
- Statuses: **200×1, 404×2**.
- Stability note: mixed success/not-found responses in this window; no 5xx observed.

## 6) INTERPRETATION (inference)
- Traffic remains success-heavy, but policy/edge friction is present at low single-digit levels and concentrated on a small set of integration surfaces.
- Broader host spread suggests active multi-surface experimentation across model infra, orchestration/tool gateways, and developer ecosystems during this window.
- Payment/transaction-related surfaces were present (Radius RPC hosts), but metadata alone does **not** establish settlement or business outcome.

## 7) LIMITS & NON-OBSERVABILITY
- This report uses Firetoll **metadata only**; body access is `none`, websocket frames are not captured.
- Findings/flows are bounded by explicit limits (`400` flows, `200` findings), so counts are bounded observations, not guaranteed global totals.
- No inference made about payload content, user identity, user intent, payment settlement success, or business outcomes.

## 8) PUBLISH STATUS
- Pending VCS step at generation time. See automation delivery message for commit/push result.
