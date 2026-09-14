# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window: **2026-09-14T21:49:33Z to 2026-09-14T22:54:33Z** (last 65 minutes, UTC)
- Session: **13** (live)
- Query bound: `since=1789422573` and `limit=5000` (545 flows in-window; 1106 flows scanned across last 130 minutes for baseline).

## 2) KPI SNAPSHOT
- total_flows_last_hour: **545**
- unique_hosts_last_hour: **6**
- success_rate ((2xx+3xx)/total): **0.9982** (544+0)/545
- friction_rate ((4xx+5xx)/total): **0.0018** (1+0)/545
- policy_pressure_index_raw (403*2 + 429*3 + 401 + 5xx): **1**
- policy_pressure_index_normalized (raw/total): **0.0018**
- Status mix: 2xx=544, 3xx=0, 4xx=1, 5xx=0; 401=1, 403=0, 429=0

## 3) TOP HOSTS BY VOLUME
- api.telegram.org: **463** flows
- openrouter.ai: **33** flows
- api.godaddy.com: **21** flows
- grug402.dev: **21** flows
- github.com: **5** flows
- iam.byterover.dev: **2** flows

## 4) EDGE/POLICY FRICTION CHANGES
- Prior 65m baseline (2026-09-14T20:44:33Z to 2026-09-14T21:49:33Z): total=561, friction_rate=0.0053, policy_pressure_index_raw=3, normalized=0.0053.
- Current vs prior delta: friction_rate **-0.0035**, policy_pressure_index_raw **-2**, normalized **-0.0035**.
- 401: current **1** vs prior **3**; 403: current **0** vs prior **0**; 429: current **0** vs prior **0**; 5xx: current **0** vs prior **0**.

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: **github.com**
- Last 65m: **5** flows, status distribution `{200: 4, 401: 1}`
- Prior 65m: **7** flows, status distribution `{200: 4, 401: 3}`
- Observed change: fewer auth-friction responses on this domain in the current window.

## 6) INTERPRETATION (inference)
- Inference: network-level friction remained low and improved hour-over-hour; policy pressure came from isolated 401 responses, without observed 403/429 bursts.
- Inference: host mix is dominated by control-plane traffic (api.telegram.org), so this slice alone does not establish end-user demand or monetization outcomes.

## 7) LIMITS & NON-OBSERVABILITY
- This study uses Firetoll metadata only (method/host/path/status/timing/app attribution). It does not infer payload content, user identity, user intent, payment settlement success, or business outcomes.
- Session capture limits: websocket frame capture is off by default; body truncation can occur above 64 KiB; observations are bounded to captured egress under this runtime configuration.
- Unmentioned behavior is **not observed under this capture configuration**.

## 8) PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T22-54-33Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T22-54-33Z.md`
- git branch: `master`
- commit SHA: `1cdbeff94fae58acd8db6c041b8a7ff33fcb35ff`
- push result: `success: To https://github.com/radius-workshop/radius-hermes-railway-template.wiki.git
   4280418..cf47ec5  master -> master`
