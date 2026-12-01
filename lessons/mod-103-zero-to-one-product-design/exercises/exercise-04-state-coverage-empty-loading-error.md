# exercise-04: State Coverage — Empty, Loading, Error, and the Full Six

**Estimated effort:** 3 hours

## Objective

Produce a **state-coverage board** at hi-fi fidelity for one AI-product surface, covering all six states from [chapter 05](../05-information-architecture-flow-and-state-coverage.md): empty, loading, error (with the AI-specific error sub-taxonomy), success, permission-denied, degraded. The deliverable is a Figma board a founding-stage engineer could build from without guessing, plus a short rationale for any state explicitly deferred.

The exercise's forcing function is *explicitness*. Every state is either designed or marked "deferred — reason". Silent gaps are the single most common founding-stage ship-day bug.

## Prerequisites

- Read [chapter 05 — Information Architecture, Flow Diagrams, and Full State Coverage](../05-information-architecture-flow-and-state-coverage.md).
- Skim [Apple HIG — Loading](https://developer.apple.com/design/human-interface-guidelines/loading), [Apple HIG — Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts), [Material Design 3 — Progress indicators](https://m3.material.io/components/progress-indicators/overview), [Material Design 3 — Dialogs](https://m3.material.io/components/dialogs/overview), and [Nielsen on response-time limits](https://www.nngroup.com/articles/response-times-3-important-limits/) before you start.
- Pick a surface to cover. Options:
  1. **The hi-fi mockup from exercise-03.** Natural continuation.
  2. **A route from your compressed MVP in exercise-01.**
  3. **A hypothetical starter**: an AI search-answer surface, where the user types a question and the model returns an answer with cited sources.
- Have Figma open with the design-system (or shadcn) library you were using in exercise-03. State-coverage without a consistent component vocabulary becomes an aesthetic drift exercise instead of a state exercise.

## Problem statement

Produce one hi-fi Figma board, titled "State coverage — [surface name]", with one row per screen and one column per state. The board is the single source of truth for every visual state the surface can be in. It is the artifact you would hand to the engineer who is about to build the surface.

## Requirements

### The board layout

- One row per screen on the surface. If the surface is a single screen with multiple states, that's one row. If the surface spans 2–3 screens (e.g., upload → processing → summary), one row per screen.
- Columns, in order: Empty, Loading, Error (one or more sub-columns — see below), Success, Permission-denied, Degraded.
- Each cell is a hi-fi Figma frame of the screen in that state. No placeholders. No lo-fi. If you cannot design the state, mark the cell "Deferred — reason" explicitly in a Figma text annotation.

### The empty state

The empty state must do three jobs (per chapter 05):

1. Tell the user what the screen is for.
2. Show what the populated version looks like without faking data the user did not create.
3. Give one action that moves to populated.

For AI products, the empty state should include **at least three example prompts or use-case hints** that teach the user what the model can do. A bare "No data yet. Create your first X" is insufficient for the exercise.

### The loading state

The loading state must:

- Be appropriate to the expected latency (see Nielsen's thresholds — 100 ms, 1 s, 10 s).
- Include either a streaming surface (for model generations) or a sense-of-progress indicator (for multi-step operations). An indeterminate spinner is acceptable only for sub-1-second operations.
- Include a cancel affordance for operations that take 10+ seconds.

### The error states (AI sub-taxonomy)

The error column expands into at least four AI-specific sub-states:

1. **Network / server error** — standard retry affordance.
2. **Rate-limit error** — tell the user when retry is possible (specific wording, e.g., "Try again in about 30 seconds").
3. **Context-window / length error** — tell the user what to do (shorten input, split, pick a different model).
4. **Model refusal** — a dedicated refusal screen with the refusal reason surfaced and a clear next action.

Each error state must pass Nielsen heuristic 9 — plain-language description, proposed recovery, no raw stack traces or HTTP codes.

### The success state

The happy-path state. Design it fully; don't under-ship because the exercise is about the other states.

### The permission-denied state

The state when the user is signed in but does not have access to the resource. Tell the user what resource they tried to access and how to request access. Do not expose any content from the resource. If permission-denied does not apply to this surface (e.g., there is no sharing yet), mark "Deferred — permission-denied does not apply until sharing ships in v2" with explicit reasoning.

### The degraded state

The state when the model / backend is slow or unavailable but the rest of the app works. Tell the user what is affected and what they can still do. Reference [Google PAIR's reliability patterns](https://pair.withgoogle.com/guidebook/patterns) if you need design inspiration.

### The rationale document (1 page)

Alongside the Figma board, a short Markdown or doc file:

- Which states required the most design iteration and why.
- Which error sub-states you added beyond the mandatory four and why (e.g., streaming interrupted mid-response, partial-success where some claims couldn't be cited, model-version-deprecated).
- Which states you deferred and when they should be revisited (which sprint / which milestone).
- Which states cited HIG or Material Design 3 guidance directly.

## Starter guidance

- **Design the error states before the success state.** Reversing the normal instinct forces you to think about how the surface recovers before you polish the happy path. Error-first design also tends to produce better error states than error-last design, where the error states are the leftovers of the time budget.
- **Keep the AI error sub-taxonomy honest.** A single "something went wrong" screen covering all four sub-states is a failure of the exercise; Nielsen heuristic 9 is the specific heuristic being practiced.
- **Example prompts in the empty state are not filler.** For AI products, the empty state is the *primary teaching surface*. Spend real time on the prompt selection: they should cover the range of jobs the surface supports, not just the easiest one.
- **The degraded state is the one most people under-ship.** Do not skip it. If the service you depend on is OpenAI / Anthropic / Gemini, the degraded state will happen — model outages, slow responses, rate limits — and deserves a designed surface.
- **Cite the HIG or Material Design 3** when you make specific component decisions (snackbar duration, dialog severity, button weight in an alert). You are not re-inventing the wheel; you are selecting from the vetted options.
- **Use the actual component library you ship with.** State coverage drifts fast if each cell uses a different button style. Use a single design-system library across the board.

## Acceptance criteria

The deliverable is complete when:

- The Figma board has one row per screen and one column per state, with every cell either fully designed at hi-fi or explicitly marked "Deferred — reason".
- The empty state includes at least three example prompts / use-case hints.
- The loading state is appropriate to the operation's latency and includes a cancel affordance for 10+ second operations.
- The error column includes at least four sub-states (network, rate-limit, context-window, refusal).
- The success state is at full hi-fi, not stubbed.
- Permission-denied and degraded states are designed or explicitly deferred with reasoning.
- The 1-page rationale document names design choices, deferrals, and at least two HIG / MD3 citations.
- An engineer unfamiliar with the surface could build each state from the board alone, without asking a clarifying question.

## Stretch goals

- **Design an additional state**: the *mid-response interrupted* state (user navigated away while streaming, or network dropped mid-response, or user hit cancel). This state is rare in state-coverage boards but common in AI products.
- **Score your board against Nielsen's ten heuristics** (per [chapter 02](../02-nielsen-heuristics-regrounded-on-ai-saas.md)). Which heuristics are now well-served by the state coverage that were not by the success-state design alone?
- **Add a motion specification** for the state transitions — how does the empty → loading → success transition animate? Reference [Material Design 3 motion](https://m3.material.io/styles/motion/overview) or [Apple HIG motion](https://developer.apple.com/design/human-interface-guidelines/motion) for the vetted easing / duration choices. Light prep for [`mod-104`](../../mod-104-ai-specific-ux-patterns/)'s streaming-motion chapter.
- **Write the engineering handoff spec** that pairs with the board — one page naming every component, every state's copy, every state's transition, every edge-case decision. This is the artifact that pairs with [Figma Dev Mode](https://help.figma.com/hc/en-us/sections/19725196028951-Dev-Mode) on the handoff.
- **Pair the exercise with a classmate** who covered a different surface. Trade boards; find the one state the other person missed or under-shipped.
