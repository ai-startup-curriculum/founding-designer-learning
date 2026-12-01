# exercise-03: Design Review and Critique Ritual

**Estimated effort:** 2.5 hours

## Objective

Design the **design-review and critique ritual** for a 2–3 designer team, grounded in [chapter 03](../03-design-review-and-critique.md). Produce a kit of six artefacts — cadence doc, craft-bar document, written-first critique template (filled with a real problem), monthly calibration plan, async critique channel conventions, and a non-designer critique one-pager — that could be dropped into a shared repo as a `/design-review` README today.

This exercise is weighted toward *writing the ritual down* and *using it once* rather than theorising about critique in the abstract. The written-first template in particular must be filled with a real design problem you are currently working on; a hypothetical does not generate the format's real benefit.

## Prerequisites

- Read [chapter 03 — Design Review and Critique](../03-design-review-and-critique.md) in full.
- At least one real, in-flight design problem you are working on — ambiguous enough that a teammate's input would actually help. (If you are between projects, pull a recent problem from the last 30 days.)
- A workspace to host the living documents — [Notion](https://www.notion.so/) <!-- needs-research: confirm URL -->, [Linear docs](https://linear.app/) <!-- needs-research: confirm URL -->, a GitHub markdown repo, or equivalent. Pick one and stay in it.
- Three Figma frames (or hand sketches) from the real design problem to attach to the written-first template.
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
- Who attends (designers only? designer + engineer? designer + CEO? async or sync?).
- The artefact going in (Figma link + written memo? prototype? PR preview?).
- The artefact coming out (decision note? punch-list? sign-off checkbox in Linear?).

The whole thing fits on one page. If it does not fit on one page, you are describing process, not cadence.

### Part 2 — the craft-bar document (~45 min)

A living document with at least **5 "good examples we point at"** entries and **5 "anti-patterns we have rejected"** entries. Each entry contains:

- A specific **interaction**, not a whole product. "Linear's keyboard shortcut overlay," not "Linear." "Stripe's inline card-input error state," not "Stripe."
- A short paragraph (60–120 words) on *why* — what the interaction is doing well (or poorly), what principle it embodies, what surface of your product it maps to.
- A screenshot or short Loom link where fair-use allows. At minimum, a URL to the live surface.

Anti-patterns can be from competitors, from your own past work, or from well-known dark patterns. Name them without naming the team if the team is a peer company; the point is the pattern, not the shame.

### Part 3 — the written-first critique template (~30 min)

The ~400-word "what I am trying to do and what I am unsure about" memo template. Structure:

- **Context (80–100 words).** What is this surface, who uses it, what problem does it solve?
- **What I am trying to do (100–120 words).** The specific design intent; the user story in one or two sentences, then the interaction shape.
- **What I have tried (80–100 words).** Attempts, dead-ends, discarded directions. Named, not vague.
- **What I am unsure about (80–100 words).** The specific question — framed tight enough that a reviewer can answer in a paragraph.
- **What I am *not* asking about (20–40 words).** Explicit out-of-scope ("not asking about colour, type, spacing yet" or "not asking about the empty state in this pass").

Then **fill the template in with a real design problem from your current work.** Not a hypothetical. Attach three Figma frames (or sketches) that correspond to "what I have tried." The real-problem constraint is the whole point of Part 3; if you skip it, the template never hits the friction that makes it useful.

### Part 4 — the monthly calibration plan (~15 min)

A short plan for the next monthly calibration session per [chapter 03](../03-design-review-and-critique.md):

- The **product** the team studies this month (e.g., [Raycast](https://www.raycast.com/) <!-- needs-research: confirm URL -->, [Height](https://height.app/) <!-- needs-research: confirm URL -->, [Arc](https://arc.net/) <!-- needs-research: confirm URL -->, [Linear](https://linear.app/) <!-- needs-research: confirm URL -->). Name a specific product.
- The **specific interactions** to screenshare — three to five, not the whole product. ("Raycast's command-palette fuzzy match + recent-items ordering," not "Raycast's UI.")
- A **30-minute agenda** with timings — 5 min framing, 15 min walkthrough, 10 min "what we would steal / adapt / reject."
- Who **facilitates** and who **takes notes** (rotate monthly).

### Part 5 — the async critique channel conventions (~15 min)

**3–5 rules on an index card** for the Slack / Discord / Linear channel where async critique happens. Index-card literal: fits in roughly 100 words.

- Posting rules — what counts as a post (memo + frames? just frames? Loom?). What does not (one-line "thoughts?").
- Response norms — expected response window, format of replies ("one concrete observation per reply" is a common rule), who the author responds to and how.
- Thread discipline — when a thread moves to a sync, when it closes.

### Part 6 — the "critique with non-designers" one-pager (~15 min)

A one-pager for inviting engineers, the CEO, PMs, or founders into design critique **without devolving into button-colour feedback**:

- The **what-to-critique** list for non-designers (positioning, framing, comprehension, task flow, edge cases they would hit as users or implementers).
- The **what-not-to-critique** list (colour, type, spacing, micro-interaction timing — unless they are being explicitly asked).
- **Specific prompts** to hand non-designers before critique — three to five questions tailored to the surface ("Does the first screen make clear what this product is for?" is useful; "What do you think?" is not).
- A norm on **how designers respond** to off-scope feedback without shutting it down (log it, thank it, move on).

## Starter guidance

- **Real problem in Part 3 or the exercise fails.** The written-first template only reveals its value when you have to actually explain something you are confused about. A fake problem gives you a fake memo. Pick the messiest live project you have.
- **Specific interactions, not products, in the craft-bar.** "Linear's keyboard shortcut overlay" is a craft-bar entry. "Linear" is a bookmark. The discipline of naming the specific surface is most of the value.
- **The index card is a literal constraint.** If the async channel rules need more than 100 words, the rules are wrong. Cut until it fits.
- **The non-designer one-pager has to make the distinction crisp.** Positioning, framing, and comprehension feedback from a non-designer is gold. Colour and spacing feedback from a non-designer is almost always noise in founding-stage. Say so, politely, in writing, up front — not in the moment.
- **The three kinds of review map to different artefacts.** Direction review wants a memo and a rough sketch, not a high-fidelity Figma file. Craft review wants a Figma file and a prototype. Ship review wants a staging URL and a checklist. If your cadence doc blurs them, you will get polished Figma files at direction review and rough sketches at ship — the worst of both worlds.
- **Name the facilitator and the note-taker every time.** Critique sessions without a named facilitator drift. Critique sessions without a note-taker generate no artefact and effectively did not happen. Both roles rotate; both are on the cadence doc.
- **The kit is a shippable `/design-review` README.** Imagine committing it to a shared repo after the exercise. If any one of the six artefacts is too vague to drop in today, it is not done.

## Acceptance criteria

The exercise is complete when:

- The **cadence doc** fits on one page and names, for each of the three kinds of review, the trigger, attendees, input artefact, and output artefact.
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
