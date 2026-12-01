# Founding Designer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 30 (hands-on IC — AI Startup family)
**Family:** AI Startup
**Status:** planned — modules and projects below are the planned scope authored from [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json). Lessons and projects will be drafted by subsequent autonomous content cycles.

## Overview

This track teaches the zero-to-one design craft an AI startup needs from its first and only designer: positioning the Founding Designer role inside a venture-backed AI startup and the founder operating cadence → running small-N discovery with Teresa Torres' continuous-discovery habits, Jobs-to-be-Done, 5-user usability, and PostHog / Amplitude / Mixpanel + FullStory triangulation → zero-to-one product design with Nielsen's 10 heuristics, Don Norman's affordances, Gall's-Law simple-system-first, full state coverage, and a working design-critique ritual with no peer designers → AI-specific UX patterns (confidence display, hallucination and citation UX, streaming / token-latency, refusal and safe-completion, EU AI Act Article 50 and C2PA transparency) grounded in Google PAIR, Microsoft HAX (Amershi et al. CHI 2019), Apple Intelligence HIG, and IBM Design for AI → agent interaction and tool-calling UX (chat-plus-canvas, tool-call cards, run / trace / replay, agent memory and consent, high-impact approval gates, voice-agent barge-in / turn-taking) → founding-stage brand identity and visual system (positioning-to-identity, logo / wordmark scope, typographic voice, colour and contrast, motion signature) grounded in Marty Neumeier and compare-points from Airbnb, Stripe, and Linear → design system and tokens at small-team scale (Figma variables and components, W3C Design Tokens Format, Style Dictionary / Tokens Studio pipelines, shadcn + Radix + Tailwind as the pragmatic default) → prototyping with AI (Figma Make, v0, Lovable, Framer AI, Anthropic Artifacts, Cursor) and the design-engineering handoff contract (Figma Dev Mode, acceptance review) → accessibility and inclusive design at zero-to-one (WCAG 2.2 AA, WAI-ARIA, Radix primitives, ADA web rule, European Accessibility Act, WebAIM WAVE, axe DevTools, Heydon Pickering's Inclusive Components) → pricing / onboarding / activation design (Stripe Elements, usage-based benchmarks, analytics funnel wire) → marketing site and content / DX design (hero / feature band / pricing / docs / changelog / blog, SEO baseline, stack decision) → design program leadership (hiring the second and third designers, interview loop, design-review ritual, DesignOps-light, cross-functional contract, protecting the craft bar under Founder Mode).

It is a **hands-on IC track at level 30**, positioned in the **AI Startup family**. The differentiator against peer `startup-product-gtm-curriculum` (level 30 — positioning, pricing-strategy, growth-loop depth) and `founder-ceo-curriculum` / `cto-curriculum` (level 30 — business model and engineering architecture) is *design-craft ownership*: this curriculum builds the product surface, the brand, the design system, the marketing site, the pricing / onboarding UX, and the design-function hiring plan the startup ships to customers and investors.

Total planned commitment: **170 hours across 12 modules** + **124 hours across 3 projects** = **~294 hours**.

## Ownership rule

Following the project-wide ownership rule, this curriculum:

- **Owns** the zero-to-one design mandate at an AI startup end-to-end — founding-designer positioning and operating cadence, small-N discovery, zero-to-one product design, AI-specific UX (confidence / hallucination / streaming / refusal / transparency), agent interaction and tool-calling UX, founding-stage brand identity, design system and tokens, prototyping with AI and code handoff, accessibility baseline, pricing / onboarding / activation UX, marketing site and content / DX design, and the design-program-leadership slice (hiring, review, cross-functional contract).
- **Defers down** to [`startup-foundations`](https://github.com/ai-startup-curriculum/startup-foundations) (level 10) for shared startup-stage vocabulary (pre-seed / seed / Series A), the venture business model, and the founder operating cadence this curriculum assumes but does not re-teach.
- **Defers sideways** to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) (peer, level 30, AI Startup family) for positioning, pricing strategy, growth loops, and lifecycle marketing — this role surfaces discovery evidence and ships the pricing / onboarding / activation UX, but the written strategy lives with GTM; to [`founder-ceo-curriculum`](https://github.com/ai-startup-curriculum/founder-ceo-curriculum) and [`cto-curriculum`](https://github.com/ai-startup-curriculum/cto-curriculum) (peer, level 30, AI Startup family) for the business model, fundraising, hiring, and engineering architecture decisions this role lands within; to peer AI Engineering tracks [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning), [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning), [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning), and [`voice-agent-engineer-learning`](https://github.com/ai-engineering-curriculum/voice-agent-engineer-learning) (peer, level 25) for the agent / LLM / RAG / voice stacks the design surfaces run on; to [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25, AI Governance) for the guardrail / safety backend behind safety UI; to [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) (peer, level 30, AI Governance) for the consent / data-use UX backend; to [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 25, AI Workforce family) for the PM-shaped work a Founding Designer may carry pre-PM-hire.
- **Defers up** to [`cpo-curriculum`](https://github.com/ai-startup-curriculum/cpo-curriculum) (level 40) for full product-management discipline, roadmap ownership, and product-org leadership; **out of scope** to `head-of-design` (level 50+, not taught in this curriculum) for multi-team design-org architecture and executive scope.
- **Out of scope** to legal counsel (trademark / IP clearance — this role handles the design, legal owns clearance) and to production engineering (this role ships prototypes, specs, tokens, and design-review feedback; engineering owns the ship, except at the design-engineer-hybrid edge covered in [`mod-108-prototyping-with-ai-and-code-handoff`](lessons/mod-108-prototyping-with-ai-and-code-handoff)).

See [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) for the requirements-to-coverage map and the cited public references the catalog is grounded in.

## Module Plan

| Module | Title | Hours | Status |
|---|---|---|---|
| mod-101-founding-designer-position-and-ai-startup-operating-cadence | The Founding Designer Position and the AI-Startup Operating Cadence | 10 | planned |
| mod-102-discovery-and-small-n-research | Founding-Stage Discovery and Small-N Research | 16 | planned |
| mod-103-zero-to-one-product-design | Zero-to-One Product Design | 14 | planned |
| mod-104-ai-specific-ux-patterns | AI-Specific UX Patterns — Confidence, Hallucination, Streaming, Safety | 20 | planned |
| mod-105-agent-interaction-and-tool-calling-ux | Agent Interaction and Tool-Calling UX | 16 | planned |
| mod-106-founding-stage-brand-identity | Founding-Stage Brand Identity and Visual System | 14 | planned |
| mod-107-design-system-and-tokens-at-small-team-scale | Design System and Tokens at Small-Team Scale | 16 | planned |
| mod-108-prototyping-with-ai-and-code-handoff | Prototyping with AI and Code Handoff | 14 | planned |
| mod-109-accessibility-and-inclusive-design | Accessibility and Inclusive Design at Zero-to-One | 12 | planned |
| mod-110-pricing-onboarding-and-activation-design | Pricing, Onboarding, and Activation Design | 14 | planned |
| mod-111-marketing-site-and-content-design | Marketing Site, Content, and DX Design | 12 | planned |
| mod-112-design-program-leadership | Design Program Leadership at Founding Stage | 12 | planned |

## Project Plan

| Project | Title | Hours | Status |
|---|---|---|---|
| project-101-zero-to-one-ai-mvp-in-one-week | Zero-to-One AI MVP in One Week | 36 | planned |
| project-102-agent-surface-with-transparency-and-safety-ux | Agent Surface with Transparency and Safety UX | 40 | planned |
| project-103-founding-designer-series-a-package | Founding-Designer Series-A Package | 48 | planned |

## Module summaries

### mod-101 — The Founding Designer Position and the AI-Startup Operating Cadence
Place the role on the level ladder; read the venture operating cadence (small team, direct customer contact, weekly release, Founder-Mode interruption) on Paul Graham essays, Brian Chesky's Founder Mode, First Round Review, Stripe Press, and the Linear Method; design the design-of-one operating contract with the founding team; name the AI-startup design mandate across product / brand / marketing site / design system / pricing / hiring and sequence it against pre-seed / seed / Series A; audit the overlap with `ai-augmented-product-manager-learning` (peer, level 25) when the founding designer carries PM-shaped work pre-PM-hire.

### mod-102 — Founding-Stage Discovery and Small-N Research
Run Torres-style continuous discovery (weekly touchpoints, opportunity-solution tree, assumption testing) at founding-team scale; apply Jobs-to-be-Done to AI products; run 5-user usability tests and triangulate with PostHog / Amplitude / Mixpanel + FullStory when analytics alone is noise; use Dovetail, User Interviews, Maze, Lookback as the working toolset; translate evidence into the next-sprint design brief, the roadmap bet, and the kill-the-feature decision. Depth of growth-loop / lifecycle research defers to `startup-product-gtm-curriculum` (peer, level 30).

### mod-103 — Zero-to-One Product Design
Compress scope to the one-page MVP that proves the core bet (Gall's Law simple-system-first, Nielsen's 10 heuristics, Don Norman's affordances / signifiers); walk the fidelity ramp (sketch → wireframe → lo-fi → hi-fi → clickable prototype); author information architecture, flow diagrams, and full state coverage (empty, loading, error, success, permission-denied, degraded); run async design critique with no peer designers; decide the ship-vs-polish trade-off at founding stage.

### mod-104 — AI-Specific UX Patterns — Confidence, Hallucination, Streaming, Safety
Read Google PAIR, Microsoft HAX (Amershi et al. CHI 2019), Apple Intelligence HIG, IBM Design for AI, and NN/g's AI-UX research as the industry references; design confidence display, hallucination / citation UX (Perplexity-style), streaming-skeleton / cancel semantics / motion signature (Lottie, Rive, Motion One), refusal and safe-completion surfaces (co-designed with `ai-risk-engineer-learning` peer, level 25), transparency and provenance disclosure (EU AI Act Article 50, C2PA, chatbot and AI-generated-content labelling). The core AI-startup delta from a generic Founding Designer packet.

### mod-105 — Agent Interaction and Tool-Calling UX
Design the chat-plus-canvas / Anthropic-Artifacts-style surface; design tool-call cards with authorisation gates for high-impact actions; design run / trace / replay surfaces and agent-memory consent flows (co-designed with `ai-privacy-engineer-learning` peer, level 30); design voice-agent UX (barge-in, turn-taking, latency tolerance, visual-when-headless) co-designed with `voice-agent-engineer-learning` (peer, level 25); working references in Cursor and Linear. Depth cap at consumer / prosumer / developer-tool surfaces — frontier-agent safety-UX research defers to `agentic-safety-engineer` (level 40).

### mod-106 — Founding-Stage Brand Identity and Visual System
Translate positioning to visual identity with Marty Neumeier's Brand Gap / Zag frame and Dieter Rams' ten principles; decide logo / wordmark / symbol scope at founding stage; author typographic voice, colour and contrast system with WCAG 2.2 AA baked in from day one, motion signature; compare-points in Airbnb, Stripe, Linear. Keeps brand scoped to founding stage — deeper brand architecture and naming defer out-of-scope.

### mod-107 — Design System and Tokens at Small-Team Scale
Author a lightweight design system one person can own; Figma variables and components, W3C Design Tokens Format Module, Style Dictionary / Tokens Studio pipelines shipping to CSS / Tailwind / iOS / Android; shadcn/ui + Radix + Tailwind as the pragmatic default; compare against Shopify Polaris, Atlassian, GitLab Pajamas, Salesforce Lightning, GOV.UK, Material Design 3, Apple HIG. Depth cap: multi-platform multi-team design-system architecture belongs to later roles.

### mod-108 — Prototyping with AI and Code Handoff
Prototype at founding-stage velocity with Figma Make, Vercel v0, Lovable, Framer AI, Anthropic Artifacts; treat Cursor as the design-engineer-hybrid environment; define the design-to-engineering handoff contract through Figma Dev Mode, component tokens, spec docs, acceptance review; audit AI-prototype quality (Mollick co-intelligence framing). Watches the role-drift signal of design-engineer hybrids supplanting Founding Designer.

### mod-109 — Accessibility and Inclusive Design at Zero-to-One
Hold the WCAG 2.2 AA baseline across product and marketing site; apply WAI-ARIA Authoring Practices and Radix UI primitives; audit with WebAIM WAVE and axe DevTools; run manual screen-reader (NVDA / VoiceOver) walkthroughs; read ADA web-accessibility guidance and the European Accessibility Act (effective 2025-06-28) as the legal baseline founding-stage startups selling to enterprise need to clear; design for inclusion beyond compliance (Heydon Pickering's Inclusive Components, cognitive accessibility, situational / temporary disability, non-English users, slow-network / low-end-device users).

### mod-110 — Pricing, Onboarding, and Activation Design
Design the pricing page (tier layout, feature comparison, usage-based vs. seat-based vs. flat, 'contact sales' pivot); design onboarding and activation funnel (first-session success metric, time-to-value, empty-state investment, sample vs. real-data onboarding, 'aha moment' identification); design in-product upgrade moment; integrate Stripe Checkout / Elements; wire PostHog / Amplitude / Mixpanel funnel measurement. Pricing strategy and packaging-tier choice defer to `startup-product-gtm-curriculum` (peer, level 30).

### mod-111 — Marketing Site, Content, and DX Design
Design the founding-stage marketing site (hero, feature band, social proof, FAQ, pricing, docs, changelog, blog); apply landing-page conversion patterns to AI-startup use cases; design documentation and DX surface for AI-SDK-flavoured products (Stripe, Linear, Vercel as references); choose the stack (Framer vs. v0 vs. Next.js + MDX vs. hosted docs); author SEO-aware content structure without over-indexing at pre-PMF.

### mod-112 — Design Program Leadership at Founding Stage
Author the design-function hiring plan; run the interview loop (JD, portfolio screen, trial, panel); run design review and critique rituals with a craft bar the whole team can see; define the DesignOps minimum viable workflow; author the cross-functional contract (eng, product, GTM, CEO); position the next career step (Founding Designer → Head of Product / CPO at level 40 vs. Head of Design outside this curriculum).

## Project summaries

### project-101 — Zero-to-One AI MVP in One Week
Pick one AI-startup bet. In one scheduled week of design time, ship: a public opportunity-solution tree and discovery insight pack; a one-page MVP in Figma at hi-fi fidelity with full state coverage; a clickable prototype generated with Figma Make and / or v0; five usability-test runs with written synthesis; a two-page design brief eng can start from on Monday. Integrates modules 101, 102, 103.

### project-102 — Agent Surface with Transparency and Safety UX
Pick one agent product. Ship the complete AI-UX pattern catalog (confidence display, hallucination / citation UX, streaming motion, refusal surface, tool-call cards with authorisation gates, run / trace / replay, agent-memory consent flow), an accessibility audit at WCAG 2.2 AA, a design-engineering code handoff with a shadcn-based component library and Style Dictionary tokens, and a design-intent doc that routes parts to `ai-risk-engineer-learning`, `ai-privacy-engineer-learning`, `voice-agent-engineer-learning` peers and depth-capped questions to `agentic-safety-engineer` (level 40). Integrates modules 104, 105, 107, 108, 109.

### project-103 — Founding-Designer Series-A Package
Ship the full founding-designer package the startup needs for the Series A raise: brand identity + mini-brand guidelines; a version-tagged design-system v0.1 with Figma library + W3C-shape design tokens + Style Dictionary pipeline shipping to Tailwind / CSS / iOS / Android; a four-page marketing site plus a quickstart doc and changelog; a pricing page plus onboarding flow plus Stripe checkout integration with PostHog funnel measurement; a design-program charter (hiring plan, interview loop, review ritual, DesignOps minimum workflow, cross-functional contract); a 2-page board-ready design appendix. Integrates modules 101, 106, 107, 110, 111, 112.
