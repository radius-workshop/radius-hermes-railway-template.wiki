# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window: 2026-09-09T19:56:26Z to 2026-09-09T21:01:26Z (last 65 minutes)
- Epoch bounds: since=1788983786, until=1788987686
- Data source: Firetoll metadata (flows/findings rollups), bounded queries with explicit limits

## 2) KPI SNAPSHOT
- total_flows_last_hour: **870**
- unique_hosts_last_hour: **15**
- success_rate ((2xx+3xx)/total): **0.980460**
- friction_rate ((4xx+5xx)/total): **0.019540**
- policy_pressure_index_raw (403*2 + 429*3 + 401*1 + 5xx*1): **6**
- policy_pressure_index_normalized (raw/total): **0.006897**
- Status mix: 200=850, 304=3, 400=1, 401=6, 404=10

## 3) TOP HOSTS BY VOLUME
1. api.telegram.org — 677
2. openrouter.ai — 91
3. github.com — 26
4. api.godaddy.com — 22
5. grug402.dev — 22
6. develop.hsbc.com — 5
7. developer.barclays.com — 5
8. developer.citi.com — 5
9. developer.payments.jpmorgan.com — 5
10. developer.wellsfargo.com — 5

## 4) EDGE/POLICY FRICTION CHANGES
- Comparison baseline: prior 65-minute window immediately preceding this one (since=1788979886, split at 1788983786).
- Current window friction statuses: 400=1, 401=6, 404=10, 403=0, 429=0, 5xx=0
- Prior window friction statuses: 400=2, 401=7, 402=3, 403=1, 404=2, 405=6, 406=2, 429=0, 5xx=0
- Policy pressure index: **9 -> 6** (decrease of 3; normalized from 0.007819 to 0.006897)
- Read: fewer hard policy signals (no 403 or 429 in current window), but 404 volume rose.

## 5) SPOTLIGHT DOMAIN STATUS
- explicit spotlight (isitagentrea*): **not observed** in host/path metadata during this bounded window (0 matching flows).

## 6) INTERPRETATION (inference)
- Inference: traffic concentration remains strongly runtime-centric (Telegram polling plus model API calls), with moderate control-plane/tool-gateway activity (GoDaddy MCP and grug402 surfaces).
- Inference: identity/discovery and market-signaling cohorts are weakly represented in this hour; payment/transaction-like policy pressure is low by status signals alone.

## 7) LIMITS & NON-OBSERVABILITY
- This report uses network metadata only; it does not infer payload semantics, user intent, identity, settlement success, or business outcomes.
- Capture limits from Firetoll session context apply (for example websocket frames not captured; body truncation policy may exist though this study is metadata-only).
- Findings query is session-scoped and not time-bounded by since; KPI math here is computed from bounded flow windows only.

## 8) PUBLISH STATUS
- pending (filled after git push in cron response)
