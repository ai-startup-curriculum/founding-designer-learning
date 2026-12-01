# Checkout Integration — Stripe Checkout, Stripe Elements, and the Founding Call

## Why this chapter

Chapter 03 landed the user at the **Upgrade** button. This chapter is what happens between that click and `payment_succeeded` landing on the server. The checkout surface decides whether a motivated upgrade click becomes revenue or becomes a tab close — and the biggest determinant of that outcome is a single founding-stage decision: **hosted checkout, embedded checkout, or fully custom.**

Stripe is the default payment processor for founding-stage SaaS. (Paddle, Lemon Squeezy, and others are legitimate alternatives — [chapter 06](06-ownership-boundary-with-gtm.md) names them.) Stripe itself ships three fundamentally different integration shapes, and picking between them is a Founding Designer's call because **the choice is a conversion-and-brand trade-off**, not only an engineering one. The CTO or engineering lead will weigh in; the designer frames the decision.

This chapter walks:

- **The three Stripe integration shapes.** Hosted Checkout, Embedded Checkout, Stripe Elements, and when the "fully custom" option is even a conversation.
- **The conversion-cost ladder.** What each integration costs you in friction, what it buys you in brand.
- **The founding call.** A decision framework and the default position.
- **The surfaces around checkout.** Pre-checkout confirmation, post-checkout success, billing portal, receipts, failed payments.
- **Subscription-model specifics.** Trials, proration, seat changes, cancellations, invoice billing.
- **Tax, compliance, and the regulatory surface.** PCI, SCA / 3-D Secure, sales tax, VAT MOSS, EU EER, and when Stripe handles it for you.
- **What the Founding Designer actually ships.** Deliverables for a working checkout surface.

Primary references: [Stripe's checkout product overview](https://stripe.com/payments/checkout) <!-- needs-research: confirm current Stripe Checkout product URL -->, [Stripe Elements documentation](https://stripe.com/docs/payments/elements) <!-- needs-research: confirm Stripe Elements docs URL -->, [Stripe Billing docs](https://stripe.com/docs/billing) <!-- needs-research: confirm Stripe Billing docs URL -->, [Stripe Tax](https://stripe.com/tax) <!-- needs-research: confirm Stripe Tax product URL -->, and the [Stripe Atlas Guide to US sales tax, VAT and other tax issues for SaaS](https://stripe.com/atlas/guides) <!-- needs-research: confirm Stripe Atlas Guides URL and whether a specific tax guide for SaaS exists -->. Alternative-processor references: [Paddle](https://www.paddle.com/) <!-- needs-research: confirm URL --> (merchant-of-record), [Lemon Squeezy](https://www.lemonsqueezy.com/) <!-- needs-research: confirm URL -->, [Chargebee](https://www.chargebee.com/) <!-- needs-research: confirm URL --> (subscription-management layer above Stripe). PSD2 / SCA baseline: [EU Payment Services Directive 2 (Directive 2015/2366)](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) <!-- needs-research: confirm PSD2 URL -->.

## The three Stripe integration shapes

Stripe has spent ten years converging on three primary integration patterns. They differ in how much of the checkout surface Stripe hosts, how much control the product keeps, and how much engineering the product owns.

### 1. Stripe-hosted Checkout (redirect)

- The user clicks **Upgrade** → the browser navigates to `checkout.stripe.com/...`.
- Stripe serves a full-page, fully-branded-as-Stripe payment UI.
- On success, Stripe redirects back to the product's success URL.
- Engineering surface: **one API call** to create a Checkout Session; one webhook listener for `checkout.session.completed`.

**What you get for free.** PCI compliance (SAQ A — the least-onerous level), SCA / 3-D Secure, Apple Pay / Google Pay / Link, Wallets, Klarna / Afterpay / local methods, automatic tax (with Stripe Tax enabled), address collection, promotion codes, and the whole running-product edge-case behaviour Stripe has tuned over a decade. Launched in minutes.

**What you give up.** The user sees `checkout.stripe.com` in the URL bar. The page layout is Stripe's. You can set your logo and a few colours; you cannot restructure the form, add in-page product confirmation, or run a bespoke A/B test on the checkout. The brand hand-off is visible.

### 2. Stripe Embedded Checkout (iframe / web component)

- The user clicks **Upgrade** → a Stripe-hosted Checkout UI is **embedded in your page**, inside an iframe or a web component served by Stripe.
- The URL stays on your domain; the UI is Stripe's; the host page frames it.
- Engineering surface: a Checkout Session plus a small JS mount; webhook listener identical to hosted.

**What you get.** All the same PCI / SCA / Wallets / local methods as hosted. The user stays on your domain. You can wrap the checkout with your product's header, product summary, and legal links without leaving the page.

**What you give up.** The checkout *form itself* is still Stripe-controlled; you style only the outer surface. The brand hand-off is softer (same URL, same header) but not eliminated.

### 3. Stripe Elements (component library, custom UI)

- You build the checkout surface yourself using Stripe Elements — small iframe-backed form controls (Card, Payment Element, Address, etc.) that you lay out inside your own page.
- Stripe handles only the sensitive bits (card number, CVC, expiry — each in its own Stripe-hosted iframe); you handle the rest of the UI.
- Engineering surface: substantial. You own the layout, the validation surfacing, the loading states, the error-handling UI, the Wallet buttons, the Stripe PaymentIntent lifecycle, the SCA challenge flow, the retry logic.

**What you get.** Full control of the surface. The checkout looks like your product and nothing else. Can tailor the information collected, the order of fields, the confirmation step, the handoff to the next surface.

**What you give up.** Weeks of engineering vs. a day. Ongoing maintenance of a checkout flow that Stripe keeps improving under you. Higher PCI compliance scope (SAQ A-EP rather than SAQ A, roughly — check with counsel and ops <!-- needs-research: confirm current PCI SAQ scoping for Elements vs. Checkout, as PCI DSS v4 shifted some requirements in 2024-2025 -->).

### 4. Fully custom / direct card-on-file (rarely the right call)

Taking the card number directly into your own server, PCI DSS Level 1 or 2 SAQ, dedicated compliance program. **Almost never the right call at founding stage.** The only reason to go here is a specific enterprise integration (private-cloud deployment, government customer) and even then Stripe or a similar PSP is almost always a better path. Named here only so the reader knows the ceiling.

## The conversion-cost ladder

The industry's rough consensus — supported by public benchmarks published periodically by [Stripe](https://stripe.com/) <!-- needs-research: confirm Stripe has published checkout-conversion benchmarks and locate them -->, [Baymard Institute](https://baymard.com/) <!-- needs-research: confirm Baymard URL and that they publish checkout-conversion research, primarily on e-commerce but with SaaS-relevant data -->, and the activation-focused work at [Reforge](https://www.reforge.com/) <!-- needs-research: confirm Reforge has specific checkout-conversion content --> — is:

- **Stripe-hosted and Embedded Checkout convert highest on average**, especially for first-time payers and mobile users, because Stripe has tuned the conversion details (wallet surface order, 3DS challenge presentation, loading-state honesty, inline validation copy) across tens of millions of flows.
- **Well-built Elements checkouts can match or beat hosted on conversion** for specific segments — notably power users, enterprise-adjacent users, and brand-sensitive audiences — but they only beat it when well built, which is non-trivial.
- **Poorly-built Elements checkouts routinely underperform hosted by 10–30%** because the team did not invest in the retry logic, the 3DS challenge, the wallet buttons, the loading states, or the copy.

The founding-stage implication: **unless brand control of the checkout surface is a top-three product priority, the hosted or embedded path dominates on expected conversion × engineering cost.**

### Where the brand case is strong enough to overcome the default

Three situations where "ship Elements" is the right founding call despite the cost.

- **The product is itself a payment / money / finance product.** The checkout *is* the product; the first impression is load-bearing. Don't send the user to a different vendor's surface mid-flow.
- **The product serves a design-sensitive audience** (design tools, agencies, luxury consumer, high-end B2B) where a visible hand-off to a third party is itself a regression.
- **The pricing requires explanation that hosted cannot carry** — complex seat math, usage estimators, mid-flow configuration. Elements lets you build the confirmation step; hosted mostly cannot.

If none of those three fits, the default is hosted or embedded.

## The founding call — a decision framework

A short framework for the Founding Designer × founder × CTO conversation.

| Question | If yes, lean toward: |
|---|---|
| Is this the first paid flow we're shipping? | Hosted Checkout |
| Do we need to ship a working subscription in a sprint, not a quarter? | Hosted Checkout |
| Is checkout brand identity a top-three product-wide priority? | Elements |
| Do we need an in-flow confirmation step (seat math, usage estimate)? | Embedded or Elements |
| Are we selling to buyers who will say "why is this on stripe.com"? | Embedded or Elements |
| Are we a pre-launch startup under PCI scrutiny? | Hosted (SAQ A) |
| Do we have design + eng capacity for ongoing checkout maintenance? | Elements |
| Are we multi-currency / multi-region / multi-tax from day one? | Hosted + Stripe Tax |

### The default position

**Ship Stripe-hosted or Embedded Checkout at founding stage.** It is the right call for ~80% of AI SaaS products. Revisit the decision at the Series A milestone, when the brand surface investment is justifiable and the engineering capacity exists. The [`mod-112`](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug --> readiness-bump pattern applies — a hosted-to-Elements migration is a legitimate Series-A quarter investment, not a founding-stage one.

### What "default" does not mean

**It does not mean "ship the default and forget it."** Hosted Checkout still has design decisions the Founding Designer owns — which payment methods are enabled, which fields are collected, how the pre-checkout and post-checkout surfaces hand off to it, what the success-page animation and copy are, what the receipt email reads like. The next section is those surfaces.

## The surfaces around checkout

Even on hosted Checkout, the product owns 80% of the checkout *journey*. Six surfaces.

### Pre-checkout confirmation

The page or modal the user sees between clicking **Upgrade** and arriving at Stripe. Its job: let the user confirm what they are about to pay for and why. Pattern:

```
┌───────────────────────────────────────────┐
│  Upgrade to Pro                           │
│                                           │
│  $20 / month, billed monthly              │
│  (or $192 / year — save 20%  [switch])    │
│                                           │
│  What's included:                         │
│  ✓ Unlimited projects                     │
│  ✓ 2,000 messages / month                 │
│  ✓ Priority support                       │
│                                           │
│  [Continue to payment →]                  │
│  [Cancel and return]                      │
└───────────────────────────────────────────┘
```

Three things it does.

- **Confirms the choice** — the user sees the plan and price before the payment UI loads. Reduces the "I hit the wrong button" bounce.
- **Lets the user switch billing cycle** without a page round-trip. Annual-vs-monthly is the single most common last-second change.
- **Carries the legal links** — Terms, Privacy, Subscription Terms — which the user needs before they pay.

This step is optional for simple one-tier products and mandatory for anything where the user is picking a plan or configuring seats.

### Post-checkout success

The page the user lands on after Stripe's success redirect. Its job: confirm the payment, orient the user to the new reality, and get them back to productive work.

```
┌───────────────────────────────────────────┐
│          ✓ You're on Pro                  │
│                                           │
│  Payment of $20.00 confirmed.             │
│  Receipt on its way to <email>.           │
│                                           │
│  [Continue to your workspace →]           │
│                                           │
│  Billing & invoices live in Settings.     │
└───────────────────────────────────────────┘
```

Rules of thumb.

- **Confirm the amount and the method**, briefly.
- **One clear next action**, back into the product.
- **Point at the billing / invoice surface** so the user knows where to find it later.
- **No confetti canon unless the brand actually supports it.** A subtle check-mark animation is usually plenty.
- **Accessibility**: the success state is announced via a polite live region; a user on a screen reader should hear "You're on Pro" without manually re-reading the page.

### The billing portal

Stripe's [Customer Portal](https://stripe.com/docs/customer-management) <!-- needs-research: confirm Stripe Customer Portal URL --> is a prebuilt page where paying users can update payment methods, download invoices, change plans, and cancel. On the hosted stack, enabling it is a configuration toggle. Design calls:

- **Link to it from the product's own Billing settings page.** A "Manage subscription in Stripe →" link is fine; a full embed is not necessary.
- **Preserve feature parity.** Everything the user can do in your Billing page (cancel, change plan, download invoice) they can do in the Stripe Portal. Do not fragment.
- **Keep the link honest.** If "Change plan" in-product lands the user back in the pricing page, that's a different flow than if it goes to Stripe. The copy should match the destination.

### Receipts and invoices

Stripe sends receipts automatically; configure the email branding in Dashboard. The design surface:

- **Logo and primary colour** from the brand system ([mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug -->).
- **"From" name and reply address** that match the product (not `stripe@`).
- **Invoice memo field** — for business customers, add fields that the user's finance team will need (VAT number, PO reference). Stripe supports this; the product's billing page needs a place to capture them.

### Failed payments

Cards decline, 3DS challenges fail, subscriptions dunning. Stripe handles the retry logic; the product handles the UX:

- **An in-product banner** when a payment is overdue, pointing to the billing portal.
- **A grace period** where the paid plan continues to work for a few days — set in Stripe Billing settings.
- **Downgrade behaviour** when grace expires. The user drops to free or read-only; pattern as per [chapter 03](03-in-product-upgrade-moment.md#reactivation-and-win-back).
- **No fire-and-brimstone email copy.** Dunning emails are a brand moment. "Your card was declined — \[Update payment method\]" is more effective and less damaging than "URGENT: Account suspended!".

### The email stack around billing

Three transactional emails the Founding Designer should design or at least template:

1. **Receipt** — the one Stripe sends. Branded template.
2. **Trial-ending reminder** — 3 days before the trial converts to paid. Required under some consumer-protection rules in the EU and UK. <!-- needs-research: confirm whether EU / UK consumer-protection rules mandate specific trial-ending notice periods at time of authoring -->.
3. **Payment failed / dunning** — triggered when the card fails. Short, direct, link to update payment.

Coordination with lifecycle email sits with [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> ([chapter 06](06-ownership-boundary-with-gtm.md)); the templates themselves are a design deliverable.

## Subscription-model specifics

Four shapes most founding-stage products need and most hosted integrations handle.

- **Trials.** Stripe supports trial periods on prices; the Checkout UI collects the card but does not charge until trial end (or does not collect a card at all, depending on configuration). Decide which with the founders; a **card-required trial** converts higher but discourages some signups; a **no-card trial** maximises sign-up but under-converts.
- **Proration.** When a user upgrades or changes plan mid-cycle, Stripe prorates. The design surface: the pre-checkout confirmation needs to show the prorated amount honestly ("You'll be charged $7.31 now — pro-rated for 11 days remaining in your cycle"). Hosted Checkout does this; a custom flow has to carry it.
- **Seat changes.** For per-seat plans, adding a seat triggers a prorated charge; removing one triggers a credit on the next invoice. Both need an in-product confirmation.
- **Invoice billing.** Enterprise customers often pay by invoice, not card. Stripe Billing supports it; the UX is usually "Contact sales → Stripe sends a hosted invoice link → customer pays by ACH / wire / card." Design surface: the Stripe invoice page can be lightly branded; the hand-off from your product's enterprise form is a design artefact.

## Tax, compliance, and the regulatory surface

Four regulatory layers the checkout flow lives inside. The Founding Designer does not implement these — the team's tax accountant, engineering lead, and counsel do — but the surface choices depend on them.

### PCI DSS

Hosted Checkout → **SAQ A** (shortest form, effectively Stripe handles everything). <br>
Embedded Checkout → **SAQ A** (same scope, Stripe iframe). <br>
Stripe Elements → **SAQ A-EP** (slightly broader; still mostly Stripe). <br>
Fully custom → **SAQ D or Level 1/2** (significant compliance program). <br>
<!-- needs-research: confirm current PCI SAQ scoping per Stripe integration shape; PCI DSS v4.0 changes effective 2025 may have shifted some requirements -->

Design implication: **the hosted integrations keep the product in the lightest PCI tier**, which is a meaningful founding-stage advantage.

### SCA / 3-D Secure (EU, UK, parts of Asia)

[PSD2 strong customer authentication](https://eur-lex.europa.eu/eli/dir/2015/2366/oj) <!-- needs-research: confirm PSD2 URL --> requires two-factor for most EU card payments. Stripe handles the SCA challenge flow on hosted / embedded; Elements requires the product to handle it (via `confirmPayment`). The challenge is a redirect to the bank's 3DS page and back. Design implication: the checkout UI must handle a **mid-flow redirect that may take 5–30 seconds**; the loading state copy matters.

### Sales tax, VAT, GST

Multi-region SaaS owes sales tax in US states, VAT in the EU and UK, GST in various Asia-Pacific jurisdictions. [Stripe Tax](https://stripe.com/tax) <!-- needs-research: confirm --> computes it at checkout; the surface change is that the pre-checkout and post-checkout screens show a tax line. Design-side: the pre-checkout confirmation needs to display the subtotal, tax, and total clearly before the user commits; the receipt needs to show the tax ID of the merchant and the customer's tax ID if captured.

### Country / state availability

Some payment methods are regional (Klarna in EU, iDEAL in NL, Alipay in CN). The Stripe Dashboard configures which are offered; the hosted UI auto-shows the right ones. Design implication: the pre-checkout surface should not itself hard-code "Pay by card" — it should hand off to the payment UI and let Stripe show the appropriate methods.

## What the Founding Designer actually ships

For a founding-stage team adopting hosted Checkout, the design deliverables are:

1. **The pricing page** ([chapter 01](01-pricing-page-surface.md)), already shipped.
2. **The in-product upgrade moment** ([chapter 03](03-in-product-upgrade-moment.md)), already shipped.
3. **The pre-checkout confirmation** — one modal or page, in the design system.
4. **The post-checkout success surface** — one page.
5. **The Billing settings page** — a lean product surface that shows current plan, next billing date, payment method, invoice history, and links to the Stripe Customer Portal for advanced actions.
6. **The failed-payment banner** — a dismissable-but-persistent surface in the product UI when dunning is active.
7. **The transactional email templates** — receipt, trial-ending reminder, payment-failed. Rendered in HTML from the brand system.
8. **The Stripe Dashboard branding configuration** — logo, primary colour, support email, support URL — handed off to the engineer or ops person who owns the Stripe account.
9. **The accessibility pass** on everything above — [mod-109](../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug --> floor applies, and the billing surfaces are frequent pain points on SR testing.
10. **The analytics wire** — the checkout funnel events ([chapter 05](05-analytics-funnel-and-cohort-wire.md)): `upgrade_clicked`, `checkout_started`, `checkout_completed`, `checkout_abandoned`, `payment_failed`.

For an Elements-based build, add: the entire checkout page layout, the wallet-button surface, the inline validation surfacing, the 3DS loading / challenge UX, the retry UX, and the mobile keyboard / viewport interaction design. Three to six weeks of extra work, versus one day on hosted. Budget it explicitly.

## Summary

- **Stripe ships three integration shapes** — hosted Checkout (redirect), Embedded Checkout (iframe), Stripe Elements (component library) — plus a rarely-right-for-founding-stage fully-custom option.
- **Hosted and Embedded dominate on expected conversion × engineering cost** for most founding-stage AI SaaS. They buy you SCA, wallets, local methods, PCI scope, and tax with one API call.
- **Elements is the right call when brand control is a top-three product priority**, when the product is itself a finance product, or when checkout needs an in-flow confirmation step that hosted can't carry. Budget three to six weeks.
- **The default founding call is hosted or embedded**; revisit at Series A if the brand case justifies the investment.
- **The product owns the whole journey, not just the checkout UI** — pre-checkout confirmation, post-checkout success, billing portal integration, receipts, failed-payment handling, dunning tone, transactional emails.
- **Subscription-model specifics** — trials, proration, seat changes, invoice billing — each have surface implications handled by Stripe Billing + a thin product layer.
- **Tax and compliance are mostly outsourced to Stripe Tax and SCA**; the design implication is that the pre-checkout surface must display the tax line honestly and tolerate 3DS mid-flow redirects.
- **Deliverables for a hosted founding integration**: 10 surfaces listed above, typically 1–2 weeks of design work; Elements adds 3–6 weeks.

[Chapter 05](05-analytics-funnel-and-cohort-wire.md) picks up the measurement wire — the funnel and cohort instrumentation that tells the team which of chapters 01–04's surfaces is actually working.
