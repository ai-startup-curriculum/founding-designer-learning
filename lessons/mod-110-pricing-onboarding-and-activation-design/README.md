# mod-110: Pricing, Onboarding, and Activation Design

**Estimated effort:** 14 hours

The pricing / onboarding / activation practice a Founding Designer runs at a seed-stage AI startup — the pricing page as a three-visitor-job surface (self-serve, team-lead, enterprise), the onboarding funnel from signup to the aha moment against a 5-minute time-to-value budget, the in-product upgrade moment at the three high-intent triggers, the Stripe-hosted-vs-Elements checkout call, and the PostHog / Amplitude / Mixpanel funnel + cohort wire that makes the whole surface measurable. Grounded in OpenView's usage-based pricing benchmarks (published through 2023) and [Stripe Atlas](https://stripe.com/atlas/guides) bodies of work on pricing framing, Amplitude's [North Star Playbook](https://amplitude.com/north-star) on activation, the Sean Ellis aha-moment framing, [Nir Eyal's *Hooked*](https://www.nirandfar.com/hooked/) for the habit loop, [Stripe's payments documentation](https://docs.stripe.com/payments) for the checkout shape, [Harry Brignull's deceptive-pattern taxonomy](https://www.deceptive.design/) and the [FTC's Negative Option / Click-to-Cancel rulemaking](https://www.ftc.gov/legal-library/browse/rules/negative-option-rule) (the 2024 final rule was vacated on procedural grounds by the Eighth Circuit in July 2025 and the FTC re-opened rulemaking in 2026; use the framework as a baseline, not a legal mandate) as the retention-friendly-deactivation baseline, and the PostHog / Amplitude / Mixpanel documentation sets for the measurement wire. Follows [mod-109](../mod-109-accessibility-and-inclusive-design/)'s WCAG 2.2 AA floor that every surface here inherits and [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/)'s handoff contract these surfaces ship through; precedes [mod-111](../mod-111-marketing-site-and-content-design/) where the marketing-site content and SEO that drives traffic into this module's pricing page gets its own treatment, and [mod-112](../mod-112-design-program-leadership/) where the Series A readiness bump that chapter 06 anticipates lands end-to-end.

## Learning objectives

- Design the pricing page — tier layout, feature comparison, usage-based vs. seat-based vs. flat framing, 'contact sales' pivot, FAQ shape — using OpenView usage-based-pricing benchmarks and Stripe Atlas pricing guides as reference.
- Design the onboarding and activation funnel — first-session success metric, time-to-value framing, empty-state investment, sample-data vs. real-data onboarding, 'aha moment' identification.
- Design the in-product upgrade moment — contextual upsell, usage-approaching-limit affordances, hard vs. soft paywall, retention-friendly deactivation.
- Integrate Stripe Checkout / Stripe Elements for the checkout surface — know the conversion-cost of a custom vs. hosted checkout and make the founding call.
- Wire measurement with PostHog, Amplitude, or Mixpanel — funnel events, cohort retention, feature-flag-aware experiments; collaborate with [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) on the growth-loop strategy this design surface implements.
- Defer pricing strategy and packaging-tier choice to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) / founders — this role owns the surface design and the measurement wire.

## Chapters

1. [Chapter 01 — The Pricing Page Surface](01-pricing-page-surface.md). Three visitor jobs (self-serve, team-lead, enterprise); the model framing decision (usage-based, seat-based, flat, hybrid); tier card layout with the mid-tier anchor; the feature comparison table; the contact-sales pivot; the six-question founding-stage FAQ.
2. [Chapter 02 — Onboarding and Activation](02-activation-funnel-first-session.md). The activation metric (specific, causal, reachable); the N-day window; 5-minute time-to-value budget; identifying the aha moment; the empty state as design surface; sample-data vs. real-data and the hybrid; the onboarding checklist; the four AI-specific first-session failure modes.
3. [Chapter 03 — The In-Product Upgrade Moment](03-in-product-upgrade-moment.md). The contextual upsell three-part shape; three triggers (limit, feature, scale); the 50 / 80 / 100 % usage meter; hard vs. soft paywall; reactivation and win-back; the retention-friendly cancel flow; deceptive-pattern taxonomy; FTC / EU-CRD baseline; AI-specific upgrade moments.
4. [Chapter 04 — Checkout Integration with Stripe](04-stripe-checkout-and-elements.md). The three Stripe shapes (hosted, embedded, Elements); the conversion-cost ladder; the founding-call decision framework; the six surrounding surfaces (pre-checkout, success, billing portal, receipts, failed payments, email stack); subscription-model specifics (trials, proration, seats, invoice billing); PCI / SCA / tax compliance.
5. [Chapter 05 — The Analytics Funnel and Cohort Wire](05-analytics-funnel-and-cohort-wire.md). PostHog / Amplitude / Mixpanel decision; event taxonomy (`object_verb`, past-tense, lowercase, properties-not-events) with the ~25-event founding-stage set; the three funnels (signup / activation / upgrade); cohort retention; feature-flag-aware experimentation; the growth-loop collaboration; AI-specific measurement.
6. [Chapter 06 — The Ownership Boundary with GTM](06-ownership-boundary-with-gtm.md). The three responsibility zones (owned / shared / deferred); the GTM collaboration contract (three weekly meetings, four shared artefacts); the pre-GTM-hire exception; lifecycle email and the long-tail surfaces; the Series A readiness bump.

## Exercises

1. [Exercise 01 — Pricing Page Tier Layout Drill](exercises/exercise-01-pricing-page-tier-layout-drill.md). Design a full pricing page (cards, feature table, contact-sales pivot, FAQ) in both themes with a critique memo arguing the layout against the three visitor jobs. ~2 hours.
2. [Exercise 02 — Activation Funnel First Session Design](exercises/exercise-02-activation-funnel-first-session-design.md). Name the activation metric; design the first-session funnel against a 5-minute budget; wire the instrumentation contract and the AI-specific design pass. ~3 hours.
3. [Exercise 03 — In-Product Upgrade Moment and Retention-Friendly Cancellation](exercises/exercise-03-in-product-upgrade-moment.md). Design three contextual upsell triggers, the three-threshold usage meter, the cancel flow, and audit against the deceptive-pattern taxonomy. ~2 hours.
4. [Exercise 04 — Stripe Checkout Integration](exercises/exercise-04-stripe-elements-checkout-integration.md). Produce the founding-stage checkout-integration decision memo; design the six surrounding surfaces; hand off the Stripe Dashboard branding config. ~2 hours.
5. [Exercise 05 — Analytics Funnel and Cohort Wire](exercises/exercise-05-analytics-funnel-and-cohort-wire.md). Ship the event taxonomy; instrument the surfaces; build three funnels and the activation-vs-not retention cohort; scaffold two feature flags; write the surface-wire doc. ~3 hours.

## Resources

- [`resources.md`](resources.md) — primary and authoritative references grouped by chapter, with `needs-research` markers on items to verify before citing in production work.
- [`labs/`](labs/) — long-form labs (currently none for this module).
- [`quizzes/`](quizzes/) — knowledge checks (currently none for this module).

## Prerequisites

See the track-level [PREREQUISITES.md](../../PREREQUISITES.md). This module assumes completion of [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) through [mod-109](../mod-109-accessibility-and-inclusive-design/), or equivalent working familiarity. In particular, [mod-106](../mod-106-founding-stage-brand-identity/) (brand voice) sits inside every copy decision in these chapters; [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) (design system and tokens) is the stack the pricing / onboarding / upgrade / checkout surfaces are built on; [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/) (handoff contract) is the spec these surfaces ship through; [mod-109](../mod-109-accessibility-and-inclusive-design/) (accessibility floor) is the baseline every surface inherits.

## Next module

After mod-110, proceed to [`mod-111`](../mod-111-marketing-site-and-content-design/) — marketing site, content, and DX design, which picks up the top-of-funnel surface that drives traffic into this module's pricing page; and then [`mod-112`](../mod-112-design-program-leadership/) — design program leadership at founding stage, where the Series A readiness bump chapter 06 anticipates lands end-to-end, including the hiring and cross-functional handoff shift this module's GTM collaboration contract prepares for.
