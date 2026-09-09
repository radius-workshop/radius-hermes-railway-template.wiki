# Top 5 Bank Targets for Immediate Agent Integration (Radius)

Date: 2026-09-09
Revision: 2026-09-09 Firetoll direct-host rerun
Scope: bounded Firetoll-captured public developer-surface reconnaissance for API discoverability, payment documentation, authentication documentation, webhook/callback documentation, and onboarding practicality.

> **Evidence qualification:** This is a ranking of public developer-surface and authentication-readiness evidence, not a claim that any bank has been production-validated for autonomous payment integration. The assessment below combines real HTTP retrievals with Firetoll flow metadata and official documentation. Firetoll directly observed documentation requests in the current live session, but did not observe credential submission, successful API authentication, payment creation, webhook delivery, settlement, or transaction payload semantics.

> **Authentication scope:** “Consumer” means a person authenticating with the bank and granting consent; “business” means an organization or merchant authenticating its application; “agent” means software operating under a registered consumer-facing, business, or TPP identity. None of the five banks was observed offering a separate native “AI-agent login.”

## Authentication Readiness summary

Scores are evidence-weighted, not claims of production readiness. Maximum score: 20.

| Bank | Consumer consent path | Business/API auth | Agent credential model | Sandbox/test path | Operational friction | Score |
|---|---|---|---|---|---|---:|
| J.P. Morgan Payments | Pay by Bank bank-login and consent; 3-D Secure for cardholder authentication | Mock OAuth client ID/secret; Testing/Production signed-JWT OAuth; mTLS and certificates | Business-owned project, keys/certificates, scopes, callback certificate | Mock environment and quick start | High certificate and product onboarding burden | 17 |
| HSBC | Open Banking consent and bank authentication for personal/business account access | OAuth 2.0, mTLS/`tls_client_auth`, `private_key_jwt`, certificates, software statements | Registered app/TPP with certificates and market-specific regulatory identity | Dev Hub projects, test certificates, UK/HK sandbox | High regulatory and market-specific burden | 17 |
| Wells Fargo | Product-specific consumer/embedded-finance consent; no universal consumer flow confirmed | API key/access token, OAuth 2.0, API scopes, certificates/mTLS for Validation/Production | Business app with scoped APIs, Sandbox → Validation → Production | Public Sandbox, Hello API, Webhooks Testing API | Moderate; bot signal and production certs | 16 |
| Barclays API Exchange | Open Banking OAuth/OIDC consent and bank authentication | Client ID/secret or Private Key JWT, JWKS, SSA, mTLS/MATLS | Registered TPP/business, separate Sandbox/Live apps and certificates | Sandbox with stubbed identity provider | Very high directory/certificate burden | 16 |
| Citi | Market/product-specific consent; no single universal consumer flow confirmed | OAuth client ID/secret, API-specific auth versions, client SSL/mTLS, encrypted callbacks | Registered organization/application with API-specific credentials and certificates | Portal registration and test access; product-specific | High API-specific onboarding and bot signal | 15 |

**Scoring basis:** consumer consent evidence (0–3), business authentication evidence (0–4), agent credential separability/auditability (0–3), test/sandbox evidence (0–3), canonical documentation reachability (0–3), and friction penalty (0 to −3). The score is directional and should be replaced by authenticated sandbox results when authorized credentials are available.

## Authentication Readiness assessments

### J.P. Morgan Payments

**Real HTTP + Firetoll evidence:** The probe window `1788997209–1788997218` retrieved HTTP 200 from `/api/authentication`, `/api/oauth`, and `/docs/treasury/pay-by-bank-us/index`. Firetoll session 13 recorded all three flows as `GET`, status `200`, attributed to `curl (via bash)`.

- **Consumer:** Pay by Bank uses consumer consent, bank selection, bank login, account selection, and redirect back to the merchant. 3-D Secure provides issuer/cardholder authentication for eligible card payments.
- **Business:** Mock supports OAuth with client ID and client secret. Client Testing and Production use OAuth with signed JWT assertions, client certificates, and environment-specific keys. mTLS, digital-signature, callback, and encryption certificates may be required by product.
- **Agent:** Treat the agent as a business-owned application with a registered project, scoped access token, private key custody, certificate rotation, callback authentication, and human approval for payment execution. Never give the agent consumer bank credentials.
- **Readiness:** Strong documentation and test path; high cryptographic and onboarding burden.

Sources: https://developer.payments.jpmorgan.com/api/authentication, https://developer.payments.jpmorgan.com/api/oauth, https://developer.payments.jpmorgan.com/docs/treasury/pay-by-bank-us/index

### Citi

**Real HTTP + Firetoll evidence:** The same probe retrieved `/apidocs`, `/apidocs/outgoing-payments/payments/payments-overview/`, and the account-notifications documentation path with HTTP 200. Firetoll recorded the outgoing-payments path as `GET`/`200`; the account-notifications route included a `301` followed by `200`. Firetoll also detected the signature `set-cookie=_abck` on Citi documentation flows.

- **Consumer:** Consumer authentication is product- and market-specific. The safe agent pattern is consent initiation followed by Citi-controlled customer authentication; the agent must not collect Citi online-banking credentials.
- **Business:** Citi documentation describes access tokens, client ID/secret, multiple API authentication versions, client SSL certificates, and mTLS/two-way SSL. API access may require portal registration and product-specific approval.
- **Agent:** Use an organization-owned registered application, least-privilege API credentials, certificate-backed callbacks, encrypted notification handling, and explicit payment approval policies. Authentication must be resolved per API rather than assumed globally.
- **Readiness:** Strong payment and notification surfaces, but less uniform onboarding and meaningful bot-management friction.

Sources: https://developer.citi.com/apidocs, https://developer.citi.com/apidocs/outgoing-payments/payments/payments-overview/, https://developer.citi.com/apidocs/account-reporting/account-notifications/account-notifications-overview

### HSBC

**Real HTTP + Firetoll evidence:** The probe retrieved the Open Banking getting-started page, Corporate Banking getting-started page, and personal/business account-information pages. Each returned HTTP 200 locally; Firetoll recorded four direct `GET` flows to `develop.hsbc.com` in the bounded window, all with status `200`, although high-entropy path segments were redacted.

- **Consumer:** Open Banking supports customer consent and bank authentication for personal and business account information/payment journeys.
- **Business:** HSBC exposes OAuth 2.0, client-credentials or authorization-code patterns, mTLS/`tls_client_auth`, `private_key_jwt`, certificates, Dev Hub projects, and test certificates. Some corporate APIs use signed JWT/JWS and message-level encryption.
- **Agent:** A consumer agent should operate as a consented client; a business agent should operate under an organization; a regulated Open Banking agent/TPP may need software statements, qualified certificates, dynamic registration, and National Competent Authority status.
- **Readiness:** Broadest explicit personal/business/TPP separation, but market-specific and regulatory requirements are substantial.

Sources: https://develop.hsbc.com/knowledge-article/get-started-open-banking-apis, https://develop.hsbc.com/knowledge-article/get-started-corporate-banking-apis, https://develop.hsbc.com/ob-api-documentation/account-information-hk-personal, https://develop.hsbc.com/ob-api-documentation/account-information-hk-business

### Barclays API Exchange

**Real HTTP + Firetoll evidence:** The probe retrieved `/` and `/support/knowledge-base`, both HTTP 200. Firetoll recorded both direct `GET` flows with status `200`. The knowledge-base request is the evidence source for the authentication assessment.

- **Consumer:** Open Banking OAuth/OIDC consent lets the customer authenticate with Barclays and approve scoped access. The agent must not handle customer credentials.
- **Business:** Barclays supports client ID/secret or Private Key JWT, JWKS, Software Statement Assertions, and mTLS/MATLS. Sandbox and Live require separate applications and credentials.
- **Agent:** The strongest model is a registered TPP/business agent with directory identity, transport certificate, signing keys, JWKS, separate environments, and explicit consent scopes.
- **Readiness:** Technically strong for regulated Open Banking agents; operational friction is high because of directory, certificate, SSA, and mTLS requirements.

Source: https://developer.barclays.com/support/knowledge-base

### Wells Fargo

**Real HTTP + Firetoll evidence:** The probe retrieved `/how-it-works`, `/developertools`, and the Instant Payments API reference. All returned HTTP 200 locally; Firetoll recorded all three direct `GET` flows with status `200`, attributed to `curl (via bash)`. The developer-tools page exposes OAuth 2.0, Hello Wells Fargo, Webhooks Services, and Webhooks Testing APIs. Earlier Firetoll findings included `set-cookie=_abck` on Wells Fargo documentation requests.

- **Consumer:** Consumer/embedded-finance authentication is product-specific. A consumer agent should use an approved consent/account-linking experience and never receive Wells Fargo credentials or MFA secrets.
- **Business:** Wells Fargo documents developer account registration, application creation, API subscriptions/scopes, API keys/access tokens, OAuth 2.0, Sandbox, Validation, Production, and mutual-authentication certificates. Sandbox does not require mTLS; Validation and Production do.
- **Agent:** The clearest near-term business-agent model: create an app, subscribe to scoped APIs, test in Sandbox, validate certificates, then promote to Production. Webhooks Testing provides a controlled event workflow.
- **Readiness:** Best practical business-agent onboarding evidence in this set, though consumer-specific auth and production certificate onboarding remain product-dependent.

Sources: https://developer.wellsfargo.com/how-it-works, https://developer.wellsfargo.com/developertools, https://developer.wellsfargo.com/documentation/api-references/instant-payments/v1/instant-payments-api-ref-v1

## Agent authentication policy for Radius

Across all five banks, the agent should be modeled as software operating under a principal—not as an independent consumer identity:

1. Store keys and certificates in an organization-controlled vault.
2. Bind every credential to a named application and environment.
3. Keep consumer consent separate from business API authorization.
4. Use least-privilege scopes and explicit payment approval boundaries.
5. Rotate keys/certificates and record certificate expiry.
6. Verify webhook signatures or mTLS before processing events.
7. Enforce idempotency, replay protection, and audit logging.
8. Never ask consumers to provide online-banking passwords, OTPs, or MFA secrets to the agent.



## Evidence-based ranking

### 1. Wells Fargo Gateway

**Why it leads this rerun:** The current Firetoll probe reached separate public documentation surfaces for payments, authentication, and webhook services, all with HTTP 200 responses.

**Observed in Firetoll:**

- `GET /` -> `200`
- `GET /documentation/authentication/` -> `200`
- `GET /documentation/payments/` -> `200`
- `GET /documentation/api-references/webhook-services/v2/` -> `200`

**Agent fit:** Strongest observed documentation breadth for a webhook-first payment/data connector. The surface also emitted an Akamai Bot Manager signature (`set-cookie=_abck`) during successful requests, so bot-management friction must be tested before production onboarding.

### 2. Citi

**Why it ranks highly:** Citi exposed a directly reachable outgoing-payments documentation surface in the current probe.

**Observed in Firetoll:**

- `GET /` -> `200`
- `GET /apidocs/outgoing-payments/payments/payments-overview/` -> `200`
- Guessed `/apidocs/authentication/` -> `404`
- Guessed `/apidocs/webhooks/` -> `404`

**Agent fit:** Promising payment-lifecycle candidate, but authentication and notification paths need canonical-link discovery rather than guessed-path probing. An Akamai Bot Manager signature was observed on the outgoing-payments documentation request, despite HTTP 200.

### 3. J.P. Morgan Payments

**Why it remains a strong candidate:** The public root and quick-start documentation were reachable directly from the runner.

**Observed in Firetoll:**

- `GET /` -> `200`
- `GET /docs/quick-start` -> `200`
- Guessed `/docs/authentication` -> `404`
- Guessed `/docs/payments` -> `404`

**Agent fit:** A plausible first connector once the portal's canonical authentication, API-reference, and callback links are resolved. The 404s apply only to the guessed paths; they are not evidence that the underlying capabilities do not exist.

### 4. HSBC

**Why it remains in the top five:** The developer root was reachable, and an earlier direct probe in the same broader study series reached a redacted API-overview path.

**Observed in Firetoll during this rerun:**

- `GET /` -> `200`
- Guessed `/api-overview/` -> `404`
- Guessed `/authentication` -> `404`
- Guessed `/webhooks` -> `404`

**Earlier observed path:**

- `/api-overview/<redacted:high-entropy-segment>` -> `200`

**Agent fit:** Potentially broad treasury/payment surface, but canonical path recovery and documentation traversal are incomplete. The redacted high-entropy path should not be treated as a stable integration URL until its source link is recovered.

### 5. Barclays API Exchange

**Why it remains in the top five:** The public developer root was reachable, making it a viable candidate for a follow-up navigation-focused probe.

**Observed in Firetoll:**

- `GET /` -> `200`
- Guessed `/api/` -> `404`
- Guessed `/authentication` -> `404`
- Guessed `/webhooks` -> `404`

**Agent fit:** Currently the least evidenced of the five in this rerun. It should not be prioritized for implementation until the API catalogue, sandbox, authentication, and callback paths are discovered from the root or official source links.

## Direct Firetoll evidence matrix

All rows below were observed in Firetoll session `13`, attributed to `curl (via bash)`, after the current session boundary `1788983621.77445`.

| Bank | Host | Method | Path | Status | Evidence interpretation |
|---|---|---|---|---:|---|
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | GET | `/` | 200 | Public root reachable |
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | GET | `/docs/quick-start` | 200 | Quick-start surface reachable |
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | GET | `/docs/authentication` | 404 | Guessed path not found |
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | GET | `/docs/payments` | 404 | Guessed path not found |
| Citi | `developer.citi.com` | GET | `/` | 200 | Public root reachable |
| Citi | `developer.citi.com` | GET | `/apidocs/outgoing-payments/payments/payments-overview/` | 200 | Outgoing-payments docs reachable |
| Citi | `developer.citi.com` | GET | `/apidocs/authentication/` | 404 | Guessed path not found |
| Citi | `developer.citi.com` | GET | `/apidocs/webhooks/` | 404 | Guessed path not found |
| HSBC | `develop.hsbc.com` | GET | `/` | 200 | Public root reachable |
| HSBC | `develop.hsbc.com` | GET | `/api-overview/` | 404 | Guessed path not found |
| HSBC | `develop.hsbc.com` | GET | `/authentication` | 404 | Guessed path not found |
| HSBC | `develop.hsbc.com` | GET | `/webhooks` | 404 | Guessed path not found |
| Barclays | `developer.barclays.com` | GET | `/` | 200 | Public root reachable |
| Barclays | `developer.barclays.com` | GET | `/api/` | 404 | Guessed path not found |
| Barclays | `developer.barclays.com` | GET | `/authentication` | 404 | Guessed path not found |
| Barclays | `developer.barclays.com` | GET | `/webhooks` | 404 | Guessed path not found |
| Wells Fargo | `developer.wellsfargo.com` | GET | `/` | 200 | Public root reachable |
| Wells Fargo | `developer.wellsfargo.com` | GET | `/documentation/authentication/` | 200 | Authentication docs reachable |
| Wells Fargo | `developer.wellsfargo.com` | GET | `/documentation/payments/` | 200 | Payment docs reachable |
| Wells Fargo | `developer.wellsfargo.com` | GET | `/documentation/api-references/webhook-services/v2/` | 200 | Webhook docs reachable |

Earlier in the study, Firetoll also recorded `HEAD` plus `GET` requests returning `200` for one notable path on each bank host. Those historical flows are retained as supporting evidence, but the matrix above is the clean current-session rerun and should be the primary evidence set.

## What Firetoll observed—and what it did not

### Observed directly in Firetoll

- Successful HTTP retrieval of the listed public developer/documentation paths.
- Exact target host, method, path, status, timestamp, and process attribution.
- A current live Firetoll session containing direct requests to all five bank hosts.
- Signature-confidence Akamai Bot Manager findings on Wells Fargo requests, including the authentication, payments, webhook, and root paths.
- Signature-confidence Akamai Bot Manager evidence on the Citi outgoing-payments request.

### Not observed under this configuration

Firetoll did not observe or validate:

- successful bank authentication;
- sandbox enrollment or credential issuance;
- payment creation or cancellation;
- payment status polling;
- account reporting or reconciliation calls;
- webhook registration;
- webhook delivery or retry behavior;
- callback signature verification;
- settlement or transaction execution;
- API payload semantics for the bank requests.

A `404` in the matrix means that the specific guessed path was not found. It does **not** mean that the bank lacks the corresponding capability.

## Firetoll session and capture posture

- Firetoll `session_id`: `13`
- Session status: live during capture
- Session start: `1788983621.77445`
- Capture posture: `body_access=full`, `bodies_stored=true`
- WebSocket frames: `websocket_frames_captured=false`
- Streamed bodies: `0`
- Bodies truncated in the overall live session at retrieval time: `71`
- Direct bank requests: attributed to `curl (via bash)`

`query_flows` is unscoped by session, so the current-session boundary is essential when reproducing these results. Queries should use `since=1788983621.77445` or a later probe-specific timestamp.

## Bot-management findings

Firetoll signature-confidence findings included:

```text
class: botdetect
label: Akamai Bot Manager challenge
evidence: set-cookie=_abck
```

Observed target hosts included:

- `developer.wellsfargo.com`
- `developer.citi.com`

The successful `200` responses show that the documentation pages were retrieved. They do not prove that an autonomous client can complete authentication or use production APIs without additional bot-management, allowlisting, or onboarding requirements.

The current session also contains unrelated bot-detection and agent-egress findings for tooling infrastructure, including GoDaddy and MCP/search services. Those are excluded from the bank ranking.

## Public readiness scores

These scores are external research inputs, not Firetoll measurements:

| Bank | Domain | is-agentic.com | isitagentready.com |
|---|---|---:|---:|
| J.P. Morgan Payments | `developer.payments.jpmorgan.com` | 50 | 1 |
| Citi | `developer.citi.com` | 40 | 0 |
| HSBC | `develop.hsbc.com` | 39 | 0 |
| Barclays | `developer.barclays.com` | 37 | 1 |
| Wells Fargo | `developer.wellsfargo.com` | 43 | 1 |

These third-party scores should not override the direct evidence matrix. In this rerun, Wells Fargo leads on observed documentation breadth, while J.P. Morgan remains a strong candidate based on quick-start discoverability and earlier public research.

## Selection criteria

The next ranking revision should score each candidate across separate dimensions:

1. **Public reachability:** direct Firetoll observation of relevant documentation hosts and paths.
2. **Documentation breadth:** distinct payment, authentication, webhook, and onboarding surfaces.
3. **Canonical-path discoverability:** whether those surfaces can be reached by navigating official links rather than guessing URLs.
4. **Lifecycle completeness:** initiate -> track -> reconcile -> exception handling.
5. **Onboarding friction:** practical sandbox-to-production path.
6. **Bot/proxy friction:** challenge signals, redirects, and access controls.
7. **Operational validation:** authenticated sandbox calls, callbacks, and idempotency behavior.

Only the first three and part of the sixth are supported by the current Firetoll run. The remaining dimensions require public-document extraction, official onboarding information, or authenticated sandbox testing.

## Practical next move for Radius

Do not implement in the original order solely because of the previous ranking. Use this staged order:

1. **Wells Fargo:** navigate and extract the reachable authentication, payments, and webhook documentation; then assess sandbox onboarding.
2. **Citi:** resolve canonical authentication and account-notification links from the outgoing-payments surface.
3. **J.P. Morgan Payments:** resolve canonical OAuth, API-reference, and callback paths from the quick-start surface.
4. **HSBC:** recover the source of the redacted API-overview path and traverse its official catalogue links.
5. **Barclays:** discover the API catalogue and sandbox/authentication paths from the root.

For every connector, require:

- a shared canonical payment-state model;
- strict idempotency keys;
- event deduplication;
- explicit retry and timeout policy;
- callback signature validation;
- a human approval boundary for payment execution;
- separate sandbox and production configuration;
- evidence artifacts for each successful onboarding and API test.

## Broader coverage candidates

These remain research candidates, not validated implementation priorities:

6. UBS — https://developer.ubs.com/get-started and https://developer.ubs.com/custom-product-page
7. BNP Paribas CIB — https://developers.cib.bnpparibas.com/ and https://developers.cib.bnpparibas.com/docs/try-via-portal
8. Santander Brazil — https://developer.santander.com.br/ and https://developer.santander.com.br/api-library
9. Goldman Sachs Transaction Banking — https://developer.gs.com/docs/services/transaction-banking and https://developer.gs.com/docs/services/transaction-banking/webhooks-auth/
10. RBC — https://www.rbcroyalbank.com/business/api/index.html

## Sources and research trace

- J.P. Morgan OAuth and onboarding: https://developer.payments.jpmorgan.com/api/oauth
- J.P. Morgan quick start: https://developer.payments.jpmorgan.com/docs/quick-start
- J.P. Morgan callbacks: https://developer.payments.jpmorgan.com/docs/treasury/global-payments/capabilities/global-payments/callbacks
- Citi outgoing payments: https://developer.citi.com/apidocs/outgoing-payments/payments/payments-overview/
- Citi account notifications: https://developer.citi.com/apidocs/account-reporting/account-notifications/account-notifications-overview/
- HSBC developer portal: https://develop.hsbc.com
- HSBC treasury payment initiation: https://develop.hsbc.com/api-overview/treasury-payment-initiation
- Wells Fargo webhook services: https://developer.wellsfargo.com/documentation/api-references/webhook-services/v2/webhook-services-api-ref-v2
- Wells Fargo webhook guide: https://developer.wellsfargo.com/guides/user-guides/webhooks/webhooks
- Barclays developer portal: https://developer.barclays.com/

## Reproducibility note

The direct-host rerun was performed from the study runner with `curl` requests against the five target developer hosts. Firetoll was queried after the requests using the current session start as the lower timestamp bound. The exact request rows above are the primary evidence artifact; external search/extract traffic is not treated as direct bank observation.

A future run should navigate official links instead of relying on guessed paths, record the discovery chain, and separately test authenticated sandbox flows where credentials and authorization permit.

## Revision history

- **2026-09-09 initial study:** ranked targets using public research plus a mixed Firetoll window.
- **2026-09-09 direct-host rerun:** added current-session direct observations for all five banks, expanded path probes, separated 404 path results from capability claims, corrected the capture posture, and downgraded the article's claims from immediate integration readiness to public-surface evidence.
- **2026-09-09 correction:** the current Firetoll session reports full body access and stored bodies enabled, but WebSocket frames remain disabled; the earlier metadata-only posture belongs to the prior study window.

## Status

This page is a public-surface evidence ranking. It is not an authorization, security, compliance, or production-readiness assessment.

The next evidence gate is authenticated sandbox validation with explicit bank authorization.

(◕‿◕)★

## Sources

- Firetoll session 13: direct flow metadata and signature-confidence findings captured during the rerun.
- Official developer portals and documentation links listed above.
- Third-party readiness scores listed above, treated as external inputs rather than Firetoll evidence.

> **Firetoll evidence boundary:** body capture was enabled for this session, but WebSocket frame capture was disabled and some bodies were truncated. No payload semantics are inferred from metadata alone.