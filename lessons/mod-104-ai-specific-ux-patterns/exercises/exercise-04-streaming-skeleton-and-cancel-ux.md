# exercise-04: Streaming, Skeleton, and Cancel UX

**Estimated effort:** 3 hours

## Objective

Design the complete streaming state surface — idle through done, cancel and failure branches — for one AI surface, applying the state-machine template and latency bands from [chapter 04](../04-streaming-cancel-and-motion-signature.md). Produce a working motion-signature artefact (Lottie, Rive, or Motion One) that implements the "thinking" state, and a one-page latency / cost communication policy for the surface.

## Prerequisites

- Read [chapter 04 — Streaming UX](../04-streaming-cancel-and-motion-signature.md).
- Read [NN/g — Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/).
- Have Figma for state-coverage design and one of [Lottie](https://lottiefiles.com/) / [Rive](https://rive.app/) / [Motion One](https://motion.dev/) set up for the motion artefact.
- Access to a real streaming AI API (OpenAI, Anthropic, or a local open-model via [Ollama](https://ollama.com/)) is helpful for the stretch prototype but not required for the baseline exercise.

## Surface selection

Pick one of three surfaces:

1. **A chat surface.** The canonical case; the state machine maps directly.
2. **A code-generation surface** (inline completion or an in-editor panel). Streaming tokens that have to render as *valid code* mid-stream; partial-output readability is the hard part.
3. **A long-form document-generation surface** (research report, long email, meeting-notes expansion). Streaming over minutes; the "named-step progress" surface becomes load-bearing.

## Problem statement

Produce the full streaming state design for the chosen surface, plus a working motion signature and a latency / cost communication policy.

## Requirements

### Full state-machine design

Apply the six-state template from chapter 04:

- **idle** — the compose surface. Submit affordance visible.
- **waiting** — post-submit, pre-first-token. Skeleton / shimmer / named-step progress. Send button is now a stop button.
- **streaming** — tokens arriving. Partial output renders cleanly.
- **done** — output complete. Post-output action bar visible.
- **cancelled** — user stopped mid-stream. Partial output marked as incomplete. Recovery affordances visible.
- **failed** — stream errored. Error microcopy specific to the error class (network, model, content filter, rate-limited).

For each state, produce:

- Hi-fi Figma frame.
- Microcopy (real text, not placeholder).
- Affordance inventory: what the user can do in this state.
- Transition triggers: what moves the surface into and out of this state.

### The skeleton / placeholder pattern

Pick one of the three placeholder patterns from chapter 04 (skeleton blocks, shimmer sweep, named-step progress) and design it specifically for the surface:

- The eventual output's expected shape (so the skeleton matches).
- The branching for *unknown shape* — what fills the space when the model's output length / structure cannot be predicted.
- The transition from placeholder to first-token. Does the skeleton fade? Does it get overwritten? Document the motion.

### Partial-output readability spec

For the streaming state, write the rules:

- **Markdown rendering** — how your surface handles unterminated bold / italic / list items / code blocks / tables. The chapter's rule: *render through a streaming-aware renderer, or buffer until a complete block is ready.*
- **Scroll anchoring** — the surface's scroll policy. What triggers auto-follow? What triggers user-takeover? How does the user get back to the latest?
- **Non-text artefacts** — how a mid-stream image / tool-result / chart shows its own placeholder.
- **Code blocks** — how code blocks render mid-stream (if the surface produces them).

One page. Rules the engineering counterpart can implement from.

### Cancel semantics

Specify:

- **The stop affordance.** Where it lives (same position as submit — verify). Microcopy. Visual.
- **The post-cancel state.** What the partial output looks like. What recovery affordances are offered. Whether the stream can be *resumed* (and if so, how; most products say no).
- **Cost already-spent communication** (if applicable). If the product charges for cancelled streams, how the user learns the cost.
- **Cancel vs. network failure.** The surface distinguishes *stream cancelled by you* from *stream failed by us.* Design both post-states with different microcopy and different recovery affordances.

### The motion signature

Pick one of Lottie / Rive / Motion One and produce a working motion signature for the *waiting* state (and, if time permits, a different-state variant for *streaming*). Deliverable:

- The asset file (.json for Lottie, .riv for Rive, or a code snippet for Motion One).
- Motion tokens: duration (ms), easing curve, loop behaviour, opacity range, colour palette (should match the design system).
- The reduced-motion fallback (for [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)) — a static or minimised variant.
- A one-sentence rationale for the chosen motion library against chapter 04's decision criteria (Lottie for mature polish; Rive for interactive state; Motion One for code-first simple).

### The latency / cost communication policy

A one-page policy document stating:

- The surface's four latency bands (from chapter 04's TTFT ≤1 s / 1–3 s / 3–10 s / >10 s), with the corresponding feedback at each band.
- The measurement method the team will use to track real TTFT and token-rate (p50 / p95; the measurement tool / library).
- The cost-communication rule for this surface — whether cost is shown, and to whom (user, admin, nobody).
- The cancel policy — whether cancel refunds tokens (if applicable).

The one-page policy is the artefact you would bring to a design-engineering sync to agree the surface's performance contract.

## Starter guidance

- **Design the states as a loop, not as pages.** Each state has to flow to the next; the transitions are where streaming UX gets its character. A set of unrelated state mocks will fail the user test.
- **Partial-output readability is where most products are weakest.** Watch three or four real streaming products (ChatGPT, Claude, Perplexity, Cursor) for one minute each with intentional scrolling-mid-stream. Note which ones behave well.
- **Pick the motion signature early.** The library choice affects the state transitions you can afford. If you pick Lottie, plan a looping idle motion; if Rive, plan a state-machine with inputs; if Motion One, keep the motion simple and in-code.
- **A good "cancelled" state is a design flex.** Most products do this badly. A clean "Stopped. The partial response is below; you can edit it or try again." with the right affordances is a signal of mature UX craft.
- **Be honest about unknown shape.** Many surfaces don't know the output length; the skeleton should degrade gracefully, not confidently mis-skeleton.
- **The reduced-motion variant is not optional.** It is a WCAG obligation (SC 2.2.2; prefers-reduced-motion). Design it alongside the full motion, not as an afterthought.

## Acceptance criteria

The deliverable is complete when:

- All six states have hi-fi Figma frames, microcopy, affordance inventories, and transition triggers.
- The skeleton / placeholder pattern is specified with the eventual-shape match, unknown-shape branching, and placeholder-to-first-token motion.
- The partial-output readability spec fits on one page and is specific enough to implement.
- The cancel semantics cover the stop affordance, post-cancel state, cost-spent handling, and the cancel-vs.-network-failure distinction.
- A working motion signature asset is produced in one of Lottie / Rive / Motion One, with motion tokens, a reduced-motion variant, and a rationale for the library choice.
- The one-page latency / cost policy is written with the four bands, the measurement method, the cost-communication rule, and the cancel-refund policy.
- Every major decision references at least one of HAX G3, PAIR Feedback + Control, NN/g response-time thresholds, Apple HIG — Machine Intelligence / Motion, or Material Design 3 Motion.
- A reader who did not run the exercise can walk the state machine in under 15 minutes.

## Stretch goals

- **Build a working prototype.** Wire the state machine to a real streaming API (Vercel AI SDK UI, OpenAI SSE stream, or a local Ollama setup). Use the motion signature in context. The quality bar jumps substantially when you can show a working stream, not just mocks.
- **Measure real TTFT on your prototype.** Log p50 / p95 across 20 real generations. Note where the measured latency lands against your designed bands. Design the fix if the measurement disagrees with the design assumption.
- **Design the agent-stream variant.** A long-running agent operation (minutes) has additional UX obligations: step-by-step progress, intermediate tool-call surfaces, pause-and-resume. Sketch the variant; defer deeper design to [`mod-105`](../../mod-105-agent-interaction-and-tool-calling-ux/).
- **Compare motion signatures across three products.** Capture screen-recordings of the thinking state in three AI products. Analyse the motion tokens (duration, easing, loop). Report which direction you would take for *this* product and why.
- **Pair with an engineer.** Hand the latency / cost policy and the partial-output spec to a working engineer and have them implement the surface. The pairing reveals which specs were ambiguous; revise the policy to close the gaps.
