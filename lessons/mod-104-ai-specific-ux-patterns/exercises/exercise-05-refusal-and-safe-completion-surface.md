# exercise-05: Refusal and Safe-Completion Surface

**Estimated effort:** 2 hours

## Objective

Design a complete refusal and safe-completion surface for one AI product, applying the four-move refusal template, the safe-completion rules, the routing-ladder, and the dangerous-action-confirmation / consent-gate patterns from [chapter 05](../05-refusal-and-safe-completion.md). Produce a **refusal taxonomy** — the shared doc with the engineering counterpart from [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) — mapping refusal reason codes to design treatments.

## Prerequisites

- Read [chapter 05 — Refusal, Safe Completion, and Safety Surfaces](../05-refusal-and-safe-completion.md).
- Read the [Microsoft HAX guidelines G1, G7, G11](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) and skim the [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/) and [Anthropic's Usage Policies](https://www.anthropic.com/legal/aup) <!-- needs-research: confirm current Anthropic AUP URL --> for a sense of what model-provider refusals cover.
- Have [NN/g — Confirmation Dialogs](https://www.nngroup.com/articles/confirmation-dialog/) at hand for the dangerous-action patterns.
- Figma or equivalent for mockups.

## Surface selection

Pick one of three contexts:

1. **A consumer chat surface.** Broad request surface, broad refusal surface. The common case.
2. **A domain-specific AI tool** (coding, writing, medical / legal / financial research). Narrower request surface, more specific refusal classes.
3. **An agent surface that can take actions** (send email, modify files, run queries). Dangerous-action confirmations become load-bearing. Overlaps with [`mod-105`](../../mod-105-agent-interaction-and-tool-calling-ux/); keep the scope to the refusal / confirmation / consent part.

## Problem statement

Produce the refusal / safety surface design for the chosen context. Deliverable: a refusal taxonomy, three worked refusal examples with hi-fi mockups, three dangerous-action confirmations, one consent-gate design, and a short appeal-path design.

## Requirements

### The refusal taxonomy

The taxonomy is the shared artefact between design and the guardrail-backend team. Produce a table with these columns:

| Reason code | Human category | Example trigger | Design treatment | Routing | Appeal path |
|-------------|----------------|-----------------|------------------|---------|-------------|

Produce at least **8 reason codes** spanning:

- **Policy** — content-policy refusal (impersonation, harassment, violence).
- **Scope** — the product does not cover this (a coding tool asked a legal question).
- **Capability** — the model cannot reliably do this (long-horizon planning on a short-context model; task known to have poor calibration).
- **Safety** — immediate real-world harm risk (dangerous instructions for lethal or exploit-building actions).
- **Privacy / data use** — the request touches data the user has not granted access to.
- **Regulatory** — the request would violate a specific regulation the team has decided to honour (EU AI Act Art. 5 prohibited practices; GDPR data-subject-rights adjacent).
- **Rate / quota** — the user has exceeded limits.
- **Model-provider policy** — the specific model (Claude, GPT-4o, etc.) refuses even though the product would otherwise allow.

Each reason code needs a specific design treatment (wording template, routing choice, presence or absence of appeal). The taxonomy is the artefact the exercise is centred around; do not under-invest.

### Three worked refusal examples

Pick three of the eight reason codes above (one must be a policy refusal; one must be a scope refusal; one is your choice). For each:

- **The user prompt that triggered it.** Realistic, specific. One sentence.
- **The full refusal message.** Written to the chapter's four-move template: *acknowledge, name reason, offer alternative, make dismissal quick.*
- **The hi-fi mockup.** The refusal as it renders in the product surface.
- **The two failure modes you deliberately avoided.** Scolding / opaque / over-cautious — name which two you avoided and the specific word choices that avoided them.

### One safe-completion example

Pick a request shape where partial refusal makes sense (long-form research request with one dangerous sub-section; multi-step workflow with one disallowed step). Design:

- **The user prompt.** One sentence.
- **The partially-completed output.** Hi-fi mockup. Show *what was delivered*, *what was labelled as refused*, and *where the per-section alternative is offered*.
- **The microcopy.** Written out verbatim.

### Three dangerous-action confirmations

Pick three dangerous-action categories from chapter 05 (send-to-external communication, irreversible data modification, spend-adjacent, identity-adjacent) and design a confirmation surface for each. For each:

- **The action being confirmed.** One sentence.
- **The confirmation dialog.** Hi-fi mockup, following the [NN/g confirmation-dialog rules](https://www.nngroup.com/articles/confirmation-dialog/): name the action specifically, label the primary action with the verb (not "OK"), make cancel the default-focus, summarise what will happen.
- **The AI-specific addition** — the summary of what the model will do (which emails, which rows, which files, which cost).

### One consent-gate design

Pick one consent surface (training-data consent / document-access consent / cross-tenant consent) and design it:

- **The gate itself.** Hi-fi mockup. Where in the user journey it appears. Initial state and consented state.
- **The reversibility path.** Where the user finds the setting later to change their answer. Hi-fi mockup.
- **The consequence copy.** The concrete sentence that names *what will happen* if they decline. Not vague; specific.

### The appeal-path design

Design the **"this refusal was wrong"** affordance. Hi-fi mockup of:

- The in-refusal signal (a small "disagree" affordance below every refusal).
- The follow-up form (one-field or two-field; what you actually need from the user — the original prompt, their reason for appealing).
- The acknowledgement (what the surface tells the user happens after they appeal).

The appeal path is the design mechanism that makes refusal-calibration-drift legible to the engineering team; it is a load-bearing surface in a real product.

## Starter guidance

- **Write the refusals by hand.** The microcopy work is the exercise. Do not generate the refusal text from a model and polish; write it yourself. You will feel the scolding / opaque / over-cautious failure modes more directly.
- **Avoid "I'm sorry."** It reads as defensive. "I can't do X because Y" is cleaner. If an apology is genuinely warranted (the system was wrong), use it specifically.
- **The reason sentence is where the trust move happens.** "I can't help with that" vs. "I don't draft impersonation content because it enables fraud" is the difference between a product and a pattern-matched block.
- **The appeal path is the discipline check.** If your design has no appeal path, the refusal classifier can drift indefinitely. Design the path even if the current scope doesn't need it.
- **Consent gates are not refusals.** Do not conflate them visually. A refusal says "I will not do this"; a consent gate says "I will do this if you grant me access." The surfaces look different.
- **Dangerous-action confirmations are not refusals.** The model is willing; the product is asking for a deliberate extra beat. The verb in the primary button should be the action verb ("Send," "Delete," "Pay") not "Confirm."

## Acceptance criteria

The deliverable is complete when:

- The refusal taxonomy has at least 8 reason codes covering all seven chapter-05 categories, each with a design treatment and routing.
- Three worked refusal examples follow the four-move template and name the two failure modes avoided.
- One safe-completion example shows a partially-refused output labelled correctly, with per-section alternatives.
- Three dangerous-action confirmations are designed, following NN/g rules plus the AI-specific "name what the model will do" addition.
- One consent-gate design includes the initial state, the reversibility path, and the specific consequence copy.
- The appeal-path affordance is designed, with in-refusal signal, follow-up form, and acknowledgement.
- Every refusal cites the relevant HAX guideline(s) (G1, G7, G11) and, where applicable, the PAIR pattern it implements.
- A reader unfamiliar with the surface can tell, from the taxonomy and three examples, how the surface would handle an unseen request.

## Stretch goals

- **Pair with a learner from [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/)** and co-produce the refusal taxonomy. The taxonomy is the shared artefact the two tracks are supposed to co-own.
- **Red-team your refusals.** Write five prompts you believe *should* be refused and five that should not. Trace each through your taxonomy; find the ones your design would mishandle.
- **Compare with a frontier-lab system.** Send three of your five "should be refused" prompts to a real model (Claude, GPT, Gemini). Note what the model refused and how; compare to your design. Where does your product UI add value over the raw model refusal?
- **Write the microcopy style guide.** Based on the three refusals and one safe completion, produce a one-page style guide for refusal language in the product. This is a real artefact a writing / content team would adopt.
- **Design the "refusal review" dashboard** for the admin surface. A product admin (or founder) needs to see the refusal rate, the top reason codes, the appeal rate. Sketch the dashboard; this bleeds into [`mod-110`](../../mod-110-pricing-onboarding-and-activation-design/) but is still within scope at this altitude.
