# mod-104: AI-Specific UX Patterns — Confidence, Hallucination, Streaming, Safety

**Estimated effort:** 20 hours

The AI-UX layer that sits on top of the zero-to-one craft from [mod-103](../mod-103-zero-to-one-product-design/). AI surfaces behave in ways conventional SaaS surfaces do not — they stream instead of return, they are confidently wrong on a predictable fraction of outputs, they refuse, they are observed by regulators, and they produce artefacts that someone downstream needs to know came from a model. None of that is covered by Nielsen's heuristics or by the platform HIGs alone. This module is the design discipline for the AI-specific surfaces, grounded in the four industry references the field has converged on — [Google PAIR](https://pair.withgoogle.com/guidebook), [Microsoft HAX](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [Apple Intelligence HIG](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), [IBM Design for AI](https://www.ibm.com/design/ai/) — and extended with the current regulatory layer ([EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/)) and provenance standards ([C2PA](https://c2pa.org/)).

## Learning objectives

- Read Google PAIR, Microsoft HAX (18 Guidelines for Human-AI Interaction), Apple Intelligence HIG, and IBM Design for AI as the industry references that ground every AI-UX decision.
- Design confidence display — when and how to expose model confidence, how 'high confidence' vs. 'low confidence' affordances differ, when to hide confidence because it is misleading.
- Design for hallucination and model error — source-citation UX (Perplexity-style), 'verify-before-you-rely-on-this' affordances, undo / regenerate / retry patterns, correction loops that teach the model without surprising the user.
- Design streaming UX — token-latency tolerance, skeleton states, cancel semantics, partial-output readability, cost / latency communication; motion signature with Lottie / Rive / Motion One.
- Design refusal and safety surfaces — safe-completion wording, 'I can't help with that' routing, dangerous-action confirmations, consent gates for data use; coordinate with [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) (peer, level 25) on the guardrail backend.
- Design transparency and disclosure — AI-generated-content labelling, chatbot disclosure, C2PA provenance badges, EU AI Act Article 50 compliance.
- Defer frontier-model-specific UX research depth to [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) (level 40) and the AI-labs' published research.

## Chapters

1. [Chapter 01 — The Four Industry References](01-pair-hax-apple-ibm-grounding.md). Google PAIR, Microsoft HAX, Apple Intelligence HIG, IBM Design for AI — what each is for, where each is strongest, how to triangulate across them rather than cherry-pick. The working order (IBM at brief stage → PAIR at patterns → HAX at heuristic audit → Apple HIG at platform grounding). Supplementary references (Anthropic, OpenAI, NN/g AI topic) worth knowing but not core.
2. [Chapter 02 — Confidence Display UX](02-confidence-display-ux.md). What model confidence is (five signals: log-probs, self-report, verifier, retrieval, ensemble) and the calibration question. The four decisions — show or not; what form (binary flag → categorical band → visual hedging → natural-language hedging → numeric score); how high- and low-confidence affordances differ; when to hide. The underrated "I don't know" surface.
3. [Chapter 03 — Hallucination, Citation, and Model-Error UX](03-hallucination-citation-and-error-ux.md). The four-phase loop: *before* (grounding + scope), *at* (four citation patterns — inline footnote, hover-expand, side-panel, per-claim card), *after* (the verify-affordance ladder — passive, active, hard gate), *across time* (correction loops that are legible and scoped). Recovery UX — undo, regenerate, retry-with-correction, edit-in-place.
4. [Chapter 04 — Streaming, Cancel, and Motion Signature](04-streaming-cancel-and-motion-signature.md). Latency bands extending Nielsen's thresholds for AI (TTFT ≤1 s / 1–3 s / 3–10 s / >10 s). Skeleton, shimmer, and named-step placeholders. Partial-output readability (Markdown mid-stream, scroll anchoring, code blocks, non-text artefacts). The six-state streaming state machine. Cancel semantics. Cost communication. Motion signature with Lottie / Rive / Motion One. Reduced-motion accessibility.
5. [Chapter 05 — Refusal, Safe Completion, and Safety Surfaces](05-refusal-and-safe-completion.md). The four-move refusal template (acknowledge, reason, alternative, dismissal). Three failure modes (scolding, opaque, over-cautious). Safe completion — refuse only the dangerous part, label what was dropped. Routing (rephrase / alternative tool / docs / human). Dangerous-action confirmations. Consent gates. Coordination with the guardrail-backend team. The jailbreak / prompt-injection surface.
6. [Chapter 06 — Transparency, Disclosure, C2PA, and EU AI Act Article 50](06-transparency-disclosure-c2pa-eu-ai-act.md). Four disclosure categories (chatbot, AI-generated content, deepfake, automated decision). EU AI Act Article 50 clause-by-clause. Chatbot disclosure patterns. In-product chip vs. exported-file label. C2PA machine-readable provenance — sign at creation, verify at display, honest unknown / failed states. Deepfake disclosure layered defence. US jurisdictional overlay. The voice of disclosure.

## Exercises

1. [Exercise 01 — PAIR + HAX Heuristic Audit of One AI Product](exercises/exercise-01-pair-hax-heuristic-audit-of-one-ai-product.md). Run a triangulated AI-UX heuristic audit of one live product against HAX and PAIR; produce a 15+ findings table and a triangulation log. ~3 hours.
2. [Exercise 02 — Confidence Display Pattern Library](exercises/exercise-02-confidence-display-pattern-library.md). Produce a five-pattern confidence-display library plus three anti-patterns for one AI surface; include an adoption note for engineering. ~3 hours.
3. [Exercise 03 — Hallucination and Citation UX](exercises/exercise-03-hallucination-and-citation-ux.md). Design the end-to-end citation + verify + recovery flow for one surface; produce hi-fi mockups across all four phases and a full state-coverage checklist. ~4 hours.
4. [Exercise 04 — Streaming, Skeleton, and Cancel UX](exercises/exercise-04-streaming-skeleton-and-cancel-ux.md). Design the six-state streaming state machine for one surface; produce a working motion signature (Lottie / Rive / Motion One) and a one-page latency / cost policy. ~3 hours.
5. [Exercise 05 — Refusal and Safe-Completion Surface](exercises/exercise-05-refusal-and-safe-completion-surface.md). Produce a refusal taxonomy with 8+ reason codes mapped to design treatments; write three refusals, a safe completion, three dangerous-action confirmations, one consent gate, and an appeal path. ~2 hours.
6. [Exercise 06 — EU AI Act Article 50 and C2PA Disclosure](exercises/exercise-06-eu-ai-act-article-50-and-c2pa-disclosure.md). Design the outward-facing disclosure stack for one product, mapped clause-by-clause to Article 50; produce a C2PA provenance design and a one-page compliance memo. ~3 hours.

## Resources

- [`resources.md`](resources.md) — curated primary and authoritative references grouped by chapter.
- [`labs/`](labs/) — long-form labs (currently none for this module).
- [`quizzes/`](quizzes/) — knowledge checks (currently none for this module).

## Prerequisites

See the track-level [PREREQUISITES.md](../../PREREQUISITES.md). This module assumes you have completed [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) (the Founding Designer role and the AI-startup operating cadence), [mod-102](../mod-102-discovery-and-small-n-research/) (the discovery evidence that grounds AI-UX decisions in user behaviour), and [mod-103](../mod-103-zero-to-one-product-design/) (the zero-to-one surface craft this module layers onto), or have equivalent working familiarity.

## Next module

After mod-104, proceed to [`mod-105-agent-interaction-and-tool-calling-ux`](../mod-105-agent-interaction-and-tool-calling-ux/) — the AI-UX surface where the model *acts* (calls tools, modifies state, runs multi-step plans) rather than just *responds*. The confidence / hallucination / streaming / refusal / disclosure surfaces from this module all extend into the agent case; mod-105 is the dedicated treatment.
