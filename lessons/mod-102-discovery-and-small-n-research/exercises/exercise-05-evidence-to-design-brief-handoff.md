# exercise-05: Evidence To Design Brief Handoff

**Estimated effort:** 2 hours

## Objective

Produce the **three artifacts** from [chapter 06](../06-evidence-to-decision-handoff.md) for a single opportunity on a founding-stage AI product: **(a) a one-page next-sprint design brief**, **(b) a roadmap-bet paragraph the design brief rolls up into**, and **(c) a kill note** for a previously-considered candidate solution on the same opportunity that you are now retiring. The three together are the public evidence trail the CEO could audit in 15 minutes.

This is the capstone exercise for the module — it integrates the OST (exercise-01), the JTBD evidence (exercise-02), the usability findings (exercise-03), and the triangulated analytics (exercise-04) into the hand-off artifacts that actually steer the company.

## Prerequisites

- Read [chapter 06 — From Evidence to Decision](../06-evidence-to-decision-handoff.md).
- Read [mod-101 chapter 02 — Reading the AI-Startup Operating Cadence](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md) (the writing-forward-operations force) and [mod-101 chapter 05 — Reconciling PM-Shaped Work](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/05-pm-overlap-and-reconciliation.md).
- Skim the two canonical pieces on kill criteria and bet-shaped roadmaps: Teresa Torres's [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) chapter on assumption tests, and Marty Cagan's [*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) / [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/) framing of product bets vs. roadmaps. <!-- needs-research: a single cited blog post on "written kill criteria reduce sunk-cost roadmap drag" — Shreyas Doshi has made the point in talks but I have not located a canonical written version -->
- Ideally, have completed at least exercises 01 and 02 (and, optionally, 03 / 04) so the evidence stubs you cite are real rather than invented. If running this exercise standalone, construct a short *context brief* (one paragraph) describing the hypothetical company, OST, and prior evidence.

## Problem statement

Pick **one opportunity** from your OST (exercise-01) and build the full evidence-to-decision trail for it. Specifically:

1. Draft **the design brief** for the next weekly sprint addressing that opportunity.
2. Draft **the roadmap bet** that this brief (and ~5 others like it) rolls up into.
3. Draft **a kill note** for a different candidate solution under the same opportunity that you considered earlier and are now retiring.

The deliverable is a single Markdown file with the three artifacts as separate top-level sections.

## Requirements

### Artifact 1 — The next-sprint design brief

One-page, roughly 400–700 words, following the seven-section structure from chapter 06:

1. **Opportunity** (1 sentence, linked to the OST node).
2. **Evidence** (3–5 bullets, each linked to a Dovetail-style reference — real or placeholder like `[Dovetail: jtbd-interview-004]`).
3. **Success criteria** (1–3, using the minimise / maximise / reach pattern from [chapter 02](../02-jtbd-for-ai-products.md)).
4. **Load-bearing assumptions** (list, riskiest first, each tagged by the five-category list from [chapter 01](../01-continuous-discovery-at-founding-scale.md)). State whether each is tested or untested.
5. **Design direction** (short — one paragraph and one or two embedded Figma frames or sketches). Include at least one AI-specific state (empty, confident output, low-confidence output, refusal, error) from [`mod-104`](../../mod-104-ai-specific-ux-patterns/)'s state catalogue.
6. **Out of scope** (list — at least three items the engineers should explicitly not add).
7. **Measurement plan** (events to instrument from [chapter 04](../04-small-n-analytics-and-session-replay.md), session-replay triggers, and the usability follow-up scheduled for post-ship).

### Artifact 2 — The roadmap bet

Three to five sentences plus the six-section structure from chapter 06:

1. **The bet** (1 sentence in the "we are betting X weeks that Y will improve Z for segment S" shape). Example shapes:
   - ✅ *"We are betting the next six weeks that adding inline confidence signals and a one-click regenerate will raise first-session summary-acceptance from 2/5 to 4/5 for new solo-operator users."*
   - ❌ *"We are going to make the summary surface better."*
2. **Why now** (2–3 sentences, cite 3+ Dovetail-linked pieces of evidence).
3. **What we will have shipped at the end** (bulleted — *capabilities*, not features). "A user can [verb] in [time / condition]" beats "we will have built the [page]."
4. **Kill criteria** (bulleted — specific results that would end the bet mid-flight). At least two, each phrased as a pre-stated numeric or evidence condition.
5. **What we are not betting on** (bulleted — the deliberately-deprioritised opportunities). At least two, each a real option the CEO or a customer has plausibly raised.
6. **Review date** (one calendar date mid-bet, one end-of-bet).

### Artifact 3 — The kill note

A single paragraph plus the five-section structure from chapter 06:

1. **What is being killed** (1 sentence; which candidate solution, linked to its original brief or sketch).
2. **Why** (3–5 bullets, evidence-linked — the specific test result or quote that invalidated the load-bearing assumption). Each bullet names the assumption and its invalidating evidence, not just a vibe. ✅ *"Desirability assumption failed: 4 of 5 interviewees in \[Dovetail: jtbd-interview-004..008\] said they would rather paste into the existing tool than open ours."* ❌ *"Users didn't seem to want it."*
3. **What we learned** — what we now know about the opportunity or the user that we did not before. One short paragraph.
4. **What we are redirecting to** — the next bet or opportunity the resources flow into. Name the OST node or the next bet; "TBD" is not a redirect.
5. **The state of the surface** — did we rip it out, hide it behind a flag, or is it never going to ship? If the surface is already in users' hands, include the one-line sunset or migration message you will send.

### The audit test

At the end of the deliverable, include a **90-second audit**: a short bullet list that imagines the CEO opening the three artifacts cold and listing the five questions they would most plausibly ask. Each question gets a one-sentence answer with a pointer into one of the three artifacts. If you cannot answer all five from the artifacts without additional context, the artifacts are not yet complete.

## Starter guidance

- **Keep the brief to one page.** A two-page brief is almost always hiding scope creep in sections 5 or 7. If you cannot fit it on one page, prune.
- **Write the kill note first.** Counter-intuitive, but it forces you to commit to what you are *not* doing before designing what you are. A kill written after the brief is almost always a rationalisation; a kill written first is a decision.
- **Each piece of evidence in the brief must be reachable in one hop.** If a reader cannot click from the brief to the specific evidence (a quote, a replay clip, a funnel number) without reading three other documents, the brief is not yet audit-proof. For the exercise, placeholder links in the shape `[Dovetail: tag-name]` are fine; the discipline is that each citation points at a *specific* artifact, not a folder.
- The **Out of Scope** section is the hardest to write honestly. Draft it, then show it to someone who does not know the product; if they cannot imagine why someone would plausibly expect those items, you have not listed the real ones. The real out-of-scope items are the ones the engineers or the CEO *would* have added absent the list.
- **Kill criteria belong on the bet, not in the brief.** If you find yourself writing "we'll stop if X" in the design brief, the condition belongs in the roadmap bet (section 4) — the brief is a one-week commitment and does not get its own kill switch. Budget-exceed and scope-drift exits live in the Monday brief review, not in the brief itself.
- **Pick an opportunity where you have an awkward kill to write.** If the kill note is easy — "we never really started building it" — you are picking a soft case. The learning shows up in killing something you had emotional investment in. A kill note on an opportunity you were personally championing is the one that makes the discipline stick.
- Use the real OST / interview / usability evidence from prior exercises wherever you have it. Invented evidence is fine for the exercise mechanics but weaker for the integration learning.

## Acceptance criteria

The deliverable is complete when:

- The design brief includes all seven sections from chapter 06, fits on one page (400–700 words), and includes at least one AI-specific state in the design-direction section.
- The design brief has at least three Dovetail-style evidence references, each linked.
- The design brief's load-bearing-assumptions section tags each assumption by the five-category list and states tested / untested.
- The roadmap bet has all six sections, with at least two kill criteria and at least two "not betting on" items.
- The kill note has all five sections and includes a redirected-resource plan.
- The 90-second audit lists five questions a CEO could plausibly ask and each gets a one-sentence answer with a pointer.
- A fresh reader can read the three artifacts + audit in under 15 minutes and correctly describe (a) what the team is doing next week, (b) why it is doing it, and (c) what it deliberately decided not to do.

## Stretch goals

- Convert the three artifacts into **live Linear + Notion + Dovetail** documents rather than one Markdown file. The practice of *where each artifact lives* is as load-bearing as the artifact itself; see [chapter 06](../06-evidence-to-decision-handoff.md)'s audit section.
- Pair with a peer and do a **15-minute CEO audit walkthrough** of each other's artifacts — the reviewer plays CEO and asks five hard questions cold. Note which of your five went unanswered in the deliverable; those are your weak spots.
- Draft a **PM-arrival transfer memo** (one page) that would hand this evidence trail to a product manager hired next month. The memo cites the three artifacts, the OST, and the Dovetail repository, and names which pieces of institutional knowledge still live in your head and need to be written down before the PM arrives. (Ties forward to the PM-overlap reconciliation from [mod-101 chapter 05](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/05-pm-overlap-and-reconciliation.md).)
- Three sprints later (real or simulated), write the **measurement result** against the brief's success criteria. Did the surface hit the criteria? Did the kill criteria for the bet fire, come close, or stay quiet? The measurement result is the artifact that closes the loop and makes the next brief better.
