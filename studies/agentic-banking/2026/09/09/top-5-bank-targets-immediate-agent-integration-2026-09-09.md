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

## Fast rationale (selection criteria)
- Webhook/callback maturity: event delivery + retry semantics are critical for autonomous agents.
- Lifecycle completeness: initiate -> track -> reconcile -> exception handling.
- Onboarding friction: practical path from sandbox to production.
- Surface breadth: multi-rail and treasury relevance for programmable payments.

## Practical first move for Radius
- Build connector order in this exact sequence: JPM -> Citi -> HSBC -> Wells -> Barclays.
- Use one shared canonical payment-state model with per-bank adapters.
- Require strict idempotency keys and event-deduplication from day one.

## Notes
- This ranking reflects currently discoverable public developer surfaces and one-off study context.
- “Not observed” network paths in Firetoll under this run configuration are not treated as absence of capability.
