# Firetoll Hourly Agent-Economy Study
## 1) OBSERVED WINDOW
- Window: **2026-09-14T16:33:27Z → 2026-09-14T17:38:27Z** (last 65 minutes, bounded via `since` filter)
- Capture source: Firetoll flow metadata (`mcp__firetoll__session_overview` then `mcp__firetoll__query_flows`)
- Query limits used: `query_flows(limit=20000, since=1789399707)` then local time-slicing into current/prior 65m windows

## 2) KPI SNAPSHOT
- **total_flows_last_hour:** 544
- **unique_hosts_last_hour:** 6
- **success_rate:** 99.82% (543/544)
- **friction_rate:** 0.18% (1/544)
- **policy_pressure_index_raw:** 1  
  Formula: `403*2 + 429*3 + 401*1 + 5xx*1`
- **policy_pressure_index_normalized:** 0.001838

## 3) TOP HOSTS BY VOLUME
- `api.telegram.org` — 471 flows
- `openrouter.ai` — 24 flows
- `grug402.dev` — 22 flows
- `api.godaddy.com` — 22 flows
- `github.com` — 3 flows
- `iam.byterover.dev` — 2 flows

## 4) EDGE/POLICY FRICTION CHANGES
- Current window non-2xx/3xx: **1 event** (401)
- Prior 65m window non-2xx/3xx: **1 event** (401)
- **No change** in policy-pressure raw score: 1 → 1
- Friction rate change: 0.18% → 0.18% (flat within rounding)
- Observed friction endpoint (both windows): `github.com` `.../info/refs` with status 401 (git-remote-http)

## 5) SPOTLIGHT DOMAIN STATUS
- **api.godaddy.com**
  - Current 65m: 22 flows, status mix: 22×200
  - Prior 65m: 21 flows, status mix: 21×200
  - Observed change: slight volume increase, no added HTTP friction in-scope

## 6) INTERPRETATION (inference)
Based on metadata only, traffic remains operationally stable with negligible edge/policy pressure and a single recurring authentication failure pattern tied to git HTTP access. This suggests low near-term protocol friction on core agent-economy HTTP surfaces in this window.

## 7) LIMITS & NON-OBSERVABILITY
- This report uses **network metadata only**; it does **not** infer payload content, user intent, identity, payment settlement success, or business outcomes.
- Firetoll `query_flows` is `since`-bounded (no `until`), so two-window comparisons are done by local slicing after retrieval.
- Session limits from overview: websocket frame capture disabled; truncated bodies can exist; these constraints can hide details not visible in metadata.
- Findings feed (`get_findings`) was available but is not time-bounded by API parameters; core KPIs are derived from time-bounded flow metadata.

## 8) PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T17-40-04Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/14/firetoll-agent-economy-2026-09-14T17-40-04Z.md`
- git branch: `master`
- commit SHA: `0c0324f6da4a847d8886f29dd8771047470b0ee3`
- push result: `success (master -> master)`
