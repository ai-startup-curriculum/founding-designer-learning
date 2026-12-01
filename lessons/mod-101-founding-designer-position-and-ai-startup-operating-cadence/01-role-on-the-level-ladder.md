# The Founding Designer on the Level Ladder

## Why this chapter

Before you can ship anything useful as the first-and-only designer at an AI startup, you need an honest answer to a short list of questions: what do you own, what do your peers own, what does your future self own at the next level up, and what have you been told is yours when it actually belongs to someone else? A founding team under pressure will try to park every open question on the one person who draws things. Without a defensible scope, your week becomes whatever the loudest unresolved thread is, and the design work that only you can do never gets done.

This chapter places the Founding Designer at **level 30 of the AI Startup family**, identifies the peers you partner with at the same level, and names the next step up the ladder. The goal is to walk out of it with a defensible answer to "that is mine, that is yours, that is ours, that we defer up" — in the language of the curricula you can point peers at.

## The level ladder in one page

The AI Career Curriculum family uses a role-level ladder from 10 (shared foundations) up through 50+ (executive). The Founding Designer sits at **level 30 — hands-on IC**, in the **AI Startup family**. The shape of the ladder around this role is:

- **Level 10 — shared foundations.** [`startup-foundations`](https://github.com/ai-startup-curriculum/startup-foundations) teaches the venture business model, startup-stage vocabulary (pre-seed / seed / Series A), cap-table literacy, and the general-purpose founder operating cadence. This is a *prerequisite*, not a peer — you are expected to arrive knowing it.
- **Level 25 — specialist IC peers across families.** Includes [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (AI Workforce), [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning), [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning), [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning), [`voice-agent-engineer-learning`](https://github.com/ai-engineering-curriculum/voice-agent-engineer-learning) (all AI Engineering), and [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (AI Governance). These are the engineers and the PM whose implementations your design surfaces run on.
- **Level 30 — hands-on IC inside the AI Startup family.** This is your level. Your three peers inside the family are:
  - [`founder-ceo-curriculum`](https://github.com/ai-startup-curriculum/founder-ceo-curriculum) — business model, fundraising, hiring, GTM strategy, board management.
  - [`cto-curriculum`](https://github.com/ai-startup-curriculum/cto-curriculum) — engineering architecture, tech choices, infra decisions, engineering hiring.
  - [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) — positioning, pricing strategy, growth loops, lifecycle marketing. Adjacent to your pricing / onboarding / marketing-site work.
  - [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) (AI Governance, same level) — consent and data-use engineering backend that your consent UX runs on.
- **Level 40 — next step up.** [`cpo-curriculum`](https://github.com/ai-startup-curriculum/cpo-curriculum) owns full product-management discipline, roadmap ownership, and product-org leadership. If you keep going on the same track at the next stage of the company, this is what the role grows into — Head of Product, then CPO.
- **Level 50+ — out of scope for this curriculum.** `head-of-design` and above own multi-team design-org architecture and executive scope. This curriculum names that path but does not teach it.

The curriculum's [`CURRICULUM.md`](../../CURRICULUM.md) and [`PREREQUISITES.md`](../../PREREQUISITES.md) describe the same picture in prose; this is the compressed version you can quote back in a kickoff conversation.

## What this role owns

You own the **zero-to-one design mandate at an AI startup, end-to-end**. In concrete terms that means:

1. **Product surface.** The actual thing the customer uses: the one-page MVP, the state coverage, the interaction patterns, and — because this is an AI startup — the AI-specific UX (confidence, hallucination, citation, streaming, refusal, transparency) and the agent-interaction surfaces (chat-plus-canvas, tool-call cards, run / trace / replay, agent memory and consent).
2. **Brand identity.** Positioning-to-identity, logo / wordmark scope, typographic voice, colour and contrast system, motion signature. At founding stage you own the whole brand because there is no brand designer and no agency in the loop. Deeper architecture and naming defer out of scope.
3. **Marketing site.** Hero, feature band, social proof, FAQ, pricing, docs, changelog, blog. Stack choice between Framer / v0 / Next.js + MDX / hosted docs. SEO-aware structure without over-indexing before product–market fit (PMF).
4. **Design system.** The lightweight Figma + token + component library a single designer can own, through to production via shadcn / Radix / Tailwind. W3C Design Tokens format and a Style Dictionary or Tokens Studio pipeline.
5. **Pricing, onboarding, activation.** The pricing page layout, tier comparison, the "contact sales" pivot, the first-session success metric, time-to-value, empty-state investment, the in-product upgrade moment, and the Stripe Elements / Checkout integration. The *strategy* is GTM's; the *surface and the measurement wire* are yours.
6. **Hiring the next designers.** The design-function hiring plan — when to hire the second and third designer, the interview loop, the portfolio screen, the trial, the panel. The craft bar the whole team sees in review and critique.

If you walk out of a planning meeting with action items in any of these six areas, you were in the right meeting.

## What the peers own (so you can say "that is yours")

The following table is the shortest defensible answer when a cofounder asks you to own something that is not yours. Each row cites the curriculum owner so you can hand off with a link rather than an argument.

| They are asking you to … | Owner | Your interface |
|---|---|---|
| Decide the pricing tiers / packaging / price points | `startup-product-gtm-curriculum` (peer) | You design the page and the usage meter UI; GTM picks the numbers. |
| Write the Series A narrative, pitch deck copy, investor memo | `founder-ceo-curriculum` (peer) | You design the visual system the deck sits inside; CEO owns the content. |
| Pick the LLM provider, evals framework, agent orchestration | `cto-curriculum` (peer) | You design the UI; CTO picks the runtime. |
| Specify the guardrail / safety backend | `ai-risk-engineer-learning` (peer, level 25) | You design the refusal and safe-completion UX; risk-eng owns the backend logic. |
| Specify the consent-store / data-deletion backend | `ai-privacy-engineer-learning` (peer, level 30) | You design the consent flow; privacy-eng owns the data model. |
| Own the roadmap end-to-end, write product strategy | `cpo-curriculum` (level 40) | You surface discovery evidence and propose bets; CPO (when hired) owns the roadmap. |
| Decide on trademark clearance for the wordmark | legal counsel (out of scope) | You produce candidate marks; legal clears them. |
| Build multi-team design-org structure | `head-of-design` (level 50+, not taught) | Not yet — this curriculum takes you up to Head of Product / CPO as the typical next move. |

The point is not to be territorial; the point is to be *legible*. A founding team that knows your scope will give you space to do your scope.

## What your future self (level 40) inherits

If you continue on the same career ladder, the next step is `cpo-curriculum` (level 40) — **Head of Product, then CPO**, not Head of Design. The reason is pragmatic: by the time a startup can afford to split product and design executive scope, a founding designer who has been carrying the AI-specific product surface, the discovery rhythm, and the pricing / onboarding wire has already built up most of a CPO skill set. Many founding designers *choose* instead to grow into `head-of-design` scope (level 50+ in a larger design org), and that is a real path, but this curriculum is deliberately pointed at the CPO track because that is where the career ladder usually goes next in a venture-backed AI startup where no separate head-of-design role yet exists.

Either way, two things that are explicitly **not yours at level 30** become yours at the next level:

- **Roadmap ownership end-to-end.** Right now you *propose bets backed by discovery evidence* and *surface the state of design work*; the founding team collectively decides. At level 40 you own the roadmap artifact itself.
- **Multi-person product-management discipline.** The PM-shaped work covered in chapter 05 is work you carry *pre-PM-hire* at level 30; at level 40 you are managing PMs.

Flag these forward: if an interviewer or a cofounder treats either as table-stakes at level 30, that is a level-mismatch, not a scope expansion.

## The 'first-and-only' qualifier

A Founding Designer is not a UX Designer, a Product Designer, a Brand Designer, or a Design Engineer. The closest off-the-shelf title is **Design Generalist, with ship authority, at founding-team seniority**. The three qualifiers each matter:

- **Design generalist.** You do product, brand, systems, marketing site, pricing UI, motion, interaction. A narrower title (Brand Designer, UX Designer) parked at founding-stage means something unowned at the end of the quarter.
- **With ship authority.** You call the design-review decision because there is nobody else to call it. That means you have to run a critique process *against yourself and against the founding team*, which chapter 03 is about.
- **At founding-team seniority.** You sit in the founder operating cadence, which chapter 02 describes, not under a design manager. There is no manager to park escalations on. You are the escalation.

Any one of those missing changes the role.

## Red-flag signals in a job description or kickoff conversation

Use this list in both directions: to evaluate a role before you take it, and to *name what is actually happening* when you are already in it and things are drifting.

- **"We need someone to own design, product, and engineering at MVP."** You are being offered three level-30 to level-40 jobs in a trenchcoat. The honest conversation is about which two you are *covering with support*, not owning.
- **"You will report to the Head of Design."** There is no first-and-only designer here. That is a mid-level IC role in an existing design org. Not this curriculum.
- **"We just need the pixels — the PM will drive discovery."** If there is a PM in place, this is a product-design IC role inside an operating PM org. Not this curriculum either.
- **"Can you also pick the pricing tiers?"** They are asking you to carry a GTM scope. Point to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) and offer the pricing-page surface and the funnel-measurement wire, not the strategy.
- **"Can you sit in on the Series A pitch and own the deck?"** You can own the *visual system* the deck lives inside — the brand you have shipped. The *narrative* is `founder-ceo-curriculum`'s.
- **"We don't need a design system yet — just ship Figma files for each feature."** This almost always flips in the two weeks after you say yes to it. Scope a minimum design system up front (chapter 04) so you are not re-doing every button in month three.

## Summary

- You sit at **level 30** in the **AI Startup family**, as a hands-on IC. Your peers at that level are `founder-ceo-curriculum`, `cto-curriculum`, `startup-product-gtm-curriculum`, and `ai-privacy-engineer-learning`.
- You **own** the full zero-to-one design mandate — product surface (including AI-specific UX and agent UX), brand, marketing site, design system, pricing / onboarding UX, and hiring the next designers.
- You **do not own** pricing strategy, business model, engineering architecture, the safety backend, the consent backend, or the roadmap-as-artifact. You *interface* with each; the owners sit at specific peer curricula you can point to.
- You will often carry **PM-shaped work before a PM is hired** — chapter 05 covers how to do that without swallowing the whole PM job.
- Your **next step up** on this track is `cpo-curriculum` (level 40 — Head of Product / CPO). `head-of-design` is an alternative path at level 50+, out of scope for this curriculum.

With that scope defensible, chapter 02 moves to the operating cadence this scope has to live inside.
