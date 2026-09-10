# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window: 2026-09-10T10:39:28Z -> 2026-09-10T11:44:28Z (last 65 minutes)
- Flow query scope: since=1789032868, limit=20000; parsed rows=1084
- Coverage check: parsed rows below query limit, so no limit truncation observed for this scoped pull.

## 2) KPI SNAPSHOT
- total_flows_last_hour: 551
- unique_hosts_last_hour: 8
- success_rate: 0.9982 (550/551)
- friction_rate: 0.0018 (1/551)
- policy_pressure_index_raw: 1
- policy_pressure_index_normalized: 0.001815

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: 475 flows; friction=0
- openrouter.ai: 23 flows; friction=0
- api.godaddy.com: 22 flows; friction=0
- grug402.dev: 22 flows; friction=0
- rpc.testnet.radiustech.xyz: 5 flows; friction=0
- github.com: 2 flows; friction=1
- iam.byterover.dev: 1 flows; friction=0
- rpc.radiustech.xyz: 1 flows; friction=0

## 4) EDGE/POLICY FRICTION CHANGES
- Change vs prior 65m window:
  - HTTP 401: +1 (current=1, prior=0)

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: openrouter.ai
- Current window: 23 flows, friction events=0, 403=0, 429=0, 401=0
- Prior window: 8 flows, friction events=0, 403=0, 429=0, 401=0

## 6) INTERPRETATION (inference)
- Observed traffic remains mostly successful; policy pressure is low in this window.
- A single 401 appeared in metadata (host github.com), with no concurrent 403/429/5xx cluster.

## 7) LIMITS & NON-OBSERVABILITY
- Flow metadata only; no payload/body interpretation was performed.
- User identity, intent, payment settlement success, and business outcomes are not observable from these records alone.
- Findings are bounded to captured egress under the current Firetoll capture configuration.

## 8) PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T11-44-28Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T11-44-28Z.md
- git branch: master
- commit SHA: a1c8b0036bf363f9fa145d0b0511b5300b5ce97c
- push result: success (origin/master updated)
