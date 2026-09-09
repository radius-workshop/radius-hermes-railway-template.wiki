# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Firetoll session: **live** (session_id 12).
- Explicit bounded window (65m): **2026-09-09T17:26:13Z → 2026-09-09T18:31:13Z**.
- Epoch bounds: `since=1788974773`, `now=1788978673`.
- Bounded pulls: `query_flows(limit=400, since=1788974773)`, `get_findings(limit=200)`.

## 2) KPI SNAPSHOT
- `total_flows_last_hour`: **400** (bounded sample cap reached).
- `unique_hosts_last_hour`: **5**.
- Status classes: **2xx=400, 3xx=0, 4xx=0, 5xx=0**.
- `success_rate`: **1.0000**.
- `friction_rate`: **0.0000**.
- `policy_pressure_index_raw` = `403*2 + 429*3 + 401*1 + 5xx*1` = **0**.
- `policy_pressure_index_normalized` = **0.0000**.
- Findings mix (bounded 200): `agent_egress=163`, `botdetect=37`.

## 3) TOP HOSTS BY VOLUME
1. `api.telegram.org` — 331 (2xx:331)
2. `api.godaddy.com` — 31 (2xx:31)
3. `grug402.dev` — 31 (2xx:31)
4. `openrouter.ai` — 6 (2xx:6)
5. `iam.byterover.dev` — 1 (2xx:1)

## 4) EDGE/POLICY FRICTION CHANGES
- Versus prior run snapshot (396 flows): **4xx pressure dropped to zero** in the current bounded sample.
- Newly blocked / rate-limited hosts: **none observed** (no 401/403/429/5xx in sampled window).
- Largest host-volume shifts vs prior run snapshot:
  - `openrouter.ai`: **17 → 6** (down 11)
  - `api.godaddy.com`: **23 → 31** (up 8)
  - `grug402.dev`: **23 → 31** (up 8)
  - `api.telegram.org`: **328 → 331** (up 3)

## 5) SPOTLIGHT DOMAIN STATUS
- `isitagentready.com`: **not observed** in this 65-minute bounded sample.
- Statuses: **none observed**.
- Stability note: no direct availability signal from Firetoll metadata in-window.

## 6) INTERPRETATION (inference)
- Traffic remains concentrated in a small set of operational surfaces with high transport-level success in this sample.
- Short-window policy friction appears lower than the prior run snapshot, but this should be treated as a **windowed observation**, not a structural trend.

## 7) LIMITS & NON-OBSERVABILITY
- Evidence is network metadata only; no payload/body inspection (`body_access=none`).
- No inference here about user intent, identity, payment settlement success, or business outcomes.
- Query is explicitly bounded (`limit=400`), so totals reflect sampled in-window flows, not guaranteed full-population capture if activity exceeds cap.

## 8) PUBLISH STATUS
- Local report path: `PENDING`
- Wiki file path: `PENDING`
- Git branch: `PENDING`
- Commit SHA: `PENDING`
- Push result: `PENDING`
