# exercise-02: Confidence Display Pattern Library

**Estimated effort:** 3 hours

## Objective

Produce a small **pattern library** of confidence-display UX for one AI surface — at least five concrete patterns, covering the show / collapse / hide decisions from [chapter 02](../02-confidence-display-ux.md). Each pattern should be production-ready visually and come with the rationale that a designer could defend in review. The library is both the exercise output and a reusable artefact you can bring into a real founding-stage project.

## Prerequisites

- Read [chapter 02 — Confidence Display UX](../02-confidence-display-ux.md).
- Read the relevant parts of [HAX G1, G2, G11](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) and the [PAIR Explainability + Trust chapter](https://pair.withgoogle.com/guidebook).
- Have a working Figma file or equivalent (Framer, Penpot) with a basic design-system (buttons, tags, icons). Chapter 02 refers to [Material Design 3 state layers](https://m3.material.io/foundations/interaction/states/overview) — these are useful but not required.
- Pick a product surface to design against. Either:
  - **A real surface** from a project you are on.
  - **A canonical starter**: an AI-powered contract-review tool that extracts and lists specific clauses (termination, indemnification, confidentiality, payment terms, liability cap) from an uploaded contract. The user is a startup operations lead who needs to triage which clauses to escalate to legal.

## Problem statement

Design a **confidence-display pattern library** of at least five patterns for the chosen surface. The library should cover the full decision ladder from chapter 02: *when to show*, *what form*, *high vs. low affordance differentiation*, and *when to hide*. For each pattern, produce the visual, the rationale, and the acceptance criteria that would govern its use in production.

## Requirements

### Five patterns, minimum

The library must contain at least one pattern from each of the following categories:

1. **Binary flag (verified / needs review).** A chip or badge that collapses confidence into two states. Include both states.
2. **Categorical band (three or four tiers).** A component that shows one of three or four confidence levels. Include all tiers.
3. **Visual hedging without a number.** A single component (a suggestion card, a quoted figure, an inline citation) whose visual treatment encodes confidence without any explicit score. Include high-, medium-, and low-confidence variants.
4. **Numeric score with calibration note.** A component that shows an actual number *and* an onboarding / tooltip disclosure of calibration. The pattern must make the "measured accuracy on held-out data" context visible somewhere.
5. **Deliberate non-display.** A component where the chapter-02 "when to hide" criteria apply. Show the before (with a misleading confidence number) and the after (without), with the rationale.

You are welcome to add more patterns if the surface calls for them (e.g., abstention / "I don't know" affordance from the chapter's underrated-cousin section; a hard-gate verification affordance; an expert-mode toggle).

### Per-pattern deliverable

For each pattern, produce:

- **The visual.** Figma frame(s), one per state. At production quality (real typography, real token-level colours, real text). Not sketch fidelity.
- **The microcopy.** The exact words that appear on the component. Hand-written; no "lorem ipsum."
- **The underlying signal.** Where does the confidence number come from? (model self-report, retrieval score, verifier score, ensemble agreement) — chapter 02's five signals. One sentence.
- **The calibration claim.** What has to be true about the signal's calibration for this pattern to be defensible? One or two sentences. "Requires measured ECE < 0.05 on the extraction task on a held-out contract set" is a good shape; "the model is pretty accurate" is not.
- **The decision rationale.** Why *this* form for *this* surface? Reference chapter 02's four decisions explicitly.
- **The affordance differentiation.** How do the high- and low-confidence variants afford *different* actions, not just look different? Reference the table in chapter 02's Decision 3.
- **The hide-condition.** Under what runtime condition should this pattern *not* be used (e.g., the calibration drifted, the signal is retrieval-score not model-confidence). One sentence.

### The anti-pattern panel

Alongside the five patterns, produce three **anti-patterns** — specific confidence-display choices you considered and rejected. For each: the visual (sketch fidelity is fine; a labelled Figma frame of what you rejected), one sentence on what reads wrong, and one sentence on which chapter-02 rule it violates.

The anti-pattern panel is where the exercise's defensibility is tested. Any designer can produce five patterns; a designer with real craft can articulate why they didn't produce six variants of a slider-based confidence.

### The adoption note

Finish the library with a one-page adoption note addressed to the hypothetical engineering counterpart that:

- Lists which signal each pattern expects (so the backend knows what to produce).
- Names the calibration measurement the team would need to run before *any* numeric-score pattern is shipped. One sentence on method, one on target metric (e.g., ECE, Brier score).
- Names the "hide" switch. How does the design degrade gracefully when the signal is not available or drifts?
- References the chapter-02 grounding explicitly so engineering sees the rationale upstream.

## Starter guidance

- **Design the signal before you design the pattern.** Every confidence pattern makes a claim about the signal it rests on. If you can't name the signal, the pattern is decorative.
- **Prefer categorical over numeric.** Numeric is tempting; it's harder to defend. Collapse where possible.
- **Design the two states together, not in sequence.** The high-confidence and low-confidence variants have to differ along *at least two axes* (saturation + microcopy, icon + border style). One-axis differentiation reads as disabled, not low-confidence; chapter 02 flags this.
- **Write the microcopy yourself.** "High," "Medium," "Low" are not microcopy; they are placeholders. "Ready to insert" vs. "Review before using" are microcopy.
- **The hide pattern is the bravest.** A designer who can articulate "I'm deliberately not showing confidence because the calibration would mislead" is demonstrating the chapter-02 judgement the module is trying to build. Make that pattern load-bearing.

## Acceptance criteria

The deliverable is complete when:

- Five patterns, each with every per-pattern deliverable item filled.
- Three anti-patterns, each with visual, wrong-signal note, and chapter-rule citation.
- An adoption note that names signals, calibration method, and the hide switch.
- A reader unfamiliar with the surface can read the library in under 15 minutes and produce the component spec from it.
- Every pattern references at least one of HAX G1 / G2 / G11, PAIR Explainability + Trust / Attribution, or IBM explainability.
- The adoption note is under 500 words and nameable in the engineering sprint-plan conversation.

## Stretch goals

- **Prototype one pattern as an interactive component.** Use shadcn + Tailwind (per [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/)) or a Figma interactive-components artefact. Connect it to a toy data source and demo the three or four states.
- **Write a one-page design-system token page** for the confidence-palette (colour, icon, glyph) that the patterns share. Chapter 02's "two-axis differentiation" rule means the token page has at least two token families.
- **User-test the top two patterns with three users.** Follow the [mod-102 chapter 03](../../mod-102-discovery-and-small-n-research/03-five-user-usability-tests.md) usability-test method. Report back whether users made the different decisions the high/low affordances were designed to produce.
- **Pair the library with a confidence-display anti-pattern catalogue** — screenshots of real AI products whose confidence UX you believe is broken, with one-line "which rule they violate" per example. A reference artefact for the design team.
- **Run the library through the chapter-01 four references.** Not just HAX / PAIR; also Apple HIG — Machine Intelligence (what would Apple Intelligence-signature look like here?) and IBM Design for AI (how would an enterprise buyer read the surface?). Produces a "four-reference triangulated" library.
