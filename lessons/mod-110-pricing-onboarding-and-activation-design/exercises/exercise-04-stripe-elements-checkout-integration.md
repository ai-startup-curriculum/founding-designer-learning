# exercise-04: Stripe Checkout Integration — Framing the Founding Call and Shipping the Surface

**Estimated effort:** 2 hours

## Objective

Produce the founding-stage **checkout integration decision memo** — hosted vs. embedded vs. Elements — grounded in [chapter 04](../04-stripe-checkout-and-elements.md), and design the full checkout journey surrounding the chosen integration. The exercise is as much a cross-functional decision artefact as it is a visual deliverable; the Founding Designer's job here is to frame the trade-off for the founder and CTO, make a recommendation, and then ship the surfaces around whichever path is picked.

**The exercise is not** to implement a working Stripe integration — that is engineering territory and the chapter is explicit that Stripe does most of the work on hosted / embedded. The exercise **is** to produce the design deliverables the engineer needs.

## Prerequisites

- Read [chapter 04 — Checkout Integration with Stripe](../04-stripe-checkout-and-elements.md).
- The product from exercises 01–03.
- A design tool with the design-system tokens from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->.
- [Stripe Checkout docs](https://stripe.com/docs/payments/checkout) <!-- needs-research: confirm URL -->, [Stripe Elements docs](https://stripe.com/docs/payments/elements) <!-- needs-research: confirm URL -->, and [Stripe Customer Portal docs](https://stripe.com/docs/customer-management) <!-- needs-research: confirm URL --> open for scan reference.
- A Stripe test account (free; `stripe.com/sign-up`). You will not implement, but seeing the real test-mode Dashboard is useful for the branding-configuration task.

## Problem statement

The founder asks you in a Monday standup: *"Do we use Stripe's hosted thing or build our own checkout? Launch is in six weeks. We're going to be in Europe eventually. The engineers say Elements looks nice but it's a lot of work."*

Your assignment: **write the decision memo, make a recommendation, and if the recommendation is accepted design the surrounding surfaces end-to-end.** The deliverable serves the founder's Monday question and the engineer's "what do I build" question in the same package.

## Requirements

### Part 1 — the decision memo (~30 min)

A 600–1,000 word memo covering, in this order:

- **The three Stripe shapes** summarised in two sentences each (hosted, embedded, Elements). The fully-custom option named and dismissed in one sentence.
- **The conversion-cost ladder** — one paragraph on what hosted and embedded give you for free (SCA, Wallets, local methods, PCI SAQ A, tax, loading-state tuning); one paragraph on what Elements costs (3–6 weeks of engineering; 3DS flow; wallet buttons; ongoing maintenance) and when it's worth it.
- **The decision framework** from chapter 04 applied to your product. Walk the 8-question table honestly; mark each answer.
- **The recommendation.** One clear sentence. "We ship Stripe hosted Checkout at launch; revisit at Series A if brand case justifies a migration to Elements."
- **The risks.** What breaks if the recommendation is wrong. The migration cost later; the brand compromise now; the enterprise objections.
- **The engineering scope.** One paragraph for the CTO: what engineering has to build on the recommended path (one API call, one webhook listener, the surrounding product surfaces); what they don't (the payment UI, SCA, PCI).

The memo reads as the designer's recommendation to a cross-functional audience. Not a tutorial on Stripe products.

### Part 2 — the surrounding surfaces (~60 min)

Design the six surfaces that live around whichever integration you recommend. Minimum:

- **Pre-checkout confirmation.** Modal or dedicated page: plan name, price, billing cycle, 3–5 included features, legal links (Terms, Privacy, Subscription Terms), billing-cycle switch, continue + cancel CTAs. Must show prorated amount honestly if the user is upgrading mid-cycle.
- **Post-checkout success.** Confirmation of amount + payment method; receipt-on-its-way message; single primary CTA back to workspace; pointer to Billing settings. Polite live-region announcement for SR users.
- **Billing settings page in-product.** Current plan, next billing date, payment method (last-4), invoice history (last 6 invoices as rows), link to Stripe Customer Portal for advanced actions, Change plan CTA, Cancel subscription link (chapter 03's cancel flow).
- **Failed-payment / dunning banner.** Dismissable-but-persistent surface in the product UI when dunning is active. "Your payment on \<date\> failed — \[Update payment method\]".
- **Receipt email template.** HTML or React Email template; logo, primary colour, line items, total, VAT line, tax ID field, support contact.
- **Trial-ending reminder email template.** 3 days before conversion. Subject, body, CTA. Specific date, specific amount.

Each surface in light + dark themes. Accessibility floor from [mod-109](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug --> applies, with special attention to the receipt-email template (dark-mode handling, image fallback for logo, readable font stack).

### Part 3 — the Stripe Dashboard branding configuration (~10 min)

A short handoff doc (markdown or Notion page) telling the engineer or ops person who owns the Stripe account exactly what to configure:

- Logo and icon file paths.
- Primary colour hex.
- Business name as it appears on statements and receipts.
- Support email and support URL.
- Which payment methods to enable (card is default; whether to enable Apple Pay, Google Pay, Link, Klarna, iDEAL, SEPA, BACS — pick based on your target regions).
- Checkout session parameters (collect billing address Y/N, collect tax ID Y/N, allow promotion codes Y/N, consent on terms Y/N).
- Customer Portal configuration (allowed features: update payment method, cancel subscription, change plan, download invoices).

The doc is a one-time setup; after it ships the engineer owns the ongoing changes.

### Part 4 — the analytics events (~10 min)

List the checkout funnel events from [chapter 05](../05-analytics-funnel-and-cohort-wire.md#founding-stage-event-set-for-pricing--onboarding--activation) that the surfaces in part 2 emit: `upgrade_prompt_clicked`, `checkout_started`, `checkout_completed`, `checkout_abandoned`, `payment_failed`, `subscription_created`, `subscription_cancel_started`, `subscription_cancelled`. For each, write the properties the surface knows (`tier`, `interval`, `amount_usd`, `currency`, `reason_code` on failed payment, etc.).

Note: *client-side analytics must not receive cost figures as unverified strings; cost / amount events should be stamped server-side on the webhook listener.* Flag this in the handoff note.

### Part 5 — the compliance posture (~10 min)

Write a short paragraph on:

- **PCI scope** on the recommended integration (which SAQ). <!-- needs-research: confirm current PCI SAQ scoping per Stripe integration shape at authoring time -->
- **SCA / 3DS behaviour.** Who handles it; what the user sees mid-flow.
- **Tax surface.** Whether Stripe Tax is enabled; what the pre-checkout confirmation shows.
- **Trial-ending reminder regulatory posture.** Whether EU / UK consumer-protection rules apply, with a flag-to-counsel sentence if uncertain.

Flag anything requiring counsel review before launch.

## Starter guidance

- **Make the recommendation early, argue it hard.** A memo that recommends "it depends" is not useful to a Monday-morning founder. Pick a side; argue the trade-off honestly.
- **Treat Stripe as a vendor whose checkout is probably better than yours.** The default for founding stage is "use what Stripe gives us"; argue the deviation if you deviate.
- **Design the surrounding surfaces before the checkout-decision is final.** Pre-checkout, post-checkout, billing settings, dunning — all of these are the same regardless of integration shape. Spending design time there is rarely wrong.
- **The pre-checkout confirmation is where proration honesty lives.** If the user is upgrading mid-cycle, show the prorated amount with the "Why?" — "pro-rated for 11 days remaining in your cycle". Hiding this feels sketchy; showing it builds trust.
- **The Stripe Customer Portal is a shortcut.** Don't rebuild "update card", "download invoice", "change plan" in-product on day one. Link to the Portal; design the link; migrate to in-product versions if there's a reason.
- **The failed-payment banner is not a crisis.** "Your card was declined — \[Update payment method\]" wins over "URGENT: Account suspended!".
- **Dark mode in email is a trap.** Many email clients ignore CSS; design the receipt so it works on light backgrounds and degrades gracefully on dark.
- **Flag what you don't know.** Compliance questions, PCI scoping, specific jurisdictional rules — mark them with the `needs-research` pattern or "counsel review required".

## Acceptance criteria

The exercise is complete when:

- The decision memo (600–1,000 words) frames the three shapes, walks the chapter-04 decision framework for the chosen product, recommends a path, names the risks, and scopes the engineering work.
- Six surrounding surfaces designed in both themes: pre-checkout confirmation, post-checkout success, billing settings page, failed-payment banner, receipt email template, trial-ending reminder email template.
- Stripe Dashboard branding configuration handoff doc covering logo, colour, business name, payment methods, checkout session parameters, Customer Portal configuration.
- Checkout analytics events list with properties, aligned to the taxonomy in [chapter 05](../05-analytics-funnel-and-cohort-wire.md), with the server-side-cost note.
- Compliance posture paragraph covering PCI, SCA, tax, trial-ending regulatory baseline, with explicit counsel-review flags.
- All surfaces meet WCAG 2.2 AA floor.
- The deliverable is cross-referenced to exercises 01 (pricing page tiers), 02 (activation funnel), and 03 (upgrade and cancel flows).

## Stretch goals

- **An Elements-path variant.** If your recommendation was hosted, additionally design the full Elements-path checkout page as a comparison — wallet surface, card fields, 3DS loading state, mobile keyboard-safe layout. Helps the founder see the delta.
- **The enterprise invoice flow.** The non-card path: Contact sales → Stripe invoice link → ACH / wire / card. Design the hand-off between the product's enterprise form and the Stripe-hosted invoice page.
- **A VAT / sales-tax display study.** Across three regions (US, UK, Germany), design the pre-checkout line items and the receipt tax line. Honest display across jurisdictions.
- **An expired-card self-serve flow.** The user's card is expiring in 7 days; design the in-product banner, email reminder, and the "Update card" surface.
- **A plan-change flow.** Upgrade from Pro to Team, or downgrade from Team to Pro. Pre-charge confirmation with proration math. Seat-count change for seat-based plans.
- **A cross-sell moment on the success screen.** After a successful Pro upgrade, a small banner introducing team features — chapter 03's scale-reached pattern, reframed.
- **A one-page comparison of Stripe vs. Paddle vs. Lemon Squeezy** <!-- needs-research: confirm vendor names current at authoring time --> on the merchant-of-record question. Chapter 04's note that alternatives exist; the stretch goal is the actual comparison.
