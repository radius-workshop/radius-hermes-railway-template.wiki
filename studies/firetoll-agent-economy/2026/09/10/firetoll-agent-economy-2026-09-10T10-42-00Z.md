# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Window type: last 65 minutes (bounded)
- Current window start: 2026-09-10T09:36:07Z (epoch 1789032967)
- Current window end: 2026-09-10T10:41:07Z (epoch 1789036867)
- Comparison window: 2026-09-10T08:31:07Z to 2026-09-10T09:36:07Z
- Query bounds: query_flows(since=1789032967, limit=10000) and query_flows(since=1789029067, limit=20000)

## KPI SNAPSHOT
- total_flows_last_hour: **538**
- unique_hosts_last_hour: **7**
- success_rate: **1.0000** ((2xx+3xx)/total = 538/538)
- friction_rate: **0.0000** ((4xx+5xx)/total = 0/538)
- policy_pressure_index_raw: **0** (403*2 + 429*3 + 401*1 + 5xx*1)
- policy_pressure_index_normalized: **0.0000** (0/538)

## TOP HOSTS BY VOLUME
1. api.telegram.org — 474
2. api.godaddy.com — 22
3. grug402.dev — 22
4. openrouter.ai — 12
5. rpc.testnet.radiustech.xyz — 5
6. iam.byterover.dev — 2
7. rpc.radiustech.xyz — 1

## EDGE/POLICY FRICTION CHANGES
- Status mix vs prior 65m window:
  - 2xx: **538** vs **524** (Δ +14)
  - 3xx: **0** vs **0** (Δ 0)
  - 4xx: **0** vs **0** (Δ 0)
  - 5xx: **0** vs **0** (Δ 0)
- Friction indicators unchanged at zero:
  - 401: 0 vs 0
  - 403: 0 vs 0
  - 429: 0 vs 0
  - 5xx: 0 vs 0
- policy_pressure_index_raw: **0** vs **0** (Δ 0)

## SPOTLIGHT DOMAIN STATUS
- Domain: openrouter.ai
- Current-window volume: **12**
- Status profile: 12x 2xx, 0x 3xx, 0x 4xx, 0x 5xx
- Observed edge/policy pressure contribution: **0**

## INTERPRETATION (inference)
- Inference: observed traffic remains operationally stable with no HTTP-level policy friction in the measured window.
- Inference: activity concentration is still dominated by Telegram polling, with smaller periodic bursts to GoDaddy/grug402/OpenRouter surfaces.

## LIMITS & NON-OBSERVABILITY
- This report is based on Firetoll metadata only for observed network flows under current capture settings.
- No payload/body intent inference is made here; business outcomes, user intent, identity, and payment settlement success are not observed from this metadata alone.
- WebSocket frame contents are not captured (websocket_frames_captured=false in session overview).
- Body truncation exists in the session globally; any truncated bodies are lower-bound artifacts and not complete payload evidence.

## PUBLISH STATUS
- Pending publication metadata is populated by cron delivery log.
