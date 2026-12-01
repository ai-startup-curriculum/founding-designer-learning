# exercise-03: Hallucination and Citation UX

**Estimated effort:** 4 hours

## Objective

Design the end-to-end hallucination-and-citation UX for one specific AI surface, applying the four-phase loop from [chapter 03](../03-hallucination-citation-and-error-ux.md): *before* (grounding + scope), *at* (citation UX), *after* (verify affordances), *across time* (correction loops). The deliverable is a full state-coverage design for the surface plus a worked recovery-flow prototype, defensible against a real hallucination the audit catches.

This is the heaviest craft exercise in the module. Expect the full four-hour budget.

## Prerequisites

- Read [chapter 03 — Hallucination, Citation, and Model-Error UX](../03-hallucination-citation-and-error-ux.md).
- Have the chapter-02 confidence-display vocabulary at hand; citation UX layers on top of it.
- Be familiar with [mod-103 chapter 05](../../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md)'s full-state-coverage pattern. This exercise applies it to an AI-grounded surface.
- Have Figma / Framer / Penpot available for hi-fi mockups.

## Surface selection

Pick one of three surfaces:

1. **A document-summarisation surface** that reads a long document (e.g., a research paper, a contract, a policy document) and produces a structured summary with claims referenced to the source.
2. **A citation-heavy search surface** (Perplexity-style) that answers a factual question by searching one or more known-source corpora.
3. **A data-extraction surface** that reads a semi-structured document (invoice, receipt, resume) and extracts named fields.

Use one from a real product context if available; otherwise, the three canonical starters above work.

## Problem statement

Design the hallucination-and-citation UX for the chosen surface, covering all four phases of the loop. The deliverable is:

- A **grounding-scope control** UI that surfaces what the model is reading before it answers.
- A **citation pattern** applied consistently across the surface's output.
- A **verification affordance ladder** (passive / active / hard-gate) applied to at least two different output types on the surface.
- A **recovery flow** (undo / regenerate / retry-with-correction / edit-in-place) worked through for one specific caught hallucination.
- A **correction-loop surface** that shows how the correction updates future behaviour, legibly and with scope control.

## Requirements

### Phase 1 — before (grounding and scope)

Design:

- The **scope selector** — chips, filters, saved-collection selector; wherever the user controls what the model reads. Include at least one of: source filter, date range, named-corpus selection. Visual + microcopy.
- The **freshness disclosure** — how the surface shows the knowledge-base freshness bound. One sentence per location where the disclosure appears.
- The **no-source-available state** — the "I don't know" surface from chapter 02 applied: explicit phrasing, productive next action, no speculation fill. Hi-fi mockup.

### Phase 2 — at (citation UX)

Pick one of the four citation patterns from chapter 03 (inline footnote, hover-expand, side-panel source list, per-claim provenance card) and apply it across the output. Document:

- **Which pattern and why.** One paragraph. Reference the surface's claim-density and stakes.
- **The exact citation component.** Hi-fi mockup with real content. Show at least three states: *quoted directly*, *paraphrased from*, *source unavailable or below retrieval threshold*.
- **The copy-flow test.** Show what the citation looks like when the user copies the output. The citation must travel with the copy as a footnote or trailing reference.
- **The failing-source state.** What the surface does when a cited source is behind a paywall or offline. Hi-fi mockup.

### Phase 3 — after (verification affordance ladder)

Design the three affordance levels for the surface:

- **Passive.** The lowest-stakes output ("here are the key points of this document"). What does the user see? Hi-fi mockup.
- **Active.** A medium-stakes output. Specify what triggers the active-level nudge (e.g., below a retrieval score threshold) and what the nudge is. Hi-fi mockup.
- **Hard gate.** A high-stakes output. Specify what triggers the gate, what action it gates (export, send, sign), and how the user clears it. Hi-fi mockup.

The three levels must correspond to *at least two different* outputs on the surface, so the level-choice rationale is visible.

### Phase 4 — recovery flow for one caught hallucination

Script a concrete hallucination the user might catch. Example: the summary attributes a figure to paragraph 14 when the figure actually appears in paragraph 12. Design the recovery flow:

- **The user notices.** What signal in the UI helped them? (The citation didn't match, the figure looked wrong, the verify-hard-gate forced the click.)
- **The recovery affordances available.** Where does the user click? Primary: edit-in-place. Secondary: retry-with-correction. Tertiary: regenerate. Undo: ⌘Z. For each, hi-fi mockup and microcopy.
- **The after-state.** What does the surface look like after the correction? Does the citation update? Is the corrected value marked?
- **The correction-loop prompt.** The "apply to this project only / your account / your team" chooser. Hi-fi mockup with a default selection and the rationale for the default.

### State-coverage checklist

Produce a one-page state-coverage checklist, applying [mod-103 chapter 05](../../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md)'s six states + the AI-error sub-taxonomy to the surface:

- empty, loading, error, success, permission-denied, degraded
- AI errors: hallucination caught by user, hallucination caught by hard gate, source-retrieval failure, model-output refused (see chapter 05 for the refusal surface), rate-limited

For each: ✓ designed in this exercise, or ✗ not in scope (with reason).

## Starter guidance

- **Pick a short real document for the grounding stage.** A 3-page PDF with citable facts is easier to build a demo around than an imaginary document. The [IPCC AR6 Synthesis Report](https://www.ipcc.ch/report/ar6/syr/) or a published open-access research paper are workable.
- **Design the fail cases first.** The failing-source state, the no-source state, and the caught-hallucination recovery are where most products are weakest. Design these first, not last; they reveal constraints that change the happy-path design.
- **Keep the citation pattern consistent.** Chapter 03 names four — pick one and apply it everywhere. Mixing patterns on the same surface fragments the user's trust.
- **The verification ladder is mapped to stakes, not to confidence.** A low-stakes output at low confidence does not get a hard gate; a high-stakes output at high confidence might. This is the hard call; make it in writing.
- **Edit-in-place is primary in the recovery flow.** Regenerate re-rolls the dice. If the user is the ground truth, edit-in-place is the correct primary.
- **The correction-loop scope defaults to the narrowest useful scope.** Project-level is usually the right default; account-level is a deliberate lift. Opaque personalisation drift is the anti-pattern.

## Acceptance criteria

The deliverable is complete when:

- All four phases are designed with hi-fi mockups (not sketches).
- The scope selector, freshness disclosure, and no-source state are specified for phase 1.
- One citation pattern is picked and applied across the surface with at least three states.
- Three verification-affordance levels are designed and mapped to at least two different outputs.
- One concrete caught hallucination has a full recovery flow worked through end-to-end, including the correction-loop scope prompt.
- The state-coverage checklist has every state marked ✓ or ✗ with reason.
- The design references at least one of HAX G9 / G10 / G11 / G13 / G15 / G18 and at least one PAIR pattern (Attribution, Partial Explanation, or Graceful Failure) for each major design decision.
- A reader unfamiliar with the surface can walk the deliverable in under 20 minutes and tell you what the surface does, where it is weakest, and how a caught error is recovered.

## Stretch goals

- **Prototype the recovery flow interactively.** Click-through prototype in Figma or Framer. The highest-fidelity recovery-flow demo is a three-minute screen recording of the user noticing, correcting, and confirming.
- **Run the surface through a red-team pass.** Try to produce a hallucination against your own design. Score how well the design caught it. Note any failures; design the fix.
- **Pair the exercise with a classmate** who designed a different surface. Audit each other's citation pattern; name the one assumption the other's pattern depends on that would break first under adversarial input.
- **Write the "copy flow" spec** for engineering: how a user-copied answer serialises its citations (Markdown footnote, inline-HTML, plain-text trailing section). The design is downstream of the spec; producing both makes the hand-off clean.
- **Produce a side-by-side with Perplexity's current citation UX.** Screenshot Perplexity doing the same task; mark where your design diverges and why. Portfolio-level artefact; makes the design decisions visible as decisions rather than defaults.
