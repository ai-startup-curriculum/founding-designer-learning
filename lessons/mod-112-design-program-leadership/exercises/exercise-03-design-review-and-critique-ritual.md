# exercise-03: Design Review and Critique Ritual

**Estimated effort:** 2.5 hours

## Objective

Design the **design-review and critique ritual** for a 2–3 designer team, grounded in [chapter 03](../03-design-review-and-critique.md). Produce a kit of six artefacts — cadence doc, craft-bar document, written-first critique template (filled with a real problem), monthly calibration plan, async critique channel conventions, and a non-designer critique one-pager — that could be dropped into a shared repo as a `/design-review` README today.

This exercise is weighted toward *writing the ritual down* and *using it once* rather than theorising about critique in the abstract. The written-first template in particular must be filled with a real design problem you are currently working on; a hypothetical does not generate the format's real benefit.

## Prerequisites

- Read [chapter 03 — Design Review and Critique](../03-design-review-and-critique.md) in full.
- At least one real, in-flight design problem you are working on — ambiguous enough that a teammate's input would actually help. (If you are between projects, pull a recent problem from the last 30 days.)
- A workspace to host the living documents — [Notion](https://www.notion.so/) <!-- needs-research: confirm URL -->, [Linear docs](https://linear.app/) <!-- needs-research: confirm URL -->, a GitHub markdown repo, or equivalent. Pick one and stay in it.
- Three Figma frames (or hand sketches) from the real design problem — one for the current primary direction, one for an alternate you tried and moved away from, and one for the specific state or edge case you are stuck on. The three frames have distinct roles in chapter 03's memo template; sourcing three interchangeable "attempts" will make Part 3 misfire.
- Optional but useful: access to [Loom](https://www.loom.com/) <!-- needs-research: confirm URL --> for the calibration-session recording stretch.

## Problem statement

The founder has asked you to formalise how the design team reviews work. Until now, review has been "grab me when you want eyes on it," which worked at one designer and is already breaking at two. You need to design the ritual that scales from today's team shape to the team shape six months from now — without turning critique into theatre or a rubber-stamp meeting.

**Team shape (default — adapt if you have a real situation).**

- Founding Designer (you), ~70% of weekly cycles on product design, ~30% on brand, marketing, hiring.
- Designer #2 started three weeks ago. Strong craft; still learning the product domain and the house taste.
- Engineering (4 engineers) and the CEO are available for direction reviews and ship reviews, not weekly craft critique.
- The product ships to a developer-facing audience; craft bar is "the Linear / Vercel / Raycast tier of polish on the surfaces that matter."
- No design manager above you. You own the ritual.

Default team shape is above. If you have a real team (two or more designers), use that instead and name the differences at the top of the cadence doc.

## Requirements

### Part 1 — the cadence doc (~30 min)

A one-page written cadence covering the **three kinds of review** per [chapter 03](../03-design-review-and-critique.md):

- **Direction review** — early, framing-level; "is this the right problem and the right rough shape?"
- **Craft review** — mid-flight; "is the interaction working, is the visual bar being met?"
- **Ship review** — pre-release; "is this ready to leave the building?"

For each, name:

- When it happens (day of week / stage of work / trigger condition).
- **Duration.** A specific block — not "~an hour." Chapter 03's defaults: direction review 20–30 min, craft review ~45 min (and no more than twice a week), ship review 10–15 min and sometimes async via Loom. If your cadence doc puts craft review at 90 minutes thrice a week, you are copying a Series-B ritual that will not survive a founding-stage shipping cycle.
- Who attends (designers only? designer + engineer? designer + CEO? async or sync?).
- The artefact going in (Figma link + written memo? prototype? PR preview?).
- **For craft review specifically, the session mechanic.** Per chapter 03's written-first pattern: the designer pins a ~400-word memo and three frames; participants read in silence for ~10 min and comment directly on the document; the remaining ~20 min discuss *only unresolved threads* — comments that got replies, comments that disagreed, comments that opened a new question. Threads the written response already closed get skipped. A craft review that opens with the designer walking through their work for fifteen minutes has reverted to presentation, not critique; the mechanic above is the structural defence.
- The artefact coming out (decision note? punch-list? sign-off checkbox in Linear?). Match the shape to the review per chapter 03: direction review outputs *"yes, design starts this week, with this scope"* or *"no, we need another conversation with two customers first"*; craft review outputs a shorter list of open questions than the designer came in with; ship review outputs *ship* or *block*. A cadence doc whose three "outputs" are all "notes in Notion" has not yet separated the reviews.

Example row shapes:

- ✅ *"Craft review — Tuesdays 10:00–10:45 (45 min), designers only, async if London is out. In: 400-word memo + three Figma frames pinned in the file. Mechanic: 10 min silent read with inline comments; 20 min unresolved-threads discussion; 15 min for the author to update and summarise. Out: unresolved-threads list copied to the Figma file comments; author follows up by Thursday EOD."*
- ❌ *"Design review — weekly, whoever can make it, bring what you have, we'll talk through it."* (no trigger, no attendee discipline, no duration, no input/output artefact, no session mechanic — the review will collapse direction, craft, and ship into one meeting, which is the chapter's named failure mode.)

The whole thing fits on one page. If it does not fit on one page, you are describing process, not cadence.

### Part 2 — the craft-bar document (~45 min)

A living document with at least **5 "good examples we point at"** entries and **5 "anti-patterns we have rejected"** entries. Each entry contains:

- A **dated, attributed** header per chapter 03's two rules (every entry dated and attributed; entries get retired when they go stale).
- A specific **interaction**, not a whole product. "Linear's keyboard shortcut overlay," not "Linear." "Stripe's inline card-input error state," not "Stripe."
- A short paragraph (60–120 words) on *why* — what the interaction is doing well (or poorly), what principle it embodies, what surface of your product it maps to.
- A screenshot or short Loom link where fair-use allows. At minimum, a URL to the live surface.

Example entry shapes (mirror the chapter 03 examples):

- ✅ *"2026-11-14 — GOOD (JF): Linear's issue-creator Cmd+Enter submit. Opening the issue-creator (C), typing the title, hitting Cmd+Enter to submit — all without touching the mouse, ~3s end-to-end. Our quick-add is ~7s because we're waiting on an animation; the craft move here is removing the animation when the keyboard is driving. Maps to our command palette and quick-add flow."*
- ✅ *"2026-11-20 — ANTI-PATTERN (JF): the 'are you sure' modal on reversible actions. Rejected in the archive-project review. If we have to ask 'are you sure', the action is too destructive to be one click away — fix the entry point, don't add a confirmation. Exception: hard delete of billing-relevant data."*
- ❌ *"Linear — good design." (no specific interaction, no date, no author, no rationale — this is a bookmark, not a craft-bar entry.)*

Anti-patterns can be from competitors, from your own past work, or from well-known dark patterns. Name them without naming the team if the team is a peer company; the point is the pattern, not the shame.

Add a short note at the bottom of the document on **retirement discipline** per chapter 03: if an anti-pattern has been impossible to avoid for three months, either the team re-litigates the rule or the rule was wrong. A craft-bar that only grows accumulates contradictions.

### Part 3 — the written-first critique template (~30 min)

The ~400-word "what I am trying to do and what I am unsure about" memo template. Mirror chapter 03's memo structure; the sections below are the exercise-required minimum. Structure:

- **Context (80–100 words).** What is this surface, who uses it, what problem does it solve?
- **What I am trying to do (100–120 words).** The specific design intent; the user story in one or two sentences, then the interaction shape.
- **What's in the frames (3 bullets, ~30 words total).** Per chapter 03's memo template the three frames have specific roles — not three interchangeable attempts. Name the role of each frame explicitly in the memo so the reviewer knows which direction is live and which is retired:
  - **Frame 1 — the current primary direction.** The strongest version you have so far; the one you would ship if critique returned no changes.
  - **Frame 2 — the alternate you tried and why you moved away from it.** Named direction, named reason. "Tried a full-screen modal; abandoned because the comparison-across-runs use case failed at the required ~900px width" beats "tried something else, didn't work."
  - **Frame 3 — the specific state or edge case you are stuck on.** The empty state, the error path, the long-list overflow — whatever the question in *What I am unsure about* actually hangs on.
- **What I have tried (80–100 words).** Attempts, dead-ends, discarded directions *beyond* Frame 2. Named, not vague.
- **What I am unsure about (80–100 words).** The specific question — framed tight enough that a reviewer can answer in a paragraph. Example shapes:
  - ✅ *"Help me decide between a full-screen modal and a right-side panel for the run-detail view. The panel lets users keep the list visible but caps content width at ~560px; the modal gives us ~900px but drops the user out of list context. I am leaning panel, but the comparison-across-runs use case (which three interviewees named) may fail at 560px."*
  - ❌ *"Is this good?"* / *"Thoughts on the design?"* — unfalsifiable; the chapter calls out *is this good* as the single non-answerable critique question.
- **What I am *not* asking about (20–40 words).** Explicit out-of-scope ("not asking about colour, type, spacing yet" or "not asking about the empty state in this pass"). This section is what keeps critique at the altitude you want; non-designers in particular will drift to colour and spacing if you leave the door open.

Optional sections from the chapter's memo template — include if useful: **What I'm confident in** (2–3 bullets the team should *not* spend critique time on); **References I'm pulling from** (1–3 links or screenshots of the specific patterns you are drawing on — the "stealing from Linear's cycle header" move gets credited in writing, lets the reviewer check the reference before responding, and quietly doubles as an entry for the craft-bar doc in Part 2); and **What would be most useful from this critique** (one sentence: *"help me decide between X and Y"*).

Then **fill the template in with a real design problem from your current work.** Not a hypothetical. Attach the three Figma frames (or sketches) in their chapter 03 roles — current primary direction, alternate retired with reason, and specific state you are stuck on. The real-problem constraint is the whole point of Part 3; if you skip it, the template never hits the friction that makes it useful.

### Part 4 — the monthly calibration plan (~15 min)

A short plan for the next monthly calibration session per [chapter 03](../03-design-review-and-critique.md):

- The **product** the team studies this month (e.g., [Raycast](https://www.raycast.com/) <!-- needs-research: confirm URL -->, [Height](https://height.app/) <!-- needs-research: confirm URL -->, [Arc](https://arc.net/) <!-- needs-research: confirm URL -->, [Linear](https://linear.app/) <!-- needs-research: confirm URL -->). Name a specific product. Per chapter 03, rotate across sessions — the reference pool should widen to brand systems, editorial sites, hardware packaging over time, not collapse to "another product like us."
- The **specific interactions** to screenshare — three to five, not the whole product. ("Raycast's command-palette fuzzy match + recent-items ordering," not "Raycast's UI.")
  - ✅ *"Linear's cycle-view header: the week-range picker, the progress bar, the hover-affordance on each issue count."*
  - ❌ *"Linear's cycles feature."* (too broad — the session will spend 10 minutes orienting and no time on specific craft moves.)
- A **30-minute agenda** with timings — 5 min framing, 15 min walkthrough, 10 min "what we would steal / adapt / reject." For each interaction in the walkthrough, name the chapter 03 three-things prompt: *what the product does*, *what it explicitly does not do* (restraint is often the craft move), *what we would borrow or learn from*.
- Who **facilitates** and who **takes notes** (rotate monthly).
- The **two or three craft-bar entries** the session commits to adding — per chapter 03, the ritual's output artefact is new rows in the craft-bar doc, not a vibes-high feeling. If the session ends and nothing lands in the doc, the session effectively did not happen.

### Part 5 — the async critique channel conventions (~15 min)

**3–5 rules on an index card** for the Slack / Discord / Linear channel where async critique happens. Index-card literal: fits in roughly 100 words.

- Posting rules — what counts as a post (memo + frames? just frames? Loom?). What does not (one-line "thoughts?"). Per chapter 03, the minimum is **frame + question + tag**: every post includes a screenshot or Figma frame link, states a specific question, and tags who the author wants eyes from.
  - ✅ *"[frame attached] Debating a right-side panel vs. a full-screen modal for the run-detail view. Panel keeps the list visible but caps content at ~560px; modal gives ~900px but drops list context. Leaning panel — the comparison-across-runs use case (three interviewees named it) may fail at 560px. @design — would especially love @sam's eye since you shipped the inspector pattern. Replying by EOD tomorrow."* (Frame + specific question + named tag + author's current lean + a resolve window. A reviewer can answer in one paragraph.)
  - ❌ *"[final design screenshot] Shipping this tomorrow — thoughts? 🚀"* (No question, no tag, work is already final, emoji signals this is an announcement not an ask. The three reactions that roll in are applause; the designer ships unchanged. This is the chapter's named auto-fail.)
- Response norms — expected response window, format of replies ("one concrete observation per reply" is a common rule), who the author responds to and how. Per chapter 03: a single emoji (eyes, thumbs-up) = *seen*; a written comment = *engaging*; the author resolves the thread with an *updated — see new frame* or *decided to keep it because X, thanks for the eye* comment and closes the loop.
- Thread discipline — when a thread moves to a sync, when it closes.

Flag the auto-fail: the channel that is **announcements-dressed-as-critique**. A final design posted with *"thoughts?"* and no real question, reactions roll in, designer ships unchanged — that is applause, not critique. The posting rules above are the structural defence against it; name the failure mode on the card itself, not just the positive rules.

Example index-card shape:

- ✅ *"Post: frame + specific question + @design or @name. Reply: one observation per thread, author resolves within 48h. No 'thoughts?' posts — they're applause, not critique. Move to sync if the thread passes three back-and-forths."*

### Part 6 — the "critique with non-designers" one-pager (~15 min)

A one-pager for inviting engineers, the CEO, PMs, or founders into design critique **without devolving into button-colour feedback**:

- The **what-to-critique** list for non-designers, organised by chapter 03's altitudes:
  - **Engineers** critique handoff and feasibility ("the way this is specified is going to be a two-day build; is it worth it?"; "the spec doesn't say what happens when the API returns 429").
  - **PMs** critique framing ("the user problem is sharper than the headline on this screen suggests"; "this assumes the user has already set up X; our data says 40% haven't").
  - **Founders** critique positioning and taste ("this doesn't feel like us; we are supposed to feel calm, this feels frantic"; "a customer would open this and think we are more enterprise than we are").
  - **Strangers in the office** critique first-impression comprehension ("what is this?", "what am I supposed to do here?").
- The **what-not-to-critique** list (colour, type scale, exact component spacing, micro-interaction timing — the craft-team-only altitudes rooted in the brand tokens from [mod-106](../../mod-106-founding-stage-brand-identity/) and the system from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/)).
- **Specific prompts** to hand non-designers before critique — three to five questions tailored to the surface. Example shapes:
  - ✅ *"When you first open this screen, what do you think it is for?"* / *"If an evaluator from a customer company lands here, what would they try first?"* / *"What on this screen does not feel like us?"*
  - ❌ *"Do you like it?"* / *"What do you think?"* / *"Thoughts?"* — elicit preferences, which the chapter names as the weakest signal in design feedback.
- A norm on **how designers respond** to off-scope feedback without shutting it down (log it, thank it, move on). Include the chapter 03 redirect move verbatim as a worked example: when a founder says *"I think this should be blue,"* respond with *"that's a signal I want to understand — what is it about the current version that is reading wrong to you?"* Converts the low-altitude prescription back into the high-altitude observation, which is the actual expertise the non-designer brought to the room.

## Starter guidance

- **Real problem in Part 3 or the exercise fails.** The written-first template only reveals its value when you have to actually explain something you are confused about. A fake problem gives you a fake memo. Pick the messiest live project you have.
- **Specific interactions, not products, in the craft-bar.** "Linear's keyboard shortcut overlay" is a craft-bar entry. "Linear" is a bookmark. The discipline of naming the specific surface is most of the value.
- **The index card is a literal constraint.** If the async channel rules need more than 100 words, the rules are wrong. Cut until it fits.
- **The non-designer one-pager has to make the distinction crisp.** Positioning, framing, and comprehension feedback from a non-designer is gold. Colour and spacing feedback from a non-designer is almost always noise in founding-stage. Say so, politely, in writing, up front — not in the moment.
- **The three kinds of review map to different artefacts.** Direction review wants a memo and a rough sketch, not a high-fidelity Figma file. Craft review wants a Figma file and a prototype. Ship review wants a staging URL and a checklist. If your cadence doc blurs them, you will get polished Figma files at direction review and rough sketches at ship — the worst of both worlds.
- **Name the facilitator and the note-taker every time.** Critique sessions without a named facilitator drift. Critique sessions without a note-taker generate no artefact and effectively did not happen. Both roles rotate; both are on the cadence doc.
- **The lead models the critique language, visibly.** Per chapter 03, the designer-lead's job is to use *"I am confused about X"* over *"this is wrong,"* *"what if you tried Y"* over *"do Y,"* *"I notice Z; what is the thinking"* over *"you forgot Z"* — in writing, in channel comments, in review — until the team starts to mimic. Culture in a five-person team is built by whoever models it most visibly most frequently. If the kit's critique-language patterns are hiding in a line of the async-channel one-pager, pull them up — they belong on their own card, or at the top of the cadence doc.
- **Name the brutal-honest / too-nice failure modes in the kit.** Per chapter 03, critique at founding stage collapses two ways and both are everywhere: *brutal-honest* critique is accurate, direct, withering — the craft bar stays high for a few months, then falls off a cliff when designers stop bringing WIP to the room because the price of exposure is too high; *too-nice* critique is generous, warm, and non-actionable — the team feels great after every session and the product ships at a lower bar each quarter. The middle voice the kit has to teach is *specific, direct, and about the work, not the person.* Do not assume the reader will navigate between the two without being told they exist — name both failure modes explicitly in the cadence doc (or the non-designer one-pager, whichever your team will read first), and attach the language patterns from the chapter as the structural defence. A kit that reads *"everyone shares candid feedback"* with no voice scaffolding will drift to one of the two failure modes within a quarter.
- **The kit is a shippable `/design-review` README.** Imagine committing it to a shared repo after the exercise. If any one of the six artefacts is too vague to drop in today, it is not done.

## Acceptance criteria

The exercise is complete when:

- The **cadence doc** fits on one page and names, for each of the three kinds of review, the trigger, duration, attendees, input artefact, and output artefact; the craft review entry additionally names the written-first session mechanic (silent-read + unresolved-threads discussion) from chapter 03.
- The **craft-bar document** has at least five "good examples" and five "anti-patterns," each targeting a specific interaction (not a product) with a 60–120 word rationale and a screenshot or URL.
- The **written-first template** is complete and filled in with a real design problem from the learner's current work, with three Figma frames or sketches attached.
- The **calibration plan** names the product, three to five specific interactions, a 30-minute agenda with timings, and the facilitator and note-taker.
- The **async channel conventions** fit on an index card (≈100 words) and cover posting rules, response norms, and thread discipline.
- The **non-designer one-pager** names what non-designers should and should not critique, and provides three to five surface-specific prompts.
- The whole kit could be committed as a `/design-review` README in a shared repo today — no placeholders, no "TBD," no "I will add this next week."

## Stretch goals

- **Run the first written-first critique with a real teammate or peer** and attach the transcript (or a short summary) of the review. This is the single highest-leverage stretch; it tests whether the template actually works.
- **Expand the craft-bar to 15 + 15 entries.** The marginal value of entries 10–15 is high because it forces the taste to generalise beyond the obvious.
- **Author a "critique language patterns" style guide** as a short reference card — the "I am confused about X" vs. "this is wrong" distinction, "the user might…" framings, "I would consider…" vs. "you should…" hedges. One index-card worth; drop it alongside the async channel conventions.
- **Build a Figma plugin or [Loom](https://www.loom.com/) <!-- needs-research: confirm URL --> recorder workflow** that captures the written-first memo + the three Figma frames into one shareable URL. Reduces the friction of the ritual's heaviest artefact.
- **Run the monthly calibration session** with your team or a peer group, and write a 300-word retro — what the team actually stole, adapted, rejected; whether 30 minutes was enough; what to do differently next month.
- **Ship a "rejected anti-patterns" post** publicly on the company blog, with team sign-off and the anti-pattern authors' companies anonymised or given advance notice. Pulls the internal craft-bar into a recruiting and brand surface.
