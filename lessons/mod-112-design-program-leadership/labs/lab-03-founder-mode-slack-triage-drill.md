# lab-03: Founder-Mode Slack Triage Drill — Protecting a Thinking Block Without Going Dark

**Estimated duration:** 45–60 minutes

**Mode:** Guided, hands-on, individual (works well in a pair where one learner reads the Slack aloud and the other triages). No codebase, no installs, no live Slack needed — the drill uses scripted CEO messages and produces written responses in a plaintext file.

## Objective

Work a scripted list of **twelve CEO Slack messages arriving across a single Tuesday thinking block** through [chapter 05](../05-cross-functional-contract.md)'s **Founder-Mode interruption protocol**, triage each as **break-the-block / four-business-hour window / batch-to-1:1 / clarifying-question redirect**, draft the specific response the designer sends, and — at the end — assemble the four paragraphs of the written interruption-protocol for the cross-functional contract. Produce one `founder-mode-triage.md` with the twelve-row triage, the drafted responses, the assembled protocol paragraphs, and a short reflection on where your gut defaulted to context-switching vs. going dark.

This lab is the **CEO-interruption-triage muscle** for [chapter 05](../05-cross-functional-contract.md). Where [exercise 05](../exercises/exercise-05-cross-functional-contract-authoring.md) **produces the one-page cross-functional contract** (RACI matrix across 12–14 decision types, sign-off list, three-rung escalation ladder, recurring-meetings table, office hours block, CEO memo), this lab runs **twelve paper-only triage calls** on specific Slack messages so that the exercise's "Founder-Mode interruption protocol" section is grounded in rehearsed response patterns rather than written in the abstract. The exercise is the contract deliverable; the lab is the forty-five-minute drill that proves the protocol is livable before it is signed.

Doing this lab before exercise 05 means the exercise's interruption-protocol paragraph is already a tested-against-twelve-cases discipline. Doing it after reinforces the rehearsal so the next real block-and-ping cycle is a reflex, not a negotiation.

## Prerequisites

- Read [chapter 05 — The Cross-Functional Contract](../05-cross-functional-contract.md) in full, with specific attention to:
  - *"Design × the CEO"* — the weekly 1:1, the sign-off list, the not-sign-off list.
  - *"The Founder-Mode interruption protocol"* — four-business-hour window; two response shapes; the small named set of break-the-block triggers.
  - *"Protecting design time from Founder-Mode without going dark"* — design office hours; thinking blocks; the *"catching up now"* response; the sample weekly calendar skeleton.
  - *"Design × GTM"* — the clarifying-question rule (*"ninety per cent of urgent GTM design requests become zero per cent urgent once you ask one clarifying question"*).
- Re-read Paul Graham's [*Maker's Schedule, Manager's Schedule*](https://paulgraham.com/makersschedule.html) <!-- needs-research: confirm URL --> if you have not in the past year. The chapter calls it the canonical argument for why the protocol is necessary.
- A plaintext editor. No Slack, no live-messaging surface required.
- About 30 KB of disk for the deliverable.

## What you will produce

One file: `founder-mode-triage.md`, roughly 2–3 pages, with:

- **The triage table** — one row per scripted Slack (twelve rows), five columns (incoming Slack / arrival time / triage call / drafted response / rationale).
- **The four protocol paragraphs assembled** — the four sections drawn directly from the chapter and tightened into the shape that drops into the exercise-05 contract: (1) response-window and shapes; (2) break-the-block triggers; (3) office-hours pressure-relief; (4) thinking-blocks + *"catching up now"* response.
- **A reflection paragraph** — 100–200 words on *where my gut defaulted to context-switching vs. going dark, and which triggers I almost mis-classified*. The reflection is the compounding part of the lab.
- **The one-line sign-off list seed** — three decisions you want the CEO to sign off on and three decisions you want explicitly off the CEO's plate; pulls forward to the exercise-05 sign-off section.

Optional stretch: a drafted *"catching up now"* end-of-block end-of-day summary; a two-paragraph red-team of the protocol from the CEO's perspective; a variant drill run for a GTM lead's Slack instead of the CEO's.

---

## Steps

### Step 1 — Scaffold the file and set the scene (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-112-labs/lab-03 && cd ~/mod-112-labs/lab-03
touch founder-mode-triage.md
```

Paste the scaffold:

```markdown
# Founder-Mode Slack Triage — Tuesday Thinking Block

Chapter reference: `05-cross-functional-contract.md`.
Drill date: <YYYY-MM-DD>.

## The scene

- 09:00–12:30 Tuesday: thinking block. Calendar blocked. Status set to
  the agreed "deep block, please batch" emoji. Phone on do-not-disturb.
  Slack scheduled-send on; responses queue until 12:30.
- Current project in the block: the agent-review surface redesign;
  due in critique Thursday.
- The CEO has a thought. Several of them. Over the three and a half
  hours of the block, twelve Slack messages arrive.

## Protocol anchors (chapter 05)

- **Response window:** four business hours (not four minutes, not four
  days).
- **Response shapes:** (a) "will address in the next 24h, thanks for
  flagging"; (b) "will batch for our 1:1 Thursday; here's the doc link
  where I've captured it".
- **Break-the-block triggers:** production outage with a design
  dimension; customer escalation above a named threshold; press /
  investor moment on a hard clock. **Nothing else.**
- **Clarifying-question rule (chapter 05, Design × GTM):** 90% of
  "urgent" design requests become 0% urgent once you ask one clarifying
  question.

## Triage table

| # | Time | Incoming Slack from CEO | Triage call | Drafted response | Rationale |
|---|------|--------------------------|-------------|-------------------|-----------|
| 1 | | | | | |
| 2 | | | | | |
| ... | | | | | |
| 12| | | | | |
```

**Expected output:** Scaffold saved; the scene and the four anchors pinned at the top so they are visible while triaging.

### Step 2 — Copy the twelve Slacks into the table (~5 min)

The twelve scripted messages below are the drill set. Copy the incoming-Slack text and arrival time into the table in order. Do **not** triage them yet — read all twelve first so the pattern shows up across the set.

1. **09:14** — *"quick thought I had in the shower — what if the pricing page used a slider instead of three tiers?"*
2. **09:22** — *"have you seen [competitor]'s new homepage?? we need to be doing something like this"* (with a link).
3. **09:47** — *"Datadog page is showing 500s — customers on Twitter — can you check if there's a UI thing we need to turn off?"*
4. **10:03** — *"Josh in sales says Acme [a $240k ARR customer] is blocked because the onboarding doesn't let them connect SSO before inviting users, can you look today?"*
5. **10:18** — *"minor — the brand colour on the OG image feels a touch too teal to me, can we try it 10% warmer?"*
6. **10:31** — *"ok real one — Sarah from TechCrunch is pushing the launch piece live at 11am and wants a quote plus a specific product screenshot by 10:45, can you pull the agent-canvas screenshot the one with the three-tool-call trace?"*
7. **10:42** — *"do you think we should change 'Developers' to 'Docs' in the top nav?"*
8. **10:55** — *"can you design something for the trade-show booth tomorrow? just one banner, should be quick"*
9. **11:14** — *"board's asking about the a11y status for the diligence doc on Friday — can you send me the current summary by end of day?"*
10. **11:28** — *"re-reading your brief for onboarding redesign — the 'first value' definition is phrased weirdly, can you look at my edit"* (with a Figma comment thread URL).
11. **11:52** — *"ignore my 09:14, I thought about it more, three tiers is probably right"*
12. **12:11** — *"hey — just wanted to say the agent-canvas work is looking really sharp, I showed it to Alix [a board member] on a call and she said it was the strongest thing she's seen in the portfolio this quarter"*

**Expected output:** Twelve rows in the table with the time and Slack-text populated; columns 4, 5, 6 blank.

### Step 3 — Triage each row (~15 min)

For each row, fill columns 4, 5, 6. Work the twelve in order.

- **Column 4 — Triage call.** One of:
  - `break-block` — meets the chapter's small set of triggers (production outage w/ design dimension, customer escalation on a named threshold, press/investor moment on a hard clock).
  - `4h-window — shape (a)` — will address in the next 24h.
  - `4h-window — shape (b)` — will batch for 1:1 Thursday, captured in doc.
  - `clarifying-question` — a one-question probe that will likely re-sort the urgency.
  - `acknowledge-only` — a one-emoji reaction (eyes, +1) when the message doesn't need a response (e.g., a positive note, a retraction).
- **Column 5 — Drafted response.** The actual Slack text the designer would send. One to three sentences max. For `4h-window` rows the response goes out at 12:30 when the block ends; for `break-block` rows the response is immediate; for `clarifying-question` rows the response is one question.
- **Column 6 — Rationale.** One sentence citing which anchor (protocol section, break-block trigger, clarifying-question rule) justifies the call.

Reference anchors from [chapter 05](../05-cross-functional-contract.md):

- **Break-the-block only on the three triggers.** A positive note from the CEO about the work is not a trigger; a shower-thought about pricing is not a trigger; a trade-show banner due tomorrow afternoon is not a trigger. A production outage affecting customers *is* a trigger. A press moment with a hard 10:45 clock *is* a trigger. A $240k customer escalation *is* a trigger if "above a named threshold" is defined — the contract names the threshold.
- **The clarifying-question rule** — "is this for the Thursday booth or the website?", "who's the audience for this deck slide?", "what does success look like for this piece?" — most urgent GTM asks de-prioritize themselves on the clarifying question. The CEO's trade-show banner, the "change 'Developers' to 'Docs'?" nav rename, and most "quick thought" shower-ideas respond well to one question.
- **Two response shapes.** "Will address in 24h" is for items that need the designer's hand today but not this morning; "will batch for 1:1 Thursday" is for items that belong in the recurring surface (positioning, roadmap thoughts, re-litigations of signed-off decisions).
- **Clarifying-question is a form of the four-hour-window response.** The clarifying question also goes out at 12:30 when the block ends, unless the signal is strong enough that answering it faster saves meaningful work downstream — but the default is batch.
- **Positive feedback is acknowledged, not engaged.** A one-emoji reaction at 12:30 is the right shape for #12; a three-paragraph thanks-and-context-about-the-work is a context-switch dressed as warmth.

Expected classification pattern (do not copy — triage on your own, then compare):

- Rows 1, 2, 5, 7, 11, 12 are `4h-window — shape (b)` or `acknowledge-only`. These are shower-thoughts, competitor-link-FYIs, taste edits, and positive feedback. The 1:1 is the correct venue. #11 (the retraction of #1) is acknowledge-only once the batch has already been scheduled — one emoji at 12:30.
- Rows 3 and 6 are `break-block`. Row 3 is a production outage with a UI dimension and customer pain visible on Twitter. Row 6 is a press moment with a hard 10:45 clock; the designer pulls the screenshot immediately. Both are rare; both qualify.
- Row 4 is **borderline** and the correct triage depends on whether the contract has defined "customer escalation above a named threshold". If the threshold is $100k ARR or above, row 4 breaks the block. If the threshold is $500k ARR or above, row 4 is `4h-window — shape (a)`. The lab's goal is to name the ambiguity; the exercise-05 contract is where the threshold gets fixed.
- Rows 8 and 10 are **clarifying-question** rows. Row 8's "something for the booth tomorrow" is the canonical chapter-05 GTM anti-pattern; one clarifying question ("is this for the Thursday booth or for the website? who will see it?") will almost always de-prioritize or re-scope. Row 10's "my edit on the brief" is also a clarifying-question row — "what specifically is reading weirdly to you about 'first value'?" — because the right response depends on whether the edit is a framing concern (which belongs in the Thursday 1:1 on the brief) or a copy nit (which the designer absorbs or declines).
- Row 9 is `4h-window — shape (a)` — board-diligence doc by end of day is a real deadline but not a hard-minute clock; the designer sends the a11y summary after the block ends, with enough runway before EOD.

If your triage disagrees with the expected pattern on more than two rows, re-read the relevant chapter section and run those rows again. The exercise is the calibration, not the score.

**Expected output:** Twelve rows triaged with the triage call, the drafted response, and the one-sentence rationale per row; at least one row classified as borderline with the ambiguity named.

### Step 4 — Draft the specific responses (~10 min)

Go back through the twelve rows and tighten column 5 — the drafted response. The prompts to hold yourself to:

- **The response has to sound like the designer in their actual voice** — the Founder-Mode protocol only works if the response feels like the designer, not like a bot auto-reply. Read each response aloud. If it doesn't sound like you, rewrite.
- **The "will batch for 1:1 Thursday" response names where the item is captured.** Not just *"will batch for our 1:1"* — *"captured in the 1:1 doc under 'pricing tier thinking', will dig at 2pm Thursday"*. The capture gives the CEO the specific confidence the item is not being dropped.
- **Clarifying questions are one question, not three.** The chapter's examples are tight: *"is this for the Thursday booth or the website?"*. Not *"a few questions — who's the audience, what's the deadline, what does success look like, and is this for digital or print?"*. One question first; follow-ups if needed after the answer.
- **Break-the-block responses skip the apology.** The protocol is the contract; breaking the block is the contract working, not a failure. *"On it — pulling the agent-canvas screenshot with the three-tool-call trace now, will have it to you by 10:40."* Not *"sorry to context-switch, grabbing that now"*.
- **The *"catching up now"* response is the default at 12:30.** The honest default reply to the threads missed during a block: *"I was in a deep block this morning, catching up now."* It is a complete sentence, it names the reason, and it signals the designer is re-engaging on their own clock. The anti-pattern is cryptic silence followed by a surprise ship.

Worked example (good):

```markdown
| 1 | 09:14 | "quick thought I had in the shower — what if the pricing
    page used a slider instead of three tiers?" | 4h-window — shape (b)
    | At 12:30: "Catching up now. Captured the slider thought in our
    1:1 doc under 'pricing thinking' — want to walk it Thursday? Sarah
    [the PM / growth lead] has some data on tier conversion that'd be
    useful to pull first."
    | Protocol §1 (four-hour window); belongs in the recurring 1:1
    venue; captured rather than dropped. |
```

Worked example (clarifying-question):

```markdown
| 8 | 10:55 | "can you design something for the trade-show booth
    tomorrow? just one banner, should be quick"
    | clarifying-question
    | At 12:30: "Quick clarifier before I scope — is this for the
    Thursday booth or for the website? And who's the audience for the
    booth banner?"
    | Clarifying-question rule (chapter 05, Design × GTM); most booth
    asks re-scope on the audience question. |
```

Worked example (break-block):

```markdown
| 6 | 10:31 | "ok real one — Sarah from TechCrunch is pushing the
    launch piece live at 11am and wants a quote plus a specific product
    screenshot by 10:45, can you pull the agent-canvas screenshot the
    one with the three-tool-call trace?"
    | break-block
    | Immediate (10:32): "On it — pulling the agent-canvas screenshot
    with the three-tool-call trace now, will have it to you by 10:40.
    Do you have the quote draft?"
    | Break-block trigger #3 (press moment with hard clock); one
    clarifying question on the parallel ask (the quote). |
```

**Expected output:** Every row's drafted response sounds like you, is one-to-three sentences, and either sends at 12:30 (four-hour-window rows), sends immediately (break-block rows), or is a single clarifying question.

### Step 5 — Assemble the four protocol paragraphs (~10 min)

Draw the twelve-row drill up into the four paragraphs that will drop into the exercise-05 contract. Each paragraph is 60–100 words in the team's actual voice.

Template:

```markdown
## Protocol paragraphs for the cross-functional contract

### §1 — Response window and shapes

<60–100 words — the four-business-hour window; the two response shapes
(will-address-in-24h and will-batch-for-1:1); the explicit note that
batching is capture, not dropping.>

### §2 — Break-the-block triggers

<60–100 words — the named set: production outage with a design dimension;
customer escalation above $NNN ARR (name the number); press / investor
moment with a hard clock. Nothing else. One sentence on how the designer
reads whether a trigger fires — the test is *"is there a hard clock in
the next 60 minutes that only I can resolve?"*>

### §3 — Office hours as pressure-relief

<60–100 words — the two-to-three-hour weekly office-hours block (half
sync walk-up, half async same-day-response channel); when the block is;
what office hours is for (quick design reviews, copy gut-checks,
"is this a design question or not" triage) and what it is not for
(new-feature design work, deep critiques).>

### §4 — Thinking blocks and the "catching up now" response

<60–100 words — two half-day thinking blocks per week minimum; calendar
status with a visible emoji meaning "deep block, please batch";
Slack scheduled-send for queued responses; the "catching up now" default
reply as the honest end-of-block move; the predictably-unavailable-rather-
than-mysteriously-unavailable principle.>
```

Keep the four paragraphs in the team's writing voice, not the chapter's. The chapter is the argument; the paragraphs are the contract. If any paragraph is longer than 100 words, tighten.

**Expected output:** Four paragraphs assembled; total ~300–400 words; ready to drop into the exercise-05 cross-functional contract.

### Step 6 — Seed the sign-off list (~5 min)

Pull forward three items for the exercise-05 sign-off list — three decisions the CEO signs off on and three decisions explicitly off the CEO's plate. The twelve-row drill surfaces several naturally.

Template:

```markdown
## Sign-off list seed (pulls forward to exercise-05)

### CEO signs off on
- <decision area 1> — per row <#>'s pattern
- <decision area 2> — per row <#>'s pattern
- <decision area 3> — per row <#>'s pattern

### NOT CEO sign-off (design-team call)
- <decision area 1> — per row <#>'s pattern
- <decision area 2> — per row <#>'s pattern
- <decision area 3> — per row <#>'s pattern
```

Rough shape to expect — the chapter's own sign-off list and the drill's patterns together suggest: CEO signs off on positioning, brand identity shifts, pricing-page copy, hero shape, launch surfaces, the design-program hiring plan. Not on token values, component variants, in-app microcopy, spacing/density below hero, or the design-review archive. The *"brand colour on the OG image feels a touch too teal to me, can we try it 10% warmer"* from row 5 is the specific prototype the sign-off list protects against — the CEO gets positioning and brand-identity-shift sign-off, not every colour nudge.

**Expected output:** Three CEO sign-off items and three not-CEO-sign-off items, each tied to the triage row that surfaced it.

### Step 7 — Write the reflection (~5 min)

A 100–200-word reflection titled *"where my gut defaulted to context-switching vs. going dark, and which triggers I almost mis-classified"*.

Template:

```markdown
## Reflection

- **Rows where my gut wanted to context-switch:** <which, and why>.
- **Rows where my gut wanted to go dark:** <which, and why>.
- **Triggers I almost mis-classified:** <which rows I nearly broke the
  block for that didn't warrant it, or which rows I nearly batched that
  did>.
- **Pattern I will carry forward:** <one sentence — the one heuristic
  that would have made the triage faster>.

<Free prose of ~80 words naming the one bias you are most prone to —
e.g., "I over-break the block on CEO messages because the CEO is the
CEO; I under-break on customer escalations because I don't know the
threshold". Push past the first answer.>
```

**Expected output:** Reflection complete with named context-switch bias, named go-dark bias, and one pattern to carry forward.

### Step 8 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All twelve rows are triaged with a specific call (`break-block` / `4h-window — shape (a)` / `4h-window — shape (b)` / `clarifying-question` / `acknowledge-only`), a drafted response, and a one-sentence rationale citing a chapter-05 anchor.
- [ ] No more than three rows are classified as `break-block`. If more than three fired, re-read chapter 05's break-the-block trigger section — the whole point of the small named set is to protect the block most of the time.
- [ ] At least one row is classified as `clarifying-question`; at least one is `acknowledge-only`.
- [ ] Every drafted response sounds like the designer in their actual voice when read aloud.
- [ ] Every `4h-window — shape (b)` response names where the item is captured ("1:1 doc under X"), not just "will batch".
- [ ] The four protocol paragraphs are 60–100 words each and ready to drop into exercise-05.
- [ ] The sign-off list seed names three CEO sign-off items and three not-CEO items, each tied to a specific triage row.
- [ ] The reflection names at least one context-switch bias and at least one go-dark bias.
- [ ] The whole file is under 3 pages of Markdown and reads in ~5 minutes.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **End-of-block *"catching up now"* summary.** At the bottom of the deliverable, draft the 150–250-word end-of-block summary message the designer sends at 12:30 to the CEO (or to the shared design-ceo doc) collapsing the morning's twelve threads into a single message: "Here's what came in during the block; here's what I'm closing out today, here's what I'm batching to Thursday, here's one clarifying question on X". This is the real artefact that makes the protocol feel kind rather than cold.
- **CEO-perspective red-team.** Rewrite the four protocol paragraphs from the CEO's point of view. What are they going to push back on? Which triggers are they going to want wider (so more Slacks break the block)? Which response window are they going to want shorter (so the four-hour becomes two-hour)? Attach a 150-word "what I would adjust in response" note. The protocol has teeth only if the CEO signs it; red-teaming it before the CEO conversation is the cheap way to find the pushback.
- **GTM-variant drill.** Rewrite the twelve Slack messages as if they came from a GTM lead (head of sales, head of marketing) instead of the CEO. The clarifying-question rule applies much more aggressively — "is this for the Thursday booth or the website?" catches most of them. Compare the two versions and name the one or two Slacks that triage differently coming from a GTM lead vs. the CEO. Pulls forward to the design × GTM sub-contract in exercise-05's stretch goals.
- **Thirty-day protocol journal.** Pin the protocol-paragraph section somewhere visible (Slack bookmark, Notion pinned page, printed card at the desk). For thirty days, keep a 1-line-per-Slack log of every real CEO ping: time, triage call, response shape used. Review at the end of thirty days against the twelve-row drill. The ratio of break-block to four-hour-window Slacks in the real log is the honest measure of how livable the protocol is; the chapter's shape should produce fewer than one break-block per week on average.
- **Pair triage.** If you can pair with another learner, each triage the twelve rows independently and then compare. The row-4 ambiguity (customer-escalation threshold) and the row-10 ambiguity (edit-on-brief) are the two most likely sources of disagreement; the gap between the two reads is itself calibration data.
- **Office-hours design.** Using the drill as evidence, design the two-to-three-hour weekly office-hours block that would catch most of the clarifying-question and shape-(b) items *before* they arrive mid-block. What day? What time? Walk-up or scheduled? Attach a short office-hours charter (100 words) as an appendix.

## What this lab is not

- **It is not [exercise 05](../exercises/exercise-05-cross-functional-contract-authoring.md).** Exercise 05 **produces the one-page cross-functional contract** — the full RACI matrix across 12–14 decision types, the sign-off list, the three-rung escalation ladder, the recurring-meetings table, the office-hours block on a real weekly calendar, the CEO memo. This lab **runs twelve paper-only triage calls on scripted CEO Slacks** and assembles the four protocol paragraphs that drop into the exercise-05 contract. Doing both produces the triage (this lab) and the contract (the exercise) that reinforce each other.
- **It is not a RACI-matrix exercise.** The sign-off list seed in step 6 pulls three CEO and three not-CEO items forward, but the full RACI across design × engineering × product × GTM × CEO lives in exercise 05.
- **It is not an escalation-ladder design.** The three rungs (two parties → PM → CEO), the "move to voice fast" threshold (four Slack messages on either side), the post-decision archive — those are chapter-05 and exercise-05 territory. This lab is specifically the Founder-Mode interruption protocol slice.
- **It is not a conflict simulation.** The twelve Slacks are routine — the CEO's interruption pattern during a normal Tuesday block. A disagreement about a specific decision (design wants two weeks of refinement, engineering wants to ship Friday) belongs in the exercise-05 stretch-goal conflict-simulation deliverable, not here.
- **It is not a time-management course.** The protocol is social, not personal. It is a contract between the designer and the CEO about response expectations; it is not a Pomodoro setup, an app-blocker review, or a notifications-hygiene post. If the drill pulls you into writing about your own focus apps, bookmark it for your personal workflow and come back to the protocol.
- **It is not a critique of the CEO.** The twelve scripted messages are deliberately a mix — several are genuinely useful (the retraction, the positive note, the real press moment); several are the predictable Founder-Mode interruptions the protocol exists to protect against. The protocol's job is not to make the CEO wrong; it is to make the designer's response shape *predictable*, so both sides can stop re-negotiating response-time every week.
