# lab-01: Real-vs-False-Signal Triage Drill — Deciding Whether to Open Designer #2

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (works well in a pair where one learner reads the symptom aloud and the other writes the triage call). No codebase, no installs — browser and plaintext editor only.

## Objective

Work a scripted list of **twelve founding-stage "we should probably hire Designer #2" symptoms** through [chapter 01](../01-design-function-hiring-plan.md)'s **three-real-signals / three-false-signals** framework, triage each as a real signal / false signal / borderline, pick the specific **next move** per the chapter (open the req / contractor / depth-cap defer / hard conversation / wait six-to-eight weeks), and — at the end — write a three-line "open or hold" recommendation that a non-designer CEO could evaluate without you in the room. Produce one `hire-signal-triage.md` with the twelve rows, the triage calls, the recommendation line, and a short "what I learned about my own instincts" reflection.

This lab is the **signal-reading muscle** for [chapter 01](../01-design-function-hiring-plan.md). Where [exercise 01](../exercises/exercise-01-design-function-hiring-plan-by-stage.md) **produces the 24-month hiring plan artefact** (quarter-by-quarter headcount, shape per hire, trigger criteria, counter-list, defence memo, board slide, CFO handoff), this lab runs **twelve paper-only triage calls** on ambiguous real-world symptoms so that the exercise's "is this the moment to open the req" decision is grounded in specific-pattern recognition, not vibes. The exercise is the plan deliverable; the lab is the one-hour drill that makes the next open-or-hold conversation faster and better-informed.

Doing this lab before exercise 01 means the exercise's "name the current bottleneck shape before you name hire #2" step is already grounded in observed patterns. Doing it after reinforces the signal-reading habit so that at month fifteen, when the next "should we open the req" question arrives, the triage is a fifteen-minute pass, not a sixty-minute one.

## Prerequisites

- Read [chapter 01 — Design Function Hiring Plan](../01-design-function-hiring-plan.md) in full, with specific attention to:
  - *"The three real signals"* — weekly-cycle overload, a consistently-slipping surface, and the founder routing design decisions around you.
  - *"The three false signals"* — a temporary launch spike, a surface the depth-cap patterns already defer, and a founder who personally dislikes designing with you.
  - *"The four shapes you can hire for"* — Product Designer, Brand / Marcom Designer, Design Engineer, UX Researcher.
  - *"Anti-patterns"* — identical-to-yourself, portfolio-aesthetic-only, premature brand, premature research, insecurity-driven seniority, network-only sourcing.
- A plaintext editor.
- No Figma, no accounts, no installs needed. The lab is prose and reasoning only.
- About 40 KB of disk for the deliverable.

## What you will produce

One file: `hire-signal-triage.md`, roughly 2–3 pages, with:

- **The symptom triage table** — one row per symptom (twelve rows minimum), five columns (symptom / real-false-borderline / which-of-the-six-named-signals-it-maps-to / shape-of-hire-if-real / next-move-this-quarter).
- **The "open or hold" recommendation** — three lines, a non-designer CEO could evaluate without you in the room, drawing the conclusion the twelve rows support.
- **The reflection** — 150–250 words on *which symptoms your gut initially mis-classified and why*. This is the compounding part of the lab.
- **The counter-list seed** — three deferred shapes with observable signals that would flip each one on. Pulls forward to the exercise-01 counter-list.

Optional stretch: a side-by-side on the four hire-shapes (product / brand / design-engineer / researcher) naming which shape each real signal would route to and why; a two-paragraph red-team of your own triage from the perspective of a skeptical board member; a dated version-2 run of the same twelve symptoms six weeks later to test drift.

---

## Steps

### Step 1 — Scaffold the file (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-112-labs/lab-01 && cd ~/mod-112-labs/lab-01
touch hire-signal-triage.md
```

Paste the scaffold:

```markdown
# Real-vs-False-Signal Triage — Designer #2 Open-or-Hold Call

Chapter reference: `01-design-function-hiring-plan.md`.
Triage date: <YYYY-MM-DD>.
Team context: <2 lines — stage, current design headcount, nearest fundraise>.

## The three real signals (chapter 01 anchors)
1. Weekly cycle is more than half review-and-context-switching (making < 50%).
2. A specific surface has slipped three planning cycles in a row with the same
   "designer capacity" reason — the slipping surface also tells you the shape.
3. The founder is routing design decisions around you (CEO shipping copy direct,
   CTO hiring a contractor, head of sales commissioning a Fiverr deck).

## The three false signals (chapter 01 anchors)
1. A temporary launch / fundraise / conference spike that resolves in 6–8 weeks.
2. A surface the depth-cap patterns in mod-110 ch06 or mod-111 ch06 already
   defer to month-three-or-later.
3. A founder who personally dislikes designing with you — a two-person fit
   problem, not a headcount problem.

## Symptom triage table

| # | Symptom | Real / False / Borderline | Maps to signal | Shape if real | Next move this quarter |
|---|---------|---------------------------|----------------|---------------|-------------------------|
| 1 | | | | | |
| 2 | | | | | |
| ... | | | | | |
| 12| | | | | |

## Open-or-hold recommendation (three lines, CEO-evaluable)

1.
2.
3.

## Reflection — what my gut initially mis-classified

<150–250 words>

## Counter-list seed — three deferred shapes

- Deferred shape 1: <shape + seniority>; flip-on signal: <specific observable>.
- Deferred shape 2: <shape + seniority>; flip-on signal: <specific observable>.
- Deferred shape 3: <shape + seniority>; flip-on signal: <specific observable>.
```

**Expected output:** `hire-signal-triage.md` scaffolded; date, team context, and the six named signals pinned at the top so they are visible while triaging.

### Step 2 — Copy the twelve symptoms into the table (~5 min)

The twelve symptoms below are the drill set. Copy them verbatim into column 2 of the table in the order given. Do **not** triage them yet — the point of the first pass is to read all twelve before scoring any, so the pattern-recognition happens across the set.

1. For three weeks running, the Founding Designer's calendar shows ~32 hours in standups, 1:1s, Figma reviews, Slack unblocking, and sales-deck fixes, and ~8 hours of actual making. The ratio has not improved despite moving two standups to async.
2. The marketing-site refresh is on the Q3 roadmap, was on the Q2 roadmap, and was on the Q1 roadmap. Each quarter it slipped with the same note: *"designer capacity, Founding Designer on the agent-review surface"*.
3. The CEO has started dropping line edits directly into the Framer homepage file — three times in the last two weeks. The CTO hired a Fiverr contractor to redo the sign-up flow illustration without looping in design. Head of sales commissioned a one-off pitch-deck template from an outside agency.
4. Next Thursday is a product launch. The designer is on 60-hour weeks for the next ten days — three times the normal load — finishing the launch page, the OG image, the launch-blog post, and the investor-deck update.
5. The founder wants to ship a six-language `hreflang` chain, a `/customers` archive with no customer stories yet, and a programmatic-SEO page system against competitor comparisons. The designer is drowning trying to make these work before the brand system is stable.
6. The CEO and the Founding Designer are in a cold-war pattern: the CEO reroutes all design decisions through Slack instead of the weekly 1:1; the designer pre-emptively ships in a style the CEO privately rolls their eyes at; three weeks ago the CEO told a board member *"we may need to think about design leadership"*.
7. Product decisions are being made in opinion-based meetings. The team cannot articulate the top three user problems with a research artefact behind each one. The Founding Designer is doing side-of-desk interviews for everything and the synthesis is eating fourteen hours a week.
8. There are three interactive-surface tickets in the backlog — an agent canvas, a real-time collab panel, a developer playground — with no clear Figma-first solution. Engineering is small and is burning days on handoff friction that a prototype in code would have resolved.
9. The brand is three Figma components, a wordmark, and a tone that reads as "generic B2B SaaS 2023". The product is a consumer-facing AI tool whose distribution depends on a distinctive visual voice. There is no marketing site traffic yet.
10. The next fundraise is seven weeks out. For seven weeks the designer is pulled onto investor-deck polish, investor-page updates, the diligence-room materials, and the fundraise-launch brand moment. After that, the roadmap shows the agent-review surface, brand-system hardening, and a blog overhaul all at once.
11. The marketing site is being carried by a strong contractor who has shipped the homepage, the pricing page, and the first launch page. The Founding Designer is now almost entirely on product. The blog, the docs IA refresh, and the customer-story collection are all slipping because nobody owns them.
12. The CEO and the Founding Designer, in the past quarter, have shipped three surfaces together where the CEO's taste was the last word and the designer executed cleanly. The designer feels mostly fine, but their LinkedIn is pinging weekly with recruiter outreach for Head of Design roles elsewhere and they have been reading them.

**Expected output:** Twelve rows in the table with column 2 populated verbatim; columns 3, 4, 5 blank.

### Step 3 — Triage each row (~25 min)

For each row, fill columns 3, 4, 5 against the chapter-01 framework. Work the twelve in order; do not skip ahead to the hardest.

- **Column 3 — Real / False / Borderline.** One word per row.
- **Column 4 — Maps to signal.** One of the six named signals (R1 / R2 / R3 / F1 / F2 / F3) or `borderline` with the two it is torn between.
- **Column 5 — Shape if real.** If the row is a real signal or borderline-leaning-real, name one of the four hire shapes (product / brand / design-engineer / researcher) and one sentence of why.
- **Column 6 — Next move this quarter.** Pick from — open the req now / open the req next quarter / contractor for the spike / depth-cap defer per `mod-110` or `mod-111` / hard conversation (possibly with coach or board member) / wait six-to-eight weeks past the spike and re-measure / escalate to CEO 1:1. Do not invent a fifth category.

Reference anchors from [chapter 01](../01-design-function-hiring-plan.md):

- **R1 — Weekly cycle > 50% review-and-context.** Primary signal. Only improves by adding a second maker.
- **R2 — Surface consistently cannot ship, same reason, three cycles.** Also tells you the shape — the slipping surface is the hire shape.
- **R3 — Founder routing design decisions around you across more than one surface and more than one quarter.** The fix is a hire, not a stern Slack message.
- **F1 — Temporary spike.** Contractor signal, not req signal; wait six-to-eight weeks past the spike.
- **F2 — Depth-cap deferred surface.** Hiring against premature scope buys expensive labour that invents work for itself.
- **F3 — Founder-fit problem.** Two-person problem the second designer makes worse; move is a hard conversation.

Expected classification pattern (do not copy — triage on your own, then compare):

- Rows 1, 2, 3 each map to exactly one of R1 / R2 / R3 and should classify as **real**.
- Rows 4, 5, 6 each map to exactly one of F1 / F2 / F3 and should classify as **false**.
- Rows 7, 8, 9 are **real** with the hire shape informed by the surface that is slipping or the question the team cannot answer (researcher / design engineer / brand).
- Row 10 is **borderline** — a seven-week spike that resolves and then exposes real R2 surfaces on the far side. The next move is probably a contractor through the fundraise and *open the req the week after close*, not open immediately.
- Row 11 is **borderline** — the contractor is carrying the surface that would otherwise be R2, but slipping-surface evidence is accumulating elsewhere. Triage question: are brand / docs / customer stories R2 now, or are they still depth-cap defer?
- Row 12 is **false** — a two-person fit question that has gone cold; the fix is a hard 1:1, not a req. The recruiter outreach is separate data and belongs in the chapter-06 career-step note, not this triage.

If your triage disagrees with the expected pattern on more than two rows, re-read the relevant chapter section and run those rows again. The exercise is the calibration, not the score.

**Expected output:** Twelve rows triaged; columns 3, 4, 5, 6 filled; at least one row classified as borderline with the reasoning in column 4 naming the two signals it is torn between.

### Step 4 — Write the "open or hold" recommendation (~10 min)

Collapse the twelve rows into a **three-line recommendation** that a non-designer CEO could evaluate without you in the room. Format:

```markdown
## Open-or-hold recommendation

1. <Open / hold> the Designer #2 req <this quarter / next quarter / after Series A close>.
2. Shape: <product / brand / design-engineer / researcher>, seniority <mid / senior / staff>.
3. The three rows that carry the recommendation are #<N>, #<N>, #<N>; the three rows that look like signals but are not are #<N>, #<N>, #<N>.
```

The recommendation holds only if a non-designer CEO can read it and answer "yes, open the req" or "yes, hold the req" without needing to call you. If you catch yourself writing *"it depends"* or *"I think we should maybe"*, the triage is not yet complete; go back to step 3.

Reference anchor from [chapter 01](../01-design-function-hiring-plan.md): **the shape sets the design-org DNA for three years**. The recommendation names a specific shape, not a generic "designer".

**Expected output:** Three lines. Readable in fifteen seconds. Names a specific hire shape and specific trigger.

### Step 5 — Write the reflection (~15 min)

A 150–250 word reflection titled *"what my gut initially mis-classified and why"*. The reflection is the compounding part of the lab — the triage drill is useful today, but the reflection is what makes the next one faster.

Template:

```markdown
## Reflection — what my gut initially mis-classified

- **Rows I initially read as real that are false:** <which, and what the misleading surface signal was>.
- **Rows I initially read as false that are real:** <which, and what the signal I almost missed was>.
- **Borderline rows I spent the longest on:** <which, and what the two-way tension was>.
- **Pattern I will carry forward:** <one sentence — the heuristic that would have made the triage faster>.

<Free prose of ~100 words naming the one bias in your own reading that
showed up most across the twelve rows — e.g., "I over-read launch spikes
as real because the hours are visible; I under-read founder-fit as a
signal because I want it to be a headcount problem.">
```

Push past the first answer on the free-prose section. The useful self-observation is usually the second or third one, not the first. If what you wrote sounds generic, rewrite it until it is specific enough to feel slightly uncomfortable.

**Expected output:** Reflection section complete, with at least one named bias and one named pattern to carry forward.

### Step 6 — Seed three counter-list entries (~10 min)

Per [chapter 01's anti-patterns](../01-design-function-hiring-plan.md) and the exercise-01 counter-list shape, name **three shapes you are explicitly not hiring in the next 24 months** and the specific observable signal that would flip each one on.

Each entry is three lines:

```markdown
- **Deferred shape:** <shape + seniority> — e.g., *dedicated UX Researcher, senior*.
- **Why it's tempting now:** <one sentence — the surface-level reason the team keeps bringing it up>.
- **Flip-on signal:** <one sentence — a specific observable a non-designer CEO could evaluate; not "when we feel ready">.
```

The counter-list earns the plan. A team over-hires because nobody wrote down what they are not hiring; three explicit entries now is cheap protection against the next feature-request-dressed-as-hiring-signal.

Pulls forward to the exercise-01 counter-list, which requires five entries total; the three you seed here are three of the five.

**Expected output:** Three deferred-shape entries, each with observable flip-on signal.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] The six named signals are pinned at the top of the file for reference.
- [ ] All twelve rows are triaged — Real / False / Borderline in column 3, a signal-code (R1–R3 / F1–F3 / borderline) in column 4, a hire shape in column 5 when applicable, a next-move in column 6 drawn from the chapter's named set.
- [ ] At least one row is classified as borderline with the two-signal tension named explicitly.
- [ ] The three-line recommendation is a specific hire shape + a specific trigger, not *"it depends"*.
- [ ] The reflection names at least one bias in your own reading and at least one pattern to carry forward.
- [ ] The counter-list seeds three deferred shapes with observable flip-on signals.
- [ ] The whole file is under 3 pages of Markdown and reads in ~5 minutes.
- [ ] A non-designer co-founder could read it in ~5 minutes and act on the recommendation without needing to call you.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Hire-shape routing pass.** For each row triaged as real or borderline-leaning-real, write one sentence naming which of the four hire shapes (product / brand / design-engineer / researcher) the signal routes to and why. Re-read the row from the perspective of a candidate reading the JD it implies — does the job the signal describes actually exist as a single role, or is it two roles the team is hoping one person will do? The second shape, when it appears, is Designer #3.
- **Board red-team.** Rewrite your recommendation from the perspective of a board member who has seen three portfolio companies over-hire a brand lead in year one and cut them in the Series B crunch. What are they going to push back on? Where is the "trigger-to-open" criterion squishy enough that it could be gamed into an immediate hire? Attach a 150-word "what I would change in response to the red-team" paragraph.
- **Time-boxed re-run six weeks out.** Put a 30-minute calendar block six weeks from today labelled *lab-01 re-run*. At the block, re-read the file, re-score any row whose context has shifted, and write a 100-word *"what changed, what didn't"* note at the bottom. The six-week delta is where the signal-reading muscle actually compounds; one run is a drill, three runs is a calibration.
- **Pair cross-check.** If you can pair with another learner, each triage the twelve rows independently and then compare. Where you disagree on a row is the lesson — one of you is probably over-reading a false signal or under-reading a real one; both are predictable biases named in the chapter.
- **Real-situation port.** Rewrite the twelve symptoms using your own team's actual last-quarter data (calendar, Linear tickets, Slack threads, slipping-surface list). The scripted symptoms are deliberately composite; the real-port version is what you take into the next CEO 1:1.
- **Anti-pattern card.** On a single index-card (~100 words), capture the one triage-level anti-pattern you are most prone to — *"I read launch spikes as real signals because the hours feel real"*, *"I read founder-fit problems as scope problems because I want them to be solvable with a hire"*. Pin it where you will see it before the next req-opening conversation.

## What this lab is not

- **It is not [exercise 01](../exercises/exercise-01-design-function-hiring-plan-by-stage.md).** Exercise 01 **produces the 24-month hiring plan artefact** — quarter-by-quarter headcount, shape per hire, trigger criteria, counter-list of five+ deferred shapes, defence memo, board slide, CFO handoff. This lab **runs twelve paper-only triage calls on ambiguous symptoms** to develop the signal-reading muscle that exercise 01 then uses as input. Doing both produces the triage (this lab) and the plan (the exercise) that reinforce each other.
- **It is not a comp benchmark exercise.** Comp bands, equity ranges, and cash-vs-equity trade-offs are exercise 01 territory and belong against `levels.fyi`, Pave, and the Index Ventures OptionPlan — not here. This lab is the open-or-hold call; the plan prices the hire.
- **It is not an interview-loop exercise.** The JD, the portfolio screen, the exercise-vs-trial decision, the panel, the references, and the offer are [chapter 02](../02-designer-interview-loop.md) and [exercise 02](../exercises/exercise-02-designer-interview-loop-build.md) territory. This lab ends at the open-or-hold recommendation; the loop starts on the other side.
- **It is not a career-step reflection.** The recruiter outreach in row 12 is deliberately placed as a false-signal pattern so that the lab names it and defers it; the real career-step conversation belongs in [chapter 06](../06-next-career-step.md) and [exercise 06](../exercises/exercise-06-career-step-decision-note.md). If row 12 pulled you into writing about your own next step, bookmark it for exercise 06 and come back to the triage.
- **It is not a hiring-shape taxonomy course.** The four shapes (product / brand / design-engineer / researcher) are summarized here only to the depth the triage needs. The deeper argument for each shape — what they own day-to-day, red flags in portfolio, when they are Designer #2 vs. #3 — lives in [chapter 01](../01-design-function-hiring-plan.md) itself.
