# Firetoll Hourly Agent-Economy Study

## OBSERVED WINDOW
- Current window: 2026-09-14T18:39:44Z to 2026-09-14T19:44:44Z (last 65 minutes)
- Comparison window: 2026-09-14T17:34:44Z to 2026-09-14T18:39:44Z (preceding 65 minutes)
- Source: Firetoll flow metadata (bounded query with explicit limits)

## KPI SNAPSHOT
- total_flows_last_hour: **533**
- unique_hosts_last_hour: **5**
- success_rate: **100.00%** (533/533)
- friction_rate: **0.00%** (0/533)
- policy_pressure_index_raw: **0**
- policy_pressure_index_normalized: **0.000000**

## TOP HOSTS BY VOLUME
- api.telegram.org: 471 flows (4xx/5xx on host: 0)
- grug402.dev: 22 flows (4xx/5xx on host: 0)
- api.godaddy.com: 21 flows (4xx/5xx on host: 0)
- openrouter.ai: 17 flows (4xx/5xx on host: 0)
- iam.byterover.dev: 2 flows (4xx/5xx on host: 0)

## EDGE/POLICY FRICTION CHANGES
- Friction events (4xx+5xx): **2 -> 0** (delta -2)
- 401 events: **2 -> 0**
- 403 events: **0 -> 0**
- 429 events: **0 -> 0**
- 5xx events: **0 -> 0**
- Policy pressure index: **2 (0.003565) -> 0 (0.000000)**

## SPOTLIGHT DOMAIN STATUS
- Spotlight host: **api.telegram.org**
- Observed status distribution in current window: 200:471

## INTERPRETATION (inference)
- Inference: Traffic in the current 65-minute window appears operationally stable, with all observed responses in 2xx and no measured policy-pressure signals (401/403/429/5xx).
- Inference: Volume remains concentrated on API infrastructure hosts, led by api.telegram.org in this interval.

## LIMITS & NON-OBSERVABILITY
- This report is based on network metadata only (method/host/path/status/app attribution).
- No payload/body content or user identity/intent is inferred here.
- Payment settlement success, business outcomes, and user-level intent are not observable from these metadata alone.
- Results are bounded to explicit windows and tool limits; unobserved activity outside capture scope is reported as not observed under this configuration.

## PUBLISH STATUS
- local report path: pending
- wiki file path: pending
- git branch: pending
- commit SHA: pending
- push result: pending
