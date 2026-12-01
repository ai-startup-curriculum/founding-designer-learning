# The Four Industry References — PAIR, HAX, Apple Intelligence HIG, IBM Design for AI

## Why this chapter

An AI product surface fails in ways a conventional SaaS surface does not. The system is non-deterministic, so the user cannot develop a stable mental model from one session; it is confidently wrong on a predictable percentage of outputs; it streams instead of returning; it refuses, and the refusal is itself a design surface; it is observed by regulators; and it produces artefacts the user will show to someone else, who needs to know they came from a model. None of this is covered by Nielsen's ten heuristics or by Apple HIG and Material Design 3 in isolation, because those references were written for deterministic interfaces.

The industry response, over roughly 2017–2024, converged on four primary references that every Founding Designer working on an AI surface should have read whole, not just excerpted: **Google PAIR (People + AI Research)**, **Microsoft HAX (Human-AI eXperience) — specifically the 18 Guidelines for Human-AI Interaction**, **Apple's Human Interface Guidelines for Machine Intelligence (Apple Intelligence HIG)**, and **IBM Design for AI**. Together they form the equivalent of "the heuristics for AI UX." No single one is sufficient; each has a distinct angle, and the triangulation is what makes them useful.

This chapter is the orientation to those four references. It names what each one is for, when to reach for which, and how to use them together on a concrete surface. Subsequent chapters in this module are specific applications of this grounding to confidence, hallucination, streaming, refusal, and disclosure. If you only have time to read one chapter in the module before your next design review, read this one — it will let you *cite* your design decisions rather than invent them.

## What the four references are

### 1. Google PAIR — People + AI Guidebook

[The People + AI Guidebook](https://pair.withgoogle.com/guidebook) is Google's PAIR team's long-form reference for designing human-AI products. It is organised into **chapters** (User Needs + Defining Success; Data Collection + Evaluation; Mental Models; Explainability + Trust; Feedback + Control; Errors + Graceful Failure) and a cross-cutting [Patterns library](https://pair.withgoogle.com/guidebook/patterns) that gives concrete UX patterns for each chapter. The guidebook is written for designers and product managers rather than researchers, and its vocabulary — *mental model*, *explainability*, *graceful failure*, *feedback loop* — is the vocabulary that has since diffused across the field.

What PAIR is best for:

- **Deciding whether to use AI at all for a given feature.** The "User Needs" chapter frames the question — *is AI the right fit here?* — more carefully than any other reference.
- **Designing explainability surfaces.** PAIR's patterns on partial explanations, source attribution, and confidence are the baseline you return to when a surface needs to justify a model output to a sceptical user.
- **Designing graceful-failure states.** PAIR's errors-and-graceful-failure chapter is the reference for the state coverage work that lives in [mod-103 chapter 05](../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md) when the surface is AI-backed.

What PAIR is not for:

- **Platform-specific layout decisions** — it deliberately does not take positions on iOS vs. Material vs. web.
- **Regulatory compliance language** — the guidebook predates EU AI Act Article 50; disclosure specifics live in chapter 06 of this module, not in PAIR.

### 2. Microsoft HAX — 18 Guidelines for Human-AI Interaction

[The Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) is a design toolkit built around the **18 Guidelines for Human-AI Interaction**, originally published by Amershi et al. in [CHI 2019 (Microsoft Research)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/). The guidelines are grouped into four phases:

- **Initially (G1–G2):** make clear what the system can do and how well it can do it.
- **During interaction (G3–G6):** time services based on context; show contextually relevant information; match relevant social norms; mitigate social biases.
- **When wrong (G7–G11):** support efficient invocation, dismissal, correction; scope services when in doubt; make clear why the system did what it did.
- **Over time (G12–G18):** remember recent interactions; learn from user behavior; update and adapt cautiously; encourage granular feedback; convey the consequences of user actions; provide global controls; notify users about changes.

The HAX Toolkit itself extends the guidelines with a Design Library of pattern cards, a Playbook for running HAX workshops, and the HAX Workbook for evaluating a product against the 18 guidelines.

What HAX is best for:

- **Heuristic evaluation against a concrete checklist.** Where PAIR gives vocabulary, HAX gives you *G7: Support efficient dismissal* as an audit line item. It is the AI equivalent of Nielsen's ten heuristics.
- **Framing error UX.** G7–G11 are the most directly actionable reference for the hallucination / correction / "when wrong" surface covered in [chapter 03](03-hallucination-citation-and-error-ux.md) of this module.
- **Framing adaptation over time.** G12–G18 cover the memory / learning / global-controls surface that chapter 05 of this module (refusal and safety) and the entire agent-interaction treatment in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) ground against.

What HAX is not for:

- **Streaming and latency UX in detail** — HAX names "time services based on context" as G3 but does not give you skeleton states or cancel semantics. Chapter 04 of this module fills that gap.
- **Regulatory framing** — HAX predates most of the current AI regulation; disclosure is covered implicitly, not explicitly.

### 3. Apple Human Interface Guidelines — Machine Intelligence

[Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) is the section of Apple's platform HIG that covers Apple Intelligence surfaces, Siri and inline-intelligence patterns, Writing Tools, Image Playground, and the visual conventions Apple has standardised for AI output across its platforms. The related [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) <!-- needs-research: confirm the exact Apple HIG section titles current at authoring time; Apple has reorganised this area more than once --> page sits alongside and covers generative-model specifics.

What the Apple HIG is best for:

- **Platform-native AI surface conventions on Apple platforms.** If you are shipping on iOS, iPadOS, macOS, or visionOS, this is the baseline — motion signature, the pulsing-rainbow-gradient "thinking" affordance for Apple Intelligence, placement conventions for inline-intelligence suggestions, Writing Tools invocation.
- **Visual signature for "the model is working."** The Apple Intelligence loading signature has become a reference point that non-Apple surfaces now cite or deliberately diverge from; chapter 04 of this module names this as the "motion signature" decision.
- **Intent-based interaction language.** Apple's framing of "intents" is the cleanest statement of how a declarative-intent UX differs from a procedural one — relevant for the agent-UX work in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).

What the Apple HIG is not for:

- **Web-first surfaces.** If your MVP is a web dashboard, the Apple HIG is informative but not prescriptive; cross-reference with Material Design 3 and with Vercel / Radix / shadcn patterns.
- **Model-error UX in the abstract.** Apple treats error cases but inside the Apple ecosystem assumption; PAIR and HAX are the more general references.

### 4. IBM Design for AI

[IBM Design for AI](https://www.ibm.com/design/ai/) is IBM's framework for designing AI systems, organised around the principles of **accountability**, **value alignment**, **explainability**, **fairness**, and **user data rights**, with a Design Ethics Framework (the [Everyday Ethics for AI](https://www.ibm.com/design/ai/ethics/everyday-ethics/) <!-- needs-research: verify current IBM Design for AI page structure; IBM re-organises these resources periodically --> field guide) and applied methods for teams.

What IBM Design for AI is best for:

- **Ethics-forward framing of product decisions.** Where PAIR is user-centred and HAX is heuristic-centred, IBM is ethics-centred — it names accountability and user data rights as design concerns, not just legal concerns.
- **Enterprise / regulated-industry contexts.** IBM's audience is enterprise buyers; the framework is the easiest to defend to a compliance officer or procurement-side reviewer.
- **Transparency and explainability vocabulary.** IBM's explanation of explainability (the *why* behind a model's output vs. the *what*) is the clearest in the four references.

What IBM Design for AI is not for:

- **Component-level UX decisions.** It operates at a higher altitude than PAIR or Apple HIG and will not tell you how to lay out a citation chip.
- **Streaming / interaction micro-UX.** Framework-level, not pattern-level.

## The triangulation — how to use the four references together

The references are not substitutes. They operate at different altitudes and emphasise different concerns:

| Reference    | Altitude            | Primary concern                | Strongest for                                       |
|--------------|---------------------|--------------------------------|-----------------------------------------------------|
| **PAIR**     | Mid (patterns)      | User mental model, graceful failure | Explainability, feedback loops, error states    |
| **HAX**      | Low (heuristics)    | Interaction-level audit         | Checklist evaluation, when-wrong UX                 |
| **Apple HIG**| Low (platform)      | Platform-native conventions     | Motion signature, inline-intelligence patterns      |
| **IBM**      | High (principles)   | Ethics, accountability          | Enterprise defence, transparency vocabulary         |

A working method on a new surface — the one you will reach for in the Monday design review — is to run the surface against each reference in turn, in this order:

1. **IBM, at the brief stage.** Before any Figma file exists, name which of IBM's five principles are load-bearing on the surface. For a citation-surfacing search product, *explainability* and *accountability* are load-bearing; for a writing assistant, *user data rights* is load-bearing. This is a 20-minute activity that shapes the scope conversation.
2. **PAIR, at the patterns stage.** Once the surface shape is known, walk the PAIR patterns for each state (loading, empty, error, success) and copy the ones that fit. Do not reinvent. PAIR's patterns are vetted enough to be the default.
3. **HAX, at the heuristic-evaluation stage.** When the hi-fi mockup is ready, run it against the 18 guidelines as a numbered audit. Each guideline is either *met*, *partially met*, *unmet with reason*, or *unmet (defer)*. The output is a findings table the way the Nielsen heuristic evaluation in [mod-103 chapter 02](../mod-103-zero-to-one-product-design/02-nielsen-heuristics-regrounded-on-ai-saas.md) is.
4. **Apple HIG, at the platform-grounding stage.** If the target surface is an Apple-platform surface, run it against the Machine Intelligence section. If it is web, use Apple HIG only as a reference for motion signature decisions and leave the platform grounding to [mod-103 chapter 05](../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md).

The anti-pattern this method guards against is cherry-picking a single reference for ammunition in a design argument. "PAIR says we should cite sources, therefore we're citing sources" is a weaker defence than "HAX G11 — make clear why the system did what it did — demands provenance; PAIR's attribution patterns show four concrete shapes; here is the shape we picked and why." The triangulation produces defensible design, not just design.

## Other references worth knowing — and why they are not core

Three further references appear frequently in AI-UX writing and are worth naming so you can place them when they come up:

- **[Anthropic's Responsible Scaling Policy](https://www.anthropic.com/news/anthropic-responsible-scaling-policy)** and **[Claude's Constitution / Constitutional AI](https://www.anthropic.com/news/claudes-constitution)** <!-- needs-research: confirm exact current URLs and titles --> are published model-provider policies that touch some UX surface (refusal wording, dangerous-task dissuasion). They are useful but model-specific; defer the detailed read to [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) at level 40, as the track scope note calls out.
- **[OpenAI's model spec](https://openai.com/index/introducing-the-model-spec/)** is a published document about intended model behaviour; relevant for designers working on top of OpenAI APIs because it clarifies what the model will and will not do, which in turn shapes refusal and safety surface design.
- **[Nielsen Norman Group's AI & Machine Learning topic](https://www.nngroup.com/topic/ai-machine-learning/)** is a running catalogue of applied NN/g research on AI UX. Shorter pieces than PAIR, more applied than IBM; a useful supplement for recent findings.

These are supplementary — the four core references above are the ones a Founding Designer should be able to cite from memory in a review.

## What NOT to carry at this chapter's altitude

- **Specific confidence-display patterns** — chapter 02 of this module.
- **Specific hallucination / citation / correction patterns** — chapter 03.
- **Streaming / cancel / motion-signature patterns** — chapter 04.
- **Refusal wording and safety-surface detail** — chapter 05.
- **Disclosure / labelling / provenance detail, including EU AI Act Article 50** — chapter 06.

This chapter's scope is only the four reference bodies and how to use them together. The applications come next.

## Summary

- **Four core AI-UX references** form the industry consensus a Founding Designer should ground every AI-UX decision against: Google PAIR, Microsoft HAX, Apple Intelligence HIG, and IBM Design for AI.
- **Each operates at a different altitude** — PAIR mid (patterns), HAX low (heuristics), Apple HIG low (platform), IBM high (principles) — and no one of them is sufficient alone.
- **A working order** when applying the four: IBM at brief stage, PAIR at patterns stage, HAX at heuristic-audit stage, Apple HIG at platform-grounding stage.
- **Anti-pattern:** cherry-picking one reference as ammunition. The defensibility comes from triangulation.
- **Supplementary references** (Anthropic policies, OpenAI model spec, NN/g AI topic) are worth tracking but model- or venue-specific; defer deeper reads to [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/).

[Chapter 02](02-confidence-display-ux.md) applies this grounding to the first specific AI-UX surface: how and when to display model confidence — and when to hide it because showing it misleads.
