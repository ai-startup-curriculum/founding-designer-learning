# exercise-01: Opportunity Solution Tree For One Bet

**Estimated effort:** 2 hours

## Objective

Produce a working **opportunity solution tree (OST)** in the Teresa Torres shape for a single desired outcome at a real-or-hypothetical AI startup, pruned to founding-team scale (one outcome, three to five opportunities, one candidate solution per opportunity under current test, one assumption test identified for the week). The tree you produce should be defensible in a 30-minute founding-trio OST review per [chapter 01](../01-continuous-discovery-at-founding-scale.md).

## Prerequisites

- Read [chapter 01 — Continuous Discovery at Founding-Team Scale](../01-continuous-discovery-at-founding-scale.md) and [chapter 02 — JTBD for AI Products](../02-jtbd-for-ai-products.md).
- Have skimmed Teresa Torres's [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) overview and at least one OST-example post on the [Product Talk blog](https://www.producttalk.org/blog/). The canonical OST introduction post — [*Opportunity Solution Trees: Visualize Your Discovery to Stay Aligned and Drive Outcomes*](https://www.producttalk.org/opportunity-solution-trees/) — is a good single read if you have time for only one.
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
- The tree renders as nested Markdown lists or as an exported FigJam / Miro image embedded in the Markdown. A text-only tree is acceptable for the exercise; a shared-workspace version is the stretch goal below.

### The assumption test

For **one** of the candidate solutions above, specify the single riskiest load-bearing assumption and the test you would run this week. The specification has six fields:

- **Opportunity.** Which level-2 node.
- **Solution.** Which level-3 node.
- **Assumption.** One sentence naming the load-bearing claim ("users will click a low-confidence sentence through to source before pasting the summary"), not a vague statement ("users want more confidence"). The assumption should be falsifiable in one week with the method you name next.
- **Category.** One of the five from [chapter 01](../01-continuous-discovery-at-founding-scale.md) (desirability, viability, feasibility, usability, ethics). Name only one; if the test spans two categories, it is probably two tests.
- **Method.** The specific tool / technique from [chapter 05](../05-research-tool-stack.md)'s tool table (e.g., a Maze unmoderated prompt, a Lookback 30-minute moderated session, a fake-door landing page, a prompt-eval benchmark run). Reference the tool by name — "we'll run a user test" is not a method.
- **Success / failure conditions.** Both stated in advance, as `N of M` counts per [chapter 04](../04-small-n-analytics-and-session-replay.md)'s small-N discipline. Example: *"Success: 3 of 5 users click through to source on a low-confidence sentence before pasting the summary. Failure: 3 of 5 users delete the low-confidence sentence without clicking through. If 2 of 5 do each, the result is inconclusive and we rerun with a sharper task next week."*

A worked example — the six fields assembled against the action-item opportunity from [chapter 01](../01-continuous-discovery-at-founding-scale.md)'s illustrative sketch, so you can see the shape before you write your own:

- **Opportunity.** *"The summary is good but the action items are generic."*
- **Solution.** Role-specific action-item templates learned from the first three meetings.
- **Assumption.** CS managers will accept a role-shaped action item ("follow up with procurement by Friday") unedited more often than a generic one ("follow up with the customer") on the same underlying meeting.
- **Category.** Desirability — the "accept unedited" behaviour is the proxy signal that the role-shaping is actually worth the model-cost of generating it.
- **Method.** A [Lookback](https://www.lookback.com/) 30-minute moderated session with three CS-manager participants from the existing design-partner list, each shown the same meeting replayed twice — once with generic action items, once with the role-shaped variant — and asked to walk through their edit behaviour out loud.
- **Success / failure conditions.** Success: 2 of 3 participants accept at least 2 of 3 role-shaped action items unedited *and* edit at least 2 of 3 generic ones. Failure: acceptance is undifferentiated across the two variants (e.g., both variants fully edited, or both fully accepted). A split result (role-shape wins for one participant, loses for two) is inconclusive — rerun with three new participants and tighter task framing before escalating to build.

### The evidence stub

For each opportunity, note what evidence *would* justify it. Three sources per opportunity is the target. An opportunity carried on *zero* sources is a hunch; an opportunity carried on *one* source is not yet triangulated per [chapter 04](../04-small-n-analytics-and-session-replay.md) — flag it in the deliverable rather than hide it.

- An interview quote / Dovetail tag (real if you have one, placeholder like `[Dovetail: insight-023]` if hypothetical). Prefer verbatim language from the user over a paraphrase — paraphrases are evidence you *interpreted* something, not evidence of what the user said.
  - ✅ *"'I literally retype the summary into Slack because I don't trust the one it gave me.' [Dovetail: jtbd-interview-004, 00:23:11]"*
  - ❌ *"Users mentioned trust issues with summaries."*
- A quantitative signal (funnel number, replay observation) if you have one, or the metric you would instrument to produce one. State the signal as `N of M at step X` per [chapter 04](../04-small-n-analytics-and-session-replay.md)'s small-N discipline, not as a percentage.
  - ✅ *"4 of 7 PostHog replays in the week of Nov 11 show the user deleting the generated summary before pasting their own text at the `summary_shared` step."*
  - ❌ *"~57% of users don't trust the summary."* (A percentage from an N of 7 is noise dressed up as signal; keep the N visible.)
- A tie to the deterministic predecessor behaviour, per [chapter 02](../02-jtbd-for-ai-products.md) ("in the old world, the user did X; the new world's job shifts because ..."). Name the predecessor tool or workflow specifically — a vague "manual process" is not the same as "the account manager wrote the summary by hand in Google Docs after a 45-minute call".
  - ✅ *"Predecessor: the account manager wrote the summary by hand in Google Docs after a 45-minute call, pasting direct quotes from their meeting notes; the AI summary removes the quote-anchoring step, which is exactly what the trust gap tracks to."*
  - ❌ *"Predecessor: the user did it manually before."*

### The pruning commentary

At the bottom of the deliverable, add a short section titled **"Pruned"** listing at least two opportunities or solutions you considered and *removed*, with a one-sentence reason each. This section is the discipline that distinguishes a usable OST from a wishlist. Each pruning note names the node, the reason, and — when the reason is evidence-driven — the evidence pointer:

- ✅ *"Pruned opportunity: 'I can't tell which model the summary came from.' Two of five interviewees mentioned the model name unprompted; three did not care. Pruned as non-blocking for the root outcome. [Dovetail: jtbd-interview-007]"*
- ❌ *"Pruned opportunity: didn't seem to matter."*

A vague reason ("felt low-priority", "out of scope") is a signal the opportunity was never properly discovered in the first place — rewrite it as a specific tie to the root outcome, a specific competing opportunity you kept, or a specific piece of evidence that invalidated it.

## Starter guidance

- Write the root outcome **last**. Most learners write it first, then can't fit opportunities under it. Start by brainstorming 10–15 candidate opportunities from the JTBD / OST reading, then ask "what single outcome do all of these contribute to?" — that is your root.
- Phrase opportunities in the **user's voice**, not the company's. The OST is a map of customer-world problems. If an opportunity reads like a product feature or a KPI, rewrite it.
- **Test the riskiest assumption**, not the easiest. For a new AI feature the easy test is usability; the risky test is almost always desirability or AI-feasibility. See [chapter 01](../01-continuous-discovery-at-founding-scale.md)'s five-category list.
- Keep the tree pruned. If you have six opportunities, remove one before submitting. If you have four candidate solutions on one opportunity, pick the most defensible one. The point of the pruning is attention, not completeness.
- Pre-state the **failure condition** of your assumption test explicitly, not just the success condition. "The confidence surface works if 3 of 5 users click through to source on a low-confidence sentence" is only half a test; the other half is "and it fails if 3 of 5 users delete the low-confidence sentence without clicking through." Writing both halves before the test prevents ex-post re-interpretation of ambiguous results.
- Resist adding a **sub-opportunity layer** on your first OST. Teresa Torres's canonical shape supports multi-level opportunity branching, but at founding scale a two-level opportunity tree is almost always over-structured — you will struggle to prune, and you will confuse "opportunity sub-type" with "candidate solution". If you believe a sub-opportunity level is earned, write the justification into the deliverable per the stretch goal below.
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
