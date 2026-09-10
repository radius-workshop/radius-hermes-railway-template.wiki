## OBSERVED WINDOW
- Window: last 65 minutes (UTC)
- Start: 2026-09-10T06:27:27Z
- End:   2026-09-10T07:32:27Z
- Flow query bounds: since=1789017747 and limit=5000 (split into current/prior 65m windows by created_at)

## KPI SNAPSHOT
- total_flows_last_hour: **597**
- unique_hosts_last_hour: **8**
- success_rate: **0.9950** (594/597)
- friction_rate: **0.0050** (3/597)
- policy_pressure_index_raw: **3**
- policy_pressure_index_normalized: **0.0050**
- Status mix: 2xx=594, 3xx=0, 4xx=3, 5xx=0

## TOP HOSTS BY VOLUME
1. api.telegram.org — 471 flows (78.9%)
2. openrouter.ai — 45 flows (7.5%)
3. api.godaddy.com — 22 flows (3.7%)
4. grug402.dev — 22 flows (3.7%)
5. rpc.testnet.radiustech.xyz — 20 flows (3.4%)

## EDGE/POLICY FRICTION CHANGES
- Friction rate moved **0.0018 -> 0.0050** (**+0.0032**).
- Policy pressure index moved **1 -> 3** (normalized **0.0018 -> 0.0050**).
- 401 responses increased **1 -> 3**; no 403, 429, or 5xx observed in-window.
- Observed 401s are GitHub info/refs requests from git-remote-http flows (metadata-only observation).

## SPOTLIGHT DOMAIN STATUS
- Domain: api.godaddy.com
- Current window: **22** flows, status mix {200: 22}
- Prior window: **21** flows, status mix {200: 21}
- Net: stable 200-only behavior, slight volume change (+1).

## INTERPRETATION (inference)
Traffic is stable and success-dominant, with friction concentrated in a small GitHub auth slice instead of broad edge degradation. This is consistent with localized credential or permission pressure rather than systemic HTTP reliability issues.

## LIMITS & NON-OBSERVABILITY
- This report uses Firetoll flow metadata only; it does not infer payload content, user identity, intent, payment settlement success, or business outcomes.
- Capture limits from session overview apply: websocket frame contents are not captured; bodies over 64 KiB are truncated when present.
- Finding tools were not used for time-sliced claims because bounded-time parameters are unavailable there; quantified claims here come from bounded flow queries.

## PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T07-32-27Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T07-32-27Z.md
- git branch: master
- commit SHA: ef2b21018784f2e5fa9a0bb9a6f63849dd742065
- push result: success (master -> master)
