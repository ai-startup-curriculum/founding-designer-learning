# exercise-03: Run, Trace, Replay Review UX

**Estimated effort:** 3 hours

## Objective

Design the **run surface**, the **trace export**, and the **replay / review** surface for an agent that performs a multi-step task. Produce hi-fi mockups for a representative 12-step run including one retry and one backtrack, plus a shareable trace export and a replay surface. The design has to answer the three hard questions from [chapter 03](../03-run-trace-replay-and-interrupt.md): how do we show the plan without overwhelming, how do we show retries and backtracks honestly, and how do we let the user interrupt / correct / rewind.

## Prerequisites

- Read [chapter 03 — Run, Trace, Replay, and the Interrupt Loop](../03-run-trace-replay-and-interrupt.md).
- Study at least two of these run surfaces for a working reference: [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/), [Cursor's agent mode](https://www.cursor.com/), [Claude Code's run logs](https://docs.anthropic.com/en/docs/claude-code/), [Linear agents](https://linear.app/), [Replit Agent](https://replit.com/), [Devin](https://www.cognition.ai/) <!-- needs-research: confirm Devin product URL / Cognition homepage current form -->, [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace) <!-- needs-research: confirm current Copilot Workspace URL and status -->.
- Scan an observability-side reference for the trace shape: [LangSmith](https://docs.smith.langchain.com/) <!-- needs-research: confirm current LangSmith URL -->, [Langfuse](https://langfuse.com/), or [Helicone](https://www.helicone.ai/).
- The [WAI-ARIA alertdialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/) and [ARIA live-region guidance](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions).

## Problem statement

Pick an agent product and a scenario that is substantial enough to produce a 12-step run. Candidate scenarios:

- **Research + brief writing.** User asks for a competitive-landscape brief on a market; agent searches 6 sources, reads them, synthesises, drafts. Includes one failed source (403 / paywall → retry different source) and one backtrack (initial plan was wrong, agent re-plans mid-run).
- **Codebase refactor.** User asks the agent to rename a symbol across a repo; agent reads 10 files, edits 6, runs tests, one test fails, agent backtracks and edits a 7th file.
- **Multi-service operation.** User asks the agent to schedule a meeting and send a prep doc; agent reads calendars, finds a slot, checks for conflicts, drafts the doc, sends the invites.

Pick one scenario and name it before you design. The design is grounded in that scenario.

## Requirements

### Part 1 — the run story (~20 min)

Write the **run story** — a 12-step timeline, in plain prose, of what the agent does. Include:

- Each step's **purpose** (one sentence).
- Each step's **tool call** (what tool, what arguments, what outcome).
- **Step 4 fails** and the agent retries with different arguments (step 5 is the retry; step 6 is the original next step).
- **Step 9 backtracks** — the agent decides the current plan is wrong and goes back, replacing a chunk of pending work with a new plan.
- **Step 12 is the final output** delivered to the user.

This is a one-page prose document that the subsequent mockups render.

### Part 2 — the run surface mockup (~70 min)

Produce 4 mockups of the run surface:

- **State A — Running (step 5 active).** The plan is partly done; current step is the retry after the step-4 failure; previous steps are collapsed as completed; next steps are visible as pending. The failure (step 4) is honestly shown with an explanation of what the agent is retrying and why.
- **State B — Running (step 9 backtrack).** The agent has just decided to backtrack. The abandoned branch of the plan is visibly abandoned (strike-through, muted, or explicit "replaced" annotation); the new plan is visible going forward.
- **State C — Interrupt moment.** The user has just hit Stop mid-step-10. The surface acknowledges within 100 ms; names what was completed, what was in-flight, and what did not run. Offers "resume", "start over", or "continue chatting about this".
- **State D — Completed run.** All 12 steps done. Headline result visible; collapsed plan behind a "View full trace" affordance.

Each state must show the current-step marker, the honest retry/backtrack annotation (states A and B), and the interrupt affordance (visible in A, B, and D; invoked in C). Each state must also have at least one annotation for *what the chat pane is showing in parallel* — this is the co-stream rule from [chapter 01](../01-chat-plus-canvas-surface.md).

### Part 3 — mid-run intervention (~30 min)

Produce 2 mockups covering the user intervening without hitting Stop:

- **Correct.** The user types a correction into the chat while the agent is running at step 7 ("focus on Q3, not Q4"). The correction is received, acknowledged by the agent in-line in the transcript, and applied to subsequent steps. Not retroactive. Design the ack chip, the in-transcript visibility of the correction, and the "corrected" marker on step 8 so the trace later shows it.
- **Rewind.** The user picks step 6 and "rewind to here". The agent undoes the subsequent edits (if any), re-plans from that state. The mockup has to show which effects are reversible, which are not (name at least one effect in your scenario that cannot be undone and show how the UI communicates that), and the resulting re-planned forward path.

### Part 4 — the trace export (~30 min)

Produce 2 mockups of the trace surface:

- **Audit view (dense).** Every step, every retry, every parameter, every result. Timestamps, durations, tokens. Sensitive values redacted. This is the view a developer or a reviewer uses.
- **Shareable view (readable).** The same run in a shareable form — a URL target, a title, attribution, a readable summary, the key artefacts, the intervention points, one-click "report an issue". Public / link-only / team-only permissioning visible on the share control.

### Part 5 — accessibility and implementation (~20 min)

Add annotations to every mockup for:

- **ARIA live-region strategy.** Which parts of the run surface are polite live regions (current-step updates); which are not. Approvals that break out use `alertdialog`.
- **Keyboard interrupt.** Esc or other binding. A visible keyboard affordance (chip / menu / tooltip) so the shortcut is discoverable.
- **Trace as a navigable list.** No visual-scrubber-only interactions; alternative step-list navigation.
- **Share permissioning as a legible chip.** "Public" and "Link-only" are visually distinct so a user does not accidentally share more widely than intended.

Then write a ½-page implementation note for the engineering counterpart covering: how the run surface subscribes to agent events; how retries and backtracks are modelled; how the trace is captured incrementally (so interrupts don't lose data); how sensitive values are redacted at export time.

## Starter guidance

- **The retry and the backtrack are the most interesting cases.** A happy-path 12-step run is too easy; make yours honest about failures.
- **Interrupt has to be the single most prominent affordance on the running surface.** If you have to hunt for it in your own mockup, it's buried.
- **The trace dense view must be readable even at 12 steps.** A trace that is unreadable for a 12-step run will be unusable for a 100-step run.
- **The share surface is where privacy fails fastest.** Design the share flow to make "public" an active choice, not a default.
- **Rewind surfaces are hard; make yours honest about limits.** It is a stronger design to say "this cannot be fully undone — the email was sent" than to pretend the agent can unsend.

## Acceptance criteria

The deliverable is complete when:

- Part 1 is a 12-step run story including one retry and one backtrack, written in prose before the mockups.
- Part 2 has 4 run-surface mockups: running mid-retry, running mid-backtrack, post-interrupt, completed.
- Part 3 has 2 intervention mockups: correction (forward-apply, with trace marker), rewind (with explicit reversibility statement).
- Part 4 has 2 trace mockups: dense audit view (with redaction) and shareable readable view (with permissioning).
- Every mockup carries at least one accessibility annotation (live region, alert dialog, keyboard-reachable control, or screen-reader behaviour).
- The ½-page engineer implementation note names event wiring, retry / backtrack modelling, incremental trace capture, and sensitive-value redaction.
- A sibling designer reading only the deliverable can tell what the agent did, where it failed, how the user intervened, and where the trust-critical affordances live.

## Stretch goals

- **Design the replay / step-through interactive surface.** A fork-from-step UX that lets the user branch a new run from step 7 with a different approach; what the fork looks like as a new object in the user's run history.
- **Do a one-page comparative audit of Cursor vs. Deep Research run surfaces** — where they agree on retries / backtracks / interrupts and where they diverge. This is an abbreviated version of [`exercise-01`](exercise-01-chat-plus-canvas-surface-exploration.md) applied to the run surface.
- **Red-team the trace share surface.** For a run that involved reading an untrusted email, design how the shared trace exposes (or hides) the provenance of the prompt-injection-triggered tool call. The surface should not let an attacker hide their tracks in the share.
- **Prototype the intervention UI in code.** A simple Vercel AI SDK + React page where "Stop" works within 100 ms, a mid-run correction appends to the context, and the trace is persisted on interrupt.
