# exercise-05: Async Design Critique Run

**Estimated effort:** 2 hours (plus ~48 hours of calendar time for the async window)

## Objective

Run a complete founding-stage **async design critique** against a design artifact you own, using the six-check self-review and four-move async-review method from [chapter 06](../06-async-design-critique-without-peers.md). Produce the critique-package artifacts — self-review log, async frame, feedback roundup, decision log — and close the critique with a defensible ship / hold decision using the framework from [chapter 07](../07-ship-vs-polish-at-founding-stage.md).

The exercise's forcing function is the written discipline. Most founding-stage designers skip the writing (because "the file is self-explanatory") and ship surprised. The exercise forces every stage to produce an artifact.

## Prerequisites

- Read [chapter 06 — Async Design Critique Without Peer Designers](../06-async-design-critique-without-peers.md) and [chapter 07 — Ship vs. Polish at Founding Stage](../07-ship-vs-polish-at-founding-stage.md).
- Have a design artifact to critique. Ideally the output of exercise-03 or exercise-04 so you carry work through the module. If neither, use a fresh hi-fi mockup of an AI-product surface of your choice.
- Line up **2–3 reviewers** for the async-critique window. Options:
  1. **A real founding team / co-workers** if you are at a startup.
  2. **A classmate pair plus one outside-design reviewer** (an engineer, a PM, a founder in your network).
  3. **A dedicated peer-review group** if you are taking this module with a cohort.
- Agree with your reviewers on a bounded 24–48-hour window before you start.

## Problem statement

Run the self-review discipline over the artifact (six checks), then run the async-critique ritual (four moves), then produce the ship-vs-polish decision log that closes the critique. Deliverable is a single critique-package file (Markdown or Notion doc) that contains every artifact in order.

## Requirements

### Part 1 — Self-review log (six checks)

Document each of the six checks from chapter 06, one short paragraph per check:

1. **One-sentence bet**: write the bet the surface is testing. If the surface was produced for exercise-01 / 03 / 04, carry the bet forward from there.
2. **Heuristic pass**: list the top 3 heuristic findings from a two-pass single-evaluator walk (the compressed method from [chapter 02](../02-nielsen-heuristics-regrounded-on-ai-saas.md)). For each: heuristic, severity, proposed fix.
3. **Signification audit**: run the 5-second test (ideally on someone outside the design; if unavailable, document the self-run), alt-text walk, keyboard walk, mobile walk. Note each audit's outcome in one sentence.
4. **State-coverage check**: confirm all six states (empty, loading, error — with AI sub-taxonomy — success, permission-denied, degraded) are designed or explicitly deferred.
5. **Evidence check**: for each major design decision, name the evidence that supports it (heuristic, discovery synthesis, usability finding, or acknowledged taste judgement).
6. **Fidelity check**: is the artifact at the right fidelity for the conversation it is about to have?

### Part 2 — The async frame (one post)

Draft the written frame you would post with the artifact (per chapter 06's move 1). Must include:

- One-sentence identification of what the artifact is.
- Specific statement of what you are asking the reviewers to look at and what you are *not* asking them to look at.
- 2–3 sentences on the major decisions and their evidence.
- 1–2 decisions still open.
- A specific deadline.

The frame should be 150–250 words. Longer is prescriptive; shorter is under-framed.

### Part 3 — Role-routing

List your 2–3 reviewers and, for each, the specific question(s) you are asking them to focus on (per chapter 06's move 2). "CEO: please read the empty-state copy for brand voice; engineer: please flag any state the current component library cannot build cleanly" is the shape.

### Part 4 — Feedback roundup

After the async window closes, collect the feedback into a single table:

| Reviewer | Feedback | Category | Decision | Reason |
|---|---|---|---|---|

Where:

- **Category** is one of: structural (flow / IA), heuristic (one of Nielsen's ten), signification (affordance / signifier), craft (visual / state), scope / out-of-bet.
- **Decision** is one of: adopt, defer, reject.
- **Reason** is a one-sentence justification — the evidence-grounding discipline from chapter 06.

Target at least 6 feedback items. If you received fewer, the frame was likely under-specified; iterate and re-request.

### Part 5 — Ship-vs-polish decision log

For each remaining rough edge after the feedback is processed, run the chapter-07 four-question framework and record the decision in the chapter-07 table shape:

| Rough edge | On bet? | First 60s? | Trust-adjacent? | Acknowledgable? | Decision | Reason |
|---|---|---|---|---|---|---|

Target 3–5 rough edges in the log, with at least one marked "hold" and at least one marked "ship with acknowledgment".

### Part 6 — The retrospective paragraph

A short closing paragraph (3–5 sentences) on what the async critique produced that you would not have caught alone. If the honest answer is "very little" — surface that; it is a legitimate finding about your self-review discipline, not a failure of the exercise.

## Starter guidance

- **Write the async frame before you share the file.** The frame is the single biggest lever for critique quality. A file shared without a frame will get generic feedback; a file with a specific frame gets specific feedback.
- **Do not defend the artifact in the thread during the window.** If a reviewer misunderstands a decision, log it; you will respond in the decision log after the window closes, not in the thread during. Defending in-thread shortens the feedback window because reviewers back off.
- **Role-route like you mean it.** Tagging a founder on a brand-feel question gets a response; tagging them on a state-coverage question gets silence. Reviewers respond to questions they can answer.
- **The hardest discipline is "reject with a reason".** Some feedback will be wrong. The move is not to silently ignore it; it is to write a one-sentence rejection reason. "Rejecting — the proposed change would weaken the trust-bet signal per the exercise-01 bet statement" is a legitimate rejection; so is "Rejecting — taste judgement, want to preserve the current visual weight" when it is honest.
- **The ship-vs-polish table is the exercise's hardest section.** Resist the pull to mark everything "hold". A disciplined founding-stage designer ships most rough edges with acknowledgment, holds the specific ones that violate craft-bar invariants.
- **If the 24–48 hour window produces zero feedback**, the problem is almost always the frame. Re-write the frame tighter and re-request. Do not file "no feedback" as a result.

## Acceptance criteria

The deliverable is complete when:

- The self-review log documents all six checks, with at least top 3 heuristic findings and evidence-grounding for major decisions.
- The async frame is 150–250 words and includes the five frame components.
- Role-routing is explicit: each reviewer tagged with a specific question.
- The feedback roundup is a table with at least 6 feedback items, each categorised and decided (adopt / defer / reject) with a one-sentence reason.
- The ship-vs-polish decision log covers 3–5 rough edges with the four-question framework explicitly applied.
- The retrospective paragraph names at least one specific thing the async critique produced that the self-review missed, or honestly surfaces that it did not.
- A reader unfamiliar with the artifact can read the critique package in 15 minutes and understand both the artifact's state and the design-decision trail.

## Stretch goals

- **Run the critique twice** — once with the full six-check self-review, once skipping it. Compare the feedback quality. The exercise is the empirical case for the self-review discipline.
- **Pair the exercise with a classmate** who ran their own critique. Review each other's critique package: did the frame match the questions? Did the role-routing get specific answers? Was the ship-vs-polish log defensible?
- **Convert the ship-vs-polish log into the week's Thursday-review artifact** from [chapter 07](../07-ship-vs-polish-at-founding-stage.md). Share it with your reviewers as the follow-up — "here's what we're shipping, what we're holding, and why" — and note which items get push-back.
- **Observe a real design critique** at a company that has peer designers, if you can arrange access. Note the mechanics that only work with peer designers present vs. the mechanics that transfer to founding stage. A paragraph in the retrospective on the comparison.
- **Record the critique thread** (with reviewers' consent) and review it a week later. Which feedback moves aged well? Which did not? This is a reflective exercise on signal vs. noise in async critique that is hard to see in the moment.
