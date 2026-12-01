# Streaming UX — Tokens, Skeletons, Cancel, and Motion Signature

## Why this chapter

An AI output is not a response that returns in one piece; it is a stream of tokens that arrives over seconds or minutes, often with variable latency, sometimes faster than the user can read, sometimes with a pause in the middle, and always open to being cancelled. Classic web-UX conventions for loading (a spinner, a progress bar, a done state) do not cover this shape. The streaming surface is the highest-frequency touch point in most AI products — chat, document generation, code completion — and the one users judge the fastest.

This chapter covers the design of the stream itself: **token-latency tolerance** (how fast is fast enough, and what the user does during the wait), **skeleton and shimmer states** (what fills the space before tokens arrive), **cancel semantics** (what "stop" means and what happens after), **partial-output readability** (how a half-finished output stays readable), **cost and latency communication** (showing the user what the operation is costing), and **motion signature** (the product-identity role of the animation that marks the model is thinking).

Grounded in [NN/g's response-time thresholds](https://www.nngroup.com/articles/response-times-3-important-limits/), [HAX G3 ("time services based on context")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [PAIR's Feedback + Control chapter](https://pair.withgoogle.com/guidebook), [Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), [Material Design 3 Motion](https://m3.material.io/styles/motion/overview), and the motion-library conventions of [Lottie](https://airbnb.design/lottie/), [Rive](https://rive.app/), and [Motion One](https://motion.dev/).

## The latency budget — borrowed and extended

Jakob Nielsen's [three response-time limits](https://www.nngroup.com/articles/response-times-3-important-limits/) are the canonical thresholds for non-AI interfaces:

- **0.1 second** — feels instant; the user perceives direct manipulation.
- **1 second** — the user notices the delay but the flow of thought is uninterrupted; no feedback indicator strictly required.
- **10 seconds** — the upper limit before attention drifts; explicit feedback and the option to abandon are required.

AI surfaces regularly blow past 10 seconds — a long generation can run 30 seconds to several minutes — so the thresholds extend rather than translate. A practical set of streaming latency bands for current-generation LLM surfaces:

- **Time-to-first-token (TTFT) ≤ 1 s.** The user has not yet lost the flow. If the model has returned anything by 1 s, the perceived experience is of a *responsive* AI.
- **TTFT 1–3 s.** The user needs feedback (skeleton, shimmer) but the operation does not need to be explained.
- **TTFT 3–10 s.** The feedback has to be specific ("Searching 4 sources…", "Reading your document…"). Generic spinners read as hung.
- **TTFT > 10 s.** The operation needs a progress surface (steps, sources, or estimated completion), *and* an explicit cancel affordance. If the surface cannot show progress, the user has to be given an exit.

Once the stream starts, a second budget applies to tokens-per-second: users read at roughly [250 words per minute for prose](https://www.nngroup.com/articles/reading-online-smartphone-content/) — ~4 words/second — so a stream faster than that risks outpacing the reader. The practical consequence: some surfaces deliberately *throttle* the token display rate to match reading speed, which is a UX decision, not a technical one. Faster-is-better is not true for text streams; sync-to-reading is.

## Skeleton, shimmer, and placeholder states

The space between the submit and the first token is where the surface earns (or loses) the user's patience. The three common placeholder patterns:

- **Skeleton blocks.** Low-contrast shapes of the output's expected layout — lines for text, rectangles for images. Communicates *we know what the shape will be; we are filling it in.* The pattern is codified in [Material Design 3](https://m3.material.io/components/loading-indicators/overview) <!-- needs-research: confirm skeleton / placeholder loader pattern page on current M3 site --> and in [Apple HIG — Loading](https://developer.apple.com/design/human-interface-guidelines/loading).
- **Shimmer / sweep animation.** A gradient that sweeps across the skeleton periodically to signal *this is still active, not frozen.* Lower-noise than a spinner; better for text-dense surfaces. [Facebook's original shimmer pattern](https://engineering.fb.com/2014/08/08/android/building-mobile-first-infrastructure-for-messenger/) <!-- needs-research: verify canonical shimmer reference; the pattern predates most documented sources --> is the usual cited reference.
- **Progress with named steps.** For operations where the stream is a pipeline (search → read → synthesise → cite), a named-step progress surface communicates the current phase. Perplexity's "searched 12 sources" line and Claude's "Reading document…" line are instances.

A rule: the skeleton has to match the eventual output shape. A skeleton that is a single line and then the output is a 20-line response is worse than no skeleton, because it trained the user to expect something small. If the shape is unknown, prefer a *progressive* placeholder (expands as the first tokens arrive) or an activity indicator rather than a misleading skeleton.

## Partial-output readability

Once tokens arrive, the partial output is itself a surface. Four practical rules:

- **The partial output must be a valid intermediate state.** A half-rendered Markdown table with no closing row is not valid; it flickers and makes the surface feel broken. Stream through a renderer that handles unterminated tokens gracefully, or buffer until a complete block (paragraph, list item, code block) is ready. [react-markdown's streaming guidance](https://github.com/remarkjs/react-markdown) <!-- needs-research: confirm current repo URL for react-markdown --> and the [Vercel AI SDK UI stream helpers](https://sdk.vercel.ai/docs/ai-sdk-ui/overview) are the current references.
- **Scroll anchoring belongs to the reader.** If the user has scrolled up to re-read something, do not yank them back to the bottom for the newest token. Honour an "auto-scroll off when user interacts" policy; offer a "jump to latest" affordance.
- **Code blocks need their own treatment.** A streaming code block that doesn't yet have a language-tag or hasn't closed its fence should render as monospace text (not styled as code) until the fence closes, or the syntax highlighter will re-paint on every token and create visual noise.
- **Images and tool results — stream in with their own placeholders.** A non-text artefact (an image, a table from a tool call) should get its own placeholder with its own shape; it should not appear as text "image: …" that then vanishes.

Partial-output readability is one of those design elements that users rarely compliment but will *leave* your product over if it's wrong. A broken partial-render pattern reads as the product being unfinished even when the model is working perfectly.

## Cancel semantics — stop, abort, keep

"Cancel" on an AI stream is not a single action — it is a family of decisions that need explicit design:

- **Stop generation.** The model is told to stop producing tokens. The partial output remains visible. The user can keep what was generated or discard it. This is the most common desired behaviour — the user has seen enough or seen it go wrong.
- **Abort and discard.** The stream is cancelled and the output is removed from the surface. The user wanted to undo the request entirely.
- **Pause and resume.** Uncommon in current products but increasingly relevant for long agent-style operations. [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) covers it in detail.

The decision for most chat / generation surfaces is between the first two; the common default is *stop generation, keep what was generated.* The user can then dismiss or edit.

The design implications:

- **The cancel affordance must be where the user looks.** On a message-style surface, the cancel button typically occupies the position the submit button occupied before the stream started (transforming the send button into a stop button). This is the [ChatGPT / Claude / Vercel AI SDK](https://sdk.vercel.ai/docs/ai-sdk-ui/overview) convention. The user never has to move their cursor.
- **Cancel has to feel instant.** Even if the backend stream takes 500 ms to actually tear down, the UI should stop appending tokens immediately and acknowledge the cancel. A cancel that keeps rendering for 3 seconds feels broken.
- **The post-cancel state has to be unambiguous.** Did the generation stop? Was anything saved? Is the surface ready to accept a new input? A short microcopy line ("Stopped. You can edit the partial response or try again.") removes ambiguity.
- **Cost already-spent must be communicated** if the product charges per-generation and cancel does not refund tokens. This is a trust-adjacent surface; see the cost communication section below.

A less-common but important case: the user *didn't* cancel, but the stream was interrupted by a network error. The surface has to distinguish *stream cancelled by you* from *stream failed by us* — the recovery affordances are different (edit-and-resubmit vs. automatic retry).

## Cost and latency communication

Most AI products do not show per-operation cost directly to the user, and in consumer chat this is fine. In three contexts, cost communication becomes a design surface:

- **Prosumer and developer surfaces** where the user is paying per-token and will ask. GitHub Copilot's quota surface, Cursor's billing surface, and the OpenAI API dashboard are examples. The design move is a lightweight after-the-fact readout ("~3,200 tokens, ~$0.02") that does not interrupt flow but is checkable.
- **Enterprise surfaces** where the organisation is paying and admins want aggregate views. Dashboarding rather than inline; usually not in the generation surface at all.
- **Long or agentic operations** where the operation is expensive enough that the user should opt in. A surface that is about to run a 10-minute agent task should surface the expected duration (and often the expected cost) before running, with a confirm step. This bleeds into [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).

The design principle: cost communication is a function of the relationship between the user and the bill. Hiding cost from a user who is going to see it on the invoice is a worse UX than surfacing it; showing cost to a user whose organisation absorbs it is a worse UX than hiding it.

## Motion signature — the identity move

Every AI product makes a motion-signature decision, either deliberately or by default. The motion signature is the small animation — gradient, breathing dot, pulsing shape — that marks *the model is thinking.* It is both functional (an activity indicator) and brand-shaping (a product identity cue). The decision is on par with picking a typeface for how much it signals *what kind of AI product this is.*

The current references to know:

- **Apple Intelligence's pulsing rainbow-gradient border** around a surface being processed by the model is the most-cited current motion signature. See [Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) and [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion). Products that want to signal "this is a thoughtful, high-end AI product" often reference or iterate on this.
- **ChatGPT's blinking caret and the small circle** are the opposite move — minimalist, nearly-invisible, communicating *this is a utility, not a personality.*
- **Claude's thinking pill** (a small indicator during extended-thinking mode) is a middle move — specific to a visible model behaviour.
- **Perplexity's "Searching X sources…" named-step progress** is a motion-adjacent decision — the "animation" is *information* rather than form.

Three libraries are the common implementations:

- **[Lottie](https://airbnb.design/lottie/)** — the mature choice. Renders After Effects animations as JSON at reasonable file sizes. Wide tooling, huge community library, acceptable performance for most cases. The default for consumer-polish motion.
- **[Rive](https://rive.app/)** — the designer-facing interactive-motion tool. State-machine animations that respond to inputs; more interactive than Lottie, requires its own authoring tool. Appropriate when the motion needs to respond to state (idle → thinking → done → error) rather than just loop.
- **[Motion One](https://motion.dev/)** (formerly Motion for web) — the code-first web-animation library. Lightweight, Promise-based, no authoring tool required. Appropriate for simple motion authored in-code — gradient sweeps, pulses, dots — where a Lottie/Rive asset would be overkill.

The design decision on motion signature is one you make once, early, and stabilise. A product whose "thinking" indicator changes every release has no motion signature. Pick a shape, pick a library, document the motion tokens (duration, easing, opacity ramp) in the design system ([`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/)).

### Motion restraint — the accessibility move

Any animation decision has an accessibility consequence. [WCAG 2.2 — Pause, Stop, Hide (SC 2.2.2)](https://www.w3.org/TR/WCAG22/#pause-stop-hide) and the [prefers-reduced-motion media query](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) require that any motion that moves, blinks, or auto-updates can be paused by the user, and that the UI respects the user's OS-level motion preference. Both Apple HIG and Material Design 3 call this out. For the motion signature this means: ship a reduced-motion variant (a static state or a much-reduced animation) and route via the media query. Full detail lives in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

## The streaming state machine — a template

A small state machine covers most streaming surfaces. Document it once; reuse it on every AI surface in the product:

```
idle ──submit──▶ waiting ──first-token──▶ streaming ──complete──▶ done
    │                                      │                       │
    │                                      │                       │
    ▼                                      ▼                       ▼
  (compose)                             cancel ──▶ cancelled    (output + actions)
                                           │
                                           ▼
                                    error ──▶ failed
                                           │
                                           ▼
                                     retry ──▶ waiting
```

- **idle:** the compose surface. Submit affordance is a send button.
- **waiting:** post-submit, pre-first-token. Skeleton / shimmer / named-step progress is visible. Send button is a stop button.
- **streaming:** tokens arriving. Partial output renders. Stop button is still visible.
- **done:** output complete. Post-output action bar (copy, regenerate, edit, undo) visible. Compose surface accepts new input.
- **cancelled:** user stopped the stream. Partial output visible but marked as incomplete; recovery affordances visible.
- **failed:** stream errored. Error microcopy explaining what failed (network, model, content-filter) and offering a retry.

Each state has its own visual treatment, microcopy, and affordance set. Documenting the state machine and reviewing against it on every AI surface is the most reliable way to avoid "forgot the cancelled state" bugs. This is the [mod-103 chapter 05](../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md) state-coverage pattern applied to the streaming case.

## What NOT to carry at this chapter's altitude

- **Agent-level cancel semantics** where cancel has to tear down in-flight tool calls, side effects, and multi-step plans — [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).
- **Refusal content that renders mid-stream** ("I can't help with that") — chapter 05.
- **The engineering of the stream itself** (SSE, WebSockets, HTTP chunked transfer, backend infrastructure) — [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/) and the engineering tracks cover this. Design works against the shape of whatever stream the engineer delivers.

## Summary

- **Streaming is a state surface,** not a loading indicator. It has at least five observable states (idle, waiting, streaming, done, cancelled, failed) and each needs its own design.
- **Latency bands:** TTFT ≤ 1 s is responsive; 1–3 s needs a skeleton; 3–10 s needs specific feedback; >10 s needs progress + cancel.
- **Partial output must render as a valid intermediate state.** Markdown, code blocks, and tool-result artefacts all need streaming-aware renderers. Scroll anchoring belongs to the reader.
- **Cancel is a family of decisions.** The common default is *stop generation, keep what was generated.* The affordance must be where the submit button was. Cancel has to feel instant. The post-cancel state has to be unambiguous.
- **Motion signature is an identity move,** not just an activity indicator. Decide once, pick a library (Lottie / Rive / Motion One), document the motion tokens. Ship a reduced-motion variant.
- **Cost communication is a function of the user-bill relationship.** Show when the user pays; dashboard when the org pays; always surface for expensive opt-in operations.
- **Grounded in NN/g response-time thresholds, HAX G3, PAIR Feedback + Control, Apple HIG — Machine Intelligence, Material Design 3 Motion, Lottie / Rive / Motion One, WCAG 2.2 Pause-Stop-Hide and prefers-reduced-motion.**

[Chapter 05](05-refusal-and-safe-completion.md) picks up the state the stream enters when the model will *not* answer — refusal, safe-completion, and the routing of user requests through safety surfaces.
