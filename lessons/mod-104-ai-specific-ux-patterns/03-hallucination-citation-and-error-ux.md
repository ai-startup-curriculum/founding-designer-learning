# Hallucination, Citation, and Model-Error UX

## Why this chapter

The single highest-stakes AI-UX failure is a user acting on a *confidently wrong* model output. Hallucination — the generation of content that sounds plausible but is not grounded in the source, the training data, or reality — is not a bug that will be fully eliminated in current-generation models. It is a load-bearing constraint the UX has to surface, mitigate, and recover from.

This chapter is about the design surfaces that make hallucination manageable: **source citation** (where did this claim come from), **verify-before-you-rely-on-this affordances** (how do I check before I act), **undo / regenerate / retry** (how do I recover when I notice), and **correction loops** (how does my correction improve the next output, and does it do so without surprising me). The grounding references are [HAX Guidelines 9, 10, 11, 15, 16, 18](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [Google PAIR's Explainability + Trust and Errors + Graceful Failure chapters](https://pair.withgoogle.com/guidebook), and [IBM Design for AI's accountability principle](https://www.ibm.com/design/ai/).

The chapter frames the design decisions as a loop: *before* the output is produced (what grounding is offered), *at* the output (what the output itself says about its sources), *after* the user reads it (what verification and recovery affordances exist), and *across time* (what the correction teaches the next turn).

## Before the output — grounding and retrieval UX

Hallucination risk drops substantially when the model is *grounded* in a trusted source (retrieval-augmented generation, or RAG, from a known corpus). The UX implication is that the *selection of grounding* is itself a design surface the user often has (or should have) a say in.

- **Source scoping.** A legal-research product that lets the user pin the response to "only U.S. federal case law after 2010" produces fewer hallucinations than one that retrieves across a mixed corpus. The scoping UX — chips, filters, saved-collection selection — is part of the hallucination mitigation stack.
- **Source freshness.** If the knowledge base has a known freshness bound ("indexed through 2024-11-30"), the UI should expose it — HAX G1 ("make clear what the system can do") applies. A hidden freshness gap is a frequent surprise-hallucination path.
- **No-source-available.** A surface that cannot find a source for a query should say so rather than generate without one. The "I don't know" surface from [chapter 02](02-confidence-display-ux.md) applies here: offer a next action (search the web, broaden the scope, route to a human) rather than filling the gap.

The design question at this stage: *is the user aware of what the model is reading before it answers?* If no, the downstream citation UX is going to have to work harder to compensate.

## At the output — citation UX

Citation is the single most-effective UX mechanism against overreliance on hallucinated content. The pattern that broke through to mainstream consumer AI was the Perplexity-style numbered citation ([Perplexity](https://www.perplexity.ai/)) — inline footnote-style markers linking each claim to its source — though the pattern itself predates Perplexity and recurs in [Bing Copilot](https://www.bing.com/chat), [Claude's citation feature in Projects](https://www.anthropic.com/news/projects), <!-- needs-research: confirm exact current product name / page for Claude citations feature --> [ChatGPT with browsing](https://openai.com/index/introducing-chatgpt-search/), and enterprise-search products like [Glean](https://www.glean.com/) and [Hebbia](https://www.hebbia.com/). <!-- needs-research: verify Hebbia's current site and citation feature description -->

### Four citation patterns worth knowing

- **Inline footnote marker.** A superscript number or chip that links to a side-panel or hovercard showing the quoted span. Perplexity is the canonical reference. Works well for text-heavy outputs where the citation density is high.
- **Hover-expand quote.** The cited phrase is underlined; hovering shows the source quote and link. Lower visual noise; good for outputs where citations are supplementary rather than central.
- **Side-panel source list with claim mapping.** The output renders on the left, the source list renders on the right, and the claims link to the source via a shared highlight. Works well for document-grounded surfaces where the user wants to see the full source alongside.
- **Per-claim provenance card.** Each claim or extracted value has its own card with source, confidence, and verify affordance. Expensive visually; justified for high-stakes surfaces (medical, legal, compliance).

### What a good citation does

- **Points to the specific span, not just the document.** A footnote that opens a 40-page PDF is barely better than no citation. The user has to be able to verify the specific claim without re-reading the whole source. Highlight the span in the PDF, scroll to the paragraph, or quote the span inline.
- **Discloses the retrieval shape.** Did the source match the claim, or did the model paraphrase the source into something adjacent? The former is a retrieval citation; the latter is a paraphrase citation. The two are different levels of evidence. The best citation UX distinguishes them — e.g., *quoted directly* vs. *paraphrased from*.
- **Fails gracefully when the source is behind a paywall or offline.** Show what the surface *can* show (title, author, date, excerpt if licensing permits); link out; do not pretend the link works.
- **Supports a copy flow that carries the citation.** If the user copies the output, the citation should travel with it as a footnote or trailing reference. A pasted paragraph that strips its citations erases the verification path.

### What a bad citation does

- **Fabricated citations.** The model invented the source — a specific real failure mode in current-generation models. Guard against this by *only showing citations that come from an actual retrieval*, not by trusting the model to produce the citation structure.
- **Citation theatre.** A citation that links to the home page of a large site, or a Wikipedia article whose relationship to the claim is unclear. Users learn to distrust the citation UX as a whole after two or three of these.
- **Citation of the model itself.** "According to our AI" is not a citation. It is a restatement of what the UI already said.

## After the output — verify-before-you-rely-on-this

Citations tell the user *where to look*. The affordance to look is the verification path. The two are distinct.

### The three verification affordances

- **The passive "sources listed" surface.** The user can look if they want to; nothing nudges them. Appropriate for low-stakes surfaces where the output is throwaway.
- **The active "review this before you act" nudge.** A visible affordance ("Review the three flagged lines before export") that gates the next action. Appropriate for medium-stakes surfaces; must not block the user, but should be unmistakable.
- **The hard gate.** The user cannot proceed until each flagged claim has been reviewed (clicked, confirmed, or overridden with a reason). Appropriate for high-stakes surfaces — medical summaries before clinician review, legal clauses before signature, financial figures before board distribution. Compliance-adjacent.

The stakes of the surface determine the affordance level, not the model's confidence. A low-stakes summary at low confidence does not need a hard gate; a high-stakes summary at high confidence might.

### The "it's on you to check" microcopy

The microcopy around verification is itself a trust surface. Two patterns worth distinguishing:

- **Deflective:** "AI can make mistakes. Check important info." — common in chat surfaces; low-cost to the product, low-friction to the user, low-information.
- **Specific:** "Three figures below are extracted by AI. Click to open the source paragraph before quoting." — specific to the output, points to what to verify, carries an action.

The specific form is work-in-progress to author per surface, but is dramatically more useful. The deflective form is fine as a generic footer; it should not be the *only* thing between the user and a trust-adjacent action.

## Recovery UX — undo, regenerate, retry

When the user catches a model error, the recovery affordances determine whether the moment is a minor correction or a product-level trust break.

- **Undo.** Removes the applied output. The affordance a user reaches for when they notice the model did something wrong *after* they accepted it. Must be reachable with [⌘Z / Ctrl+Z](https://www.w3.org/WAI/ARIA/apg/) and must actually reverse all the side effects (file write, message send, calendar event create). An undo that only reverses *some* side effects is worse than no undo because the mental model is broken.
- **Regenerate.** Re-runs the same prompt. Appropriate when the user believes the model can do better on a retry without additional input. Should be visually quiet, placed near the output, and should *preserve* the previous output so the user can compare. A regenerate that overwrites blind erases the user's basis for judgement.
- **Retry with correction.** Re-runs with a specific user correction injected. "You said X, but the source says Y — try again." This is the common-case correction loop: the user noticed something specific, says so, the model incorporates. Design the correction composer so it supports a short targeted edit, not just "rewrite."
- **Edit in-place.** The user corrects the output themselves rather than asking the model to. Important because for many corrections the model will not do better; the human is the ground truth. Edit-in-place should be cheap (direct text edit, no modal) and should feed back to the correction loop ("you changed Y to Z — want me to remember this pattern?").

The ordering of these affordances on the surface matters. A surface where "Regenerate" is primary and "Edit in-place" is buried trains users to re-roll the dice instead of fixing the thing, which wastes tokens, wastes time, and often produces a new wrong output. A surface where "Edit" is primary and "Regenerate" is secondary respects the user's own expertise.

## Across time — correction loops that don't surprise

The valuable part of a correction is the *learning* — the next turn is better because the user corrected the previous one. This is the surface [HAX G13 ("learn from user behaviour")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) and [G15 ("encourage granular feedback")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) govern. The failure mode is a system that silently changes its behaviour based on past corrections, so the user cannot predict what the system will do on a new input — a direct violation of HAX G14 ("update and adapt cautiously") and G18 ("notify users about changes").

The two design moves:

- **Make the correction legible.** When the user corrects an output, the UI should acknowledge what was corrected and what, if anything, will change. "Noted — I'll call that company 'Acme' not 'ACME' from now on" is a legible correction. A silent model update is not.
- **Scope the learning.** Was this correction for *this project*, *this user*, *this team*, or *everyone*? A correction that applies in the wrong scope surprises other users. The surface has to make the scope selectable (or at least visible), typically defaulting to the narrowest useful scope (this project / this chat) and requiring an explicit lift to broaden it.

The anti-pattern is an opaque personalisation layer where the same prompt produces different outputs across sessions without a surfaced reason. This degrades the user's mental model (PAIR's Mental Models chapter) and is a hard-to-debug source of apparent hallucination — the user remembers an earlier correct output, sees a later wrong one, and does not know whether the model got worse or the personalisation drifted.

## A worked flow — citation plus verify plus correct, end-to-end

Imagine a compliance-review surface that extracts regulatory citations from a long document and summarises them for the user.

1. **Before the output.** The user picks the regulatory corpus (chip filter: *EU GDPR, CCPA, HIPAA*). The freshness line reads "indexed through 2024-10-01."
2. **At the output.** Each extracted citation shows the regulatory source, the paragraph number, and a small *quoted directly* vs. *paraphrased* chip. The three citations whose retrieval score is below threshold carry a dashed-border chip and a "review before quoting" line.
3. **Verify path.** Clicking a citation opens the source document scrolled to the paragraph with the relevant span highlighted. The export button is disabled until each dashed-border citation has been acknowledged (hard gate, because export leaves the product).
4. **Recovery.** If the user notices a mis-mapping, they can *edit in-place* to correct the citation, *regenerate* to re-run on the source, or *retry with correction* ("the figure you cited is in paragraph 12, not 14"). Undo is always available via ⌘Z and reverses the edit cleanly.
5. **Learning.** The correction asks "apply to this project only / your account / your team" and defaults to "this project." A later turn in the same project references the corrected mapping; a new project does not inherit it silently.

Every element is grounded in a referenceable guideline: scope & freshness from HAX G1; citation from PAIR attribution patterns; dashed-border chip from chapter 02's confidence-display decisions; hard-gate export from the verification-affordance ladder above; correction legibility from HAX G14 / G15 / G18; scope-selection from the "surface the personalisation" move above.

## What NOT to carry at this chapter's altitude

- **The loading / streaming UX that runs *during* generation** — chapter 04. Citation UX is after-the-token; streaming UX is during-the-token.
- **Refusal wording and safe-completion UX** — chapter 05. A refusal is "I will not answer"; a hallucination is "I did answer, incorrectly."
- **Disclosure / labelling / provenance at the artefact level** (AI-generated label, C2PA badge) — chapter 06. Citation is *at claim* provenance; disclosure is *at artefact* provenance.
- **Agentic tool-call correction loops** — [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/). Correction loops where the "action" was a tool call rather than a text output live in the agent-UX module.

## Summary

- **Hallucination is a design constraint, not a bug.** Design the surface for when (not if) the model is confidently wrong.
- **The loop has four phases:** before (grounding and scope), at (citation UX), after (verify affordances), across time (correction learning). Each phase has its own design moves.
- **Citation UX** has four main patterns (inline footnote, hover-expand, side-panel, per-claim provenance). Good citations point to the specific span, disclose retrieval shape, fail gracefully, and travel with copy. Bad citations are fabricated, generic, or reference the model itself.
- **Verify affordances** climb three rungs (passive, active, hard gate). The stakes of the surface determine which rung, not the model's confidence.
- **Recovery UX** has four patterns (undo, regenerate, retry-with-correction, edit-in-place). Order them so edit-in-place is primary when the user is the ground truth, not regenerate.
- **Correction loops** must be legible (acknowledge the correction) and scoped (default narrow, require explicit lift). Silent personalisation drift is a worse-than-hallucination trust break.
- **Grounded in HAX G9/G10/G11/G13/G14/G15/G18, PAIR explainability + attribution + graceful-failure patterns, IBM accountability.**

[Chapter 04](04-streaming-cancel-and-motion-signature.md) covers the surface *during* generation — token-latency, skeleton states, cancel semantics, partial-output readability, and the motion signature that marks the product's AI character.
