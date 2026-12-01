# The AI-Startup Design Mandate, Sequenced by Stage

## Why this chapter

Two Founding Designer roles can have the same job description and produce wildly different output over 12 months, because they sequenced the work differently. One shipped a one-page MVP on day 30 and a working design system on day 180; the other spent three months building a brand identity and never caught up on product UX. Scope is table-stakes; **sequencing** is what separates the ones who ship from the ones who get re-orged.

This chapter does two things:

1. Names the **six surfaces** of the Founding Designer mandate at an AI startup — the full list, so the next chapter's exercise can check a plan against it.
2. **Sequences the surfaces against stage** — pre-seed, seed, Series A — so you have a defensible argument about what to do first.

`startup-foundations` (level 10) teaches the stage vocabulary; this chapter uses it. If you are shaky on pre-seed vs. seed vs. Series A, re-read that track first.

## The six surfaces

Every Founding Designer at an AI startup, every time, ends up carrying these six surfaces. They are the row headers in your mandate map. Reasoning about them explicitly gives you a tool to stop the "can you also do X" conversation before it becomes seven unplanned surfaces.

1. **Product surface.** The actual thing customers use. For AI startups this includes the AI-specific UX of chapter 104 (confidence, hallucination, citation, streaming, refusal, transparency) and the agent-interaction UX of chapter 105 (chat-plus-canvas, tool-call cards, run / trace / replay, agent memory and consent). This is the surface the company is being valued on.
2. **Brand identity.** Positioning-to-identity, logo / wordmark scope, typographic voice, colour and contrast system, motion signature. The degree of brand fidelity that is table-stakes at pre-seed is very different from what Series A will demand; getting that wrong wastes months.
3. **Marketing site.** Hero, feature band, social proof, FAQ, pricing, docs, changelog, blog. The single most visible investor-and-customer artifact after the product itself. Stack choice (Framer / v0 / Next.js + MDX / hosted docs) is a stage-sequenced decision.
4. **Design system.** Figma variables + components + tokens + production implementation (shadcn / Radix / Tailwind is the current pragmatic default). The question is not "do we need one" (yes) but "when does it earn its weight."
5. **Pricing, onboarding, activation.** Pricing page, tier comparison, first-session success, time-to-value, empty-state investment, Stripe Elements / Checkout integration, PostHog / Amplitude / Mixpanel funnel wire. Strategy is GTM's; surface and measurement are yours.
6. **Hiring the next designers.** The design-function hiring plan — when to hire the second and third designer, interview loop, portfolio screen, trial, panel. This is a *design mandate* surface, not an HR surface.

Chapters 102 through 112 of this curriculum each cover one or two surfaces in depth. This chapter does the *stage planning* — in what order each surface earns your hours.

## The stage-mandate matrix

Below is the **working stage-mandate matrix** for a venture-backed AI startup. The rows are the six surfaces. The columns are pre-seed, seed, and Series A. Each cell names *what shipped looks like at that stage* and *what should not yet be in your plan*.

The table is deliberately opinionated — your actual startup may push a row forward or back by half a stage. The point is to have a defensible baseline you are either following or explicitly varying from.

| Surface | Pre-seed (0–3 people, no PMF, no funding or small angel round) | Seed ($1–5M raised, searching for PMF with first paying customers) | Series A ($8–30M raised, PMF-ish, scaling) |
|---|---|---|---|
| **Product surface** | One-page MVP at hi-fi fidelity; full state coverage on the core flow; a single AI-UX pattern done well (chapter 104 says which to pick); clickable prototype generated with Figma Make or v0 or Lovable. | Second and third core flow at the same craft bar; AI-UX pattern catalog (confidence, hallucination, citation, streaming, refusal); agent-interaction surface if agentic (chapter 105). | Full pattern catalog; investments in polish and motion; UI primitives hardening for scale; design-engineer review on every ship. |
| **Brand identity** | Wordmark and 3–5 colour palette; one display type pair; a defensible visual tone. **Do not** invest in a full identity system, animation suite, or custom typeface. | Logo refined; full type system across sizes and weights; motion signature on one or two key moments; brand voice guidance for marketing. | Mini-brand guidelines doc; full motion system; brand pattern library; investment in brand-level photography / illustration. |
| **Marketing site** | One-page site with hero, 2–3 feature bullets, email capture. Framer or v0 or a `<section>`-per-concept Next.js template. **Do not** build a docs site yet — you have one feature. | 4–6 page site: hero, features, pricing, docs stub, changelog, blog. Decide the stack choice now — this is the stack the Series-A site inherits. | 10+ page site with structured docs, API reference, blog and content pipeline, SEO structure. Dedicated technical content writer typically joins at this stage. |
| **Design system** | **Explicitly: not a design system.** A Figma file with a half-dozen components reused across screens, using Figma variables for colour and type. Keep it inside your Figma file; do not export tokens yet. | A real but small design system: Figma library, W3C Design Tokens, Style Dictionary pipeline shipping to Tailwind / CSS and iOS/Android if needed, 20-ish primitives on shadcn + Radix. Versioned (v0.1). | Design system v1.0+; contribution model; breaking-change policy; promotion criteria for new components; design-engineer dedicated to maintenance at least part-time. |
| **Pricing, onboarding, activation** | **Usually not yet.** Early users are onboarded by the founder personally (chapter 02 — Do Things That Don't Scale). If there is a pricing page, it is "contact us." | Pricing page with 2–3 tiers (or usage-based meter UI), self-serve Stripe Checkout, onboarding funnel wired to PostHog / Amplitude / Mixpanel, in-product upgrade moment designed. | Experimentation infrastructure on the pricing page; conversion-rate design work; multi-geo pricing UI; enterprise "contact sales" pivot built cleanly. |
| **Hiring the next designers** | **Absolutely not yet.** You are one designer. If the CEO raises hiring a second designer at pre-seed, push back — see "the premature-hire anti-pattern" below. | Plan when the second designer joins: typically after PMF is clear and the design system v0.1 exists. Interview loop drafted; portfolio screen + 1-day trial. | Second designer onboarded; begin planning third designer or first design-engineer; cross-functional contract updated (chapter 112). |

Three operating rules sit on top of the matrix:

- **No single stage ships fewer than two surfaces well.** If your plan has you shipping all six at seed, you are planning to fail at all six. Pick two or three surfaces as the stage-defining investments; keep the others at a "known floor" level.
- **Every stage leaves the previous stage's surfaces upgraded, not restarted.** If your seed design system is a replacement rather than an upgrade of your pre-seed Figma file, you spent pre-seed design hours badly.
- **AI-specific product UX is the stage-defining investment at every stage.** This is the differentiator in an AI startup; it is what the competitors do not have; it is what investors look at. If any other surface is eating your weeks at the expense of this one, you are being miscast.

## The stage-defining investment, per stage

For each stage, name the single thing you are expected to walk out with. If a cofounder cannot restate this, your scope is still being negotiated.

- **Pre-seed: the proof of taste and feasibility.** Ship a one-page MVP at hi-fi fidelity with one AI-UX pattern done well, under a credible wordmark, on a one-page marketing site. If this surface cannot be screenshotted onto a slide in the pitch deck, the round is harder to raise.
- **Seed: the proof of operating cadence.** Ship the AI-UX pattern catalog (confidence, hallucination, citation, streaming, refusal), the versioned design system v0.1, and the pricing / onboarding funnel with analytics wire. The signal is less "is it beautiful" and more "does this company ship weekly without regressing craft."
- **Series A: the proof that the design function scales.** Ship the full product surface, motion / brand depth, documented design system v1.0+, structured marketing + docs site, and the plan + loop for the second (and sometimes third) designer. The signal is "the design function is not blocked on the one founding designer."

## Common sequencing mistakes

Each of these shows up often enough that it is worth naming.

### Mistake 1: Brand-first at pre-seed

A Founding Designer, often one with a brand background, spends weeks at pre-seed polishing the logo, the brand book, the micro-motion, and the colour system. The product is still a wireframe. This is a *seed-stage* investment carried out at pre-seed; every week spent on it is a week not spent on the MVP that the pre-seed round will actually be raised against. The correction is to cap pre-seed brand at wordmark + 3–5 colour palette + 1 display type pair and move on.

### Mistake 2: Design system before second designer

A Founding Designer spins up a full design system — tokens pipeline, 60-component library, contribution docs — at pre-seed or very early seed. This is a *Series-A-scale* investment. It is not wrong because design systems are wasteful; it is wrong because your one hour on a token pipeline is an hour you did not spend on the product surface, and *nobody is going to contribute to the design system while you are the only designer anyway*. Correction: ship the system at v0.1 size at seed, and let it grow with the team.

### Mistake 3: Marketing site hanging on because it is 'quick'

The marketing site gets patched instead of redesigned across three stage transitions. At Series A you are shipping investor-facing changes onto a Framer site from pre-seed with an unsustainable copy / IA structure. Correction: *name the seed-stage stack choice* explicitly (chapter 111 goes deep on this), with the knowledge that the Series-A site will be built on top of that choice. Do not patch at seed what you will have to replace at Series A.

### Mistake 4: Pricing-page design at pre-seed

A Founding Designer burns two weeks on a beautiful pricing page before the company has a priced product. At pre-seed, the pricing page is "contact us" or does not exist. Correction: at pre-seed, the only pricing-adjacent design you may need is an "early access" waitlist page. The pricing page is a *seed* deliverable.

### Mistake 5: Premature-hire anti-pattern

A nervous CEO wants to hire a second designer at pre-seed. This usually means they do not have a clear picture of what the first designer should be doing. A second designer almost never fits before three conditions are met: (a) PMF is visible, (b) design system v0.1 exists, (c) the Founding Designer is turning down work that is in-scope because they are time-bound, not because they are unwilling. Correction: in the decision-rights matrix (chapter 03), name "hiring the second designer" as a Founding-Designer-Decider row with CEO consulted.

## Adapting the matrix

The matrix above is the default. Three variants are common enough to flag:

- **Developer-tool AI startups** (CLIs, SDKs, APIs) — invest earlier in the docs surface of the marketing site at seed, and earlier in agent-interaction / tool-call UI (chapter 105). Brand tends to lag slightly.
- **Consumer AI startups** — invest earlier in motion signature and brand (because taste is more visible to end users) and in the pricing / onboarding activation funnel at seed rather than seed-to-A. AI-UX for consumers is non-expert-user; confidence and hallucination UX moves earlier.
- **Vertical B2B AI startups** (legal, medical, financial, etc.) — invest earlier in refusal / safe-completion UX and transparency / provenance (chapter 104) at seed. Pricing is almost always "contact sales," and the marketing site is more content-driven at Series A than for horizontal B2B.

If your startup fits one of these variants, say so in the operating contract (chapter 03), and shift one or two surfaces half a stage accordingly.

## Summary

- The Founding Designer mandate covers **six surfaces**: product surface, brand identity, marketing site, design system, pricing / onboarding / activation, and hiring the next designers.
- Each surface is **sequenced against stage** (pre-seed / seed / Series A). The matrix in this chapter is the default plan; vary from it explicitly, not by accident.
- Each stage has a **single stage-defining investment**: proof of taste and feasibility (pre-seed), proof of operating cadence (seed), proof that the design function scales (Series A).
- The common sequencing mistakes are **brand-first at pre-seed, design-system-before-second-designer, marketing-site-patching, pricing-page-at-pre-seed, and premature second-designer hire.** Each is an avoidable error if you plan explicitly.
- Adapt the matrix for **developer-tool, consumer, or vertical B2B** AI startups by shifting one or two surfaces half a stage.

Chapter 05 tackles the last open question: what happens when a Founding Designer carries PM-shaped work before a PM is hired?
