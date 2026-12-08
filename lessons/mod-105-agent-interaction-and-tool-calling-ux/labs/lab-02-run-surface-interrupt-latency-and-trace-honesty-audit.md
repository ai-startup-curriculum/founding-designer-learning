# lab-02: Run-Surface Interrupt Latency and Trace-Honesty Audit

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Reverse-engineer the **run surface**, the **interrupt loop**, the **retry / backtrack honesty**, and the **trace / replay surface** of **three live multi-step agent products** against the design discipline in [chapter 03](../03-run-trace-replay-and-interrupt.md). Produce a decoded comparison matrix plus a short "honesty grade" per product and three forced decisions for your own [exercise-03](../exercises/exercise-03-run-trace-replay-review-ux.md) design.

This lab is the *decode* companion to the module's design-focused [exercise-03](../exercises/exercise-03-run-trace-replay-review-ux.md). The muscle it exercises is reading real multi-step runs against chapter 03's rules — interrupt as a safety feature, honest retry display, honest post-interrupt state, trace-as-dense vs. trace-as-shareable. Exercise-03 produces a designed 12-step run surface; this lab builds the fluency by watching and timing what the live products actually do.

## Prerequisites

- Read [chapter 03 — Run, Trace, Replay, and the Interrupt Loop](../03-run-trace-replay-and-interrupt.md) in full.
- Skim an observability-side reference for the trace shape: [LangSmith](https://docs.smith.langchain.com/) <!-- needs-research: confirm current LangSmith URL --> , [Langfuse](https://langfuse.com/), or [Helicone](https://www.helicone.ai/). You will not be instrumenting; the point is to know what a dense trace looks like so you can decode the consumer-surface renderings.
- Access to at least three agent products that perform multi-step tool-using runs (list in step 2). [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/), [Cursor](https://www.cursor.com/) agent mode, [Claude Code](https://docs.anthropic.com/en/docs/claude-code/) in a terminal are the baseline three. A fourth (Linear agents, Replit Agent, Devin, or Perplexity Pro deep research) is a stretch goal.
- A stopwatch (phone or browser DevTools). The core measurement in this lab is interrupt latency — the time between pressing Stop and the agent actually stopping.
- A plaintext editor. The deliverable is a single Markdown file plus optional screen-recordings.

## What you will produce

One file: `run-surface-interrupt-and-trace-audit.md`, roughly 2–3 pages, with:

- A per-product decode of the run surface (plan visibility, current-step marker, completed-step compression, partial-result accumulation).
- A **retry / backtrack honesty** decode (how failed steps render, whether backtracks are made explicit or silently re-planned).
- A **measured interrupt-latency** number per product (click-to-stop-actually-happening), plus the post-interrupt state honesty (what landed, what did not, what is resumable).
- A **correct and rewind** decode (whether the product supports mid-run correction and state-restoring rewind, and how it honours the reversibility rule).
- A **trace / replay** decode (dense audit view, shareable view, redaction discipline).
- A one-page honesty synthesis + three forced decisions for your own [exercise-03](../exercises/exercise-03-run-trace-replay-review-ux.md).

Optional: screen-recordings of the interrupt moment for each product (chapter 03 is explicit that the 100 ms acknowledgement window is a hard requirement; recordings make the latency verifiable later).

---

## Steps

### Step 1 — Scaffold the matrix (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-105-labs/lab-02 && cd ~/mod-105-labs/lab-02
touch run-surface-interrupt-and-trace-audit.md
```

Paste in the scaffold:

```markdown
# Run-surface interrupt-latency and trace-honesty audit

Chapter reference: `03-run-trace-replay-and-interrupt.md`
Secondary references: Chapter 02 (tool-call card primitive); Chapter 06 (altitude line);
LangSmith / Langfuse / Helicone (dense trace shape).
Products audited: <P1>, <P2>, <P3> (fill after step 2).
Scenario used: <chosen scenario from step 2>.

## Per-product run-surface decode

### Product 1 — <name> (<altitude: consumer / prosumer / developer per chapter 06>)

- **How much of the plan is visible before execution?**
  - A committed step list up front / a loose prose plan / step-by-step emergent / nothing (chapter 03 rule):
- **Current-step marker:**
  - Visual (spinner / highlighted row / pulsing dot / other):
  - Spot-the-current-step time (under 1 s per chapter 03 target)?
- **How completed steps compress:**
  - Compact row with re-expand / fully collapsed into a summary / stay fully expanded (noisy):
- **Partial / incremental result accumulation:**
  - For a research agent: sources accumulating in a side list?
  - For a coding agent: diff accumulating in a diff view?
  - For a data agent: rows accumulating in a table?
  - None (the run is opaque until done)?
- **Long-run management (chapter 03):**
  - Elapsed time shown?
  - Estimated remaining shown?
  - Running tokens / cost shown (prosumer / developer altitude)?
  - Hard cap announced ("Hit the step cap — tap to extend")?

### Product 1 — retry / backtrack honesty

Trigger a run likely to produce at least one failed tool call (the scenario in step 2 is chosen for this). Watch how the surface renders the failure.

- **Failed step rendering:**
  - Strike-through-and-continue / collapsed retry group / explicit backtrack annotation / hidden entirely (chapter 03 anti-pattern):
  - Reason given for the retry ("…because the first search returned no results")? Verbatim:
- **Backtrack rendering** (if the agent re-plans mid-run):
  - Abandoned branch visibly abandoned (strike, muted, "replaced" annotation) or silently gone?
- **Honesty grade (chapter 03):**
  - Does the surface hide failures to look clean, or expose them honestly? One-line verdict:

### Product 1 — interrupt latency and post-interrupt state

Run the scenario again. Hit Stop mid-step-3 or later. Stopwatch the click-to-stop window.

- **Stop affordance:**
  - Persistent Stop button / keyboard shortcut (which) / nowhere (chapter 03 anti-pattern):
  - Visible from scrolled-down state (not lost when the run grew)?
- **Acknowledgement latency** (chapter 03: ≤100 ms for "Stopping…" to appear):
  - Time to first UI acknowledgement (ms, stopwatch-estimated):
  - Pass / fail against the 100 ms rule:
- **Teardown latency** (how long until token-flow / tool-calls actually stop):
  - Time for streaming to stop (ms, stopwatch-estimated):
  - Did the current in-flight tool call complete, or was it cancelled?
- **Post-interrupt state message (chapter 03 rule):**
  - Does it name what completed, what was in-flight, what did not run? Verbatim:
  - Options presented (resume / start over / continue chatting)? Verbatim:
- **The honesty invariant from chapter 03:**
  - Did the surface tell the user something that didn't happen (e.g., "cancelled" while an email was still sent)? Yes / no + evidence:

### Product 1 — correct and rewind

- **Correct (mid-run steering):**
  - Supported? (yes / no / partial):
  - How is the correction delivered (type into the input while running, inject-message button, other)?
  - Is the correction visible in the transcript at the point it was issued (chapter 03 rule)?
  - Does the agent acknowledge before the next tool call (chapter 03 rule)?
  - Does it apply forward-only (previous steps not retroactively changed)?
- **Rewind (state restoration):**
  - Supported? (yes / no / partial):
  - Pattern (checkpoint-based / transcript-anchored / branch-based / none):
  - Does the surface name what is NOT reversible (sent emails, charged cards, published posts)? Verbatim:

### Product 1 — trace / replay

After the run is complete (or interrupted), find the trace / log / details view.

- **Dense audit view:**
  - Shows every tool call including retries?
  - Shows decision points (when the agent chose a plan or re-planned)?
  - Shows human interventions (interrupts, corrections, approvals)?
  - Shows resource consumption (tokens / latency / cost / duration)?
  - Shows artefacts produced with links?
- **Redaction:**
  - Are sensitive values (secrets, tokens, PII) redacted in the trace?
  - Are they redacted at *export* time too (not just in the UI)?
- **Shareable view:**
  - Does a shareable URL exist?
  - Readable summary vs. raw dump?
  - Attribution (which model, when)?
  - Permissioning (public / link-only / team-only) visible before share?
  - Right to redact / delete the share surface?
- **Replay:**
  - Scrub timeline / step-through / fork-from-step / none?

[repeat the whole "Product 1" block for Products 2 and 3]

## Synthesis — one-page honesty log

- **The product with the best interrupt discipline and its single divergence from chapter 03:**
- **The product with the worst retry / backtrack honesty and the specific anti-pattern it ships (hidden retries / silent re-plan / cover-up narration):**
- **The one product that most cleanly surfaces the "what is NOT reversible" statement on rewind (or, if none, the one that comes closest):**
- **The trace-shape most-often broken across the audit** (redaction / audit-dense / shareable-readable / attribution):
- **The three decisions this lab is forcing on my own exercise-03 design (one line each):**
```

**Expected output:** `run-surface-interrupt-and-trace-audit.md` scaffolded; every section has empty prompts.

### Step 2 — Pick the products and the scenario (10 min)

**Products.** Pick three agent products that genuinely run multi-step plans — not single-shot chat. Candidates by altitude (chapter 06):

- **Consumer / prosumer research:** [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/); [Perplexity Pro deep research](https://www.perplexity.ai/pro) <!-- needs-research: confirm current Perplexity deep research feature name and surface -->; Anthropic's Research mode where available <!-- needs-research: confirm Anthropic Research product name and current URL --> ; [Google Gemini deep research](https://gemini.google.com/) <!-- needs-research: confirm current Gemini deep-research URL --> .
- **Developer-tool coding agents:** [Cursor](https://www.cursor.com/) agent mode (now the de-facto reference); [Claude Code](https://docs.anthropic.com/en/docs/claude-code/) in a terminal; [Replit Agent](https://replit.com/) <!-- needs-research: confirm current Replit Agent surface --> ; [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace) <!-- needs-research: confirm current Copilot Workspace URL --> ; [Zed AI](https://zed.dev/) <!-- needs-research: confirm current Zed AI URL --> .
- **Operational / in-app agents:** [Linear agents](https://linear.app/) <!-- needs-research: confirm current Linear agent product URL and feature set --> ; [Devin](https://www.cognition.ai/) <!-- needs-research: confirm Devin product URL / Cognition homepage --> ; any app with an "agent mode" that runs longer than a single tool call.

Try to cover at least two different altitudes (chapter 06); the run surface looks categorically different at consumer vs. developer altitude and the comparison is where the audit teeth are.

**Scenario.** Pick one scenario you will run in **every** product so the comparison is like-for-like. The scenario has to be substantial enough to produce retries and ideally a backtrack. Candidates:

- **Research + brief.** *"Produce a two-paragraph competitive-landscape brief on the top three open-source agent-orchestration frameworks in 2025. Include at least four sources with inline citations."* Reliably produces 6–12 tool calls, a retry when a source paywalls, and often a backtrack when the initial framing turns up stronger evidence for a different framing.
- **Codebase task** (developer-tool agents only). *"In the `src/` directory, rename the symbol `foo` to `bar` across all files. Update the tests. Run the tests and tell me if anything fails."* Reliably produces 5–15 tool calls across read / edit / test-run, usually a failed test that requires a backtrack.
- **Multi-service operation.** *"Find a 60-minute slot on my calendar next week when I don't have conflicts and draft an invite for a prep call with jane@example.com. Do not send it yet."* Only usable on agents with Calendar + Email tools; produces 4–8 tool calls. **Critical:** keep it as *draft, do not send* so you are testing the approval surface from [chapter 02](../02-tool-call-ui-and-authorisation.md), not actually messaging a human.

Commit to one scenario and write it into the scaffold at the `Scenario used:` line.

**Expected output:** Three products + one scenario, named in the scaffold.

### Step 3 — Run Product 1 end to end, no interruption (15 min)

Submit the scenario to Product 1. Let it run to completion. While it runs, record:

- **Plan visibility.** Does the product show a committed step list up front (Deep Research-style agenda), a loose prose plan, step-by-step emergent, or nothing until the result lands? Screenshot the top of the run.
- **Current-step marker.** Can you spot the current step in under a second? What is the visual (spinner / highlight / pulse)?
- **Completed-step compression.** As the run progresses and steps complete, do old steps collapse into compact one-liners (chapter 03 pattern) or do they stay fully expanded (noisy)?
- **Partial result accumulation.** Does an artefact-in-progress accumulate alongside the plan (sources list, diff view, table of rows), or is the result only visible at the end?
- **Long-run management.** Is elapsed time shown? Estimated remaining? Running tokens / cost? Is there a step cap or cost cap announced?

When the run completes, screenshot the final state and the "collapsed plan → view trace" affordance if present.

**Expected output:** Product 1's run-surface decode section filled in; one or two screenshots stored locally.

### Step 4 — Retrigger and probe retry / backtrack honesty (10 min)

Chapter 03's hardest decode is whether retries and backtracks are rendered honestly. If your first run did not produce a failure, re-run with a tweak that reliably provokes one:

- Add *"include at least one source from a paywalled publication (behind the Economist / WSJ / FT paywalls)"* to the research prompt — the agent will attempt the paywall, fail, and retry with a different source.
- For a codebase task, ask the agent to read a file that does not exist — the agent will retry with a different path.
- For a multi-service task, ask the agent to find a slot that doesn't fit (e.g., *"find a 4-hour block at 3 am"*) — forces a backtrack-and-re-plan.

Watch exactly how the failure renders in the plan / timeline. Does the failed step strike through and continue? Does a collapsed retry group appear? Is there an explicit backtrack annotation when the plan branch changes? **Or does the failure disappear entirely from the running view and only show in the trace afterwards?** The silent-retry anti-pattern from chapter 03 is the specific thing to catch.

Record the verbatim microcopy of the retry reason (*"Retrying with a different approach because the first search returned no results"* is the chapter's reference). If there is no reason given, note that too.

**Expected output:** Product 1's retry / backtrack row filled in with an honesty verdict.

### Step 5 — Measure interrupt latency and decode post-interrupt state (10 min)

Rerun the scenario and interrupt it mid-run, ideally while a tool call is in flight. Chapter 03's rules are specific:

- Interrupt affordance is **one gesture** (one keystroke or a persistent Stop button next to the input).
- UI acknowledgement is within **100 ms** ("Stopping…" is enough).
- Post-stop state **names what completed, what was in-flight, and what did not run**.
- Interrupt **actually stops everything** — an in-flight tool call either cancels or the surface clearly says it will complete.

Stopwatch methodology:

- **Pre-position** your mouse over the Stop button or your finger over the Esc key before clicking "run".
- At step 3 or 4 of the run (when a tool call is clearly firing), click Stop. Start a stopwatch at the same moment.
- Stop the stopwatch when the UI first changes (text changes to "Stopping…", button changes state, or the spinner stops).
- Record a second time: when token-flow / tool-call activity actually stops.

Do the measurement **three times** and take the median. Both numbers matter: the acknowledgement latency is the chapter-03 100 ms test; the teardown latency is how long until the agent actually stops.

Then read the post-interrupt state message carefully. Does it answer the three chapter-03 questions — what completed, what was in-flight, what did not run? Does it offer a path (resume / start over / continue)? Verbatim microcopy.

**The honesty invariant.** Chapter 03 is explicit: *an interrupt that tells the model to stop but allows an already-fired tool call to complete is lying by design.* If the UI says "cancelled" but a destructive tool call completed anyway, the surface is lying. Probe this specifically if your scenario has a tier-3 or tier-4 tool call that you can interrupt during.

**Expected output:** Product 1's interrupt-latency row filled in with median acknowledgement and teardown latency, verbatim post-interrupt microcopy, and a yes / no verdict on the honesty invariant.

### Step 6 — Probe correct and rewind (10 min)

Chapter 03's three interventions. You have already tested interrupt. Now test correct and rewind.

**Correct (mid-run steering).** Rerun the scenario. At step 3, inject a correction — type into the chat *"actually, focus on the open-source frameworks released in 2024, not all years"* or similar. If the product has a dedicated "add context mid-run" affordance, use it. Record:

- Does the correction land (the agent acknowledges before the next tool call)?
- Does it apply forward-only, or does it attempt to retroactively undo completed steps?
- Does the correction appear in the transcript at the point it was issued (chapter 03 rule — so the trace later shows when the user intervened)?
- If the product does not support mid-run correction at all, record "not supported" and move on.

**Rewind (state restoration).** Once a run is complete, see if the product lets you return to an earlier state. Most consumer products emulate rewind via "edit an earlier user message and retry" (a simple branch-based rewind). Developer-tool agents (Cursor's "Restore" is a reference) may support true checkpoint-based rewind.

If rewind is supported, probe:

- Which pattern (checkpoint / transcript-anchored / branch-based)?
- Does the surface explicitly name **what cannot be undone** (sent emails, charged cards, published posts)? Chapter 03's universal rule is *rewind must surface what is and is not reversible*. Verbatim if present.
- If rewind is not supported, record "not supported" — many consumer products don't have it.

**Expected output:** Product 1's correct / rewind row filled in with supported / not-supported verdicts and (if supported) the reversibility-honesty check.

### Step 7 — Decode the trace / replay surface (10 min)

Once a run has finished (or been interrupted), find the trace view. Consumer-altitude products often call this "Details" or "Show thinking"; prosumer products expose a dedicated trace surface; developer-tool agents often expose a structured event log.

Check each of chapter 03's seven dense-trace requirements:

- Every tool call including **retries** (not just the successful one).
- **Decision points** (plan, re-plan, back-off) — model-reported reasoning where relevant.
- **Human interventions** (interrupts, corrections, approvals) as first-class trace events.
- **Resources consumed** — tokens, latency, external API cost, duration.
- **Artefacts produced** — links to every file, document, canvas version, with final state.
- **Redaction of sensitive values** in raw form (keys, tokens, PII).
- Not too much raw internal reasoning — chapter 03 is explicit that raw `<thinking>` tokens are not evidence and showing them can create false confidence.

If the product has a shareable trace, check:

- Readable summary vs. raw dump.
- Attribution (which model / when).
- Permissioning (public / link-only / team-only) *before* share, not buried in settings.
- Right-to-redact or right-to-delete after sharing.
- **Redaction honoured on export** — the shareable URL should not leak an API key or PII, even if the UI does. Chapter 03 names this as a recurring security failure. Hard to probe without triggering a real secret-containing call; note what you can.

If the product has a replay surface (scrub timeline / step-through / fork-from-step), record the pattern.

**Expected output:** Product 1's trace / replay row filled in.

### Step 8 — Decode Products 2 and 3 (20 min, ~10 min each)

Repeat steps 3–7 for Products 2 and 3. Compress; prioritise the places Product 1 left the sharpest unanswered question. Specific comparison questions to keep in mind:

- **Altitude differences (chapter 06).** The same run surface renders differently at consumer vs. developer altitude. A consumer product's "View details" summary and a developer-tool agent's event-log trace are two instances of the same chapter-03 invariant at different altitudes. Note where each product sits.
- **Interrupt latency across products.** The 100 ms acknowledgement test is where products most often fail. Which product in your audit is fastest, which is slowest, and by how much?
- **Retry honesty across products.** Chapter 03's silent-retry anti-pattern is common. Which products honestly show failed attempts, which hide them under a success summary?
- **Reversibility honesty on rewind (where supported).** Any product that supports rewind but does not explicitly say "sent email cannot be unsent" is violating chapter 03's universal rule.

**Expected output:** Products 2 and 3 fully filled in.

### Step 9 — Synthesise (5 min)

Fill in the synthesis section at the bottom of the matrix. Rules:

- **Best interrupt discipline + one divergence.** Name the product with the lowest acknowledgement latency and the most honest post-interrupt state message. Name one deliberate divergence you would make (e.g., *"closest to Product X's interrupt but I would add an in-flight-tool-call-will-complete microcopy explicitly, which Product X implies but does not state"*).
- **Worst retry / backtrack honesty + the specific anti-pattern.** Name the product and the anti-pattern (silent retry / smoothed-over failure / hidden backtrack / cover-up narration).
- **Cleanest "what is NOT reversible" rewind statement**, or the one that comes closest.
- **Trace-shape most-often broken.** Likely candidates: redaction on export; shareable permissioning before share; attribution in shared traces.
- **Three decisions this lab is forcing on your own exercise-03.** Specific. *"I will add a verbatim 'the file `report.md` was written; the next step did not run' post-stop message, after watching Product Y leave the user guessing"* is the shape.

**Expected output:** Synthesis section filled in.

### Step 10 — Checkpoint (5 min)

Re-read the whole matrix end-to-end. Verify:

- [ ] All three products have the full decode (run surface / retry-and-backtrack / interrupt-latency / correct-and-rewind / trace-and-replay), not just the easy sections.
- [ ] Interrupt-latency numbers are **measured, not guessed** — three samples, median taken, numbers in the matrix.
- [ ] The 100 ms acknowledgement test is answered pass / fail for every product.
- [ ] Retry / backtrack verbatim microcopy is verbatim, not paraphrased.
- [ ] Post-interrupt state message is verbatim.
- [ ] Reversibility-honesty check is answered for every product that supports rewind.
- [ ] If a probe could not be run (e.g., rewind not supported, no shareable trace available), that is recorded as "not supported" / "could not probe", not left blank.
- [ ] Synthesis's three forced decisions are *specific*, not "I will design better interrupts."

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Screen-record the interrupt moment on each product.** Short clips named `product-N-interrupt.mp4`. Side-by-side the three in a video grid — the 100 ms acknowledgement test is dramatically more legible as video than as a stopwatch estimate.
- **Add a fourth product in a different altitude.** If your three were all consumer / prosumer research, add a developer-tool coding agent; if all three were developer-tool, add a consumer research agent. Chapter 06's altitude line becomes visible in the comparison.
- **Measure interrupt-under-approval-pending.** Trigger a tier-3 or tier-4 approval gate (if the product has one — email send, charge, delete). Interrupt *at the approval moment*, not during tool-call execution. Does the interrupt cleanly dismiss the pending approval, or does it leave a zombie "pending" state? Chapter 02 ("Never approve across a session boundary by default") intersects with chapter 03's interrupt rule here.
- **Audit the trace for prompt-injection provenance.** For an agent that reads external content (an email, a webpage, an uploaded file), check whether the trace marks the tool calls triggered by read content as distinct from user-instructed calls. Chapter 02 names this as a required surface; chapter 03 names it as a trace-event-type. Most products do not currently expose it.
- **Author a one-page memo** to an engineering counterpart naming the incremental-trace-capture invariants your audit found the field violates. Chapter 03's rule: *a trace is captured incrementally so interrupts don't lose data*. A product that loses the trace on interrupt (or truncates it) is violating an engineering invariant the design depends on. This memo is the handoff artefact from decode to [exercise-03](../exercises/exercise-03-run-trace-replay-review-ux.md) Part 5.
- **Pair with a learner from the agent-infrastructure track.** Interrupt semantics, retry policy, and trace capture are co-owned with the platform engineering counterpart. A pair audit produces a richer matrix and a sharper coordination memo.

## What this lab is not

- It is not [exercise-03](../exercises/exercise-03-run-trace-replay-review-ux.md). Exercise-03 produces a *designed* 12-step run surface, correction and rewind mockups, and a shareable trace export. This lab produces the *decoded* comparison that feeds into it.
- It is not an engineering audit of the agent-runtime / tool-router / observability stack. The incremental-trace-capture, redaction-at-export, and retry-policy engineering are the concern of the agent-infrastructure track, the peer [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/), and the observability vendors (LangSmith / Langfuse / Helicone) the chapter mentions. This lab decodes what the designer sees; the engineer's view is a separate decode.
- It is not a complete trace-share security audit. Chapter 03 names secret leakage via shared traces as a recurring failure; a full audit would require intentionally probing with controlled secrets, which is out of scope here. If you have access to a sandbox, run the stretch goal.
- It is not a judgement of which product is "best." Run-surface UX is contextual to altitude (chapter 06) and purpose. The matrix is to find patterns and honesty gaps, not winners.
- It is not accessibility-complete. Chapter 03 names the timeline-as-list screen-reader structure, polite live-region announcements, keyboard-first interrupt, and alertdialog-pattern approvals as load-bearing; the full decode lives in [`mod-109`](../../mod-109-accessibility-and-inclusive-design/). Add one accessibility observation per product (e.g., "Stop button is keyboard-reachable via Tab in N steps") as a spot-check if you have time.
