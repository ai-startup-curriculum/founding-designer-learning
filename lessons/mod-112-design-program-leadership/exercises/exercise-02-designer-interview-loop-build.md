# exercise-02: Designer Interview Loop Build

**Estimated effort:** 3 hours

## Objective

Design and document the **full interview loop for Designer #2** at a founding-stage AI startup, end-to-end, from the job description through the offer close. The loop must be grounded in [chapter 02 — The Designer Interview Loop](../02-designer-interview-loop.md), must consume the hire shape set by [chapter 01](../01-design-function-hiring-plan.md) (and [exercise 01](exercise-01-design-function-hiring-plan-by-stage.md) if you authored one), and must fit in a **10-business-day calendar window** from first screen to signed offer.

The output is a loop that a co-founder could run with you — not a brainstormed sketch. Every artefact is written at the fidelity that would survive being sent to a real candidate or panelist tomorrow morning.

## Prerequisites

- Read [chapter 02 — The Designer Interview Loop](../02-designer-interview-loop.md) in full.
- Read or skim [chapter 01 — The Design-Function Hiring Plan](../01-design-function-hiring-plan.md) to inherit the hire shape (Product Designer vs. Brand Designer vs. Design Engineer vs. UX Researcher).
- Ideally have completed [exercise 01](exercise-01-design-function-hiring-plan-by-stage.md). If not, write a two-sentence hire-shape statement at the top of your deliverable ("Designer #2, Product Designer shape, Series A pre-close, $165–190k cash band, 0.4–0.75% equity band") and anchor everything else to it.
- An ATS or a shared doc where real artefacts would live. [Ashby](https://www.ashbyhq.com/) <!-- needs-research: confirm URL -->, [Gem](https://www.gem.com/) <!-- needs-research: confirm URL -->, or a Notion / Google Docs folder is enough for this exercise.
- One willing reader (a peer, a coach, a friend-of-friend founder) who can red-team the loop at the end. Optional but strongly recommended.

## Problem statement

You are the Founding Designer. The CEO has signed off on opening a req for Designer #2, you have ten business days before the strongest candidate in your current pipeline will accept another offer, and you do not yet have a written loop. You have the hire shape from exercise 01 (or the two-sentence stand-in above) and access to three cross-functional interviewers: the CEO, the lead engineer, and a product-facing cofounder. You personally run the design exercise and the debrief.

The output of the exercise is a **complete, sendable loop package**: a JD, a portfolio rubric, a scoped design-exercise (or paid-trial) brief, a cross-functional panel plan with rubrics, a reference-call script, and an offer-and-close plan. It must be concrete enough that if you were hit by a bus tomorrow, the CEO could run the loop from your document.

**Default team shape (adapt if you have a real situation).**

- 12-person seed- or Series-A-stage AI startup, developer-facing product.
- Founding Designer (you) + CEO + lead engineer + product-facing cofounder available for the panel. No other designers.
- Hire targeted to close in a **10-business-day window** from first candidate conversation to signed offer. Candidate is currently employed and can give notice after signing.
- Comp band roughly $165–190k cash + 0.4–0.75% equity + standard benefits. Adapt to your real market and stage; name your assumption at the top.

## Requirements

### Part 1 — the job description (~30 min)

Write a complete JD using **chapter 02's four-block structure**:

1. **The role.** One paragraph. Who the person is, what the team looks like, what the product does. Resist the generic "we are a fast-moving AI startup" opener; name the actual product category and the specific design problem the hire is here to solve.
2. **What you will own in first 90 days.** Three to five bullets of concrete, observable surfaces or outcomes — not aspirations. "Ship the first-run onboarding for the Python SDK to GA" is observable. "Elevate our design culture" is not.
3. **What we are not.** Two to four bullets that disqualify the wrong candidates on purpose. "We are not a design-system-only role; you will own end-to-end flows in your first month" is the shape. The point is to repel the wrong fit, not to sell.
4. **How we hire.** The entire loop, front to back, with time commitments per round and an honest total hour count for the candidate. This is where "we respect your time" stops being a cliché and becomes a published number.

**Hard constraints.** Under 600 words total. Four blocks clearly labelled. Comp band named explicitly (chapter 01's position on title-inflation vs. cash-match applies — if you need the hire, price-match cash, don't inflate the title).

### Part 2 — the portfolio rubric (~20 min)

A portfolio-review rubric that **two different panelists can use without talking first** and still produce calibrated scores. Four or five dimensions, each scored 1–4 with **observable-behaviour language per level** — not adjectives.

Minimum dimensions to cover:

- **Craft bar.** What does level 4 craft look like in a case study at this stage? What does level 2 look like? Be specific — "ships at the fidelity our product ships at" beats "high craft".
- **Decision reasoning.** How well the candidate explains *why* a surface looks the way it does, and what they considered and rejected.
- **Constraint-handling.** How the candidate behaved against real constraints (deadline, engineering capacity, ambiguous PRD, missing research). Level 1 is "no constraints visible in the case study"; level 4 is "names the constraint, the tradeoff, and the surface that moved as a result".
- **Collaboration shape.** Evidence of working with PM, engineering, and leadership. Solo-author portfolios are a signal, not a disqualifier; name what you look for.
- **Red-flag indicators.** Dedicated section. Portfolio-only-redesigns, no shipped evidence, process documents longer than case studies, exclusively consumer work for a B2B role, etc. Per [chapter 01's anti-patterns](../01-design-function-hiring-plan.md).

**Hard constraints.** Each level description is one sentence of observable behaviour. No "shows great judgment" — show what great judgment *looks like* in the artefact.

### Part 3 — the design exercise or paid trial (~40 min)

**First, a decision paragraph.** Pick one — **design exercise OR paid trial** — and defend it in a short paragraph (~100 words). The defence covers: which signal matters more for this hire shape, which one the candidate is more likely to accept at this stage of their career, and the cost per candidate in your time and theirs. Per [chapter 02](../02-designer-interview-loop.md)'s position on paying for real-work tracks: if you pick paid trial, name the rate and the hour cap. If you pick design exercise, name the compensation (yes, even for exercises — $200–500 is common at this stage). <!-- needs-research: confirm common design-exercise honoraria range -->

**Second, the brief itself.** A 1–2 page document that the candidate will actually receive. The brief must be a **real-but-bounded backlog problem** — the kind of thing a Designer #2 would plausibly ship in their first six weeks. Candidate examples:

- "Redesign the first-run onboarding for an AI SDK product." (Developer tools.)
- "Design the empty-state and first-value moment for an agent-UI product." (Agentic products.)
- "Design the citations and transparency layer for an AI research assistant." (AI-specific UX from [mod-104](../mod-104-ai-specific-ux-patterns/).)

The brief must include:

1. **Context.** The product in two to three sentences. The user. The current state (what exists, what is broken). No fake company names — use *your* product shape or a close analogue.
2. **The prompt.** The specific question to answer. One or two sentences, phrased as a design question.
3. **Scope limits.** What is in scope, what is explicitly out of scope. Time budget for the candidate (4–6 hours is common; name yours). Deliverable format (Figma file, two to three frames, a short Loom, etc.).
4. **Evaluation dimensions.** What you will score the exercise on, linked to the portfolio rubric from Part 2.
5. **How we debrief.** The 45–60 minute debrief call format — candidate walks the work, panel asks questions, what you are looking for in the walk-through vs. the artefact. Per chapter 02, the walk-through is often more signal than the Figma file.

**Hard constraints.** Real enough to produce signal. Bounded enough to not be exploitation of free candidate labour. Pay for the time.

### Part 4 — the cross-functional panel (~40 min)

A panel plan with **role-per-slot, not names**. For each slot, name:

1. **The role.** CEO, lead engineer, product-facing cofounder, Founding Designer (you).
2. **The specific lens.** What this slot is uniquely positioned to assess. The CEO assesses leadership-fit and ambition. The lead engineer assesses handoff-quality and systems-literacy. The product-facing cofounder assesses user-empathy and product-sense. You assess craft and collaboration shape. No two slots should assess the same lens; if they do, cut one.
3. **A written rubric per slot.** Three or four questions that produce signal on that lens, with a note on what strong vs. weak answers sound like. Specific enough that the panelist walks into the room knowing what "a good answer" looks like.
4. **Time budget.** 30, 45, or 60 minutes. Resist 60 for anything except the design-exercise debrief.

Then, author a **30-minute calibration-meeting agenda** that runs after all panel interviews are done. It should cover: scorecard round-up (each panelist shares their 1–4 on their lens), divergence discussion (where did panelists disagree and why), vote (hire / no-hire / strong-hire / strong-no-hire), and reference-call handoff. Per chapter 02, the calibration is where hiring mistakes are caught; make the agenda real.

**Hard constraint.** Total loop length (not counting the exercise itself) should be **five rounds including the offer conversation**. Resist seven-round loops. If a slot cannot be defended on its own lens, it comes out.

### Part 5 — the reference-call script (~15 min)

A **20-minute reference-call script** of five to seven questions that produce signal in a real conversation, not a HR-form call. Include:

- One opener that calibrates the reference ("how do you know the candidate, and in what context did you work together").
- One or two questions on craft and collaboration.
- One question on decision-making under constraint — behavioural, not hypothetical.
- One question on the candidate's growth edges ("what would you push them to work on next if they joined you again").
- **At least one explicit deal-breaker question.** Chapter 02's framing: "Is there anything about working with them again that would give you pause?" The silence or the hesitation is the signal, not the words.

**Hard constraint.** A real panelist should be able to run the script cold in a 20-minute slot and come out with a clear hire / no-hire read.

### Part 6 — the offer and the close (~15 min)

Two artefacts:

**An offer-letter template** that is complete enough to send to a real candidate tomorrow. Must include: cash comp, equity (shares or percent, with strike-price framing), title, start-date target, team / reporting-line, benefits one-liner, and the expiry (offers expire; name the window).

**A first-48-hours close plan** covering the moves that happen *after* the offer is verbally accepted but *before* it is signed. Chapter 02's position is that most offers are won or lost in these 48 hours, not in the loop. Include:

- A **founder-to-candidate 1:1** (CEO owns this one, 45 minutes, "here is why we are betting the company on this problem").
- A **team dinner** or equivalent informal setting with the three or four people the candidate will work with most closely.
- A **product demo** at a depth they did not see in the loop — show them the code, the data, the roadmap doc, the thing you only show to employees.
- A **written answer to "why I want you specifically"** — a short, personal letter from you (the Founding Designer) that names the exact reasons this candidate, not another one, is the person you want. One page. Chapter 02's framing: the letter is the artefact candidates screenshot and send to their partner at 10pm on decision day.

**Hard constraint.** The close plan is the Founding Designer's job, not the recruiter's. Write it as if there is no recruiter.

## Starter guidance

- **Resist seven-round loops.** The temptation at founding stage is to over-engineer the loop because the hire feels existential. It is. The fix is better signal per round, not more rounds. Five rounds including the offer conversation is the target per chapter 02.
- **The brief is the hardest part.** A brief that is too open (*"redesign our product"*) produces no signal; everyone gets a different problem. A brief that is too closed (*"redesign this exact Figma file"*) tests Figma speed, not product sense. The craft is finding a real backlog problem that is one-session-wide, named-constraint-rich, and does not exploit the candidate for unpaid labour. **Pay for real-work tracks.** Honoraria for design exercises at this stage are common; paid-trial rates should be at the candidate's current day rate or higher.
- **Write the rubric as if two panelists will use it without talking first.** This is the specificity test. "Shows strong craft" fails the test because two panelists will score it differently. "Ships at a fidelity within one notch of our current product surface" passes the test. Observable behaviour, not adjective.
- **Reference-call script should produce signal in 20 minutes.** This is a constraint on the question set, not an aspiration. If a question requires a long warm-up or depends on the reference's mood to produce useful answer, cut it. The deal-breaker question earns its place because the *pause* before the answer is the signal.
- **Do not inflate title to close. Price-match cash instead if the candidate is strong.** Per chapter 01's anti-patterns, a title inflation at Designer #2 (*"Head of Design"*, *"Design Lead"*) is a load-bearing mistake visible three years later. If the candidate is a strong-hire and the comp band is the blocker, raise the cash offer by 10–15% and leave the title intact.
- **The 10-business-day window is real, not a soft constraint.** Candidates with other offers close in that window or less. Build the loop so it fits — parallel scheduling for the panel, pre-booked debrief slot on calendar, references contacted in parallel with offer-letter drafting. The window is the design constraint, not an afterthought.

## Acceptance criteria

The exercise is complete when:

- The **JD is under 600 words** with the four-block structure clearly labelled (role / 90-day ownership / what we are not / how we hire), comp band named, and the total candidate hour-count published.
- The **portfolio rubric** has four or five dimensions, each scored 1–4, with observable-behaviour language per level. No adjective-only descriptors.
- The **brief fits in two pages** with context, prompt, scope limits, evaluation dimensions, and debrief format. Pay is named. Hour cap is named.
- The **panel plan** names a role-per-slot, a specific lens per slot (with no two slots assessing the same lens), a three-to-four-question rubric per slot, and a 30-minute calibration-meeting agenda.
- The **reference-call script** has five to seven questions, runs in 20 minutes, and includes an explicit deal-breaker question.
- The **offer letter is complete enough to send** — cash, equity, title, start date, team, benefits one-liner, expiry window.
- The **first-48-hours close plan** includes the founder-to-candidate 1:1, the team dinner, the deeper product demo, and the one-page "why I want you specifically" letter.
- The **full loop fits in 10 business days** end-to-end. Sketch the calendar on one page: day 1 = screen, day 3 = portfolio walk, day 5 = exercise brief sent, day 8 = exercise debrief, day 9 = panel, day 10 = calibration + offer.
- The **total loop (excluding the exercise) is five rounds including the offer conversation**.

## Stretch goals

- **Run a mock panel on a willing friend-of-friend candidate** and debrief using your own calibration-meeting agenda. Attach the calibration notes and name one thing you would change about the loop after running it live. This is the single highest-signal stretch goal; the loop almost always shifts after first contact.
- **Author a "feedback to a no-hire candidate" email template.** Three to four sentences, specific enough to be useful, kind enough to preserve the relationship, honest enough that the candidate knows why. Per chapter 02, the no-hire email is a reputation artefact; most founders write it badly and never recover the goodwill.
- **Price-model the whole loop in team-hours.** Count every hour every panelist spends per candidate — screens, exercise-reviews, debriefs, calibration, close work. Multiply by candidates in the funnel to close (typically 20–40 to close one at this stage). The number is almost always surprising; it changes how you build the top of the funnel.
- **Write the senior-panelist briefing deck** — a one-page document for each non-designer panelist (CEO, lead engineer, product-facing cofounder) on how to run their specific slot. What question to open with, what to listen for, what to score, what to avoid. This is the artefact that makes the loop run without you in the room.
- **Design the candidate-experience survey sent to all candidates post-loop.** Five questions, 2-minute fill-in, sent to every candidate (hire or no-hire) one week after the loop ends. Compile hypothetical responses — what would strong-hire, weak-hire, and no-hire candidates likely say — and write what you would change as a result.
- **Write the "when we re-run this loop for Designer #3" delta memo.** A 300-word document that captures what shifts when the hire is Designer #3 instead of #2 — different hire shape (likely the specialist surface, per [chapter 01](../01-design-function-hiring-plan.md)), different panelist mix (Designer #2 is now in the panel), different lens on fit (team-shape matters more). Pulls forward to [chapter 03 — Design Review and Critique](../03-design-review-and-critique.md) on how the growing team integrates.
