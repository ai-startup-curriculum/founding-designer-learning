# exercise-01: MVP Scope Compression Drill

**Estimated effort:** 2 hours

## Objective

Take a mid-scope AI product spec — either a real one you are working on or a hypothetical one — and compress it to a defensible **one-page MVP** using the three-pass method from [chapter 01](../01-scope-compression-and-galls-law.md). The deliverable is the compressed spec plus a written defence of the cuts; the point of the exercise is the compression discipline, not the specific product.

## Prerequisites

- Read [chapter 01 — Scope Compression and Gall's-Law Simple-System-First](../01-scope-compression-and-galls-law.md).
- Have a reference for Eric Ries's [MVP definition](http://theleanstartup.com/) and Gall's Law ([overview](https://en.wikipedia.org/wiki/John_Gall_(author))) at hand.
- Pick one of three starting points:
  1. **A real spec** from your current company / startup (anonymise if needed).
  2. **A public-knowledge AI product** — write a 1-paragraph pseudo-spec of a mid-stage AI product (e.g., a research assistant, a coding agent, a meeting-notes tool) with roughly 6–10 planned routes.
  3. **A hypothetical AI startup** — use this canonical starter: *"An AI legal-summary tool for small-business operations teams. First-release scope: landing page, signup / login, document upload, processing / progress view, summary view, summary history, team management, billing, integrations, help center, settings."*

## Problem statement

Produce a **one-page MVP spec** from the starting point, using the three-pass method:

- **Pass 1** — per-route job statement: for every proposed route, write the one-sentence job the user hired the product for on that route. Cut routes that cannot support a sentence.
- **Pass 2** — primary-action naming: for each surviving route, name the single primary action.
- **Pass 3** — cut-vs-keep interrogation: walk every remaining element and ask whether removing it would break the user's ability to make progress.

Then write the compressed MVP spec in the structure specified below, plus a written defence of the cuts.

## Requirements

### The core-bet statement (1 paragraph)

Name the single core bet the MVP is testing. Use one of the four shapes from chapter 01 (capability, workflow, trust, distribution). The sentence has to be specific enough that a usability test finding could invalidate it. "*Users will trust AI legal summaries when every claim is cited back to the source paragraph*" is a bet; "*users will like the product*" is not.

### The compressed route list

List the surviving routes after all three passes. For each:

- Route name and one-sentence job statement.
- Primary action.
- Allowed secondary actions (max 2).
- Any deferred-but-flagged elements (things you cut but want to revisit).

### The three-pass log

Document the compression trail:

- **Pass 1 output**: starting route count → surviving route count. For each cut route, one-sentence reason.
- **Pass 2 output**: primary action per surviving route. Highlight any where you had to decide between two plausible candidates — note the decision and the reasoning.
- **Pass 3 output**: per-element cut-vs-keep decisions on the primary surface. At least three "cut" decisions with reasoning.

### The defence paragraph (3–5 sentences)

Write a short defence for the compressed spec addressed to a sceptical founder who thinks you cut too much. Reference Gall's Law, the Ries MVP definition, and the specific core bet. The defence should not read as "I cut it because chapter 01 said to"; it should read as "I cut it because keeping it would distort the test of the specific bet."

## Starter guidance

- **Resist the urge to keep "small" features.** A settings page is small in design time and huge in engineering commitment. Each kept feature pulls time from the primary surface. If it is not load-bearing on the bet, cut.
- **Name the bet before you cut the features.** Compression is derivative of bet selection. If the bet is a trust bet, keep features that build trust (citation, source-check) even if they feel "extra"; if the bet is a workflow bet, those features might be cuts.
- **Write the defence paragraph before you share.** Being able to defend the cuts to yourself is the discipline that makes the exercise worth doing. If you cannot defend a cut, keep the element — your reasoning is probably not yet complete.
- **Deferrals are not cuts.** A deferred-but-flagged element is on the backlog and visible to the team. Mark these explicitly in the spec so the team knows the scope didn't disappear; it just moved to a later phase.
- **The harder case is cutting things you built last time.** If you've worked in mid-stage SaaS, you'll reach for team / permission / billing patterns by muscle memory. Interrogate those first — they are the single most common over-scope source.

## Acceptance criteria

The deliverable is complete when:

- A single-paragraph core-bet statement is written in one of the four chapter-01 shapes and is specific enough to be falsifiable.
- The compressed route list has fewer routes than the starting list, and every surviving route has a one-sentence job + a primary action.
- The three-pass log documents every cut with a one-sentence reason.
- At least three "cut" decisions from pass 3 are called out with reasoning.
- A 3–5-sentence defence paragraph references Gall's Law, Ries's MVP definition, and the specific core bet.
- A reader unfamiliar with the starting point can read the deliverable in under 10 minutes and tell you what the MVP is testing, which routes exist, and what was cut.

## Stretch goals

- **Pair the exercise with a classmate** who compressed a different starting point. Review each other's spec and defence paragraph; name the one cut the other person made that you would re-open and why.
- **Convert the compressed spec into a sketch-level fidelity artifact** (per [chapter 04](../04-the-fidelity-ramp.md)) — one FigJam / Miro board with a sketch of each surviving route and the flow between them. Share with a friend outside the field and ask them to tell you back what they think the product does.
- **Score the compressed spec against Nielsen's ten heuristics** (per [chapter 02](../02-nielsen-heuristics-regrounded-on-ai-saas.md)) at the spec level — which heuristics are already well-served by the compression, which need deliberate design work on the remaining surface.
- **Write a kill-the-compressed-feature decision note** for the single most borderline "defer" element in your list, in the shape of the [`mod-102`](../../mod-102-discovery-and-small-n-research/) chapter 06 kill-note.
