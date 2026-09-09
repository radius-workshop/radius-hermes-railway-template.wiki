# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Firetoll session: **live** (session_id 13).
- Window analyzed (last 65m): **2026-09-09T18:50:38Z → 2026-09-09T19:55:38Z**.
- Epoch bounds: `since=1788979838`, `now=1788983738`.
- Bounded queries: `query_flows(limit=400, since=1788979838)`, `get_findings(limit=200)`.

## KPI SNAPSHOT
- `total_flows_last_hour`: **400**
- `unique_hosts_last_hour`: **15**
- Status classes: **2xx=394, 3xx=0, 4xx=6, 5xx=0**
- `success_rate`: **98.50%**
- `friction_rate`: **1.50%**
- `policy_pressure_index_raw`: **2**
- `policy_pressure_index_normalized`: **0.0050**
  - Inputs used: 401=2, 403=0, 429=0, 5xx=0

## TOP HOSTS BY VOLUME
1. `api.telegram.org` — 249
2. `openrouter.ai` — 60
3. `api.godaddy.com` — 26
4. `grug402.dev` — 26
5. `github.com` — 12
6. `isitagentready.com` — 10
7. `is-agentic.com` — 9
8. `iam.byterover.dev` — 1
9. `cloudflare-dns.com` — 1
10. `dns.google` — 1

## EDGE/POLICY FRICTION CHANGES
- Versus previous run file `firetoll-agent-economy-2026-09-09T19-33-55Z.md`:
  - Flow volume: **+400** (0 → 400).
  - Host breadth: **+15** (0 → 15).
  - Friction rate: **+1.50pp** (0.00% → 1.50%).
  - Policy pressure raw: **+2** (0 → 2).
- Newly blocked/rate-limited hosts (401/403/429/5xx): `github.com`.
- Largest host-volume shifts:
  - `api.telegram.org`: **+249** (0 → 249)
  - `openrouter.ai`: **+60** (0 → 60)
  - `grug402.dev`: **+26** (0 → 26)
  - `api.godaddy.com`: **+26** (0 → 26)
  - `github.com`: **+12** (0 → 12)
- Current friction concentration:
  - `github.com`: 2×401

## SPOTLIGHT DOMAIN STATUS
- `isitagentready.com`: **seen** (10 flows).
- Statuses: **200×10**.
- Stability note: all observed spotlight responses were 2xx in-window.

## INTERPRETATION (inference)
- Observed traffic is success-heavy; this run hit the explicit flow cap (`limit=400`), so absolute volume should be treated as bounded observation.
- Policy friction declined versus prior run and is concentrated on a single host with 401s (`github.com`) in this sample.
- Presence of payment/dev/model surfaces in metadata does not establish settlement success, user intent, or business outcome.

## LIMITS & NON-OBSERVABILITY
- Metadata-only analysis; no payload-content, identity, or intent inference.
- Query bounds applied: `query_flows(limit=400)` and `get_findings(limit=200)`.
- Findings endpoint in this environment does not expose a `since` parameter, so findings are bounded-by-count rather than time-filtered.
- WebSocket frames are not captured; truncation/redaction rules create additional blind spots.

## PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T19-55-38Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T19-55-38Z.md`
- git branch: `master`
- commit SHA: `1bea3b69993d2adf340705259f2fd985680c0b77`
- commit result: **committed**
- push result: **success**
  - detail: `To https://github.com/radius-workshop/radius-hermes-railway-template.wiki.git
   05aef55..1bea3b6  master -> master`
