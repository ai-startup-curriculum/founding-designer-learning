# Prerequisites for the Founding Designer Track

**Role level:** 30 (hands-on IC — AI Startup family)

This track assumes design fluency *and* founding-stage startup fluency. It teaches the AI-startup zero-to-one design mandate on top of both. It does not re-teach the design fundamentals of its underlying crafts, nor the venture business model it operates inside.

## Assumed lower-level tracks

- [`startup-foundations`](https://github.com/ai-startup-curriculum/startup-foundations) (level 10) — shared startup-stage vocabulary (pre-seed / seed / Series A / A+), the venture business model, cap-table literacy, founder operating cadence, and the shape of a weekly release at a startup. This curriculum assumes that vocabulary and the operating cadence. Mod-101 names the mandate inside that cadence rather than re-teaching it.

There is no lower-level Design track in this curriculum: Founding Designer *is* the entry point to the Design discipline inside the AI-Startup family. The track therefore spends more time than a mid-level packet on grounding design fundamentals (Nielsen's heuristics, Don Norman's affordances, Dieter Rams, WCAG) before layering AI-specific craft on top.

## Working-knowledge baseline

Learners are expected to arrive with working fluency at the following, independently of any specific tooling vendor's current product:

- **Figma at a working level** — components, variants, auto-layout, shared libraries, prototyping. The track teaches variables, token workflow, and Dev Mode on top but does not re-teach the Figma basics. See [Figma Help](https://help.figma.com/).
- **HTML / CSS at a reading level** — enough to inspect a shipped page, understand selectors and the box model, read a Tailwind-class string, and form opinions about the component's HTML tree even if you don't write it. The track assumes this and extends into design-engineering in [`mod-108`](lessons/mod-108-prototyping-with-ai-and-code-handoff).
- **One-year foundation in product design or interaction design practice** — enough to have run a lo-fi → hi-fi fidelity ramp on a real product, received design critique, and shipped something to real users. Entry-level portfolio quality is the reasonable baseline; the track pushes toward the founding-stage craft bar.
- **Reading literacy with Nielsen's 10 Usability Heuristics** — see [Jakob Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/). Mod-103 re-grounds these on AI products rather than teaching them from scratch.
- **Reading literacy with WCAG 2.1 AA at minimum** — see [WCAG 2.1](https://www.w3.org/TR/WCAG21/) and [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/). Mod-109 raises the baseline to WCAG 2.2 AA and layers legal context (ADA, European Accessibility Act).
- **Basic user-research instinct** — at least one round of user interviews or usability tests on a real product. Mod-102 teaches continuous-discovery and small-N rigor on top; it does not teach the first interview you ever run.
- **Operating with AI tools as a daily collaborator** — regular use of Claude, ChatGPT, or equivalent for writing, prototyping, or research. [Ethan Mollick's One Useful Thing](https://www.oneusefulthing.org/) is a good orientation. Mod-108 raises this to design-specific generative tools (Figma Make, v0, Lovable, Framer AI, Anthropic Artifacts, Cursor).

## Not taught here (linked out)

- **Deep ML / AI engineering fundamentals** — Python, PyTorch, training, fine-tuning, RAG construction, evaluation. The founding designer partners with [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning), [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning), [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning), and [`voice-agent-engineer-learning`](https://github.com/ai-engineering-curriculum/voice-agent-engineer-learning) peers for implementation; it is useful but not required to read those tracks shallowly.
- **AI safety / risk-engineering backend** — guardrails, red-team, adversarial-ML, fairness-engineering, privacy-risk engineering are owned by [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25). Mod-104 co-designs the safety UI with that backend but does not teach the backend.
- **Consent / privacy-engineering backend** — data-use flows, consent records, deletion, data minimisation are owned by [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) (peer, level 30). Mod-105 co-designs the consent UI with that backend but does not teach the backend.
- **Positioning / pricing strategy / growth-loop strategy / lifecycle marketing** — owned by [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) (peer, level 30). Mod-110 and mod-111 ship the surface and the measurement wire; the strategy work lives in GTM.
- **Business model, fundraising, hiring, legal, engineering architecture** — owned by [`founder-ceo-curriculum`](https://github.com/ai-startup-curriculum/founder-ceo-curriculum) and [`cto-curriculum`](https://github.com/ai-startup-curriculum/cto-curriculum) (peer, level 30).
- **Full product-management discipline, roadmap ownership, product-org leadership** — owned by [`cpo-curriculum`](https://github.com/ai-startup-curriculum/cpo-curriculum) (level 40). Mod-101 and mod-112 name the overlap when a Founding Designer carries PM-shaped work pre-PM-hire and explicitly route it up.
- **Multi-team design-org architecture, executive design scope** — handled by `head-of-design` (level 50+), not taught in this curriculum.
- **Trademark / IP clearance** — handled by legal counsel, not taught here.
- **Production front-end engineering at scale** — accessibility, performance, state management, test coverage, build systems. Mod-108 extends into design-engineering for ship-quality components in a founding-stage repo; it does not teach production front-end at a Series B scale — that belongs to a front-end-engineering track not covered here.

## Recommended reading before starting

- [Google People + AI Guidebook (PAIR)](https://pair.withgoogle.com/guidebook) — the single most useful reference to read before mod-104.
- [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) and the underlying [Guidelines for Human-AI Interaction (Amershi et al., CHI 2019)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [Teresa Torres — Continuous Discovery Habits](https://www.producttalk.org/continuous-discovery-habits/) — before mod-102.
- [Marty Cagan — Inspired](https://www.svpg.com/inspired-how-to-create-products-customers-love/).
- [Marty Neumeier — The Brand Gap / Zag](https://www.martyneumeier.com/books) — before mod-106.
- [The Linear Method](https://linear.app/method) and [First Round Review design-leadership archive](https://review.firstround.com/) — before mod-101 and mod-112.
- [Paul Graham — Founder Mode](https://paulgraham.com/foundermode.html) — context for the operating cadence this role lives inside.
