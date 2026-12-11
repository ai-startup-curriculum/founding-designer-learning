# exercise-01: Opportunity Solution Tree For One Bet

**Estimated effort:** 2 hours

## Objective

Produce a working **opportunity solution tree (OST)** in the Teresa Torres shape for a single desired outcome at a real-or-hypothetical AI startup, pruned to founding-team scale (one outcome, three to five opportunities, one candidate solution per opportunity under current test, one assumption test identified for the week). The tree you produce should be defensible in a 30-minute founding-trio OST review per [chapter 01](../01-continuous-discovery-at-founding-scale.md).

## Prerequisites

- Read [chapter 01 — Continuous Discovery at Founding-Team Scale](../01-continuous-discovery-at-founding-scale.md) and [chapter 02 — JTBD for AI Products](../02-jtbd-for-ai-products.md).
- Have skimmed Teresa Torres's [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) overview and at least one OST-example post on the [Product Talk blog](https://www.producttalk.org/blog/). The canonical OST introduction post is a good single read if you have time for only one <!-- needs-research: cite the exact canonical Torres OST introduction post URL on producttalk.org (approx. 2016 "Opportunity Solution Tree: Visualize Your Discovery…") -->.
- Have the five-category assumption-test list from chapter 01 (desirability, viability, feasibility, usability, ethics) open while you build the level-4 test — the categories are also discussed in Marty Cagan's [*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and the [SVPG product-discovery articles](https://www.svpg.com/articles/).
- Pick a target company. Three options; pick one:
  1. A **real AI startup** you are working at, interviewing with, or would plausibly consider.
  2. A **public-knowledge AI startup** you can study from their site, changelog, and press.
  3. A **hypothetical AI startup** with a two-sentence brief: stage, product, target customer.

## Problem statement

Pick one **desired outcome** at your chosen company — the kind the CEO would accept as a "this is what we are optimising for right now" statement (not an annual OKR, not a vanity metric). Build an OST with the structure from chapter 01:

- Root: the desired outcome.
- Level 2: 3–5 customer opportunities (needs, pains, desires), each phrased as a customer-perspective statement.
- Level 3: one candidate solution currently under test per opportunity.
- Level 4: for one of those candidate solutions, the single riskiest load-bearing assumption and the test you would run this week to validate or invalidate it.

The deliverable is a single file (Markdown or FigJam / Miro export + Markdown). Produce it in a form the fictional founding team could read on a Monday morning.

## Requirements

### The tree itself

- One root outcome, one sentence, measurable (contains a verb and a metric direction — minimise / maximise / reach).
- 3–5 opportunities on level 2, each written as a customer-voice sentence (not a feature phrasing). Example of each shape:
  - ✅ *"I don't trust the summary enough to forward it to my director."*
  - ❌ *"Add a confidence indicator to the summary surface."*
- Under each opportunity, name **one** candidate solution currently under test. If you do not have a candidate solution, explicitly write `candidate solution: none yet — under discovery`.
- One assumption test described in full: which opportunity, which solution, which assumption, which of the five categories (desirability, viability, feasibility, usability, ethics), which method ([chapter 05](../05-research-tool-stack.md) tool table), success / failure condition pre-stated.

### The evidence stub

For each opportunity, note what evidence *would* justify it. Three sources per opportunity is the target:

- An interview quote / Dovetail tag (real if you have one, placeholder like `[Dovetail: insight-023]` if hypothetical). Prefer verbatim language from the user over a paraphrase — paraphrases are evidence you *interpreted* something, not evidence of what the user said.
- A quantitative signal (funnel number, replay observation) if you have one, or the metric you would instrument to produce one. State the signal as `N of M at step X` per [chapter 04](../04-small-n-analytics-and-session-replay.md)'s small-N discipline, not as a percentage.
- A tie to the deterministic predecessor behaviour, per [chapter 02](../02-jtbd-for-ai-products.md) ("in the old world, the user did X; the new world's job shifts because ..."). Name the predecessor tool or workflow specifically — a vague "manual process" is not the same as "the account manager wrote the summary by hand in Google Docs after a 45-minute call".

### The pruning commentary

At the bottom of the deliverable, add a short section titled **"Pruned"** listing at least two opportunities or solutions you considered and *removed*, with a one-sentence reason each. This section is the discipline that distinguishes a usable OST from a wishlist.

## Starter guidance

- Write the root outcome **last**. Most learners write it first, then can't fit opportunities under it. Start by brainstorming 10–15 candidate opportunities from the JTBD / OST reading, then ask "what single outcome do all of these contribute to?" — that is your root.
- Phrase opportunities in the **user's voice**, not the company's. The OST is a map of customer-world problems. If an opportunity reads like a product feature or a KPI, rewrite it.
- **Test the riskiest assumption**, not the easiest. For a new AI feature the easy test is usability; the risky test is almost always desirability or AI-feasibility. See [chapter 01](../01-continuous-discovery-at-founding-scale.md)'s five-category list.
- Keep the tree pruned. If you have six opportunities, remove one before submitting. If you have four candidate solutions on one opportunity, pick the most defensible one. The point of the pruning is attention, not completeness.
- Pre-state the **failure condition** of your assumption test explicitly, not just the success condition. "The confidence surface works if 3 of 5 users click through to source on a low-confidence sentence" is only half a test; the other half is "and it fails if 3 of 5 users delete the low-confidence sentence without clicking through." Writing both halves before the test prevents ex-post re-interpretation of ambiguous results.
- The *shape* of the tree matters more than the specific content for this exercise; a defensible tree about the wrong product beats a confused tree about the right one.

## Acceptance criteria

The deliverable is complete when:

- The OST has exactly one root outcome, 3–5 opportunities, one candidate solution per opportunity (or an explicit "none yet").
- The root outcome is measurable and uses minimise / maximise / reach phrasing.
- Every opportunity is phrased in customer-voice, not feature-voice.
- One assumption test is fully specified: opportunity, solution, assumption, category, method, success / failure condition.
- Each opportunity has an evidence stub listing at least two of: interview quote reference, quantitative signal, predecessor-behaviour tie.
- A **Pruned** section lists at least two removed opportunities / solutions with a reason each.
- A reader unfamiliar with the chapters can read the whole deliverable in under 10 minutes and tell you what the team is betting on next week.

## Stretch goals

- Convert the tree into a **FigJam** or **Miro** board as it would actually live in the shared team workspace, with each node linked to its evidence stub in a Dovetail-style sidebar. Export a PNG + the Markdown narrative.
- Add a second level of opportunities ("sub-opportunities") under one of the main ones. Note explicitly when the sub-opportunity level earned the extra depth and when it was over-structuring.
- Pair with a peer who did the same exercise on a different company. Review each other's trees for: customer-voice phrasing, riskiest-assumption choice, whether the "Pruned" section is honest. Note the single piece of feedback that would most improve your tree.
- Draft the **30-minute founding-trio OST review agenda** (per chapter 01) you would run against this tree, including the specific quote or metric you would open with.
