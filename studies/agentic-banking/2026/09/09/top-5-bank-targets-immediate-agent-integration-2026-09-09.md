# Top 5 Bank Targets for Immediate Agent Integration (Radius)

Date: 2026-09-09
Scope: one-off traffic study + public developer-surface reconnaissance focused on API maturity, webhook/callback support, payment lifecycle coverage, and onboarding practicality.

## Ranking

1. J.P. Morgan Payments
- Why now: strong end-to-end payment lifecycle APIs, explicit callbacks/webhooks, broad payment-rail coverage, mature developer portal onboarding.
- Agent fit: best for autonomous payout/status/reconciliation loops with resilient webhook handling.

2. Citi
- Why now: robust initiation + status inquiry + enhanced payment status notifications (webhooks), treasury/account-reporting depth.
- Agent fit: excellent for cross-border payment tracking and exception automation.

3. HSBC
- Why now: treasury payment initiation and status enquiry surfaces, real-time plus bulk patterns, clear sandbox/get-started path.
- Agent fit: strong corporate treasury orchestration target.

4. Wells Fargo Gateway
- Why now: clear app/scope/sandbox flow and explicit Webhooks Services references for event-driven updates.
- Agent fit: good integration target for webhook-first payment and data workflows.

5. Barclays API Exchange
- Why now: explicit sandbox/prod split, consent/payment-initiation style open-banking surfaces.
- Agent fit: solid for consent-aware agent workflows and payment initiation paths.

## Traffic study rerun details (2026-09-09)

### Design patterns observed
- Developer-portal roots with shallow entry points and docs-first navigation.
- Most surfaces are documentation-heavy, human-readable, and still not especially agent-native.
- JPMorgan, Citi, HSBC, Barclays, and Wells Fargo all expose clear public developer-doc paths, but the machine affordances are uneven.
- Wells Fargo is the strongest discoverability story in this set thanks to its sitemap and broad docs inventory.

### Bot protection observed
- Citi: Akamai Bot Manager challenge (`set-cookie=_abck`)
- Wells Fargo: Akamai Bot Manager challenge (`set-cookie=_abck`)
- JPMorgan / HSBC / Barclays: no signature bot-detection finding observed in the bounded Firetoll results for this rerun.

### Well-known / notable URIs observed
- JPMorgan: `/docs/quick-start`
- Citi: `/apidocs/outgoing-payments/payments/payments-overview/`
- HSBC: `/api-overview/<redacted:high-entropy-segment>`
- Barclays: `/`
- Wells Fargo: `/documentation/api-references/webhook-services/v2/<redacted:high-entropy-segment>`

### Public readiness scores
| Bank | Domain | is-agentic.com | isitagentready.com |
|---|---|---:|---:|
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | 50 | 1 |
| Citi | `developer.citi.com` | 40 | 0 |
| HSBC | `develop.hsbc.com` | 39 | 0 |
| Barclays | `developer.barclays.com` | 37 | 1 |
| Wells Fargo | `developer.wellsfargo.com` | 43 | 1 |

### Interpretation
- Best agent-readiness signals in this set: JPMorgan, then Wells Fargo and Barclays.
- Weakest scores: Citi and HSBC on isitagentready.com.
- These surfaces are usable but still mostly classic developer portals, not agent-native surfaces.

## Fast rationale (selection criteria)
- Webhook/callback maturity: event delivery + retry semantics are critical for autonomous agents.
- Lifecycle completeness: initiate -> track -> reconcile -> exception handling.
- Onboarding friction: practical path from sandbox to production.
- Surface breadth: multi-rail and treasury relevance for programmable payments.

## Broader coverage candidates (next 5)

6. UBS
- Why now: multiple ecosystems (PSD2, bLink, QR Portal, TWINT) with consented account, payment, and funds-confirmation paths.
- Agent fit: strong for multi-ecosystem European banking workflows.
- Source: https://developer.ubs.com/get-started and https://developer.ubs.com/custom-product-page

7. BNP Paribas CIB
- Why now: discover/test/subscribe portal with fast sandbox onboarding and interactive API testing.
- Agent fit: good for corporate/institutional API onboarding and authenticated sandbox runs.
- Source: https://developers.cib.bnpparibas.com/ and https://developers.cib.bnpparibas.com/docs/try-via-portal

8. Santander (Brazil)
- Why now: broad API library covering Pix, bills, open finance data sharing, balance/statement, and FX.
- Agent fit: broad retail/corporate payment and account-data coverage for Brazil-focused automations.
- Source: https://developer.santander.com.br/ and https://developer.santander.com.br/api-library

9. Goldman Sachs Transaction Banking
- Why now: unified payments API, callbacks/webhooks, and payment-status reporting across rails.
- Agent fit: strong for treasury-grade status orchestration and high-value payment flows.
- Source: https://developer.gs.com/docs/services/transaction-banking and https://developer.gs.com/docs/services/transaction-banking/webhooks-auth/

10. RBC
- Why now: public developer portal plus business banking API surface for digital payments and information retrieval.
- Agent fit: useful North American expansion target for business banking automation.
- Source: https://www.rbcroyalbank.com/business/api/index.html and https://www.rbc.com/newsroom/news/article.html?article=123919

## Practical first move for Radius
- Build connector order in this exact sequence: JPM -> Citi -> HSBC -> Wells -> Barclays -> UBS -> BNP -> Santander -> GS TxB -> RBC.
- Use one shared canonical payment-state model with per-bank adapters.
- Require strict idempotency keys and event-deduplication from day one.

## Notes
- This ranking reflects currently discoverable public developer surfaces and one-off study context.
- “Not observed” network paths in Firetoll under this run configuration are not treated as absence of capability.

## Evidence appendix (Firetoll + research trace)

### A) Firetoll evidence snapshot (bounded)
- Firetoll session_id: 12 (live)
- Capture posture: metadata-only (`body_access=none`, `bodies_stored=false`, websocket frames disabled)
- Bounded flow sample used for evidence: `mcp__firetoll__query_flows(since=1788973039, limit=200)`
- Observed sample window from returned flow timestamps: 2026-09-09T18:46:08Z -> 2026-09-09T18:57:30Z

Sample host distribution (N=200 flows):
- api.telegram.org: 82
- openrouter.ai: 53
- mcp.exa.ai: 13
- api.keenable.ai: 13
- api.godaddy.com: 11
- grug402.dev: 10
- github.com: 5
- api.tavily.com: 5
- api.firecrawl.dev: 5
- search.parallel.ai: 3

Sample status distribution (N=200 flows):
- 200: 194
- 401: 1
- 402: 1
- 422: 3
- 429: 1

Direct bank developer-host observation checks in this bounded window:
- `host=developer.payments.jpmorgan.com` -> 2 flows (HEAD + GET), both HTTP 200
- `host=developer.citi.com` -> 2 flows (HEAD + GET), both HTTP 200
- `host=develop.hsbc.com` -> 2 flows (HEAD + GET), both HTTP 200
- `host=developer.barclays.com` -> 2 flows (HEAD + GET), both HTTP 200
- `host=developer.wellsfargo.com` -> 2 flows (HEAD + GET), both HTTP 200

What this direct-host pass showed
- The bank-host requests were observed directly in Firetoll metadata, so this rerun is no longer only tool-provider traffic.
- The observed paths were the expected public developer/documentation entrypoints:
  - JPMorgan: `/docs/quick-start`
  - Citi: `/apidocs/outgoing-payments/payments/payments-overview/`
  - HSBC: `/api-overview/<redacted:high-entropy-segment>`
  - Barclays: `/`
  - Wells Fargo: `/documentation/api-references/webhook-services/v2/<redacted:high-entropy-segment>`
- Signature bot-detection findings were present for Citi and Wells Fargo, both showing Akamai Bot Manager challenge signaling with `_abck` cookies.

Search results and rationale
- JPMorgan search results emphasized quick-start, OAuth, home docs, API reference, and callback/webhook docs, which is consistent with a mature payments portal and the strongest agent-readiness score in this set.
- Citi search results emphasized outgoing-payments and account-notifications docs, matching a payment/status/webhook-oriented surface, but the public readiness score was weaker and bot protection was observed.
- HSBC search results emphasized treasury payment initiation, BaaS payment initiation, and API catalogue pages, which supports breadth but still scored poorly on the readiness tools.
- Barclays search results emphasized sandbox vs production, API catalogue, and onboarding flows, which supports integration practicality but not strong agent-native structure.
- Wells Fargo search results emphasized APIs, SDKs, webhooks, instant payments, and documentation, which is why it ranked above the lower-scoring portals even though bot protection was also observed.

Interpretation constraint
- The one-off study used both direct HTTP clients and web-search/extract backends (for example mcp.exa.ai, api.keenable.ai, search.parallel.ai), so Firetoll still captures a mix of direct bank-domain traffic and tool-provider traffic in this run.
- Payload-level semantics remain unavailable in the current capture mode (`body_access=none`, `bodies_stored=false`, websocket frames disabled).

### B) Firetoll findings evidence (signature-confidence)
From `mcp__firetoll__get_findings(min_confidence="signature", limit=80)`:
- Repeated `agent_egress` evidence for MCP method calls:
  - host `mcp.exa.ai`, path `/mcp`, evidence includes `jsonrpc=2.0`, `method=tools/call`
  - host `search.parallel.ai`, path `/mcp`, evidence includes `jsonrpc=2.0`, `method=tools/call`
- Repeated `botdetect` evidence:
  - host `api.godaddy.com`, path `/v1/domains/mcp`
  - evidence includes `set-cookie=_abck`
  - label `Akamai Bot Manager challenge`

### C) Research evidence used for ranking decisions (public docs/pages)
- J.P. Morgan:
  - OAuth and onboarding flow: https://developer.payments.jpmorgan.com/api/oauth
  - Quick start and first payment flow: https://developer.payments.jpmorgan.com/docs/quick-start
  - Callback/webhook orientation in Global Payments: https://developer.payments.jpmorgan.com/docs/treasury/global-payments/capabilities/global-payments/callbacks
- Citi:
  - Payments lifecycle and status/webhook semantics: https://developer.citi.com/apidocs/outgoing-payments/payments/payments-overview/
  - Account notifications (webhooks): https://developer.citi.com/apidocs/account-reporting/account-notifications/account-notifications-overview/
- HSBC:
  - Portal and API catalogue positioning: https://develop.hsbc.com
  - Treasury payment initiation/status surface: https://develop.hsbc.com/api-overview/treasury-payment-initiation
- Wells Fargo:
  - Webhook services and integration references: https://developer.wellsfargo.com/documentation/api-references/webhook-services/v2/webhook-services-api-ref-v2
  - Webhooks user-guide references: https://developer.wellsfargo.com/guides/user-guides/webhooks/webhooks
- Barclays:
  - API Exchange landing and sandbox/production posture: https://developer.barclays.com/

## What would improve evidence quality in the next run
1) Run a direct-host capture pass (browser or direct HTTP clients) against target bank developer domains during the study window so Firetoll can observe those hosts directly.
2) Use the same bounded Firetoll workflow but expand the run length (for example 30-60 minutes) to reduce sampling noise.
3) For deeper request/response semantics, enable richer Firetoll capture at the platform/operator configuration layer (not available via the approved MCP query tools in this session). Current mode is metadata-only by policy/config (`body_access=none`).
4) Keep secret-redaction controls enabled when increasing capture granularity.

## Configuration action status
- Attempted to access Hermes runtime config in this environment to increase Firetoll granularity; `hermes` CLI is not present in PATH in this runner.
- No Firetoll configuration changes were applied from this session.

## Rerun update (2026-09-09T19:11Z)

### Firetoll mode verification after rerun
- `body_access`: **none**
- `bodies_stored`: **false**
- `websocket_frames_captured`: **false**

Requested full-capture mode (`body_access=full`, `bodies_stored=true`, `websocket_frames_captured=true`) is **not active** in this running deployment.

### What changed in the rerun (improved direct-host evidence)

A direct-host pass was executed from this runner using `curl` against the 5 ranked bank developer endpoints, then validated in Firetoll metadata.

Observed direct bank-host flows in bounded window sample (N=400 total flows):
- developer.payments.jpmorgan.com: 2 flows (HEAD+GET), status 200
- developer.citi.com: 2 flows (HEAD+GET), status 200
- develop.hsbc.com: 2 flows (HEAD+GET), status 200
- developer.wellsfargo.com: 2 flows (HEAD+GET), status 200
- developer.barclays.com: 2 flows (HEAD+GET), status 200

Window bounds from sampled flows:
- start: 2026-09-09T18:43:26Z
- end: 2026-09-09T19:11:17Z

Firetoll findings (signature-confidence) relevant to this rerun:
- `botdetect` findings now include the direct bank-host pass for:
  - developer.wellsfargo.com (`set-cookie=_abck`, Akamai Bot Manager challenge)
  - developer.citi.com (`set-cookie=_abck`, Akamai Bot Manager challenge)
- This indicates anti-bot/challenge signaling on those surfaces during our requests, even on successful 200 responses.

### Interpretation update
- The ranking still stands, and now has direct-host Firetoll evidence for all five targets from this environment.
- However, payload-level semantics remain unavailable in current mode (metadata-only capture).

### Action required to unlock full payload semantics

This deployment hard-codes privacy-first Firetoll startup flags in `/app/scripts/entrypoint.sh`:
- `--set firetoll_store_bodies=false`
- `--set firetoll_body_access=none`

To run full-mode studies, update startup/runtime configuration at deployment level to enable body storage/access and websocket frame capture, then restart Firetoll/agent so a new live session starts in that mode.

Until that restart/reconfigure happens, Firetoll analysis remains metadata-only by design.
