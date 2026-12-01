# exercise-02: Nielsen Heuristic Re-grounding on an AI Product

**Estimated effort:** 3 hours

## Objective

Run a **single-evaluator heuristic evaluation** (the founding-stage compression of NN/g's [canonical method](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/)) against a live AI product surface. Score each of Nielsen's ten heuristics with specific findings at the [four-level severity scale](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/). Pay specific attention to the **AI-era delta** on each heuristic from [chapter 02](../02-nielsen-heuristics-regrounded-on-ai-saas.md) — most of the interesting findings sit where the plain heuristic reads differently because the surface is AI.

## Prerequisites

- Read [chapter 02 — Nielsen's Ten Heuristics, Regrounded on AI SaaS](../02-nielsen-heuristics-regrounded-on-ai-saas.md).
- Have the original references at hand: [Nielsen's ten heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [severity-rating article](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/), [how-to-conduct guide](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/).
- Pick a target surface. Three options:
  1. **Your own product's primary flow.** If you're at an AI startup, use your own first-session or primary workflow.
  2. **A public AI product.** A specific flow on ChatGPT, Claude.ai, Perplexity, Cursor, Linear's AI features, GitHub Copilot, v0, Lovable, or similar. Scope to *one flow* (e.g., the first-session onboarding, a document-upload-and-summarise flow, a code-edit flow) — not the whole product.
  3. **A paired evaluation** with a peer where each of you evaluates a flow the other uses regularly, so you each get a fresh-eyes read.

## Problem statement

Walk the target flow end-to-end **twice**, 24 hours apart (per the two-pass compression from chapter 02). Score every heuristic against every screen you traverse. Produce a heuristic-evaluation report that documents your findings, flags the AI-era deltas, and proposes specific fixes. Use the deliverable as if you were about to hand it to the founding team at the next weekly design critique.

## Requirements

### The scoping statement (short)

- Name the specific surface under evaluation (product + flow).
- State the assumed primary user and the job they are trying to accomplish.
- State the environment you tested in (browser / OS / device / signed-in or signed-out).

### The findings table

One row per finding, with columns:

- **Heuristic** — which of Nielsen's ten the finding relates to. One heuristic per finding (if a finding spans several, pick the strongest and note the others).
- **Screen** — which specific screen or state the finding occurred on.
- **Severity** — 0 (not a problem), 1 (cosmetic), 2 (minor), 3 (major), 4 (catastrophic), per NN/g's scale.
- **AI-era?** — yes / no. If yes, note which AI-era delta from chapter 02 it corresponds to.
- **Description** — one sentence on what the problem is. Include specific detail: "the Send button gives no loading state and remains clickable during the 4-second model response" is a finding; "the button is bad" is not.
- **Proposed fix** — one sentence on the specific change you would make. "Disable the button on press and show an inline spinner; expose Esc / Cmd+. to cancel" is a fix; "fix the button" is not.

Target: **at least 12 findings** across the flow, with at least 5 flagged as AI-era. (If you cannot find 5 AI-era findings on your target surface, the surface is either exceptionally mature or you are reading the plain heuristics without the AI-era delta — re-read chapter 02's second half and re-walk.)

### The severity rollup

A short summary of counts:

- Catastrophic (severity 4): N
- Major (severity 3): N
- Minor (severity 2): N
- Cosmetic (severity 1): N

Any catastrophic or major finding is called out individually in the summary with the proposed fix.

### The AI-era delta read (3–5 sentences)

A short written reflection on which AI-era deltas were most load-bearing on the surface under test. The goal is to practice the pattern that mature AI-UX critique routes through — not generic heuristic complaints but specific AI-era-informed ones.

## Starter guidance

- **Use the live product, not a Figma file** or documentation. The heuristics are evaluating the surface's actual behaviour, including states that only appear under real conditions (slow network, failed response, empty state).
- **Make the second pass 24 hours after the first.** A single evaluator doing two walks is a reasonable substitute for two evaluators doing one walk; the gap matters because fresh eyes catch things familiarity hides.
- **Write findings in the user's voice, not the designer's.** "Users cannot tell when the model is working because the Send button looks the same whether the request is in flight or not" beats "visibility of system status heuristic violation".
- **Pay specific attention to the AI-specific error sub-taxonomy** from chapter 02 — refusal, context-limit, rate-limit, hallucination surfaces. Production AI surfaces consistently under-ship here.
- **Don't invent severity levels.** Stick to NN/g's 0–4; it exists so your critique is comparable to others'.
- **If you find zero findings on a heuristic, say so explicitly.** "Heuristic 10 (help and documentation) — no findings; the empty state and example-prompt gallery adequately cover the documentation surface." No-finding statements are evidence the heuristic was evaluated, not that it was skipped.

## Acceptance criteria

The deliverable is complete when:

- A scoping statement names the specific surface, user, job, and test environment.
- The findings table has at least 12 rows, with at least 5 AI-era-tagged findings referring to specific deltas from chapter 02.
- Every finding has a specific description and a specific proposed fix.
- The severity rollup is present with counts in all four levels, and any catastrophic or major finding is called out with its proposed fix.
- A 3–5-sentence AI-era delta read closes the deliverable.
- Both passes of the evaluation are documented (even if the second pass only produced incremental findings).

## Stretch goals

- **Run a third pass as a mobile walk** (per chapter 03's signification audit). Note any AI-era findings that only surface on the smaller viewport (streaming responses that scroll off screen, chat composer keyboard interactions, etc.).
- **Convert the top 3 major / catastrophic findings into Figma frames** showing the current state and the proposed fix. This is the artifact that would actually reach engineering.
- **Pair with a classmate** who evaluated the same surface. Compare findings. Where you both found the same issue, note the convergence; where you disagreed, discuss whether it's a real heuristic disagreement or a different interpretation of the surface.
- **Score your own in-progress product surface** with the same method and defend any heuristic you intentionally violate. The "intentionally" word is the discipline — accepted violations are design decisions; unintentional ones are bugs.
- **Write a one-page memo to the founding team** summarising the top 3 findings in the chapter-06 critique-ritual shape — frame, decisions-and-evidence, what's open, deadline.
