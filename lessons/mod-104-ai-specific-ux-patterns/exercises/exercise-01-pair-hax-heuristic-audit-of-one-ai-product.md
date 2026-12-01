# exercise-01: PAIR + HAX Heuristic Audit of One AI Product

**Estimated effort:** 3 hours

## Objective

Run a triangulated AI-UX heuristic audit of one live AI product against the two primary heuristic / pattern references from [chapter 01](../01-pair-hax-apple-ibm-grounding.md): the [Microsoft HAX 18 Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) and the [Google PAIR Patterns library](https://pair.withgoogle.com/guidebook/patterns). Produce a findings table that is defensible against a product-review audience (CEO, head of engineering) and that makes the module's "triangulate across references, don't cherry-pick" discipline visible in the output.

The audit is the equivalent of [mod-103 chapter 02](../../mod-103-zero-to-one-product-design/02-nielsen-heuristics-regrounded-on-ai-saas.md)'s Nielsen heuristic evaluation, applied to the AI-specific layer.

## Prerequisites

- Read [chapter 01 — The Four Industry References](../01-pair-hax-apple-ibm-grounding.md) of this module.
- Read the [HAX 18 Guidelines](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) in full; keep the one-line summary for each guideline at hand.
- Scan the [PAIR Patterns library](https://pair.withgoogle.com/guidebook/patterns) and bookmark the patterns you expect to use (Attribution, Partial Explanation, Thoughtful Defaults, Graceful Failure, etc.).
- Familiarise with the [NN/g heuristic-evaluation method](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/) and [severity scale](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/). The method translates directly; only the heuristics change.

## Product selection

Pick one AI product you can access and use for at least 30 minutes:

- Either a consumer AI product ([Perplexity](https://www.perplexity.ai/), [ChatGPT](https://chat.openai.com/), [Claude](https://claude.ai/), [NotebookLM](https://notebooklm.google/), [Gemini](https://gemini.google.com/)) or an embedded AI feature (GitHub Copilot in VS Code, Notion AI, Google Docs AI).
- Pick one you have *not* used heavily. Fresh eyes produce more findings.
- Limit scope to one surface — one tab, one feature. "Audit all of Claude" is out of scope; "Audit Claude's citation feature in Projects" or "Audit Perplexity's search → answer flow" is in scope.

## Problem statement

Produce a **findings table** of at least **15 findings**, each tied to a specific HAX guideline *or* PAIR pattern *or both*, with severity, a verbatim UI quote / screenshot reference, and a recommended design move. Then produce a **triangulation log** that shows where HAX and PAIR agreed, where they diverged, and where one surfaced a finding the other missed. The point of the exercise is practising the triangulation discipline, not finding the most problems.

## Requirements

### The two-pass audit

Run the audit in two passes:

- **Pass 1 — free exploration (~30 min).** Use the product for its intended purpose. Try the happy path, the empty state, the long-wait state, an edge case, a request you expect it to refuse. Take screenshots. Do not consult the reference list yet.
- **Pass 2 — structured audit (~90 min).** Walk the 18 HAX guidelines one by one, then walk the PAIR patterns for each state. For each, decide: *met*, *partially met*, *unmet with reason*, or *unmet (defer)*. Record the specific UI element you were looking at.

The two-pass method is from NN/g's canonical heuristic evaluation and holds here. Pass 1 makes sure findings are grounded in real product behaviour, not reference text; pass 2 makes sure the audit is systematic.

### The findings table

Produce a table with these columns:

| # | Guideline / Pattern | Status | Severity (0–4) | UI location | Observation | Recommended move |
|---|---------------------|--------|----------------|-------------|-------------|------------------|

- **Guideline / Pattern** — HAX guideline number *and name* (e.g., "G2: Make clear how well the system can do what it can do"), or PAIR pattern name (e.g., "Attribution and provenance"), or both when both apply.
- **Severity (0–4)** — use [NN/g's severity scale](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/): 0 no issue, 1 cosmetic, 2 minor, 3 major, 4 catastrophic.
- **UI location** — specific screen / component and screenshot reference.
- **Observation** — what you saw. One or two sentences. Factual, not interpretive.
- **Recommended move** — what you would do. One or two sentences. Specific enough to prototype.

Target: at least 15 findings, at least 5 of which are severity 3+, and at least 5 of which cite *both* HAX and PAIR for the same finding (the triangulation requirement).

### The triangulation log

Below the findings table, write a short log (1–2 pages) that answers:

- **Where did HAX and PAIR agree?** Pick two findings where both references independently produced the same observation. What did having both references change about your confidence in the finding?
- **Where did they diverge?** Pick one finding where HAX flagged it but PAIR did not, or vice versa. Which reference caught the issue, and why do you think the other missed it?
- **Where did one reference miss a real issue entirely?** Name one finding you noted in pass 1 that neither reference surfaced in pass 2. What is the issue, and what reference (in or out of the four from chapter 01) *would* have caught it?
- **What would Apple HIG or IBM have added if applied?** One paragraph. Not a full audit — just the sanity check that the two chapter-01 references not used in this audit would have added something.

### The one-page product memo

Package the findings table and triangulation log into a one-page memo addressed to the product's design team (hypothetical; you are not sending it). The memo should:

- Lead with the three highest-severity findings.
- Reference the triangulation log as the audit methodology.
- Be readable in under 5 minutes by a product lead who was not in the review.

The memo format is the deliverable you would produce in a real founding-designer review; the findings table and log are the working artefacts.

## Starter guidance

- **Resist "this is bad design" interpretations.** A missing confidence display may be deliberate (chapter 02's "when to hide" decision); a defensive refusal (chapter 05) may reflect a well-tuned safety layer. Record what you observed; recommend a move; don't moralise.
- **The HAX guidelines are not equally weighted.** G1, G2, G7, G11 are heavy on most surfaces; G12–G18 (over-time behaviour) may be hard to evaluate in a 30-minute session. Note what you could not evaluate rather than skipping.
- **PAIR patterns are more open-ended than HAX guidelines.** Some patterns ("Thoughtful Defaults") show up as one UI element; others ("Explainability + Trust") show up across the whole surface. Both are valid finding altitudes.
- **Take screenshots as you go.** The memo is dramatically more credible when you can show the UI element the finding references. A labelled screenshot per severity-3+ finding is a minimum.
- **Compare with a peer if possible.** Pair with someone who audited the same product (or a different one) and look for where your observations agree. Independent-agreement audits produce the most-trusted findings.

## Acceptance criteria

The deliverable is complete when:

- The findings table has at least 15 findings, each with every column filled.
- At least 5 findings are severity 3 or 4.
- At least 5 findings cite both a HAX guideline *and* a PAIR pattern.
- The triangulation log has all four sections (agreement, divergence, missed, Apple/IBM sanity check).
- The one-page memo leads with the three highest-severity findings and can be read in under 5 minutes.
- A reader who did not run the audit can tell, from the memo alone, which surface was audited, what the top issues are, and what the recommended moves would be.

## Stretch goals

- **Compare two competitors.** Run the same audit on a second AI product in the same category and produce a comparative memo. The exercise doubles in effort; the triangulation quality is noticeably higher because you have a baseline.
- **Run the findings through Apple HIG and IBM Design for AI.** Take the top five findings and show how the Apple HIG Machine Intelligence page and the IBM accountability / explainability principles frame them. Produces a "four-reference" findings version — the ideal end state the triangulation discipline points at.
- **Author a design brief** addressing the top three findings, formatted as the [mod-102 chapter 06](../../mod-102-discovery-and-small-n-research/06-evidence-to-decision-handoff.md) design-brief pattern. The brief is downstream of the audit; producing it closes the loop from audit → recommendation → decision artefact.
- **Produce a public write-up.** Audit a public product (nothing proprietary), anonymise appropriately, and publish as a case study. Portfolio-quality artefact.
