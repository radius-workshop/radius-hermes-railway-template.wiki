# Cron Job: firetoll-hourly-agent-economy-study

## 1) OBSERVED WINDOW
- Firetoll session: **live** (session_id 12).
- Window (last 65m): **2026-09-09T15:19:57Z → 2026-09-09T16:25:41Z** (since=1788967197).
- Bounded queries:
  - mcp__firetoll__query_flows(since=1788967197, limit=2000)
  - mcp__firetoll__query_flows(host=isitagentready.com, since=1788967197, limit=100)

## 2) KPI SNAPSHOT
- total_flows_last_hour: **854**
- unique_hosts_last_hour: **12**
- success_rate: **96.72%** (826 2xx, 0 3xx)
- friction_rate: **3.28%** (28 4xx, 0 5xx)
- policy_pressure_index_raw: **16**
- policy_pressure_index_normalized: **0.0187**

## 3) TOP HOSTS BY VOLUME
1. api.telegram.org — **478** (2xx:478, 4xx:0, 5xx:0)
2. openrouter.ai — **183** (2xx:183, 4xx:0, 5xx:0)
3. api.godaddy.com — **72** (2xx:66, 4xx:6, 5xx:0)
4. grug402.dev — **72** (2xx:66, 4xx:6, 5xx:0)
5. github.com — **36** (2xx:22, 4xx:14, 5xx:0)
6. api.github.com — **5** (2xx:4, 4xx:1, 5xx:0)
7. api.githubcopilot.com — **2** (2xx:1, 4xx:1, 5xx:0)
8. api.tavily.com — **2** (2xx:2, 4xx:0, 5xx:0)
9. api.keenable.ai — **1** (2xx:1, 4xx:0, 5xx:0)
10. api.firecrawl.dev — **1** (2xx:1, 4xx:0, 5xx:0)

## 4) EDGE/POLICY FRICTION CHANGES
- Versus previous run baseline (reported total 396, PPI raw 2):
  - Total flow delta: **+458**
  - Friction rate delta: **+1.76 pp**
  - Policy pressure delta (raw): **+14**
- Largest host-volume shifts:
  - openrouter.ai: **+166**
  - api.telegram.org: **+150**
  - grug402.dev: **+49**
  - api.godaddy.com: **+49**
  - github.com: **+36**
  - api.github.com: **+4**
- Current pressure contributors (weighted statuses only):
  - 429: 0
  - 403: 4
  - 401: 8
  - 5xx total: 0
- Additional 4xx concentration: 405=9, 406=3, 404=3, 400=1.

## 5) SPOTLIGHT DOMAIN STATUS
- isitagentready.com: **not observed** in bounded window query (0 flows, no statuses).
- Stability note: no direct traffic evidence under current capture window.

## 6) INTERPRETATION (inference)
- Inference: observed activity rose materially vs prior run, while remaining concentrated in a small set of operational/control and model-provider endpoints.
- Inference: reliability stayed high (no 5xx observed), but policy/auth friction increased, led by github.com 401/403/404 and method/policy-style 405/406 pockets on api.godaddy.com and grug402.dev.
- Inference: this is network metadata only and is not proof of payment settlement success, user identity, intent, or business outcomes.

## 7) LIMITS & NON-OBSERVABILITY
- Metadata-only observability; no payload/body access (body_access=none).
- Findings feed was not used this run because it cannot be explicitly time-bounded with current tool parameters.
- Not observed under this capture configuration should be treated as not observed, not as definitive absence.

## 8) PUBLISH STATUS
- local report path: /app/reports/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T16-26-56Z.md
- wiki file path: studies/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T16-26-56Z.md
- git branch: master
- commit SHA: 6a7a8461baaf4e6f38f0b13b7b861834d8b4855a
- push result: success (origin/master updated to 6a7a8461baaf4e6f38f0b13b7b861834d8b4855a)
