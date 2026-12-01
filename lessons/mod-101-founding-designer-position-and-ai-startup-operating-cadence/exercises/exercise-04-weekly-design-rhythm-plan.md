# exercise-04: Weekly Design Rhythm Plan

**Estimated effort:** 2 hours

## Objective

Produce a **weekly design rhythm plan** — a full operating contract that integrates the scope (exercise 01), the cadence (exercise 02), and the stage mandate (exercise 03) into a single actionable document covering a working week. It is the artifact you would pin at the top of the design channel in Slack or Linear on day 1 of a Founding Designer role.

This exercise ties the whole module together. It operationalises the design-of-one operating contract from [chapter 03 — The Design-of-One Operating Contract](../03-design-of-one-operating-contract.md) and connects it to the chapter-02 cadence and the chapter-04 mandate.

## Prerequisites

- Complete exercises 01, 02, and 03 in this module (even in rough draft).
- Read chapter 03 in full; re-read chapters 01, 02, 04, and 05 at skim level.
- Pick the same target company you used in the previous exercises.

## Problem statement

Produce a single Markdown document, 2–3 pages, titled `weekly-design-rhythm-plan.md`, structured as a full design operating contract plus a working-week implementation. Audience: Founding Designer + the full founding team, pinned in a public team location.

## Requirements

The document has two parts: the **contract** (what the rules are) and the **implementation** (what the week looks like under those rules).

### Part A — the operating contract (one page)

Follow the five-part shape from chapter 03. Each section is short — a list or a short paragraph.

1. **Decision Rights Matrix** — at least 10 rows covering the standard design-work classes from chapter 03. Each row has Decider, Consulted, Informed, Escalation.
2. **Async / Sync Defaults** — restate the chapter-03 default (async with decision tags; sync only for brand direction, pricing-page architecture, or genuinely stuck). Adapt specific decision-tag syntax to your target company's tooling (Linear, Notion, GitHub, Slack).
3. **Critique Practice** — name the three substitutes from chapter 03: external peer circle (with concrete names or sourcing plan), delayed self-critique (with the weekly slot), engineer-as-reviewer (with the handoff mechanic).
4. **Craft-Bar Protection** — 4–5 non-negotiable floors, phrased concretely enough that a cofounder could hold you to them. At least one must be AI-UX-specific per chapter 03's example (e.g. "every AI output surface has a confidence or uncertainty cue and a cancel affordance on streaming").
5. **Legibility** — name the three artifact slots (weekly design-cycle memo; design decision records; critique notes) and where each lives.

### Part B — the working week (one page)

A specific weekly calendar — the chapter-02 shape, instantiated for this company, enforced by Part A. Include:

- **A week-level calendar table** of at least 12 rows covering all five working days. Mark protected maker time explicitly. Mark which cadence force each block serves. (This is a tightened version of exercise 02's calendar.)
- **A weekly ritual map** — short list of recurring rituals: the Monday kickoff, the Thursday async critique round, the Friday release ritual, the weekly design-cycle memo deadline. One line each: *what, when, who, what artifact comes out of it.*
- **The Founder-Mode interruption plan** — a short written policy for how the Founding Designer responds when the CEO reaches in mid-week. 3–5 bullets, per chapter 02's insight that interruptions are productive only if the Founding Designer's current state is legible.

### Part C — review cadence (two lines)

Name the specific date the contract is re-read (default: 60 days out), and the trigger conditions that force an earlier re-read (e.g. "second designer joins," "pivot in product bet," "pricing-model change"). This closes the loop and makes the artifact a living document.

## Starter guidance

- The decision rights matrix is the hardest row-by-row to get right. Use chapter 03's worked example as the starting shape, then edit to match the real people and decisions. A matrix where every row has the Founding Designer as Decider is probably over-claimed; a matrix where every row has the CEO as Decider is a pixel-pusher contract.
- The craft-bar floors are the part the team will test first under release pressure. Write them *before* the first release-day argument so they are not negotiated in the moment. Keep them short — four or five bullets, each one sentence.
- Legibility is the slot people skip. Do not — this is the slot that makes Founder-Mode interruptions productive instead of disruptive. Pick a real location (a specific Linear project, a specific Notion page, a specific repo directory) and commit to it.
- Part B's calendar should reuse exercise 02's weekly plan if you did that exercise — but tighten it to reflect Part A. If Part A says "default async for critique" but Part B schedules a 90-minute sync critique on Thursday, you have an inconsistency; fix one or the other.
- The Founder-Mode interruption plan is a surprisingly small piece of writing (3–5 bullets) that pays back disproportionately. It is often something like: "If I have one open question for you, I will Slack it with a `DECIDE(@name, by [time])` tag" / "If you reach into a design decision mid-week, I will pause and give you the one-minute context, then propose whether we decide now or in Thursday review" / "If you want to co-work on a design in the moment, offer it as an invite — I will say yes if I can hold the maker block, or propose an alternative slot."

## Acceptance criteria

Your document is complete when:

- It is a single Markdown file, 2–3 pages, titled `weekly-design-rhythm-plan.md`.
- **Part A** has all five sections from chapter 03, in the chapter's order. The decision rights matrix has at least 10 rows and names an escalation path for each. The craft-bar protection has 4–5 floors with at least one AI-UX-specific.
- **Part B** has a calendar of at least 12 rows across a 5-day working week, with protected maker time explicitly marked and at least 10 hours of protected maker time total; a ritual map of at least 4 rituals; and a Founder-Mode interruption plan of 3–5 bullets.
- **Part C** names a specific review date and at least two trigger conditions for earlier re-read.
- The document is internally consistent — Part B honours Part A, not contradicts it.
- A reader who has read the five chapters of this module can finish the document in 5 minutes and tell exactly how this Founding Designer intends to operate.

## Stretch goals

- **Dogfood test.** Try to run your rhythm for a week (real or simulated) and write a half-page retrospective. Note anything that broke, especially around the Founder-Mode interruption plan — that is the most reality-tested part.
- **Red-team review.** Have one peer Founding Designer (or peer PM, peer engineer) adversarially review the document for ambiguity: any sentence that could be read two ways is a bug. Fix the bugs.
- **PM-handoff appendix.** Add a one-paragraph note anticipating what in this document changes when a PM is hired (per chapter 05 — the PM transfer artifact). This gives you the first draft of the transfer artifact when the time comes.
- **Combine into a single packet.** Produce a composite PDF or Markdown bundle of exercises 01, 02, 03, and 04 as the full "first-week operating packet" you would present to the founding team. This is portfolio-grade output.
