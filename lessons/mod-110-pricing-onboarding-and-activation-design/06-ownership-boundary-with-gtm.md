# The Ownership Boundary — Surface and Wire for Design, Strategy and Packaging for GTM

## Why this chapter

The previous five chapters hand the Founding Designer a lot of power over the revenue surface of the product. The pricing page converts. The onboarding funnel activates. The upgrade moment sells. The checkout collects. The analytics wire measures. It is tempting — and at founding stage the alternatives are usually "no one is doing this yet" — to let that power expand into **actually setting the pricing, picking the packaging, running the growth-loop strategy, writing the lifecycle emails, and owning the activation and conversion numbers.**

Don't. Those are peer-curriculum and founder responsibilities, and taking them on produces three predictable failures:

- **Pricing-strategy drift.** The designer's best guess at packaging tiers looks like a good surface and lands wrong against the market; the business learns the lesson slowly through churn.
- **GTM capture.** The Founding Designer disappears into ops-shaped work for a quarter; the brand system, the product-UX pattern language, and the design-handoff contract stop advancing.
- **Hand-off debt.** The first GTM hire inherits a surface they did not design, a taxonomy they did not shape, and lifecycle email they did not write — all of which get rewritten.

This chapter draws the line. The **Founding Designer owns the surface design and the measurement wire**; the **founders and the peer [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL --> own the strategy and the numbers**. The relationship is a close collaboration; the ownership is named explicitly.

This chapter walks:

- **The three responsibility zones.** Owned, shared, deferred. Item-by-item against the previous five chapters.
- **The GTM collaboration contract.** How the handoff actually runs on a weekly cadence.
- **The pre-PM / pre-GTM-hire exception.** When the founder asks the Founding Designer to carry GTM-shaped work before the hire lands — pattern for saying yes without the three failures above.
- **Lifecycle email and the long tail of surfaces.** The next edge of ownership the designer will be pulled into.
- **The Series A readiness bump.** How this chapter's boundaries shift when the GTM hire lands and the design team grows.

Reference work: [Founder Mode](https://paulgraham.com/foundermode.html) <!-- needs-research: confirm Paul Graham's Founder Mode essay URL --> for the Founding-Designer-to-founder operating model this depends on; the operating cadence from [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) <!-- needs-research: confirm mod-101 slug -->; the handoff-contract pattern from [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/) <!-- needs-research: confirm mod-108 slug --> this chapter reapplies to GTM; [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> as the peer owner of the strategy side.

## The three responsibility zones

Every surface, decision, and artefact in chapters 01–05 maps to one of three zones.

### Owned — the Founding Designer's call

The Founding Designer decides and ships.

- **The pricing page as a layout.** Card count, mid-tier anchor, feature-table shape, FAQ accordion, visual hierarchy ([chapter 01](01-pricing-page-surface.md)).
- **The onboarding and activation surface.** Welcome screen, empty states, sample-data vs. real-data pattern, onboarding-checklist shape, first-run tour ([chapter 02](02-activation-funnel-first-session.md)).
- **The in-product upgrade moment.** Contextual-upsell shape, usage-meter copy and colour, hard/soft paywall UX, cancel-flow design ([chapter 03](03-in-product-upgrade-moment.md)).
- **The checkout surface.** Pre-checkout confirmation, post-checkout success, billing settings page, failed-payment banner, transactional-email templates ([chapter 04](04-stripe-checkout-and-elements.md)).
- **The event taxonomy.** Event names, property shape, user and group identifiers, funnel definitions ([chapter 05](05-analytics-funnel-and-cohort-wire.md)).
- **The surface-wire deliverable.** The doc that maps every surface to the events it emits, the funnels it participates in, the flags it's behind.
- **The accessibility floor** across all of the above ([mod-109](../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->).
- **The brand voice** across all of the above ([mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug -->).

### Shared — the Founding Designer × founder × GTM call

Decisions where the Founding Designer is one of three or four voices; the call is made together.

- **The checkout integration shape.** Hosted / Embedded / Elements ([chapter 04](04-stripe-checkout-and-elements.md#the-founding-call)). Designer frames the conversion-vs-brand trade-off; CTO weighs engineering cost; founder makes the call.
- **The activation-metric definition.** Which event counts, which time ceiling ([chapter 02](02-activation-funnel-first-session.md#the-activation-metric)). Designer surfaces the hypothesis from session replay; founder and GTM confirm against business reality.
- **The paywall location.** Which features sit behind which tier. Designer surfaces the UX implications of each option; GTM and founder decide the business case.
- **The experiment list.** Which surfaces get A/B tested, which just ship ([chapter 05](05-analytics-funnel-and-cohort-wire.md#feature-flag-aware-experimentation)). Designer names candidates based on expected lift; GTM / data operator picks the ones worth running against traffic.
- **The analytics tool.** PostHog vs. Amplitude vs. Mixpanel. Designer names the taxonomy implications; GTM / ops picks the one the whole team will use.
- **Tier naming and marketing copy on the pricing page.** The copy framing of "Pro" vs. "Business" vs. "Team" vs. "Enterprise" lives at the intersection of brand voice (designer) and positioning (GTM).

### Deferred — the founder's or GTM's call

Decisions the Founding Designer informs but does not make.

- **Price points.** The actual numbers on each tier card. Pricing strategy is a packaging and willingness-to-pay question; it is [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> and founder territory. The designer ships the surface with placeholder numbers and iterates after each pricing iteration.
- **The pricing model.** Usage-based, seat-based, flat, hybrid ([chapter 01](01-pricing-page-surface.md#the-model-framing-decision)). Model choice is a business-model question. Designer surfaces the per-model design-work implications; founder and GTM pick the model.
- **Packaging** — what goes in which tier. A product-management question; GTM at founding stage, the first PM at Series A.
- **Trial length and shape.** 7 days vs. 14 vs. 30; card-required vs. not. GTM call based on target conversion rate; designer executes.
- **Discount programs.** Startup / non-profit / education / open source discount programs. GTM call.
- **The growth-loop strategy.** Which loop the business is running; which channels feed which loop; the referral mechanics ([chapter 05](05-analytics-funnel-and-cohort-wire.md#the-growth-loop-measurement-collaboration)). GTM and founder territory.
- **Lifecycle email strategy.** Which emails go out when, to what cohort, with what call-to-action ([lifecycle email section below](#lifecycle-email-and-the-long-tail-of-surfaces)). GTM owns the strategy; designer owns the template.
- **Sales motion.** Self-serve vs. sales-led vs. hybrid at scale, outbound targets, enterprise-contract pricing. [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> territory.
- **Numbers accountability.** Being on the hook for "signups-to-paid conversion rate this week". The designer surfaces the numbers; the business accountability lives with founder and GTM.

## The GTM collaboration contract

A working founding-stage pattern for the designer × GTM × founder weekly cadence.

### Weekly rhythm

- **Monday — surface-wire sync (30 min).** Designer and GTM review the surface-wire doc. What shipped last week; what's instrumented; what funnel moved; what question needs new instrumentation. One owner per new instrumentation task leaves with it.
- **Wednesday — funnel review (30 min, founder optional).** Designer, GTM, founder-if-available read the three funnels (signup, activation, upgrade) and the retention curve. Any surface where the drop-off exceeded a pre-committed threshold gets a redesign task.
- **Friday — pricing-page / upgrade-moment critique (30 min, cross-functional).** Any week where the pricing page or upgrade moment is being iterated on. Designer presents; GTM critiques the copy and positioning; founder critiques the business framing. Half of the Fridays are "no changes"; the other half the surface moves.

Three 30-minute meetings is the floor. Add a weekly 1:1 if either side wants it; otherwise the three recur.

### Artefacts the collaboration produces

- **The surface-wire doc.** One source of truth for every surface, event, funnel, flag. Owned by the designer.
- **The pricing / packaging doc.** One source of truth for the current tiers, prices, features, caps, discount policies. Owned by the founder or GTM.
- **The experiment log.** Every A/B test with hypothesis, result, decision. Owned by GTM.
- **The funnel weekly.** A one-screen snapshot of the three funnels' conversion rates week-over-week. Owned by GTM.

The designer should know all four exist and should update the surface-wire doc on every surface change.

### When the collaboration is working, signals

- The weekly funnel review takes 30 minutes, not 90.
- Both sides use the same event names in meetings. "Upgrade-clicked" means the same thing to both.
- A design change ships with the matching event wiring in the same PR.
- The GTM operator can answer "which surface did this user see?" without pinging the designer.
- The designer can answer "which funnel is this surface in?" without pinging GTM.

### When it is broken, signals

- The designer is in a dashboard trying to figure out why a number moved.
- The GTM operator is in Figma trying to copy-edit a modal.
- The founder is forwarding competitor pricing pages and asking "why don't we do this".
- Different parts of the team use different event names for the same action.
- The surface-wire doc is three weeks stale.

Any of these is a recoverable signal; two of them at the same time is a sign the collaboration contract needs an explicit reset.

## The pre-PM / pre-GTM-hire exception

At the earliest founding stage, there is no PM, no GTM person, no growth operator — and sometimes no CEO-of-revenue. The founder is doing all three plus engineering plus sales. The Founding Designer can get pulled in; the peer [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) <!-- needs-research: confirm peer repo URL --> curriculum covers the PM-shaped work explicitly; the GTM-shaped work doesn't have the same cover.

The pattern for saying yes without the three failures at the top of this chapter:

- **Name the arrangement explicitly.** "I'm covering the GTM analytics layer until \<hire date\>; this is a temporary extension of my ownership and the design mandate still comes first." Document in the founder-designer operating contract from [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) <!-- needs-research: confirm mod-101 slug -->.
- **Budget it explicitly.** "I can spend 20% of my time on the funnel operations work; that comes out of the brand-system / product-UX budget for the quarter." The founder needs to know the trade.
- **Build for handoff from day one.** Every doc the designer produces in this window must be readable and inheritable by the first GTM hire — surface-wire, funnel weekly, experiment log all follow the same template a new GTM hire would recognise.
- **Set a review date.** Three months in, review: is the hire on the horizon? If not, re-scope. If yes, start the handoff.

This is the same pattern as the PM-hybrid work that the founding designer sometimes carries pre-PM-hire — temporary, named, time-boxed, built for handoff.

## Lifecycle email and the long tail of surfaces

Lifecycle email is the first place the ownership line gets blurry. Every founding-stage product has lifecycle email: welcome, verify-email, onboarding reminder, trial-ending, payment-failed, re-engagement, win-back. Who designs them, who writes them, who ships them?

- **Templates** — HTML / MJML / React Email layout, typography, hierarchy, dark-mode handling, accessibility — **designer owns.**
- **Copy** — subject line, body language, call-to-action framing — **shared, with GTM taking the lead once a hire lands.** Pre-hire, the designer and founder write it together.
- **Timing and trigger logic** — which event fires which email after how many hours — **GTM's call once a hire lands; pre-hire, the designer and founder decide.**
- **A/B tests of subject lines and copy** — **GTM once a hire lands; pre-hire, the team skips most of them for traffic reasons.**
- **Compliance** — CAN-SPAM, GDPR unsubscribe, preference center — **shared with legal / counsel.**

The designer-owned template is a reusable design-system surface ([mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->). The GTM-owned triggers live in whatever lifecycle tool the team picks ([Customer.io](https://customer.io/) <!-- needs-research: confirm URL -->, [Resend](https://resend.com/) <!-- needs-research: confirm URL -->, [Loops](https://loops.so/) <!-- needs-research: confirm URL and whether still active -->, [Postmark](https://postmarkapp.com/) <!-- needs-research: confirm URL -->).

### Other long-tail surfaces

Similarly split-ownership surfaces that come up in the founding-stage quarter:

- **The help centre / docs** — [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> and the forthcoming [mod-111](../mod-111-marketing-site-and-content-design/) <!-- needs-research: confirm mod-111 slug --> on marketing-site and content; the designer owns the IA and the page template, GTM owns the content strategy.
- **The changelog / release notes** — design owns the page template, GTM / founder writes the entries.
- **Referral mechanics** — GTM owns the program design; the designer owns the surface (invite modal, reward UI).
- **The customer-success onboarding call** — GTM / founder territory; the designer may contribute a one-pager "what we ship / what we measure" to help calibrate expectations.

## The Series A readiness bump

The ownership boundary shifts once the GTM hire lands and the design team grows (covered end-to-end in [mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug -->). The founding-stage Founding Designer should be building toward that shift intentionally:

- **Everything owned becomes documented.** The surface-wire doc, the event taxonomy, the brand-system patterns the pricing / onboarding / upgrade surfaces live inside — each is a living artefact a new designer or a new GTM hire can read and extend.
- **Shared decisions move to GTM.** Paywall location, trial shape, activation-metric definition — all become GTM-primary once the hire lands.
- **Deferred decisions stay deferred.** Pricing strategy, packaging, lifecycle email strategy continue to live with the founder or GTM.
- **The designer takes back the brand / design-system / product-UX time.** The 20% ops budget converts back into design-of-the-craft investment.

The Founding Designer's Series A deliverable here is a **working, instrumented, handoff-ready revenue surface** — not "I own the revenue numbers". The former is a design artefact the next hire inherits; the latter is a role swap that leaves the design mandate unfilled.

## Summary

- **Three responsibility zones.** Owned: the surfaces and the measurement wire. Shared: the integration shape, activation-metric definition, paywall location, experiment list, analytics tool, tier naming. Deferred: pricing strategy, packaging, pricing model, trial shape, discount programs, growth-loop strategy, lifecycle email strategy, sales motion, numbers accountability.
- **Collaboration runs on three 30-minute weekly meetings** (surface-wire sync, funnel review, pricing-page critique) and four shared artefacts (surface-wire doc, pricing/packaging doc, experiment log, funnel weekly).
- **The pre-GTM-hire exception is temporary, named, time-boxed, and built for handoff** — not a role expansion.
- **Lifecycle email and other long-tail surfaces split ownership along the template-vs-trigger line.**
- **The Series A readiness bump pulls shared decisions toward GTM and keeps deferred decisions deferred**, freeing the designer to invest back in brand, design system, and product UX.
- **The Founding Designer's Series A deliverable is the instrumented revenue surface**, not the revenue numbers.

This chapter closes the module. The exercises in `exercises/` apply the five surface chapters to a real product end-to-end; the project track in the curriculum ([projects/project-103-founding-designer-series-a-package](../../projects/project-103-founding-designer-series-a-package/) <!-- needs-research: confirm project-103 slug and directory --> ) sits above the module and integrates this module's surfaces into the Series-A package. [mod-111](../mod-111-marketing-site-and-content-design/) <!-- needs-research: confirm mod-111 slug --> picks up next, taking the marketing-site content and DX surface the pricing page lives inside into its own module-length treatment; [mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug --> extends to the hiring and program-leadership shift this chapter's Series-A readiness anticipates.
