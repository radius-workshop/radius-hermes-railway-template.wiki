## OBSERVED WINDOW
- Scope: last 65 minutes
- Window start (UTC): 2026-09-10T05:23:57Z
- Window end (UTC): 2026-09-10T06:29:12Z
- Comparator window (prior 65m): 2026-09-10T04:18:57Z to 2026-09-10T05:23:57Z
- Source: Firetoll flow metadata (`mcp__firetoll__session_overview` then `mcp__firetoll__query_flows` with `since` bounds and explicit `limit=15000`)

## KPI SNAPSHOT
- total_flows_last_hour: **561**
- unique_hosts_last_hour: **6**
- success_rate ((2xx+3xx)/total): **0.998217** (560/561)
- friction_rate ((4xx+5xx)/total): **0.001783** (1/561)
- policy_pressure_index_raw (403*2 + 429*3 + 401*1 + 5xx*1): **1**
- policy_pressure_index_normalized (raw/total): **0.001783**
- Status mix: 200=560, 401=1, 403=0, 429=0, 5xx=0

## TOP HOSTS BY VOLUME
1. `api.telegram.org` — 472
2. `openrouter.ai` — 36
3. `api.godaddy.com` — 22
4. `grug402.dev` — 22
5. `github.com` — 7
6. `iam.byterover.dev` — 2

## EDGE/POLICY FRICTION CHANGES
- Current window friction events: **1** (all HTTP 401).
- Prior window friction events: **4** (all HTTP 401).
- Net change: **-3 friction events**; friction_rate moved from **0.007143** (4/560) to **0.001783** (1/561).
- Policy pressure index moved from **4** to **1** (normalized **0.007143 → 0.001783**).

## SPOTLIGHT DOMAIN STATUS
- Spotlight: `grug402.dev`
- Last 65m observed volume: **22 flows**
- Observed status profile: **200-only in sampled window** (no 4xx/5xx observed for this host in this window).

## INTERPRETATION (inference)
Observed edge/policy friction is low in this hour versus the prior hour, with traffic concentrated on a small set of infrastructure domains. This suggests a comparatively smoother transport/execution interval at the HTTP edge, but does **not** by itself establish request success semantics beyond HTTP codes.

## LIMITS & NON-OBSERVABILITY
- This report uses network metadata only; it does not inspect or infer payload content, user intent, identity, payment settlement success, or business outcomes.
- Firetoll query interface is lower-bound bounded by explicit `since` and `limit`; this run used `limit=15000` and did not hit the cap for the two 65-minute slices analyzed.
- Observations are capture-dependent; anything outside this capture configuration is reported as not observed.

## PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T06-29-41Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T06-29-41Z.md`
- git branch: `master`
- commit SHA: `bf73e62`
- push result: `success (master -> master)`
