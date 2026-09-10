# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Window: **2026-09-09T23:05:23Z → 2026-09-10T00:10:23Z** (last 65 minutes, bounded)
- Comparison baseline: **2026-09-09T22:00:23Z → 2026-09-09T23:05:23Z**
- Source: Firetoll flow metadata only (no payload interpretation)

## KPI SNAPSHOT
- total_flows_last_hour: **722**
- unique_hosts_last_hour: **16**
- success_rate ((2xx+3xx)/total): **0.9945** (718/722)
- friction_rate ((4xx+5xx)/total): **0.0055** (4/722)
- policy_pressure_index_raw (403*2 + 429*3 + 401*1 + 5xx*1): **4**
- policy_pressure_index_normalized (raw/total): **0.0055**

## TOP HOSTS BY VOLUME
1. `api.telegram.org` — 564
2. `openrouter.ai` — 44
3. `api.godaddy.com` — 22
4. `grug402.dev` — 22
5. `github.com` — 16

## EDGE/POLICY FRICTION CHANGES
- 4xx: **3** now vs **1** baseline (**+2**)
- 5xx: **1** now vs **0** baseline (**+1**)
- 401: **3** now vs **1** baseline (**+2**)
- 403: **0** now vs **0** baseline (**no change**)
- 429: **0** now vs **0** baseline (**no change**)
- Policy pressure raw: **4** now vs **1** baseline (**+3**)
- Non-success statuses observed this window: `401 github.com` (3), `503 api.tavily.com` (1).

## SPOTLIGHT DOMAIN STATUS
- **github.com**: 16 flows total; status mix **200:13, 401:3** (baseline was 7 flows; **200:6, 401:1**).
- Observation only: repeated 401s increased in count, but metadata alone does not establish root cause.

## INTERPRETATION (inference)
Friction remains low in absolute terms (<1%), but policy-pressure rose versus the prior hour due to additional 401s and one 503 event. Traffic concentration remains heavily skewed to Telegram polling and model/API orchestration hosts.

## LIMITS & NON-OBSERVABILITY
- This report uses network metadata (method/host/path/status/timestamps) only.
- No inference is made about payload content, user identity, intent, payment settlement, or business outcome success.
- Capture limits from Firetoll session overview apply (for example truncation behavior and scope constraints).

## PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T00-11-01Z.md`
- wiki file path: `pending publish step`
- git branch: `pending publish step`
- commit SHA: `pending publish step`
- push result: `pending publish step`
