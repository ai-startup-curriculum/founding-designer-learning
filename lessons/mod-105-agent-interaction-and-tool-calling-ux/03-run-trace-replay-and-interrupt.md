# Run, Trace, Replay — Exposing Multi-Step Reasoning and the Interrupt Loop

## Why this chapter

A single tool call is one event. An agent *run* is a sequence of them — a plan, a series of calls, their results, a retry when one fails, a backtrack when the plan doesn't survive contact with reality, a final answer. The design surface for this sequence is categorically different from the surface for a single call. The user has to see the shape of the plan, where the agent is in it, where it failed and recovered, and — critically — where they can jump in to correct, interrupt, or rewind.

This is the surface where agents feel either *transparent* (Cursor's accept-each-edit flow, Linear's agent "working on" panel) or *opaque* (an agent that disappears for ten minutes and comes back with a result that may or may not reflect what was asked). The honest-transparent surfaces get adopted; the opaque ones get mistrusted even when they work.

This chapter covers:

- **The run surface** — showing the agent's plan and progress as it runs.
- **The trace surface** — the auditable record after the fact: every step, retry, backtrack, result.
- **The replay surface** — re-walking a run for debugging, teaching, or sharing.
- **Interrupt / correct / rewind** — the user's in-band controls while the agent is working.

Grounded in [HAX G7 ("support efficient dismissal")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G9 ("support efficient correction")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G11 ("make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [PAIR's Feedback + Control chapter](https://pair.withgoogle.com/guidebook), and the working references of [Cursor](https://www.cursor.com/), [Linear's agents](https://linear.app/) <!-- needs-research: confirm current Linear agent product URL and feature set --> , [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace) <!-- needs-research: confirm current Copilot Workspace URL and status --> , [Replit Agent](https://replit.com/) <!-- needs-research: confirm current Replit Agent product surface --> , and [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/).

## The run surface — showing the plan as it runs

The simplest run surface is just a chat transcript with tool-call cards streaming in. That works for short runs (two or three tool calls). For longer runs — a research task that visits twenty pages, a coding task that edits fifteen files, a multi-stage agent plan — the chat transcript stops being the right container. A dedicated **run surface** takes over.

Representative shapes:

- **Collapsed plan header, expanded steps.** [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/)'s run surface shows a running agenda at the top ("Searching for recent publications on…", "Cross-checking against primary sources…") with sources accumulating below. The plan is legible without expanding every tool call.
- **Step list with status.** Cursor's agent mode displays each file-edit / terminal-command / search step as a line with status (pending → running → succeeded → failed). The user can expand any step for detail.
- **Timeline with retries.** Devin's <!-- needs-research: confirm Devin product URL and current feature set; Cognition's Devin has limited public-facing documentation --> run timeline shows the full sequence including retries and backtracks, with the "current step" clearly marked.
- **Side-panel progress with chat parallel.** Linear's agent-working panel is a persistent sidebar that shows the agent's progress while the user keeps using the rest of the app.

The design decisions across these:

- **How much of the plan is visible before execution.** A plan the agent announces up front, then executes, is more legible but also more wrong-when-the-world-changes. A plan that emerges step by step is more honest about the model's actual behaviour but harder to follow. Most products show a loose plan ("I'll search, then synthesise, then draft") without committing to a step list that the agent then has to deviate from.
- **How the "current step" is marked.** A spinner, a highlighted row, a pulsing dot. The user has to be able to spot *where the agent is right now* in under a second. HAX G3 ("time services based on context") applies — a 90-second step without a visible "still working on step 2 of 5" produces panic.
- **How completed steps collapse.** In a 20-step run, the completed steps need to compress without losing the ability to re-expand. A typical shape: compact "✓ Searched the web (4 results)" rows, each expandable to the full card from [chapter 02](02-tool-call-ui-and-authorisation.md).
- **How partial / incremental results are shown.** For a research agent, sources accumulate in a side list as the agent reads them. For a coding agent, edits accumulate in a diff view. For a data agent, intermediate rows accumulate in a table. The "partial result as the run proceeds" surface is as much about keeping the user engaged as it is about auditability.

### Showing retries and backtracks

Retries and backtracks are where the agent's non-linearity becomes visible. They are also where users lose trust fastest, because "the agent tried something, it didn't work, so it tried something else" reads as *the agent didn't know what it was doing*. The honest surface is: show the retry, name the reason, and show that the agent recovered.

Patterns:

- **Strike-through-and-continue.** The failed step renders with a muted strike-through; the next step renders below it with a one-line note ("Retrying with a different approach because the first search returned no results"). Keeps the history visible.
- **Collapsed retry group.** All the retries for one sub-goal collapse into a single expandable chip ("3 attempts, 2 failed — tap to expand"). Trades auditability for a cleaner timeline.
- **Explicit backtrack annotation.** When the agent decides a whole branch of the plan is wrong and backtracks to re-plan, show the branch explicitly as abandoned, not just missing. A silent re-plan reads as the agent having been doing something different all along.

The anti-pattern is *hiding* retries entirely. An agent that tries five queries and only shows the one that worked produces a result that is less trustable than one that honestly shows "I tried three queries before finding something useful". Users can forgive non-linearity; they cannot forgive the sense that something is being hidden.

## The interrupt / correct / rewind loop

While the agent is running, the user has three distinct kinds of intervention. Each is a separate affordance:

- **Interrupt.** Stop the current step — or the whole run — now. The user has seen enough, or seen it go wrong, and wants it to stop before more actions fire. This is the most-used intervention and deserves the most-prominent affordance.
- **Correct.** Let the agent keep running, but add context, rephrase, or push it in a different direction. "Actually, focus on Q3 2024 not Q4" injected mid-run. The agent picks up the correction without starting over.
- **Rewind.** Return the agent's state to an earlier point in the run and resume from there. "Go back to before you edited the config file" — the agent undoes the subsequent edits and continues from the earlier state.

These are different operations with different difficulty. Interrupt is cheap and should always be available. Correct is medium-complexity — requires the agent to mid-stream reconsider — and most current products support a flavour of it ("add a message while the agent is running"). Rewind is hard — requires state to be checkpointed in a way that can be restored — and is currently rare outside of developer-tool agents (Cursor's checkpoint restoration, [git-backed workflows](https://docs.github.com/) <!-- needs-research: confirm any dedicated agent-rewind feature in Copilot Workspace --> in coding agents).

### Interrupt — the hard-stop affordance

Rules for interrupt:

- **One keystroke.** Esc is the convention for terminal / dev-tool agents; a persistent "Stop" button next to the input is the convention for chat agents. Either is a one-gesture stop.
- **Immediate acknowledgement.** The surface has to show the interrupt was received within 100 ms, even if teardown takes seconds. "Stopping…" is enough.
- **Clear post-stop state.** Did the current tool call complete? Did anything partial land? Is the run abandoned or paused? The post-interrupt message has to answer these without the user asking: *"Stopped after 3 of 5 steps. The file `report.md` was written; the next step (send email) did not run. You can resume or start a new run."*
- **Interrupt has to actually stop everything.** An interrupt that tells the model to stop but allows an already-fired tool call to complete is lying by design. Either cancel in-flight tool calls where possible, or surface clearly that an in-flight call will complete.

### Correct — mid-run steering

The correct operation is stylistically similar to a chat message but has a distinct design shape:

- **Visible as a mid-run message.** The correction shows up in the transcript inline with the agent's work, at the point it was issued, so the audit later shows *when* the user intervened. Not just appended to the end.
- **The agent acknowledges before acting.** A one-sentence ack ("Got it — refocusing on Q3 2024.") so the user knows the correction was heard before the next tool call fires.
- **Correction applies forward, not retroactively.** Steps already completed are not undone by a correction; only subsequent steps use the new context. For retroactive change, the user wants rewind.
- **Repeated correction is a signal of a bigger problem.** If the user is correcting every other step, the plan is wrong and the agent should re-plan or ask for clarification. The surface should recognise this (a "Re-plan?" affordance after N consecutive corrections) and offer the escape.

### Rewind — state restoration

Rewind is the hardest surface; the three patterns in use:

- **Checkpoint-based rewind.** The agent's state is checkpointed at certain boundaries (end of plan step, before destructive operation); the user can jump back to any checkpoint. Cursor's behaviour on "Restore" is this flavour.
- **Transcript-anchored rewind.** The user picks a message in the transcript and "rewind to here"; the agent undoes everything after and resumes from that state. Easiest to design, hardest to implement safely (not all tool effects are undo-able).
- **Branch-based rewind.** The rewind creates a new branch of the conversation; the original branch is retained for comparison. [ChatGPT's "Edit" on a user message](https://help.openai.com/en/articles/) <!-- needs-research: confirm current ChatGPT message-edit behaviour and branching UX --> is a simple version.

The universal rule: **rewind must surface what is and is not reversible.** Some agent actions (sent emails, charged cards, published posts) cannot be undone by a rewind; the surface has to say so explicitly ("Rewinding will reset the conversation but will not unsend the email you approved at step 3") and offer appropriate recovery (compose an apology, refund, un-publish).

## The trace surface — after the run

Once a run completes (or is interrupted), the user may want to review it — to debug, to share, to teach a collaborator what the agent did, or to audit before committing destructive results. The **trace** is the full, structured record of the run, and the trace surface is how it is browsed.

Two use cases drive different trace designs:

- **Audit / debugging.** The user needs to see every step, every parameter, every result, every retry. Density is the priority. Developer-tool agent traces (Cursor, Devin, Claude Code's run logs) look like IDE call-stack views — timestamps, step durations, raw arguments on expand.
- **Review / share.** The user wants to understand what the agent did, share it with a colleague, or ask for feedback. Readability is the priority. Deep Research's shareable run and Linear's agent "did these things for issue X" summaries are the shape.

A good trace surface serves both — a dense default view with a "share" or "readable summary" export that strips to the audit-irrelevant and highlights the audit-important.

### What to include in the trace

- **Every tool call, including retries.** Retries that were hidden in the running view should be visible in the trace. The user auditing after the fact is explicitly looking for them.
- **Decision points.** When the agent chose a plan, re-planned, decided to back off, or selected one of several options, the trace should note the decision. Model-reported reasoning ("because the first API returned 500") is useful even when uncertain.
- **Human interventions.** Interrupts, corrections, rewinds, approvals are first-class trace events.
- **Resources consumed.** Tokens, latency, external API cost, duration. Especially relevant for developer / prosumer surfaces.
- **Artefacts produced.** Links to every file, document, canvas version the run produced, with their final state.

### What not to include in the trace

- **Raw model internal reasoning the user has no way to verify.** The model's `<thinking>` tokens are not evidence; showing them in a trace can create false confidence. Narrated reasoning is fine; raw reasoning is a separate decision (see [chapter 06](06-consumer-prosumer-devtool-depth-cap.md)'s depth-cap discussion).
- **Secrets, tokens, PII in raw form.** The trace must redact or mask — a trace exported to a shared URL that leaks an API key is a recurring security failure.
- **Noise.** A 10 000-line trace is unreadable. Group sub-steps, collapse retries, elide low-information events.

## Replay — re-walking the run

Replay is the trace made interactive: the user can step through the run, see what the agent saw at each point, and (in some products) fork from any step. Three shapes:

- **Scrub timeline.** A timeline control at the top of the trace lets the user scrub through the run, with the state (which tool call is active, what the plan was, what the artefact looked like) updating as the scrubber moves. Rare but powerful for debugging; Devin and [LangSmith's trace viewer](https://docs.smith.langchain.com/) <!-- needs-research: confirm current LangSmith trace-view UX for agent runs --> are near-references.
- **Step-through.** A "next step" button walks the trace one step at a time; useful for teaching or for showing a stakeholder what the agent did.
- **Fork-from-step.** The user picks a step and "start a new run from here with a different approach" — the trace becomes a source for new runs. Intersects with rewind.

Replay is a nice-to-have for consumer surfaces and a near-requirement for developer / enterprise surfaces where the trace is also a debugging tool. Scope it by audience ([chapter 06](06-consumer-prosumer-devtool-depth-cap.md)).

## Surfacing cost and time during long runs

Long agent runs have two enemies: **user patience** and **unbounded cost**. The run surface has to manage both:

- **Show elapsed time.** A "Running for 2 min 14 s" line in the header is the simplest anti-anxiety affordance.
- **Show estimated remaining, when possible.** An agent that can name its remaining steps can estimate remaining time. ("Step 3 of 5 — ~1 min remaining"). Honest ranges beat false precision.
- **Show tokens / cost accumulating, where relevant.** For prosumer / developer surfaces, a running token / cost readout prevents surprises on the invoice. [OpenAI's API usage dashboard](https://platform.openai.com/usage) <!-- needs-research: confirm current OpenAI usage dashboard URL and per-run readout --> is an after-the-fact reference; the in-run readout is the inline analogue.
- **Cap the run by default.** An agent that runs forever is a product failure. Either a hard timeout, a step-count cap, or a cost cap (whichever is tightest) with a surface that announces "Hit the step cap — tap to extend by 10 more?" before continuing.

## Sharing runs — the social surface

An agent run is increasingly something users share — a Deep Research report, a Devin task, a Replit Agent build. The sharing surface deserves explicit design:

- **Shareable URL with a readable view.** The shared view is the trace export (see above): readable, redacted, artefact-linked.
- **Permissioning.** Public, link-only, or team-only; the share surface has to be legible, not buried. A user who meant "share with my team" and accidentally shared publicly is a recurring privacy failure.
- **Attribution.** The share should mark which agent / which model produced the output, and when, so downstream readers can calibrate.
- **Right to redact or delete.** The user can revoke a share, remove specific steps from the shared view, or change permissions. Shared traces are long-lived artefacts; the design has to treat them as first-class content, not an export.

Deep Research's share surface and the share-run flows in developer-tool agents are the current references.

## Interrupt and intervention as safety features

Beyond UX quality, the interrupt-correct-rewind loop is a **safety feature**. An agent that is about to send the wrong email can be stopped. An agent that has gone off the rails can be redirected. An agent that produced wrong intermediate state can be rolled back. These are the primary mitigations for the class of agent failures where the model is confidently doing the wrong thing.

Design implications:

- **Interrupt affordances have to be keyboard-first.** A user who spots an error wants to hit Esc, not reach for the mouse.
- **The interrupt has to beat the agent to the next tool call.** If the UI only lets the user interrupt *between* tool calls, a fast agent can fire three destructive calls before the user's reaction time. Interrupt affordances need to abort in-flight calls where possible.
- **The default should be "ask before destructive tier-4 calls" even in auto-accept.** As covered in [chapter 02](02-tool-call-ui-and-authorisation.md), tier-4 calls break out of auto-accept. The run surface should make clear when the agent is about to pause for that approval, and should resume cleanly when the approval is granted.
- **Repeated interrupts are a signal.** If the user is interrupting every run, the product is misaligned with what the user needs; the surface should surface this as feedback to the product, not just handle each interrupt locally.

This is the design-side half of a conversation the engineering side is also having; coordinate with the guardrail backend (`ai-risk-engineer-learning`) and, for frontier-scale safety, defer to the depth treatment in `agentic-safety-engineer` (see [chapter 06](06-consumer-prosumer-devtool-depth-cap.md)).

## Accessibility implications

- **The run surface is a timeline / list, not a visual diagram.** Even if the visual is a flowchart, the semantic structure has to be a list or tree a screen reader can walk.
- **"Current step" announcements are live-region updates.** Polite, not assertive — a step change every 2 seconds assertive-announced is unbearable.
- **Interrupt is a keyboard shortcut with a visible affordance.** Both must exist; neither alone is accessible.
- **Approval breakouts are modal dialogs with the WAI-ARIA alertdialog pattern.** See [chapter 02](02-tool-call-ui-and-authorisation.md).
- **Traces must be navigable without a scrubber.** Users on assistive tech cannot operate a drag timeline; always offer a step-list alternative.

## What NOT to carry at this chapter's altitude

- **The tool-call card itself.** Chapter 02.
- **Agent memory and consent.** Chapter 04.
- **Voice barge-in semantics (the voice analogue of interrupt).** Chapter 05.
- **Consumer / prosumer / developer altitude differences in trace depth.** Chapter 06.

## Summary

- The **run surface** shows the plan as it runs — step list, current-step marker, honest retries and backtracks, partial / incremental results.
- **Interrupt, correct, rewind** are three different user interventions; design them as three distinct affordances, with interrupt one-keystroke, correct in-line, rewind explicit about reversibility.
- The **trace** is the auditable record after the run — dense for debugging, readable for review; redacts secrets and noise; captures retries, decision points, interventions, cost, artefacts.
- **Replay** makes the trace interactive — scrub, step-through, fork-from-step; near-requirement for developer / enterprise surfaces.
- **Long-run management** needs elapsed time, estimated remaining, running cost, and a hard cap with explicit extension.
- **Sharing a run** is a first-class surface — URL, permissioning, attribution, right to redact.
- **Interrupt-correct-rewind is a safety surface** as much as a UX surface — coordinate with the guardrail-backend and safety-engineering tracks.
- **Accessibility:** timeline-as-list, polite live regions, keyboard-first interrupt, alertdialog-pattern approvals, trace navigable without a scrubber.

[Chapter 04](04-agent-memory-and-consent.md) covers the other long-lived agent surface — what the agent *remembers* about the user, how that is made legible, and how consent and deletion work.
