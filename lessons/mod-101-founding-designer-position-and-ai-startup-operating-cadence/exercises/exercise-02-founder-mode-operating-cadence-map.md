# exercise-02: Founder Mode Operating Cadence Map

**Estimated effort:** 2 hours

## Objective

Produce a **Founder-Mode operating cadence map** — a single artifact that reads the operating cadence of a real or hypothetical AI startup against the five forces named in [chapter 02 — Reading the AI-Startup Operating Cadence](../02-ai-startup-operating-cadence.md), diagnoses where it is working and where it is not, and proposes a specific redesign of the Founding Designer's week inside it.

The output is primarily a diagnostic + weekly-plan document. It is the artifact you would use in a 1:1 with the CEO in month two to agree on how design time gets spent.

## Prerequisites

- Read chapter 02 of this module in full.
- Read the three primary references at skim depth if you have not already:
  - Paul Graham, [Founder Mode](https://paulgraham.com/foundermode.html) and [Maker's Schedule, Manager's Schedule](https://paulgraham.com/makersschedule.html).
  - [The Linear Method](https://linear.app/method).
  - At least one First Round Review piece on operating cadence — [Shishir Mehrotra's rituals piece](https://review.firstround.com/the-rituals-every-leader-needs-to-adopt-for-hypergrowth-from-coda-ceo-shishir-mehrotra/) is a good choice.
- Pick the same target company you used in exercise 01, or declare a new one. Note it at the top of the artifact.

## Problem statement

Produce a Markdown document, roughly 1–2 pages, titled `founder-mode-operating-cadence-map.md`, structured in the three sections below. The intended audience is you + the CEO.

## Requirements

### 1. The five-forces read of the current cadence

For each of the five forces from chapter 02, write 2–4 sentences diagnosing the target company's current cadence. Be concrete — do not generalise to "we're a startup." For each force, cite at least one observable signal (a recurring meeting, a specific interruption pattern, a shipped artifact, a missing one).

The five forces to cover:

1. **Pre-PMF search behaviour** — how much of the roadmap is genuinely a search vs. a build-what-we-promised plan?
2. **Direct customer contact** — who talks to users, how often, and does design sit in those conversations?
3. **Weekly release** — is there a real weekly release? What does "release day" actually look like?
4. **Founder-Mode interruptions** — how often does the CEO context-switch into design work? Is it productive? What makes it productive or disruptive?
5. **Writing-forward operations** — are decisions written down? Where? Can a cofounder retrieve a decision from last week in under a minute?

### 2. A weekly plan for the Founding Designer

Design a specific **weekly calendar** for yourself in this cadence. Use the day-by-day shape from chapter 02 as the starting point and adjust to reality. The deliverable is a short table — day, blocks, what happens, which cadence force each block serves.

A minimal version of the table shape:

| Day | Block | Activity | Which force this serves |
|---|---|---|---|
| Mon AM | Weekly kickoff | 45-min team meeting; design priorities for the week | Weekly release + legibility |
| Mon PM | Maker block | Core product work | Pre-PMF search |
| … | … | … | … |

Your version should have at least 8 rows. For any block that is *protected maker time*, explicitly label it as such.

### 3. Three cadence redesign bets

Pick **three specific changes** to the current cadence that would make it more supportive of Founding Designer work. For each, name: the problem, the proposed change, the tradeoff. Do not propose more than three — the point of the exercise is to force prioritisation.

Each bet should correspond to one of the three cadence anti-patterns from chapter 02 (monthly sprint grafted onto weekly release / blocking design review / founder interruption as noise) *or* to a specific force that is currently not working. If you propose something that does not map to an anti-pattern or a force, flag it and justify.

## Starter guidance

- Resist the urge to blame the cadence. Most founding-stage cadences are *reasonable but mis-tuned for one specific role*. Your job here is tuning, not rebellion.
- A good weekly plan has **at least 10–12 hours of protected maker time per week**. If your plan has fewer than that, redesign before you ship it. Design-of-one roles die from death-by-meetings before they die from any other cause.
- A good diagnostic has at least one *productive* finding per force — the thing the current cadence is doing *well*. If every finding is negative, you are reading critically but not fairly.
- Keep the legibility-of-decisions force honest. A cadence that passes the weekly-release test but fails the writing-forward test will break at month 4 when the CEO cannot find a decision you made in month 2.

## Acceptance criteria

Your document is complete when:

- It is a single Markdown file, roughly 1–2 pages, titled `founder-mode-operating-cadence-map.md`.
- Section 1 covers all five forces explicitly, each with at least one observable signal cited.
- Section 2 is a table of at least 8 rows, covering a full week, with protected maker time explicitly labelled as such.
- Section 3 proposes exactly three cadence-redesign bets, each with problem + change + tradeoff.
- The document references at least two of the chapter-02 primary sources (Paul Graham essays, Chesky's Founder Mode talk, First Round Review pieces, Stripe Press titles, The Linear Method) by name.
- A reader who has not read chapter 02 could follow the document — the five-forces framing is explicit, not implicit.

## Stretch goals

- Run a **1-week shadow test** — try to actually run your proposed weekly plan for a week (real or at a hypothetical scale of work you simulate) and write a half-page retrospective: what held, what broke, what you would change.
- Produce a **cadence health score** — a short checklist (10–15 items across the five forces) that you can rate yourself on monthly. Use the same scale (red / amber / green) so the trend is legible.
- Compare your plan against one public reference implementation of a weekly operating cadence (e.g. the shape described in The Linear Method, or a First Round Review case study), and note where you deviated and why.
