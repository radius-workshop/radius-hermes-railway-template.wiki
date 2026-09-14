# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Window: 2026-09-14T14:27:58Z to 2026-09-14T15:32:58Z (last 65 minutes, UTC)
- Source: Firetoll flow metadata (session_overview, query_flows)
- Scope note: metadata-only HTTP flow observations

## KPI SNAPSHOT
- total_flows_last_hour: **578**
- unique_hosts_last_hour: **8**
- success_rate: **0.9965** (576/578; 2xx+3xx)
- friction_rate: **0.0035** (2/578; 4xx+5xx)
- policy_pressure_index_raw: **2** (403*2 + 429*3 + 401*1 + 5xx*1)
- policy_pressure_index_normalized: **0.0035**

## TOP HOSTS BY VOLUME
1. api.telegram.org — 471
2. openrouter.ai — 42
3. grug402.dev — 22
4. api.godaddy.com — 21
5. rpc.testnet.radiustech.xyz — 10
6. github.com — 8
7. rpc.radiustech.xyz — 2
8. iam.byterover.dev — 2

## EDGE/POLICY FRICTION CHANGES
- Current window friction statuses: **2x 401**, **0x 403**, **0x 429**, **0x 5xx**
- Prior 65-minute window friction statuses: **0x 401**, **0x 403**, **0x 429**, **0x 5xx**
- Change vs prior window:
  - friction_rate: **+0.0015** (from 0.0019 to 0.0035)
  - policy_pressure_index_raw: **+2** (from 0 to 2)
  - policy_pressure_index_normalized: **+0.0035** (from 0.0000 to 0.0035)

## SPOTLIGHT DOMAIN STATUS
- Spotlight host: api.telegram.org
- Observed status mix in-window: **471x 200** (no non-2xx observed for this host in this window)

## INTERPRETATION (inference)
The observed agent-economy HTTP surface remains high-throughput and low-friction in this slice, with a small new pocket of auth friction (401s) relative to the immediately prior window. This is an inference from status-code metadata only, not evidence of user-level or business-level outcomes.

## LIMITS & NON-OBSERVABILITY
- Observations are limited to captured network metadata in current Firetoll session scope.
- No payload/body semantics, user identity, intent, payment settlement success, or business outcomes are inferred here.
- Capture limits apply (for example, websocket frames not captured by default; truncated bodies possible), and unobserved events should be treated as not observed under this capture configuration.

## PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T15-32-51Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T15-32-51Z.md
- git branch: pending
- commit SHA: pending
- push result: pending
