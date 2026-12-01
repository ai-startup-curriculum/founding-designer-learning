# mod-103: Zero-to-One Product Design

**Estimated effort:** 14 hours

Design craft for the first product surface an AI startup ships. The Founding Designer builds the MVP that tests the core bet; this module is the discipline for making that surface small enough to be readable, correct enough to pass Nielsen and Norman, legible enough to be built by engineers who have no peer designer to ask, and defensible enough to ship with known rough edges and known trust lines. The chapters ground the craft in primary design theory — Gall's Law, Ries's MVP, Nielsen's ten heuristics, Don Norman on affordances and signifiers, the platform HIGs (Apple and Material Design 3) — and translate each to the founding-stage conditions where you are the only designer, the week is weekly, and the CEO will context-switch into your Figma file on Tuesday.

## Learning objectives

- Compress scope to the one-page MVP that proves the core bet — Gall's-Law simple-system-first, Nielsen's 10 heuristics applied, affordances and signifiers from Don Norman grounded in modern SaaS patterns.
- Walk the fidelity ramp — sketch, wireframe, lo-fi mockup, hi-fi mockup, clickable prototype — and know which fidelity belongs in which conversation.
- Author information architecture, flow diagrams, and state coverage (empty, loading, error, success, permission-denied, degraded) for a web and / or mobile app on Apple HIG and Material Design 3 primitives.
- Run design critique with no peer designers — self-review heuristics, async critique with founders and engineers, bringing user-research evidence to the review.
- Decide the ship-vs-polish trade-off at founding stage — when a known rough edge is worth shipping and when it kills early-adopter trust.

## Chapters

1. [Chapter 01 — Scope Compression and Gall's-Law Simple-System-First](01-scope-compression-and-galls-law.md). Gall's Law, Ries's MVP definition, the core-bet typology (capability / workflow / trust / distribution), the one-page-MVP shape, and the three-pass compression method. Anti-patterns: feature flags, admin surfaces, premature brand systems.
2. [Chapter 02 — Nielsen's Ten Heuristics, Regrounded on AI SaaS](02-nielsen-heuristics-regrounded-on-ai-saas.md). Each of Nielsen's ten heuristics restated against modern SaaS and against the AI-era delta (latency + confidence, cancel + agentic authorisation, model memory, refusal / context / rate-limit errors, prompt-teaching empty states). The single-evaluator two-pass method for founding-stage heuristic evaluation.
3. [Chapter 03 — Affordances, Signifiers, and Modern SaaS Patterns](03-affordances-signifiers-and-modern-saas-patterns.md). Don Norman's distinction restated in modern-SaaS vocabulary; the dominant pattern families (buttons, inputs, selections, destructive actions, drag targets, shortcuts, chat composers) as contracts of signification; three deeper principles (hover is desktop-only, keyboard focus is essential, expert affordances live behind progressive disclosure); four quick audits (5-second test, alt-text walk, keyboard walk, mobile walk).
4. [Chapter 04 — The Fidelity Ramp](04-the-fidelity-ramp.md). The five rungs — sketch, wireframe, lo-fi mockup, hi-fi mockup, clickable prototype — and the conversation each belongs in. Decision matrix for which rung to stop at. When to walk sequentially vs. jump. How AI prototyping tools change the economics of the top two rungs.
5. [Chapter 05 — Information Architecture, Flow Diagrams, and Full State Coverage](05-information-architecture-flow-and-state-coverage.md). IA at founding stage (one entity-plural, no premature containers, one primary navigation metaphor); flow diagrams (every screen in Figma, every transition labelled, every terminal state named); the six-state coverage pattern (empty / loading / error / success / permission-denied / degraded) with AI error sub-taxonomy; platform-HIG grounding ([Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) and [Material Design 3](https://m3.material.io/)).
6. [Chapter 06 — Async Design Critique Without Peer Designers](06-async-design-critique-without-peers.md). The six-check self-review (bet, heuristics, signification, state coverage, evidence, fidelity); the four-move async-critique ritual (written frame, role-routed questions, bounded window with decision log, sync for the hard call); the evidence-grounding discipline (heuristic / HIG, discovery synthesis, usability finding). The weekly 30-minute critique slot.
7. [Chapter 07 — Ship vs. Polish at Founding Stage](07-ship-vs-polish-at-founding-stage.md). Hoffman / Graham (ship rough, learn faster) vs. Rams / Chesky / Zhuo (craft bar is trust). The four-question decision framework (on-bet? first 60 seconds? trust-adjacent? acknowledgable?). The craft-bar invariants. The Thursday-review decision log.

## Exercises

1. [Exercise 01 — MVP Scope Compression Drill](exercises/exercise-01-mvp-scope-compression-drill.md). Compress a mid-scope AI product spec to a one-page MVP using chapter 01's three-pass method; defend the cuts in writing. ~2 hours.
2. [Exercise 02 — Nielsen Heuristic Re-grounding on an AI Product](exercises/exercise-02-nielsen-heuristic-regrounding-on-ai-product.md). Run a single-evaluator two-pass heuristic evaluation against a live AI product; produce a findings table with at least 12 findings, 5 of them AI-era-flagged. ~3 hours.
3. [Exercise 03 — Fidelity Ramp, Sketch to Prototype](exercises/exercise-03-fidelity-ramp-sketch-to-prototype.md). Walk one AI-product surface through all five rungs; document which decisions each rung locked. ~3 hours.
4. [Exercise 04 — State Coverage, Empty / Loading / Error and the Full Six](exercises/exercise-04-state-coverage-empty-loading-error.md). Produce a hi-fi state-coverage board for one AI-product surface, including the AI error sub-taxonomy and a 1-page rationale. ~3 hours.
5. [Exercise 05 — Async Design Critique Run](exercises/exercise-05-async-design-critique-run.md). Run a complete async critique on your own artifact: six-check self-review, four-move async ritual, feedback roundup, ship-vs-polish decision log. ~2 hours + 24–48 hour async window.

## Resources

- [`resources.md`](resources.md) — curated primary and authoritative references grouped by chapter.
- [`labs/`](labs/) — long-form labs (currently none for this module).
- [`quizzes/`](quizzes/) — knowledge checks (currently none for this module).

## Prerequisites

See the track-level [PREREQUISITES.md](../../PREREQUISITES.md). This module assumes you have completed [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) (the Founding Designer role and the AI-startup operating cadence) and [mod-102](../mod-102-discovery-and-small-n-research/) (the discovery evidence that grounds the design decisions in this module), or have equivalent working familiarity.

## Next module

After mod-103, proceed to [`mod-104-ai-specific-ux-patterns`](../mod-104-ai-specific-ux-patterns/) — the AI-UX detail (confidence, hallucination, citation, streaming, refusal, provenance) that lives on the surfaces produced in this module. The core zero-to-one craft here is a prerequisite for the AI-specific layer there.
