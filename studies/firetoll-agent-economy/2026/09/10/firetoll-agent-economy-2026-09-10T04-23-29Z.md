# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window: 2026-09-10T03:18:29Z to 2026-09-10T04:23:29Z (last 65 minutes)
- Comparison window: 2026-09-10T02:13:29Z to 2026-09-10T03:18:29Z
- Firetoll scope check: session_overview returned live session data (session_id 13)
- Query bounds used: query_flows since comparison-window start, limit=5000; metrics post-filtered to explicit bounded windows.

## 2) KPI SNAPSHOT
- total_flows_last_hour: **545**
- unique_hosts_last_hour: **8**
- success_rate = (2xx + 3xx) / total: **0.9963** (543/545)
- friction_rate = (4xx + 5xx) / total: **0.0037** (2/545)
- policy_pressure_index_raw = 403*2 + 429*3 + 401*1 + 5xx*1: **2**
- policy_pressure_index_normalized = raw / total: **0.0037**

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: 460
- openrouter.ai: 27
- api.godaddy.com: 22
- grug402.dev: 21
- github.com: 8
- rpc.testnet.radiustech.xyz: 5
- iam.byterover.dev: 1
- rpc.radiustech.xyz: 1

## 4) EDGE/POLICY FRICTION CHANGES
- Versus previous 65-minute window:
  - flow delta: -5
  - success_rate delta: -0.0019
  - friction_rate delta: +0.0019
  - 401 delta: +1
  - 403 delta: +0
  - 429 delta: +0
  - 5xx delta: +0
  - policy_pressure_index_raw delta: +1
  - policy_pressure_index_normalized delta: +0.0019

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: **api.telegram.org**
- Flow count: 460
- Status-class split: 2xx=460, 3xx=0, 4xx=0, 5xx=0
- Top statuses: 200:460

## 6) INTERPRETATION (inference)
- Inference: observed traffic remained dominated by API polling/agent operations against api.telegram.org.
- Inference: measured policy pressure stayed low in this window; only 401 contributed to friction.
- Inference: no observed 403, 429, or 5xx spikes suggesting rising edge-enforcement intensity in this interval.

## 7) LIMITS & NON-OBSERVABILITY
- This study uses network metadata only (host/path/status/app attribution), not payload/body meaning.
- From metadata alone, payment settlement success, user identity, user intent, and business outcomes are not observable.
- Results are limited to captured flows under the current Firetoll capture configuration and limit window.

## 8) PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T04-23-29Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/10/firetoll-agent-economy-2026-09-10T04-23-29Z.md`
- git branch: `master`
- commit SHA: `2b0d9ca8d6aeb2a64c0d08de6031f595491f5843`
- push result: success
