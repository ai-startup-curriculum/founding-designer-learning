# Confidence Display UX — Showing, Hiding, and Calibrating

## Why this chapter

Every model produces an output and, implicitly, a confidence in that output. The designer's question is not *does the model have confidence?* — it does — but *should the user see it, in what form, and when?* Getting this wrong has a specific failure mode: a user who trusts a confidently wrong answer because the UI asserted confidence it had no basis for. The opposite failure — hedging on every output until the surface is useless — is also real.

This chapter distinguishes **model confidence** (a probability-like score the model or system produces) from **displayed confidence** (what the UI communicates to the user) and treats displayed confidence as its own design surface. It grounds the decisions in [HAX Guideline 2 ("make clear how well the system can do what it can do") and Guideline 11 ("make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), in [Google PAIR's Mental Models and Explainability + Trust chapters](https://pair.withgoogle.com/guidebook), and in [IBM Design for AI's explainability principle](https://www.ibm.com/design/ai/).

The chapter answers four decisions: should you show confidence at all; if yes, in what form; how do affordances differ between high and low confidence; and what are the specific moments you deliberately hide confidence because showing it would mislead.

## What "confidence" is — and the calibration problem

Model confidence is not a single thing. Depending on the model and the task, it can be any of:

- **Token-level log-probabilities** — the per-token probability the model assigned while generating. Can be reduced to a sequence-level score but noisy for user-facing use.
- **Self-reported confidence** — asking the model "how confident are you, 0–100?" and parsing the answer. The *numbers are not calibrated* in the statistical sense; a model that says "90% confident" is not correct 90% of the time, and may be more or less overconfident than that.
- **Verifier / critic score** — a second model (or the same model in a separate call) scoring the first model's output. More expensive but more useful for user-facing confidence.
- **Retrieval score** — for RAG systems, how well the retrieved source matches the query. Not confidence in the generated text; confidence in the *retrieval*. Easy to confuse.
- **Ensemble agreement** — running the same query N times and reporting the inter-run agreement. Good signal when it is consistent; expensive.

The **calibration** question — does the displayed number match the empirical frequency of being right? — is a central one. A system that says "90% confident" should be right 90% of the time on outputs it so labels; one that says "90%" and is right 60% of the time is **overconfident** and will burn user trust, while "90%" and right 99% of the time is **underconfident** and leaves user value on the table. Calibration can be measured and reported ([the Expected Calibration Error (ECE)](https://arxiv.org/abs/1706.04599) is the standard metric), and the decision of *whether* to surface confidence should be contingent on calibration quality — not on whether the model emits a number.

The practical consequence for a designer: **do not display a number you cannot defend.** If the team has not measured calibration on the task the surface is for, either defer the confidence display, display it as a categorical band (high / low) rather than a number, or get the measurement done before the surface ships.

## The four decisions

### Decision 1 — should you show confidence at all?

Default to *no*. Showing confidence is useful only when all of the following are true:

- **The output has verifiable ground truth.** A fact extraction, a classification, a retrieval match — all have ground truth and confidence can be checked. A creative generation ("write a product description") has no ground truth and confidence is not well-defined; do not display it.
- **The user will act differently based on the confidence.** If the user will click "accept" regardless of the number, the number is ornament. Confidence belongs on surfaces where a user *gates* their action on it — e.g., *review this flagged line, accept this unflagged one*.
- **Calibration has been measured or can be defended.** If the number is uncalibrated, the display misleads even when it is technically accurate.
- **The user is able to interpret probability-like information.** A consumer surface aimed at a lay audience is a harder context than an expert surface aimed at radiologists; the latter has a working intuition for probabilistic output.

HAX Guideline 2 ("make clear how well the system can do what it can do") is often interpreted as "show a confidence number." It does not say that. It says make clear how well the system can do the task — which may be, *at onboarding*, "this model is right about 85% of the time on standard contract clauses; always review flagged clauses before signing." A calibration statement at onboarding is often a better implementation of G2 than a per-output number.

### Decision 2 — if yes, in what form?

The common forms, in rough order of specificity:

- **Binary flag — "verified" / "needs review."** Collapses confidence into a two-state affordance. Easiest to defend because it requires only a decent threshold, not a calibration curve. Example: the "verified source" badge in an enterprise-search surface.
- **Categorical band — "high / medium / low" or "confident / likely / uncertain."** Three or four bands backed by threshold ranges. Good for expert users; still defensible with minimal calibration. Example: three-tier colour-coded citation scores.
- **Visual hedging — pill colour, icon, typography weight.** Encodes confidence into the affordance itself without any explicit number. A yellow underline under a quoted figure that is model-extracted; a solid vs. dashed border on a model suggestion; a muted vs. saturated colour on a tag. Compatible with [Material Design 3's state layers](https://m3.material.io/foundations/interaction/states/overview).
- **Natural-language hedging — "likely," "probably," "I'm not sure, but…".** The output itself carries the confidence rather than a separate UI element. Good for conversational surfaces; risky if the model's hedging is itself miscalibrated.
- **Numeric score (0–100, 0.00–1.00, star rating).** The most specific; the most dangerous. Only defensible with measured calibration.

A rule of thumb from the HAX workshop materials: *prefer the most-collapsed form that still supports the user's decision.* A binary flag that triages correctly is better than a precise score the user cannot interpret.

### Decision 3 — how affordances differ between high and low confidence

High and low confidence should not merely *look* different — they should *afford* different actions. A high-confidence output should afford the natural next step (accept, continue, insert) with a clear primary button. A low-confidence output should afford the review/verify step as primary and make the accept-anyway path quieter but available.

Concrete differences on a single component (an AI-suggested completion):

| Affordance             | High confidence                                       | Low confidence                                          |
|------------------------|-------------------------------------------------------|---------------------------------------------------------|
| Primary action         | Insert / Accept                                        | Review / Verify / Edit                                 |
| Secondary action       | Reject (muted)                                         | Insert anyway (muted)                                  |
| Visual weight          | Full saturation, solid border, typographic parity     | Reduced saturation, dashed border, slight italic       |
| Microcopy              | "Ready to insert"                                      | "Review before using — I'm not sure about <cite>"     |
| Keyboard default       | Tab to insert                                          | Tab moves focus to review link, not to insert          |
| Source / citation      | Collapsed (expand on demand)                            | Expanded by default                                   |

The invariants: the destructive-or-trust-adjacent path (insert without review) should always be reachable, but should require *deliberate* effort at low confidence and be the *default* at high confidence. This mirrors the "confirmation dialogs for destructive actions" pattern from [NN/g](https://www.nngroup.com/articles/confirmation-dialog/) but applies it to *epistemic* trust rather than data destruction.

A second invariant: the two states should not be a linear slider across saturation or opacity alone. Users read a low-saturation element as *disabled*, not as *low-confidence*; disabled means "cannot do this" which is wrong. Use a second visual channel (an icon, an outline style, a microcopy hedge) so the state is not confused with disabled. This is a direct application of Don Norman's signifier discipline from [mod-103 chapter 03](../mod-103-zero-to-one-product-design/03-affordances-signifiers-and-modern-saas-patterns.md).

### Decision 4 — when to hide confidence

Deliberate non-display is a design decision, not a default. Hide confidence when:

- **The task has no ground truth** (creative generation, open-ended advice, brainstorm). There is nothing to be confident *about* in a way the user can check; a number here is theatre.
- **Calibration has not been measured.** Showing a confidence you cannot defend is actively worse than showing nothing. This is a specific application of HAX G18 ("notify users about changes") — if calibration has not been verified, the honest state is *we are not surfacing this signal yet*, not *we are surfacing it with no backing*.
- **The score would push the user to overrely.** A 95% confidence displayed on an output in a high-stakes domain (medical, legal, financial) can lower the user's own verification effort more than the signal warrants. PAIR's guidebook names this the *overreliance* failure mode. In high-stakes contexts, prefer a verification affordance ("review and confirm each line") over a confidence number.
- **The score would push the user to underuse.** The symmetric failure: a 60% confidence displayed on an output that is in fact reliable enough to use may cause the user to discard it. Same failure mode, opposite direction.
- **Displaying would reveal system internals that do not belong in the user's mental model.** If the number comes from a retrieval score and the user will read it as output confidence, the number lies. Either translate or hide.

A pragmatic test before shipping any confidence surface: *if the model is at the displayed level of confidence, what will the user do? What should they do? If those differ, the display is wrong.*

## The "I don't know" display — confidence's underrated cousin

Confidence display is usually treated as "between 0 and 100 how sure." The more useful axis is often the **abstention** axis: the system should sometimes refuse to answer because it is not confident enough. The surface for that is not a number; it is an *affordance* — a specific "I don't know" state the system can enter without this reading as a bug.

The three ingredients of a well-designed "I don't know" surface:

- **The explicit phrasing.** "I don't have a reliable answer for this" reads better than "no results." The former is an act of epistemic honesty; the latter reads as a failure of the UI.
- **A productive next action.** Offer a related query the system *can* answer; or route to a human (support, sales, docs); or offer to perform a slower but more reliable operation ("I can search the web and get back to you").
- **No false content.** The system does not fill the gap with speculation that reads as authoritative. This is the hallucination-adjacent failure mode covered in detail in [chapter 03](03-hallucination-citation-and-error-ux.md).

The abstention axis is closer in spirit to [HAX G7 — support efficient dismissal](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) than to the confidence guidelines; the user dismisses the "I don't know" the way they would dismiss any output they cannot use. Making the dismiss / retry / rephrase path quick is the practical measure.

## Two worked patterns

### Pattern — the inline citation confidence chip

Context: the surface quotes a figure or claim extracted from a source document. The citation is clickable, and the chip encodes confidence.

- **High confidence:** solid chip with the source name, tooltip on hover shows the exact quoted span. Primary action on the parent element is "insert as a quote."
- **Low confidence:** dashed-border chip with a caution glyph, tooltip reads "extracted figure — verify against source." Primary action on the parent element is "open source to verify." Insert-as-quote demotes to secondary.
- **Not surfaced** at all when the source retrieval score is below a published threshold; the output is suppressed with an "I don't have a reliable source for this" line.

Grounding references: PAIR patterns — *Attribution and provenance*; HAX G1 ("make clear what the system can do") and G11 ("make clear why the system did what it did"); IBM's *explainability*.

### Pattern — the model-suggested value with thresholded auto-fill

Context: the model suggests a field value (e.g., a line on an expense report) and the UI either pre-fills or prompts.

- **Above a high-confidence threshold** (typically measured on held-out data at a rate of ≤5% false acceptance for the task): the field is pre-filled with a subtle "AI-suggested" badge. The user can keep or edit; no modal interrupts flow.
- **Between the high and low thresholds:** the field is empty but accompanied by a suggestion card the user can accept with one click. The card carries a short reason ("I matched this to invoice #4411").
- **Below the low threshold:** the field is empty and no suggestion is offered. The user fills from scratch.

Grounding references: HAX G3 ("time services based on context"), G6 ("mitigate social biases"); PAIR pattern — *Thoughtful defaults*; the confidence-display decision matrix above (two thresholds collapse to three visible states).

## What NOT to carry at this chapter's altitude

- **Citation and hallucination UX in detail** — chapter 03.
- **The "model is working" loading UX, which is sometimes mistaken for confidence display** — chapter 04.
- **Refusal wording, which is sometimes mistaken for low-confidence output** — chapter 05. A refusal is "I will not do this"; a low-confidence output is "I did this but am not sure."

## Summary

- **Confidence is multiple things** (log-probs, self-reported, verifier score, retrieval score, ensemble). The designer's job is not to pick one but to decide what the user needs to act on.
- **Calibration is the gating question.** Do not display a number the team cannot defend; use a categorical band or a binary flag instead.
- **Four decisions** — show or not; what form; how affordances differ; when to hide. Default to not showing; collapse to the simplest form that supports the decision; make high-confidence and low-confidence afford different actions; hide when the display would mislead.
- **The "I don't know" surface** is often more valuable than a confidence number. Phrase explicitly, offer a next action, do not fill with speculation.
- **Grounded in HAX G1/G2/G11, PAIR explainability/attribution patterns, IBM explainability.** These are the citations the review conversation defends against.

[Chapter 03](03-hallucination-citation-and-error-ux.md) picks up where confidence leaves off: when the model is *confidently wrong*, what the surface has to do.
