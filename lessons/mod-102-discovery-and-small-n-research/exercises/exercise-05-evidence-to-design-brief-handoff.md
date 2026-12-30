# exercise-05: Evidence To Design Brief Handoff

**Estimated effort:** 2 hours

## Objective

Produce the **three artifacts** from [chapter 06](../06-evidence-to-decision-handoff.md) for a single opportunity on a founding-stage AI product: **(a) a one-page next-sprint design brief**, **(b) a roadmap-bet paragraph the design brief rolls up into**, and **(c) a kill note** for a previously-considered candidate solution on the same opportunity that you are now retiring. The three together are the public evidence trail the CEO could audit in 15 minutes.

This is the capstone exercise for the module — it integrates the OST (exercise-01), the JTBD evidence (exercise-02), the usability findings (exercise-03), and the triangulated analytics (exercise-04) into the hand-off artifacts that actually steer the company.

## Prerequisites

- Read [chapter 06 — From Evidence to Decision](../06-evidence-to-decision-handoff.md).
- Read [mod-101 chapter 02 — Reading the AI-Startup Operating Cadence](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md) (the writing-forward-operations force) and [mod-101 chapter 05 — Reconciling PM-Shaped Work](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/05-pm-overlap-and-reconciliation.md).
- Skim the two canonical pieces on kill criteria and bet-shaped roadmaps: Teresa Torres's [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) chapter on assumption tests, and Marty Cagan's [*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) / [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/) framing of product bets vs. roadmaps.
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

1. **Opportunity** (1 sentence, linked to the OST node). Verbatim from the tree, not a re-paraphrase — if the brief's opportunity sentence drifts from the OST node, the OST is now the stale document, and either the tree or the brief should be reconciled before the brief ships.
2. **Evidence** (3–5 bullets, each linked to a Dovetail-style reference — real or placeholder like `[Dovetail: jtbd-interview-004]`). Each bullet names the specific observation or quote and points at a specific artifact, not a folder.
   - ✅ *"4 of 5 solo-operator JTBD interviewees in the week of Nov 11 said they retype the summary into Slack rather than paste it verbatim. [Dovetail: jtbd-interview-004..008, tag: trust-retype]"*
   - ✅ *"PostHog replays from the Nov 11 week show the user deleting the generated summary before pasting their own text in 4 of 7 sessions at the `summary_shared` step. [PostHog: replay-collection #trust-retype-nov11]"*
   - ❌ *"Users don't trust the summary. [Dovetail: research folder]"* (Vague, and a folder is not an artifact — the reader cannot reach the specific quote or clip in one hop.)
3. **Success criteria** (1–3, using the minimise / maximise / reach pattern from [chapter 02](../02-jtbd-for-ai-products.md)). Each criterion is a measurable outcome with a pre-stated `N of M` threshold.
   - ✅ *"Reduce time-to-first-shareable-summary below 120 seconds for 4 of 5 new solo-operator users on their first session."*
   - ❌ *"Make summaries faster."*
4. **Load-bearing assumptions** (list, riskiest first, each tagged by the five-category list from [chapter 01](../01-continuous-discovery-at-founding-scale.md)). State whether each is tested or untested, and — if tested — link to the result. Format: `[category] Assumption sentence — tested (link) / untested`.
   - ✅ *"[desirability] Solo operators will prefer an inline confidence pill to a separate "sources" tab — tested, [Maze unmoderated run #14, 4 of 5 clicked the pill before opening sources]."*
   - ✅ *"[AI-feasibility] The model will return a confidence score correlated with human-judged correctness within ±15% — untested, benchmark eval scheduled Wednesday."*
   - ❌ *"Users want more confidence — untested."* (Too vague to falsify; rewrite as a one-sentence behaviour claim.)
5. **Design direction** (short — one paragraph and one or two embedded Figma frames or sketches). Include at least one AI-specific state from [`mod-104`](../../mod-104-ai-specific-ux-patterns/)'s state catalogue — pick from empty, loading, confident output, low-confidence output, refusal, or error. The embedded frame should show the state, not just reference it in prose; a confidence state described in words but not sketched is not yet a design direction.
   - ✅ *"Inline confidence pill on each summary sentence, plus two embedded frames: (1) a confident-output state showing a sentence at 92% model-reported confidence with no pill, and (2) a low-confidence-output state showing a sentence at 54% with a yellow pill that expands to the anchored source quote on hover. [Figma: trust-retype-exploration-v3, frames #confident-state and #low-confidence-state]"*
   - ❌ *"A new inline confidence pattern on the summary surface, covering the low-confidence state."* (The pattern is named but not sketched — the reader cannot see what "the low-confidence state" looks like on the actual surface. A direction described in prose but not drawn is still at the discovery stage.)
6. **Out of scope** (list — at least three items the engineers should explicitly not add). The honest out-of-scope list names the items the engineers *or* the CEO *would* have added absent the list — not safe exclusions like "theming" that nobody was going to ship anyway.
   - ✅ *"Not the 'always expand sources inline' option the CEO raised in the Nov 22 Acme demo debrief; not the per-user confidence-threshold setting engineer A sketched in #product on Nov 24; not the Confluence pulled-quote mode a design-partner CS lead asked for on Nov 19."* (Each item names the plausible adder and the date they raised it — the list is defensible against the exact pressure it is written to resist.)
   - ❌ *"Not theming, not internationalisation, not analytics dashboards."* (All three are items nobody was going to ship this week; the real pressure points are missing, so the list adds no decision-making value and no one is actually prevented from quietly adding the Acme-demo option.)
7. **Measurement plan** (events to instrument from [chapter 04](../04-small-n-analytics-and-session-replay.md), session-replay triggers, and the usability follow-up scheduled for post-ship). Name the events by their taxonomy entry (e.g., `summary_generated`, `confidence_pill_clicked`, `output_regenerated`), name the replay triggers by the tool's native label (e.g., PostHog session-replay trigger on `output_regenerated > 3 in session`), and name the follow-up as a specific calendar slot (e.g., "5-user moderated replay review, Thursday of the shipping week").
   - ✅ *"Instrument `confidence_pill_shown` (per-sentence), `confidence_pill_clicked`, `source_quote_expanded`, and `summary_pasted_to_slack`; PostHog session-replay trigger on `summary_pasted_to_slack AND session_duration > 180s` (watches the users who spent longer than the 120s success target before pasting); follow-up: 5-user moderated replay review, Thursday of the shipping week at 14:00, participants recruited from the existing solo-operator design-partner list by the previous Tuesday."*
   - ❌ *"Instrument the key usage events, add session replay, and schedule a usability follow-up."* (No events named by taxonomy entry, no replay trigger specified, no calendar slot pinned — so the plan reads as an intention rather than a ticket the engineer can file on Monday.)

### Artifact 2 — The roadmap bet

Three to five sentences plus the six-section structure from chapter 06:

1. **The bet** (1 sentence in the "we are betting X weeks that Y will improve Z for segment S" shape). Example shapes:
   - ✅ *"We are betting the next six weeks that adding inline confidence signals and a one-click regenerate will raise first-session summary-acceptance from 2/5 to 4/5 for new solo-operator users."*
   - ❌ *"We are going to make the summary surface better."*
2. **Why now** (2–3 sentences, cite 3+ Dovetail-linked pieces of evidence). The "now" matters as much as the "why" — if you cannot say what has changed in the last 4–8 weeks that makes this the right bet to start *this week*, the bet is probably premature or probably stale.
   - ✅ *"Three solo-operator interviews in the last three weeks [Dovetail: jtbd-interview-004, 006, 008] surfaced the retype-into-Slack behaviour; PostHog replays from the Nov 11 week show 4 of 7 sessions ending with the user deleting the generated summary; competitor Y shipped a confidence-score pill on Nov 20, which raises the 'looks trustworthy on first contact' bar across the category."*
   - ❌ *"Users keep saying the summary isn't trustworthy."* (True, but silent on why *this* six-week window and not last quarter or next — no "now".)
3. **What we will have shipped at the end** (bulleted — *capabilities*, not features). "A user can [verb] in [time / condition]" beats "we will have built the [page]."
   - ✅ *"A new solo-operator user can produce a confidence-annotated meeting summary and paste it into Slack in under 90 seconds on their first session."*
   - ❌ *"We will have built the confidence-pill component and the summary-review surface."*
4. **Kill criteria** (bulleted — specific results that would end the bet mid-flight). At least two, each phrased as a pre-stated numeric or evidence condition. Each criterion includes the measurement window and the sample size, not just the threshold.
   - ✅ *"If by end of week 3, fewer than 2 of 5 users in moderated usability sessions click a low-confidence sentence through to source before pasting, we stop the bet."*
   - ❌ *"If adoption is low, we reassess."*
5. **What we are not betting on** (bulleted — the deliberately-deprioritised opportunities). At least two, each a real option the CEO or a customer has plausibly raised. "Not multi-language support" is weak unless a customer has actually asked; "not the enterprise SSO integration that Acme requested on Nov 14" is the real shape.
6. **Review date** (one calendar date mid-bet, one end-of-bet). Both dates land on the team calendar *before* the bet starts, with the owner (usually the CEO + the Founding Designer) named for each review.
   - ✅ *"Mid-bet review: Thursday 2027-01-14 at 11:00, 30 minutes, calendar invite sent Monday 2027-01-04. End-of-bet review: Thursday 2027-02-04 at 11:00, 60 minutes. Owners: CEO + Founding Designer, with the engineer who shipped the primary surface present at both."*
   - ❌ *"We'll check in mid-January and again in early February."* (No specific dates, no durations, no invites, no owners — neither review is actually on the team calendar, so both are implicitly cancelable and the bet will drift past its horizon unreviewed.)

### Artifact 3 — The kill note

A single paragraph plus the five-section structure from chapter 06:

1. **What is being killed** (1 sentence; which candidate solution, linked to its original brief or sketch). Name the candidate solution *and* the opportunity it sat under — a kill without the opportunity context reads as a feature retreat rather than an OST update.
   - ✅ *"Killing the standalone 'Confidence tab' candidate solution under the opportunity 'I don't trust the summary enough to forward it' — see [original brief, week of Oct 14](link)."*
   - ❌ *"Killing the confidence feature."* (Which candidate? Under which opportunity? No link to the brief or sketch — the reader cannot reconstruct what was tested.)
2. **Why** (3–5 bullets, evidence-linked — the specific test result or quote that invalidated the load-bearing assumption). Each bullet names the assumption and its invalidating evidence, not just a vibe. ✅ *"Desirability assumption failed: 4 of 5 interviewees in \[Dovetail: jtbd-interview-004..008\] said they would rather paste into the existing tool than open ours."* ❌ *"Users didn't seem to want it."*
3. **What we learned** — what we now know about the opportunity or the user that we did not before. One short paragraph. The learning is phrased as a sharper claim about the user or the job, not as a self-assessment of the team.
   - ✅ *"Solo operators treat the summary as a draft to be pasted-and-edited, not a final artifact — so confidence belongs on the sentence level, not the summary level."*
   - ❌ *"We moved too fast and didn't validate the assumption."*
4. **What we are redirecting to** — the next bet or opportunity the resources flow into. Name the OST node or the next bet; "TBD" is not a redirect. If the resources are being redirected *out of* the team entirely (hiring delay, shifted to another workstream), name that explicitly.
   - ✅ *"Redirecting the two engineer-days per week and the designer's Monday-to-Wednesday attention to the sibling candidate solution 'inline confidence pill' under the same opportunity — now the active bet per [roadmap-bet #3, dated 2026-11-18]."*
   - ❌ *"We'll figure out the next bet after we debrief."* (Debriefing is not a redirect; the resources are implicitly idle until the debrief lands, which is the pathology the kill note exists to prevent.)
5. **The state of the surface** — did we rip it out, hide it behind a flag, or is it never going to ship? If the surface is already in users' hands, include the one-line sunset or migration message you will send.
   - ✅ *"Shipped behind a feature flag to 3% of traffic; flag will be removed and surface deleted in next Thursday's release. Users on the surface will see a one-line in-app notice: 'The sidebar summary is being replaced by inline confidence this Thursday — here's a link to the new flow.'"*
   - ❌ *"We'll figure out how to turn it off later."*

### The audit test

At the end of the deliverable, include a **90-second audit**: a short bullet list that imagines the CEO opening the three artifacts cold and listing the five questions they would most plausibly ask. Each question gets a one-sentence answer with a pointer into one of the three artifacts. If you cannot answer all five from the artifacts without additional context, the artifacts are not yet complete.

The five questions tend to cluster around the same shapes — use them as a starter if you are stuck, but write your own in the voice of your actual CEO:

- *"Why this opportunity and not the one Acme asked for last week?"* → pointer into the bet's **What we are not betting on** section.
- *"When would we stop this bet?"* → pointer into the bet's **Kill criteria**.
- *"Where is the evidence that this matters?"* → pointer into the brief's **Evidence** bullets (and the Dovetail links behind them).
- *"What exactly is the engineer building next week?"* → pointer into the brief's **Design direction** and **Out of scope**.
- *"What happened to the thing we were working on last month?"* → pointer into the **kill note**'s *what we learned* and *redirect* sections.

If any of your five answers is "I'd have to explain in person," the artifacts are not yet audit-proof — fix the artifact, not the answer.

## Starter guidance

- **Keep the brief to one page.** A two-page brief is almost always hiding scope creep in sections 5 or 7. If you cannot fit it on one page, prune.
- **Write the kill note first.** Counter-intuitive, but it forces you to commit to what you are *not* doing before designing what you are. A kill written after the brief is almost always a rationalisation; a kill written first is a decision.
- **Each piece of evidence in the brief must be reachable in one hop.** If a reader cannot click from the brief to the specific evidence (a quote, a replay clip, a funnel number) without reading three other documents, the brief is not yet audit-proof. For the exercise, placeholder links in the shape `[Dovetail: tag-name]` are fine; the discipline is that each citation points at a *specific* artifact, not a folder.
- The **Out of Scope** section is the hardest to write honestly. Draft it, then show it to someone who does not know the product; if they cannot imagine why someone would plausibly expect those items, you have not listed the real ones. The real out-of-scope items are the ones the engineers or the CEO *would* have added absent the list.
- **Kill criteria belong on the bet, not in the brief.** If you find yourself writing "we'll stop if X" in the design brief, the condition belongs in the roadmap bet (section 4) — the brief is a one-week commitment and does not get its own kill switch. Budget-exceed and scope-drift exits live in the Monday brief review, not in the brief itself.
- **Pick an opportunity where you have an awkward kill to write.** If the kill note is easy — "we never really started building it" — you are picking a soft case. The learning shows up in killing something you had emotional investment in. A kill note on an opportunity you were personally championing is the one that makes the discipline stick.
- **Write the three artifacts to different readers.** The brief is written for the engineer who will build it (so specifics and out-of-scope matter most). The bet is written for the CEO (so the tradeoff with other opportunities matters most). The kill note is written for *future-you and the next PM* (so the learning and the redirect matter most). If all three sound the same, you are writing one audience's voice three times.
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
