# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Window end (UTC): 2026-09-09T23:08:09Z
- Window start (UTC, -65m): 2026-09-09T22:03:09Z
- Scope rule: Firetoll flow metadata only, bounded query window via `since` with explicit limits.

## 2) KPI SNAPSHOT
- total_flows_last_hour: **548**
- unique_hosts_last_hour: **6**
- success_rate ((2xx+3xx)/total): **99.82%**
- friction_rate ((4xx+5xx)/total): **0.18%**
- policy_pressure_index_raw (403*2 + 429*3 + 401*1 + 5xx*1): **1**
- policy_pressure_index_normalized (raw/total): **0.001825**
- Status mix: 2xx=547, 3xx=0, 4xx=1, 5xx=0

## 3) TOP HOSTS BY VOLUME
- `api.telegram.org` — 473 flows (86.31%)
- `openrouter.ai` — 22 flows (4.01%)
- `api.godaddy.com` — 22 flows (4.01%)
- `grug402.dev` — 22 flows (4.01%)
- `github.com` — 7 flows (1.28%)
- `iam.byterover.dev` — 2 flows (0.36%)

## 4) EDGE/POLICY FRICTION CHANGES
- 401: 1 (prev 1, delta 0)
- 403: 0 (prev 0, delta 0)
- 429: 0 (prev 0, delta 0)
- 5xx: 0 (prev 0, delta 0)
- Observed current-window friction event: one `401` on `github.com` (`git-remote-http`); no observed 403/429/5xx in-window.

## 5) SPOTLIGHT DOMAIN STATUS
- `grug402.dev`: 21 flows (200x21).
- `api.godaddy.com`: 21 flows (200x21).
- `github.com`: 7 flows (200x6, 401x1).

## 6) INTERPRETATION (inference)
- Inference: transport reliability stayed high (near-100% success), with policy friction low and flat hour-over-hour.
- Inference: the only visible friction came from a GitHub auth edge case, not broad API throttling or widespread policy rejection.

## 7) LIMITS & NON-OBSERVABILITY
- This report uses metadata (method/host/path/status/app attribution) and does **not** inspect payload semantics.
- No claims are made about user intent, identity, payment settlement success, or business outcomes from network metadata alone.
- Prior-window comparison was computed by client-side slicing of a bounded (`since`) pull with explicit limit.
- Missing evidence is reported as not observed under this capture configuration.

## 8) PUBLISH STATUS
- local report path: `/app/reports/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T23-08-09Z.md`
- wiki file path: `studies/firetoll-agent-economy/2026/09/09/firetoll-agent-economy-2026-09-09T23-08-09Z.md`
- git branch: `master`
- commit SHA: `pending`
- push result: `pending`
