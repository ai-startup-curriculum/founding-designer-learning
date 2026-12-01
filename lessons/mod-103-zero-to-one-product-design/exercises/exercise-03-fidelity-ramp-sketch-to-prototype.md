# exercise-03: Fidelity Ramp — Sketch to Prototype

**Estimated effort:** 3 hours

## Objective

Walk a single surface — one route of an AI product — through all five rungs of the fidelity ramp from [chapter 04](../04-the-fidelity-ramp.md): **sketch → wireframe → lo-fi mockup → hi-fi mockup → clickable prototype**. For each rung, note explicitly which design decisions were locked at that rung and which remained open. The deliverable is the five artifacts plus a short decision-log showing the ramp's forcing function.

The point of the exercise is not to produce a shippable prototype in 3 hours (you won't). The point is to feel the forcing function — each rung locks a specific decision — and to build the muscle of deciding, in real time, which rung to stop at for a given conversation.

## Prerequisites

- Read [chapter 04 — The Fidelity Ramp](../04-the-fidelity-ramp.md).
- Have working access to [Figma](https://www.figma.com/) (the free tier is sufficient). Optional: one AI prototyping tool from [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/)'s list — [Figma Make](https://www.figma.com/make/), [Vercel v0](https://v0.dev/), [Lovable](https://lovable.dev/), [Framer AI](https://www.framer.com/ai), or [Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them).
- Have pen and paper (or a tablet with a sketching app) for the sketch rung — this is not negotiable; sketching on screen in Figma from frame-one erases what the sketch rung is supposed to teach.
- Pick a surface. Three options:
  1. **A route from your exercise-01 compressed MVP.** Pick the primary-flow route (the one the core bet depends on).
  2. **A specific AI-product surface you want to redesign**. Pick one route; don't try to redesign the whole product.
  3. **A hypothetical starter**: the summary view of an AI meeting-notes agent, where the user sees the AI-generated summary of a 45-minute meeting with action items extracted.

## Problem statement

Produce, in order, all five rungs for the chosen surface. For each rung, write down (in a decision log) what the rung locked in and what remained open. Share the final artifact plus the decision log as if you were handing it to the founding team for a Monday review.

## Requirements

### Rung 1 — Sketch (15 minutes, pen and paper)

- 3–5 alternative layouts of the surface, each on a quarter-sheet. Boxes, labels, arrows. No typography commitments, no colour, no refinement.
- Photograph or scan the sketches; include the photo in the deliverable.
- Decision-log entry: which structural layout did you pick and why?

### Rung 2 — Wireframe (30 minutes, Figma)

- One wireframe of the chosen structural layout. Monochrome or near-monochrome. Correct spacing. Placeholder copy allowed but sections named accurately. Components approximate the design system's structure but not visuals.
- Include the flow context — one wireframe of the preceding screen and one of the following screen, to show the surface in the flow.
- Decision-log entry: which components (button, input, card, list, etc.) did you select for each region? What information architecture did the wireframe commit to?

### Rung 3 — Lo-fi mockup (30 minutes, Figma)

- One lo-fi mockup. Correct typography scale, defensible colour palette (free to grab a Tailwind palette or shadcn defaults), real-ish copy, real logo if you have one. Still lacks interaction states.
- Decision-log entry: what brand / feel decisions were locked? Does the surface feel like a trustworthy enterprise tool, a playful consumer tool, or something else?

### Rung 4 — Hi-fi mockup (60 minutes, Figma)

- One hi-fi mockup, pixel-correct, with the six-state coverage board from [chapter 05](../05-information-architecture-flow-and-state-coverage.md) — empty, loading, error (at least two error types for an AI product), success, permission-denied, degraded. If a state does not apply, mark "N/A — reason" explicitly.
- Real copy for the primary surface. Real-ish data. Final typography and colour. Component states visible (default, hover, pressed, disabled, focused where relevant).
- Decision-log entry: what interaction-state decisions were locked? Which states were hardest to design and why?

### Rung 5 — Clickable prototype (45 minutes)

- Either (a) a Figma prototype with click-targets linking the three states of the primary action (default → loading → success / error), or (b) an AI-tool prototype (v0, Lovable, Figma Make, Artifacts) that renders the surface as a working page.
- Must support *actual interaction* on the primary action — clicking the button produces a visible response, even if the AI response is faked / stubbed.
- Decision-log entry: what did you learn from the interactive prototype that you had not noticed in the static hi-fi? Flag any changes you would make to the hi-fi based on the prototype.

### The decision log

A short table (five rows, one per rung):

| Rung | Time spent | What was locked | What remained open | What surprised you |
|---|---|---|---|---|

Plus a 3–5 sentence reflection at the bottom: *for this specific surface*, which rung's conversation would have been the right stopping point if you had only an hour? If you had only 30 minutes? Which rung produced the most learning per minute?

## Starter guidance

- **Pen on paper, actually.** Resist the urge to sketch in Figma. The forcing function of sketching is its imprecision; Figma removes the imprecision and the forcing function with it.
- **Timebox each rung.** Overrunning a rung is the exercise failing. If your sketch rung takes 45 minutes, you have drifted into wireframing without noticing.
- **The decision log is the deliverable.** The artifacts are the evidence; the log is the point. If you cannot articulate what each rung locked, the rung wasn't doing its job.
- **Hi-fi is the longest rung and the hardest to compress.** The state-coverage board is where the time goes. Resist the temptation to ship only the happy path; chapter 05's six states exist because the states are the bugs.
- **For the prototype rung, pick the tool that fits what you already have.** If your hi-fi is in Figma, Figma prototyping is the fast path. If you want to try an AI tool and have one ready, use it — but budget the tool-learning time outside the 45-minute window, or you will not finish.
- **If you run out of time**, stop the exercise at the current rung and write a decision-log entry explaining what remained. A partial walk with an honest log is more valuable than a hurried full walk.

## Acceptance criteria

The deliverable is complete when:

- All five rungs are produced (even if the clickable prototype is minimal).
- The sketch rung is photographed pen-and-paper work (or equivalent — a stylus on a plain-canvas sketching app is acceptable, Figma frames are not).
- The hi-fi rung includes a six-state coverage board with every state either designed or explicitly marked N/A with a reason.
- The clickable prototype supports at least one interaction on the primary action, showing at least two state transitions.
- The decision log has one filled row per rung and a 3–5 sentence reflection answering the "which rung for which conversation" question.

## Stretch goals

- **Run the ramp twice** on the same surface — once sequentially (as above) and once *jumping* to hi-fi directly. Compare: did the sequential walk catch anything the jump missed? Did the jump save time in a way the sequential walk did not? This is the empirical version of chapter 04's "variants jump, novelties walk" rule.
- **Ship the clickable prototype to a real user** (a classmate, a friend, a colleague) and watch them use it for 5 minutes. Note what the prototype's rough edges taught them about the surface that the hi-fi static did not. If this is your first exposure to [`mod-102`](../../mod-102-discovery-and-small-n-research/) chapter 03 usability testing, run it as a very short version of that test.
- **Compare the AI-tool prototype path to the Figma-tool prototype path** — build the same prototype in both, time it, note what was easier / harder in each. Writeup should be a paragraph. This is prep for [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/).
- **Pair the exercise with a classmate** who ran it on a different surface. Trade decision logs; note the one entry in their log you would challenge and why.
