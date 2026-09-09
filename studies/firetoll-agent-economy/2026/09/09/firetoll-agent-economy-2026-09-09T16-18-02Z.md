# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Firetoll session: **live** (session_id: 12).
- Explicit 65-minute window: **2026-09-09T15:13:02Z → 2026-09-09T16:18:02Z**
  - since epoch: **1788966782**
  - now epoch: **1788970682**
- Bounded queries used:
  - `query_flows(since=1788966782, limit=400)`
  - `query_flows(host=isitagentready.com, since=1788966782, limit=100)`

## 2) KPI SNAPSHOT
- `total_flows_last_hour`: **400** (bounded sample cap reached)
- `unique_hosts_last_hour`: **10**
- Status classes: **2xx: 387 | 3xx: 0 | 4xx: 13 | 5xx: 0**
- `success_rate` = (2xx+3xx)/total = **0.9675 (96.75%)**
- `friction_rate` = (4xx+5xx)/total = **0.0325 (3.25%)**
- `policy_pressure_index_raw` = 403*2 + 429*3 + 401*1 + 5xx*1
  - counts: 403=1, 429=0, 401=3, 5xx=0
  - **raw = 5**
- `policy_pressure_index_normalized` = raw/total = **0.0125**

## 3) TOP HOSTS BY VOLUME
1. `api.telegram.org` — **229** (2xx:229, 4xx:0)
2. `openrouter.ai` — **82** (2xx:82, 4xx:0)
3. `api.godaddy.com` — **36** (2xx:33, 4xx:3)
4. `grug402.dev` — **35** (2xx:33, 4xx:2)
5. `github.com` — **10** (2xx:4, 4xx:6)
6. `api.github.com` — **3** (2xx:2, 4xx:1)
7. `api.githubcopilot.com` — **2** (2xx:1, 4xx:1)
8. `api.keenable.ai` — **1** (2xx:1, 4xx:0)
9. `api.firecrawl.dev` — **1** (2xx:1, 4xx:0)
10. `api.tavily.com` — **1** (2xx:1, 4xx:0)

## 4) EDGE/POLICY FRICTION CHANGES
Versus prior run (15:40:56 UTC report):
- Friction increased: **4xx 13 vs 6** (**+7**); 5xx remained **0**.
- PPI increased: **5 vs 2** (**+3**), driven by new **401** concentration.
- New/expanded friction pockets:
  - `github.com`: **6x 4xx** (401:3, 404:3) — newly material vs prior top set.
  - `api.godaddy.com`: 4xx from **2 → 3** (all 405).
  - `grug402.dev`: 4xx **2 → 2** (mix shifted to 405/406).
- Rate-limit pressure: **no 429 observed**.
- Largest host-volume shifts in bounded sample:
  - `openrouter.ai` **+65** (17 → 82)
  - `api.telegram.org` **-99** (328 → 229)
  - `github.com` **+10** (not previously in top list)

## 5) SPOTLIGHT DOMAIN STATUS
- `isitagentready.com` seen in 65-minute bounded query: **No**
- Statuses observed: **none**
- Stability note: **not observed under this capture window/configuration**.

## 6) INTERPRETATION (inference)
- **Inference:** Traffic remains operationally healthy (high 2xx share), but policy/edge friction rose hour-over-hour.
- **Inference:** The main mix shifted toward model-provider + messaging surfaces (`openrouter.ai`, `api.telegram.org`) while GitHub-adjacent 401/404s became a larger friction contributor.
- **Inference:** No evidence of broad runtime outage patterns (no 5xx, no 429 burst) in this window.

## 7) LIMITS & NON-OBSERVABILITY
- Metadata-only observability (`body_access: none`); no payload/body interpretation performed.
- Results are explicitly bounded by time and capped by query limit (`limit=400`), so counts are observed-sample totals, not guaranteed full-population totals if cap is reached.
- Non-observation (including spotlight domain absence) means **not observed under this capture configuration**, not proof of absence.
- No inference made about user identity, intent, payment settlement success, or business outcomes from metadata alone.

## 8) PUBLISH STATUS
- Pending git publish steps in this artifact; see cron delivery output for final publish result.
