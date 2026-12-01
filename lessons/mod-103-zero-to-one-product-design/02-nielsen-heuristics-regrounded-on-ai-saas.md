# Nielsen's Ten Heuristics, Regrounded on AI SaaS

## Why this chapter

Jakob Nielsen's [ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) are the single most durable usability reference in the field. Published in 1994, revised with commentary several times since, they remain the first-pass check almost every usability practitioner runs against a new surface — including at NN/g's own [heuristic-evaluation research](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/). They are good enough that a Founding Designer should know them well enough to recite them under pressure, because you will frequently be the only person on the team who can apply them in real time to a Figma file the engineers are about to start building.

The heuristics were written against the UI conventions of their era (desktop GUIs, simple form-driven applications). They apply cleanly to modern SaaS; they apply *less cleanly* to AI products, because several of the heuristics encode assumptions about system behaviour that AI breaks. This chapter walks each of the ten with a two-part treatment: how it reads against a modern SaaS surface, and the delta required when the surface is an AI product.

The goal is not to replace the heuristics — they are still the right first-pass check — but to know where the plain reading of each heuristic *underfits* an AI surface, so your evaluation is correct, not just conforming.

## The ten heuristics — plain statement

Direct from Nielsen's original formulation (as currently maintained on [NN/g's site](https://www.nngroup.com/articles/ten-usability-heuristics/)):

1. **Visibility of system status.**
2. **Match between system and the real world.**
3. **User control and freedom.**
4. **Consistency and standards.**
5. **Error prevention.**
6. **Recognition rather than recall.**
7. **Flexibility and efficiency of use.**
8. **Aesthetic and minimalist design.**
9. **Help users recognise, diagnose, and recover from errors.**
10. **Help and documentation.**

The NN/g write-up for each is worth a re-read — it is short, each heuristic has an illustrating example and a small taxonomy of violations. Below, each heuristic gets a SaaS-era grounding and then the AI-era delta.

## Heuristic 1 — Visibility of system status

### SaaS grounding

A surface should at all times tell the user *what is happening right now*. In a modern SaaS surface this shows up as: progress indicators on multi-step forms, breadcrumbs on deep navigation, loading skeletons on slow components, state badges on resources ("Draft", "Published", "Archived"), and real-time collaboration cursors on shared documents. The common failure mode in SaaS is *silent async work* — a save button whose click produces no visible confirmation, a bulk operation that runs for 20 seconds with no progress indicator, a webhook queue the user cannot see.

### AI-era delta

AI products shift this heuristic on two dimensions. First, latency is often multi-second and highly variable — a model may produce the first token in 400 ms or 4 s, the full response in 2 s or 30 s. The user needs a progress signal that distinguishes "working" from "hung", and ideally a streaming surface that shows the response as it is produced. [Google PAIR's "Explainability + Trust" chapter](https://pair.withgoogle.com/guidebook/patterns) and [Microsoft HAX guideline 1 ("Make clear what the system can do")](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/) both call this out explicitly; the practical surface patterns live in [`mod-104`](../mod-104-ai-specific-ux-patterns/) on streaming and in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) on tool-call run/trace views.

Second, AI responses are probabilistic — the system status includes not just "what happened" but "how confident is the output". A visibility-of-system-status surface for an AI product should expose confidence cues in an honest form (covered in `mod-104`), and where the model took a tool-call action, the trace of that action should be visible. A surface that hides the tool call fails the modern reading of this heuristic.

## Heuristic 2 — Match between system and the real world

### SaaS grounding

The product should speak the user's language, use metaphors the target user already has, and present information in a natural, logical order. SaaS products routinely violate this by using internal-engineering vocabulary on user-facing surfaces ("workspace" where the user would say "account", "resource" where the user would say "file"), or by surfacing database-shaped data without the human framing ("You have 3 records" where the user expects "3 drafts").

### AI-era delta

The AI-era delta is subtle but consistent: the user's mental model of what AI can and cannot do is almost always wrong on the first interaction. Users who have used ChatGPT may think your product can also browse the web; users who have used Claude for creative tasks may think your product can also execute code. A real-world match for an AI surface requires the system to *shape* the user's expectation of what it can do, through copy, empty states, and example prompts, before it is asked to do something it cannot. [Microsoft HAX guideline 1](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/) is specifically on this — "make clear what the system can do" — and [Google PAIR's "Mental Models" chapter](https://pair.withgoogle.com/guidebook/patterns) treats the problem as a first-class surface design concern.

## Heuristic 3 — User control and freedom

### SaaS grounding

Users make mistakes and need clearly marked "emergency exits" to leave unwanted states without penalty — undo, redo, cancel, back. SaaS surfaces that violate this heuristic typically do so around destructive actions (delete without confirmation or undo) or around multi-step flows that silently discard user input on back-navigation. The modern baseline is a 10-second toast-based undo for any reversible destructive action and an explicit confirmation for anything irreversible.

### AI-era delta

AI products expand the set of actions that need undo / cancel in two ways. First, *in-progress generations* should always be cancellable — a user realises mid-stream that the prompt was wrong and should be able to stop the response without closing the tab. Second, *agentic actions* — tool calls that have side effects in the world — require a different control surface than simple undo. Once an AI has sent an email, scheduled a meeting, or committed a change, undo may not be possible; the control surface shifts up to pre-action authorisation, covered in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/). Treating agentic UX as "just regular UI with AI underneath" misses this; the heuristic reads differently when the system can take side-effecting action on your behalf.

## Heuristic 4 — Consistency and standards

### SaaS grounding

Users should not have to wonder whether different words, situations, or actions mean the same thing. Consistency comes in two layers — *internal consistency* (across your own product) and *external consistency* (with platform conventions). External consistency defers substantially to the platform HIGs — [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) and [Material Design 3](https://m3.material.io/) — covered in detail in [chapter 05](05-information-architecture-flow-and-state-coverage.md). Internal consistency is enforced by the design system (see [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/)).

### AI-era delta

AI surfaces are young enough that the "standards" layer is still consolidating. The emerging conventions for chat UX (bubbles for messages, streaming-dot indicators, slash-command invocation, `@` mentions for entity references) are stable enough that violating them produces real confusion. [Vercel AI SDK UI patterns](https://sdk.vercel.ai/docs/ai-sdk-ui/overview), [Google PAIR patterns](https://pair.withgoogle.com/guidebook/patterns), and the public interaction patterns in [Cursor](https://docs.cursor.com/) are the reasonable reference set for current AI-UX conventions. When you deviate from them, do it deliberately and know you are paying a learning-cost from users; `mod-104` and `mod-105` cover specific cases where the deviation is worth it.

## Heuristic 5 — Error prevention

### SaaS grounding

A design that prevents errors from happening in the first place is better than one that recovers well from them. SaaS implementations include: inline form validation that fires before submit, confirmation dialogs on irreversible actions, "are you sure?" patterns for destructive operations with expensive undo, disabling buttons that cannot produce a valid action in the current state. The principle is that the easy path is also the correct path.

### AI-era delta

For AI products, error prevention splits into two sub-domains. The first is *input prevention* — guiding the user to prompts the model can handle well, usually through example prompts, structured fields, or scoped input modes. The second is *output prevention* — not letting the AI produce outputs that will harm the user or violate policy. Output prevention is the refusal / safe-completion surface covered in [`mod-104`](../mod-104-ai-specific-ux-patterns/); the UX design of the refusal is as much a Founding Designer concern as the refusal policy itself (which is the `ai-risk-engineer-learning` peer's concern — [peer curriculum](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)).

## Heuristic 6 — Recognition rather than recall

### SaaS grounding

Users should not have to memorise information from one part of the interface to use it in another. SaaS surfaces apply this through: visible navigation (don't require recall of the URL), prompted fields rather than freeform recall, autocomplete rather than remembering exact names, pinned recent items. A common violation is a modal that requires the user to remember a value from a page they were just on, instead of displaying that value in the modal's context.

### AI-era delta

AI products regularly fail this heuristic in a subtle way: the model requires the user to re-state context in every prompt because the surface has no memory of what the user did one turn ago. If the user just produced a summary, the next action ("regenerate but shorter") should be a button, not a prompt the user has to type. If the user uploaded a document, the AI's subsequent references to it should surface the document name, not require the user to remember what they attached. [Microsoft HAX guidelines 11–13](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/) ("learn from user behaviour", "update and adapt", "remember recent interactions") are on this directly. Chat-only interfaces are especially prone to this failure because every interaction defaults to typed input even when a button would be structurally superior.

## Heuristic 7 — Flexibility and efficiency of use

### SaaS grounding

Design should accelerate for expert users without slowing down novices. The standard pattern is keyboard shortcuts and a command palette (see [Linear's command-K implementation](https://linear.app/method)) that mirrors every click target, template galleries, bulk actions, URL state so power users can bookmark. Novices never see these affordances; experts rely on them.

### AI-era delta

For AI products, the expert-mode surface is a deeper and more interesting design problem than it is in deterministic SaaS. Expert users want to: pin a model version so outputs are reproducible, adjust temperature / sampling parameters, save prompt templates, chain prompts into workflows, inspect token-level logprobs. The novice user should not see any of this. Expert affordances in AI products regularly leak into the default surface because engineers (who are often the first expert users) over-expose the knobs. A Founding Designer's job is to keep the novice surface clean and put expert affordances in a separate layer — typically a settings drawer or a command palette — that novices never discover.

## Heuristic 8 — Aesthetic and minimalist design

### SaaS grounding

Interfaces should not contain information that is irrelevant or rarely needed. Every extra unit of information competes with the relevant unit and diminishes its relative visibility. In mid-stage SaaS this shows up as: cluttered dashboards with every metric shown at equal weight, overloaded top navigation with 12 items, feature-tour overlays that repeat on every session. The modern reaction (Linear, Stripe, Notion, Vercel, Figma) is a pared-down surface where whitespace does most of the hierarchy work.

### AI-era delta

For AI products, the aesthetic-minimalist tension often lands on the chat / command surface vs. the artifact surface — see the chat-plus-canvas pattern covered in detail in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/). The minimal surface is almost always "a text input and a response", but the response needs to carry several AI-specific pieces of metadata (confidence, sources, provenance). The craft is to present that metadata in a form that respects the heuristic — progressive disclosure, hover affordances, dedicated detail panes — rather than crowding every response with every signal.

## Heuristic 9 — Help users recognise, diagnose, and recover from errors

### SaaS grounding

Error messages should be plain language, precisely indicate the problem, and constructively suggest a solution. The modern SaaS baseline is that *every* error message passes the test "could a user, reading this alone, take the next step?" HTTP status codes do not meet this bar; "Something went wrong" does not meet this bar; stack traces visible to users almost never meet this bar.

### AI-era delta

AI error surfaces have three failure modes that the plain heuristic does not anticipate. First, *model errors* that are not really errors — the model "refused" but gave no reason, or hallucinated and the user has to detect the error themselves. Second, *context-window errors* — the user hit a limit they did not know existed and the error is phrased in developer terms ("exceeded 200K context window"). Third, *rate-limit / quota errors* — surfaced with API-style messages instead of user-level affordances ("try again in a few minutes" with no indication of the retry window). All three need UX attention beyond the plain-language rule. [Google PAIR's "Errors + Graceful Failure" chapter](https://pair.withgoogle.com/guidebook/patterns) is the primary reference.

## Heuristic 10 — Help and documentation

### SaaS grounding

Even if the system is usable without documentation, providing documentation reduces the cost of discovering the next useful feature. SaaS norms are: inline tooltips, an in-app help search, a public docs site keyed to the current context (e.g., [Stripe Docs](https://stripe.com/docs) deep-link from the dashboard). Documentation is a design surface, not a deliverable — the writing and the structure matter.

### AI-era delta

Documentation for AI products has to teach the user *how to prompt*, not just *how to use the product*. The empty state (see [chapter 05](05-information-architecture-flow-and-state-coverage.md)) and the example-prompt gallery are the real documentation surface for most AI products — they teach the user what the product can do by giving them a working first prompt they can adapt. Traditional docs pages still apply for developer-facing AI products (think the [OpenAI API docs](https://platform.openai.com/docs), [Anthropic API docs](https://docs.anthropic.com/), [Vercel AI SDK docs](https://sdk.vercel.ai/)) but the first-user teaching surface is almost always inside the product.

## How to run a heuristic evaluation at founding scale

NN/g's [canonical heuristic-evaluation method](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/) is three to five evaluators independently walking the surface, scoring each violation on a severity scale, and then merging findings. At founding stage you almost never have three to five evaluators; you have you. The practical compression is a *single-evaluator heuristic pass*, run as follows:

1. **Walk the primary user flow end-to-end**, in a browser or device, not in the Figma file. Figma does not expose the states you need to evaluate — loading, error, permission-denied — and reading the design file encourages designer-mode over user-mode.
2. **For each screen**, score every heuristic against the surface using NN/g's [four-level severity scale](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/) — cosmetic (0 or 1), minor (2), major (3), catastrophic (4). Record each violation with: heuristic, screen, severity, one-sentence description, one-sentence proposed fix.
3. **Run the walk a second time** a day later. Fresh eyes catch things familiarity hides. A single evaluator doing two passes is a reasonable substitute for two evaluators doing one pass.
4. **Hand the findings to the founder-team review** per the critique ritual in [chapter 06](06-async-design-critique-without-peers.md) — the review's job is to accept, defer, or reject each major / catastrophic finding before the next ship.

Heuristic evaluation is not a substitute for user testing. It is a cheap pre-test filter that catches obvious issues before you spend a round of five on them.

## What NOT to carry at this chapter's altitude

- *How affordances and signifiers are designed* — [chapter 03](03-affordances-signifiers-and-modern-saas-patterns.md).
- *The AI-specific UX patterns themselves* (confidence, citation, refusal, streaming) — [`mod-104`](../mod-104-ai-specific-ux-patterns/).
- *Agent / tool-call UX detail* — [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).
- *Accessibility compliance mapping (WCAG, ARIA)* — [`mod-109`](../mod-109-accessibility-and-inclusive-design/). Several of Nielsen's heuristics overlap with WCAG requirements (especially #1 visibility of status, #9 error recovery), but the legal / compliance mapping belongs in `mod-109`.

## Summary

- **Nielsen's ten heuristics** remain the first-pass check for every surface. Know them well enough to apply in real time.
- Each heuristic has an **AI-era delta** — most commonly around visibility of status (latency + confidence), user control (cancel + agentic authorisation), recognition over recall (model memory), error recovery (refusal / context / rate-limit), and documentation (prompt-teaching empty states).
- Primary AI-UX references to consult alongside Nielsen: [Google PAIR](https://pair.withgoogle.com/guidebook), [Microsoft HAX](https://www.microsoft.com/en-us/haxtoolkit/), [Apple Machine Intelligence HIG](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), [IBM Design for AI](https://www.ibm.com/design/ai/), [NN/g's AI-UX topic](https://www.nngroup.com/topic/ai-machine-learning/).
- **Founding-stage heuristic evaluation** is a single-evaluator, two-pass walk of the live surface, scored on NN/g's four-level severity scale, handed to the weekly design-critique ritual.

[Chapter 03](03-affordances-signifiers-and-modern-saas-patterns.md) picks up the component-level question: once the heuristics are passing at the flow level, what does Don Norman's distinction between *affordance* and *signifier* teach about the individual interactive elements on the surface, especially in a modern SaaS pattern vocabulary?
