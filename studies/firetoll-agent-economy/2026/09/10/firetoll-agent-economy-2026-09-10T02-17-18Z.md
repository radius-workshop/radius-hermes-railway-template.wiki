## OBSERVED WINDOW
- Window (analyzed): 2026-09-10T01:11:35Z to 2026-09-10T02:16:35Z (last 65 minutes)
- Firetoll session_id: 13 (live)
- Flow query bounds: since=1789002695, limit=10000 (plus comparison window since=1788998795, limit=10000)

## KPI SNAPSHOT
- total_flows_last_hour: **559**
- unique_hosts_last_hour: **6**
- success_rate: **99.64%** ((2xx+3xx)=557/559)
- friction_rate: **0.36%** ((4xx+5xx)=2/559)
- policy_pressure_index_raw: **2** (403*2 + 429*3 + 401*1 + 5xx*1)
- policy_pressure_index_normalized: **0.0036** (2/559)

## TOP HOSTS BY VOLUME
1. api.telegram.org — 472
2. openrouter.ai — 33
3. api.godaddy.com — 22
4. grug402.dev — 22
5. github.com — 8
6. iam.byterover.dev — 2

## EDGE/POLICY FRICTION CHANGES
- Comparison window: 2026-09-10T00:06:35Z to 2026-09-10T01:11:35Z
- Friction rate: **0.36%** now vs **0.19%** prior (**+0.17 pp**)
- Policy pressure normalized: **0.0036** now vs **0.0019** prior (**+0.0017**)
- Status mix shift: 401 increased from 1 -> 2; 403 remained 0; 429 remained 0; 5xx remained 0.

## SPOTLIGHT DOMAIN STATUS
- Spotlight domain: **api.telegram.org** (top-volume host)
- Observed flows: **472**
- Observed status distribution: **200: 472** (no 3xx/4xx/5xx observed for this host in-window)

## INTERPRETATION (inference)
Traffic remains high-success and low-friction overall, with only a slight uptick in authentication-style edge friction (401 count). No congestion/policy-throttle signature (429) was observed in this window.

## LIMITS & NON-OBSERVABILITY
- This report is based on Firetoll flow metadata only; it does **not** establish payload content, end-user identity, intent, payment settlement success, or business outcomes.
- Findings APIs were not used because this run enforces explicit time bounds, while findings endpoints here are not time-filterable.
- Results are constrained by capture configuration and metadata visibility in the active Firetoll session.

## PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T02-17-18Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T02-17-18Z.md
- git branch: pending
- commit SHA: pending
- push result: pending
