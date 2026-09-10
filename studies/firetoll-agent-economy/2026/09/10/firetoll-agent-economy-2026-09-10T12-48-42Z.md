# Firetoll Hourly Agent-Economy Study

## 1) OBSERVED WINDOW
- Current window (bounded): **2026-09-10T11:43:42Z to 2026-09-10T12:48:42Z** (last 65 minutes)
- Comparison window: **2026-09-10T10:38:42Z to 2026-09-10T11:43:42Z** (previous 65 minutes)
- Data source: Firetoll flow metadata (query_flows since 1789036722, limit 20000)

## 2) KPI SNAPSHOT
- total_flows_last_hour: **555**
- unique_hosts_last_hour: **8**
- success_rate ((2xx+3xx)/total): **0.9964** (553/555)
- friction_rate ((4xx+5xx)/total): **0.0036** (2/555)
- policy_pressure_index_raw (403*2 + 429*3 + 401 + 5xx): **2**
- policy_pressure_index_normalized (raw/total): **0.0036**

## 3) TOP HOSTS BY VOLUME
- `api.telegram.org`: **462** flows
- `openrouter.ai`: **31** flows
- `api.godaddy.com`: **21** flows
- `grug402.dev`: **21** flows
- `rpc.testnet.radiustech.xyz`: **10** flows
- `github.com`: **6** flows
- `iam.byterover.dev`: **2** flows
- `rpc.radiustech.xyz`: **2** flows

## 4) EDGE/POLICY FRICTION CHANGES
- 4xx+5xx count: **2** (current) vs **1** (previous)
- 401: **2** vs **1**
- 403: **0** vs **0**
- 429: **0** vs **0**
- Policy pressure index: **2** vs **1** (normalized **0.0036** vs **0.0018**)

## 5) SPOTLIGHT DOMAIN STATUS
- Domain: `openrouter.ai`
- Flow volume: **31** (current) vs **19** (previous)
- Observed status profile in current window: only **2xx** observed for this domain under this capture.

## 6) INTERPRETATION (inference)
- Inference: traffic remains dominated by Telegram polling plus model/API orchestration hosts, with very low observed HTTP error pressure.
- Inference: policy friction is present but minor and currently concentrated in 401 responses rather than 403/429 throttling/challenge patterns.

## 7) LIMITS & NON-OBSERVABILITY
- This report is based on HTTP metadata only (method/host/path/status/app attribution).
- No payload/body content, user identity, intent, payment settlement success, or business outcome is inferred here.
- Observations are limited to the active Firetoll capture scope and configured retention/truncation behavior.

## 8) PUBLISH STATUS
- local report path: _pending_
- wiki file path: _pending_
- git branch: _pending_
- commit SHA: _pending_
- push result: _pending_
