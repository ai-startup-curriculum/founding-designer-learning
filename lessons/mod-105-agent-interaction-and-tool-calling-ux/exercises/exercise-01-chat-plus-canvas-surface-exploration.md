# exercise-01: Chat-Plus-Canvas Surface Exploration

**Estimated effort:** 3 hours

## Objective

Audit the chat-plus-canvas surfaces of three live AI products against the design decisions from [chapter 01](../01-chat-plus-canvas-surface.md), then design a canvas surface for one of your own products (or a hypothetical one). The deliverable is a short comparative audit, an inline-vs-canvas rule set, a fork-vs-edit decision map, and a hi-fi mockup set covering open, stream, and multi-version states.

## Prerequisites

- Read [chapter 01 — The Chat-Plus-Canvas Surface](../01-chat-plus-canvas-surface.md).
- Have access to at least three of: [Anthropic Artifacts in Claude](https://claude.ai/), [OpenAI Canvas in ChatGPT](https://chatgpt.com/), [Cursor](https://www.cursor.com/), [Replit Agent](https://replit.com/), [NotebookLM](https://notebooklm.google/), [Zed AI](https://zed.dev/) <!-- needs-research: confirm Zed AI current URL/docs -->, or any other product with a canvas-style side pane.
- Familiarity with [mod-103 chapter 05 — Information Architecture and State Coverage](../../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md); you will apply the state-coverage discipline to the two-pane layout.

## Problem statement

The chat-plus-canvas pattern looks superficially the same across products but the decisions underneath — what triggers the canvas, what edit-in-place vs. fork means, how the panes co-stream — differ noticeably. Your deliverable is both an audit of how three real products handle these decisions and your own designed answer for one surface, grounded in observations rather than invented.

## Requirements

### Part 1 — three-product audit (~45 min)

Pick three products with a canvas pattern. For each, produce a table with:

| Product | Primary pane (chat / canvas) | Canvas trigger rule (observed) | Edit-in-place vs. fork default | Co-streaming behaviour | Mobile collapse |

Spend ~15 minutes per product. Take at least two screenshots per product (one chat-only state, one canvas state). Notes should be observational, not evaluative — this is a factual pass before the design pass.

For each product, also note **one thing the product does that you would steal** and **one thing you would do differently** — one sentence each, as feedback to yourself for part 2.

### Part 2 — your inline-vs-canvas rule set (~30 min)

For a product of your choice (a real one you work on, or a plausible hypothetical — a founder's-journal AI, a design-critique AI, a PRD writer, etc.), write down the rule for *when an output opens in the canvas vs. renders inline*. The rule should:

- Be a multi-signal rule from chapter 01's five signals (length, edit intent, reference persistence, export intent, interactivity), or a justified deviation from them.
- Name at least three concrete model outputs and say whether each inline-renders or canvas-opens, and why.
- Include at least one "edge case I will escalate to a design review" entry.

The output is a 3/4-page document, not a mockup.

### Part 3 — fork-vs-edit decision map (~30 min)

For the same product, write down the rule for *when a model edit forks a new canvas vs. edits in place*. The output is a decision map or short table with:

- **User-phrasing signals** that point to each direction (chapter 01 gives a starting list — refine it for your product's modal user).
- **Model-side signals** (if any) you want the agent to use when the phrasing is ambiguous.
- **The surfaced pre-edit chip** — the exact text the agent will show before the edit to let the user correct the branch decision.

Include at least one example per direction (edit-in-place, fork, destructive overwrite).

### Part 4 — hi-fi mockups (~75 min)

Produce 4–6 mockups for your chosen surface covering:

- **State A — Chat-only.** The user has not yet produced a canvas-worthy artefact. What does the surface look like? Where is the "promote to canvas" affordance, even hidden?
- **State B — Canvas just opened.** The first artefact lands. How does focus move? What does the chat look like now? Is there a pane-handle for close / collapse?
- **State C — Mid-edit streaming.** The agent is editing the artefact. The chat is narrating. Both panes are active. What's the co-stream story?
- **State D — Two versions compared.** The user asked for an alternative; a fork happened. Both versions are present. How are they visually distinct? How does the user pick one?
- **State E — Mobile narrow viewport.** Collapsed two-pane. Which strategy (tabs / sheet / primary-only) did you pick and why?
- **State F — Error / interrupt.** The stream was cancelled or errored mid-edit. The partial state is preserved. What does the surface say?

Any fidelity is fine — Figma, FigJam, hand-drawn, slide deck — as long as the states are legible and the handoff decisions (focus, references across panes, version chip) are visible.

## Starter guidance

- **Observe before you argue.** Part 1 is the longest-rewarding section; a thorough audit gives you material to steal from and specific reasons to deviate. Do not skip it.
- **Pick a real product you can observe, not a product that "would be nice to design".** If you are not actively working on an AI product, pick one you use often (a research tool, a writing tool, a code assistant) and design the canvas surface it would need if it had one.
- **State coverage is the thing.** Four mockups covering happy path only is a weaker deliverable than six covering happy, edge, and error. Chapter 05 of [mod-103](../../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md) is the discipline.
- **Don't invent pixel conventions.** If you need a specific Material / HIG token for a chip, use the real one from [Material Design 3](https://m3.material.io/) or [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/). The exercise is about the agent-surface decisions, not the pixel craft.
- **Bring accessibility into the mockups.** Each state should have an annotation for how a screen reader walks it — landmarks, live regions, focus moves.

## Acceptance criteria

The deliverable is complete when:

- Part 1 has a comparative table for three products with observed canvas trigger, fork/edit default, co-streaming behaviour, and mobile collapse.
- Part 2 is a documented inline-vs-canvas rule with at least three concrete-output examples and one escalation case.
- Part 3 is a fork-vs-edit decision map with user-phrasing signals, model-side signals, and the exact pre-edit chip text.
- Part 4 has 4–6 hi-fi mockups covering chat-only, canvas-opened, mid-edit streaming, compared versions, mobile collapse, and error / interrupt.
- Every mockup has at least one accessibility annotation (landmark / live region / focus move).
- A reader who has not seen the source products can tell from the deliverable alone what your canvas rules are and how they differ from the three audited products.

## Stretch goals

- **Extend the audit to a fourth product with the inverse (canvas-primary) layout** — e.g., Cursor or Replit Agent — and discuss where the chat-primary and canvas-primary patterns disagree.
- **Prototype a working two-pane in code** using the [Vercel AI SDK UI](https://sdk.vercel.ai/docs/ai-sdk-ui/overview) streaming helpers or an equivalent, even in a minimal form. Clicking "Open in canvas" opens a side pane; a model-output gets written into it character-by-character; cancel preserves partial.
- **Author a one-page design memo** addressed to an engineering counterpart, naming the implementation implications of your decisions (focus management, scroll anchoring, canvas-close-preserving-state).
- **Red-team your own rules** — for each rule in parts 2 and 3, write one scenario where the rule produces a worse outcome than a different rule. This is the discipline-building part.
