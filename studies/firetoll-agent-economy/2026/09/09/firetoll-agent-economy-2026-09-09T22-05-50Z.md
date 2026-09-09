# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Current window (bounded): **2026-09-09T21:00:50Z → 2026-09-09T22:05:50Z** (last 65 minutes)
- Comparison window (bounded): **2026-09-09T19:55:50Z → 2026-09-09T21:00:50Z** (previous 65 minutes)
- Flow sample source: mcp__firetoll__query_flows(since=1788983750, limit=5000); loaded rows: **1440**

## 2) KPI SNAPSHOT
- total_flows_last_hour: **551**
- unique_hosts_last_hour: **6**
- success_rate ((2xx+3xx)/total): **0.9982**
- friction_rate ((4xx+5xx)/total): **0.0018**
- policy_pressure_index_raw (403*2 + 429*3 + 401 + 5xx): **1**
- policy_pressure_index_normalized (raw/total): **0.0018**

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: **462** flows
- openrouter.ai: **39** flows
- api.godaddy.com: **21** flows
- grug402.dev: **21** flows
- github.com: **6** flows
- iam.byterover.dev: **2** flows

## 4) EDGE/POLICY FRICTION CHANGES
- 4xx+5xx volume: **1** (current) vs **17** (previous), delta **-16**
- 401: **1** vs **6**, delta **-5**
- 403: **0** vs **0**, delta **+0**
- 429: **0** vs **0**, delta **+0**
- 5xx: **0** vs **0**, delta **+0**

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: **github.com**
- Status mix in current window: **200:5, 401:1**
- Policy-pressure score contribution: **1**

## 6) INTERPRETATION (inference)
- Inference: network-visible friction eased hour-over-hour (lower friction_rate and lower normalized policy pressure), with remaining pressure concentrated in isolated auth failures rather than broad edge throttling.

## 7) LIMITS & NON-OBSERVABILITY
- Metadata-only interpretation: no payload-content, identity, intent, or business outcome claims are made.
- Settlement/payment success cannot be concluded from these HTTP metadata rows alone.
- Capture limits apply (including body truncation and websocket-frame visibility limits as disclosed by Firetoll).

## 8) PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T22-05-50Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T22-05-50Z.md
- git branch: TBD
- commit SHA: TBD
- push result: TBD
