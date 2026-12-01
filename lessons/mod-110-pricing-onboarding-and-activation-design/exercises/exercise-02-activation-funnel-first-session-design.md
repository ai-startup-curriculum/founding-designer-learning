# exercise-02: Activation Funnel — First Session Design

**Estimated effort:** 3 hours

## Objective

Design the onboarding and activation funnel for a founding-stage AI product end-to-end — from the post-signup welcome through the empty state, the first action, and the activation event — grounded in [chapter 02](../02-activation-funnel-first-session.md). Name the activation metric, build the funnel step-by-step in Figma, and produce a short memo arguing the shape against the time-to-value budget.

Scope: one critical first-session journey. The deliverable is the funnel surface and its measurement contract, not the backend wiring (that is [chapter 05](../05-analytics-funnel-and-cohort-wire.md)'s exercise).

## Prerequisites

- Read [chapter 02 — Onboarding and Activation](../02-activation-funnel-first-session.md).
- The product or reference product from exercise 01. For consistency, use the same one.
- A design tool with the design-system tokens from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->.
- Session replay access if available ([PostHog](https://posthog.com/) <!-- needs-research: confirm URL -->, [FullStory](https://www.fullstory.com/) <!-- needs-research: confirm URL -->, [LogRocket](https://logrocket.com/) <!-- needs-research: confirm URL -->); if not, 2–3 live user calls lined up for the "watch the session" step is a close substitute.
- The activation / retention references from [chapter 02](../02-activation-funnel-first-session.md#why-this-chapter) bookmarked — [Reforge](https://www.reforge.com/) <!-- needs-research: confirm --> and [Amplitude North Star Playbook](https://amplitude.com/north-star) <!-- needs-research: confirm --> in particular.

## Problem statement

The founder tells you the product converts 11% of signups to activated users in the first week and 2% of signups to paid in the first month. The numbers are below the benchmarks the team is reading. Nobody is fully sure which step of the funnel is leaking.

Your assignment: **name the activation metric honestly, design the first-session funnel against a 5-minute time-to-value budget, and produce the funnel surface + instrumentation contract that will let the team diagnose where activation is leaking.**

## Requirements

### Part 1 — name the activation metric (~30 min)

Write a short document (300–500 words) that names:

- **The activation event.** Specific, user-level, measurable. "Sent 3 messages that received replies within the first session" beats "Used the product". Cite the three qualities from chapter 02 (specific, causal not vanity, reachable in one session) and argue your choice against each.
- **The time window.** First-session, 24-hour, or 7-day. Pick one and explain why; the choice shapes the whole exercise.
- **The hypothesis for why this is the right metric.** Based on either session-replay observation of 5+ users (ideal) or stand-in reasoning ("the retained users all seem to do X in the first session; the churned users do not"). If stand-in, flag it as a hypothesis to validate.
- **The aha moment** the activation metric is a proxy for. Pick one of the four shapes (the result / the find / the automation / the team moment) from chapter 02 and argue the fit.

### Part 2 — design the first-session funnel (~90 min)

Design the five-to-seven surfaces the user traverses from signup to the activation event. For each, a Figma frame (or equivalent) plus a one-line "why this screen exists" note.

Minimum surfaces:

- **Welcome screen or post-signup landing.** One-sentence welcome, single CTA to next step. Under 15 s of user attention.
- **Minimum setup.** No more than 2 fields; justify each. Ask only what the first session genuinely needs.
- **The empty state for the primary surface** (dashboard, workspace, or inbox). Benefit heading, two sentences of context, primary + secondary CTA. Follow the pattern in chapter 02.
- **The first-action surface** where the user does the activation-generating thing. Show the pre-action state and the post-action state. If it's an AI product, show the streaming / in-progress state.
- **The aha-moment surface** — the screen where the first value is visible. The design question: how do we make the win feel visible, not accidental?
- **A sample-data vs. real-data decision** for the first-session flow. Pick one of (a) land in an empty workspace with a prompt to create, (b) land in a sample-populated workspace, (c) the hybrid "sample items + prompt for real" pattern. Design the matching screens and justify the choice.
- **An onboarding-checklist widget (optional, ship only if justified).** If you ship one, it has 3–7 real activation steps, is dismissable, persists state, and has an honest completion state. If you don't ship one, write one sentence on why.

For each surface the design meets the accessibility floor — Tab-reachable, Radix `:focus-visible` ring in both themes, `prefers-reduced-motion` respected, non-decorative images alt-texted, form fields labelled — per [mod-109](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->.

### Part 3 — budget the time-to-value (~20 min)

Produce a table matching the one in chapter 02:

| Step | Seconds (p50 target) | What happens | Why these seconds |
|---|---|---|---|

Rows: every surface from part 2. The "seconds" column is a target budget, not a measurement (the measurement will come from [exercise 05](exercise-05-analytics-funnel-and-cohort-wire.md)). The total p50 target is 5 minutes or less. Any step that budgets more than 60 s has a "why these seconds" note defending it.

### Part 4 — name the instrumentation contract (~20 min)

For each surface in part 2, list the events it emits per the taxonomy in [chapter 05](../05-analytics-funnel-and-cohort-wire.md#event-taxonomy--naming-is-the-whole-game). Minimum:

- `signup_completed`, `onboarding_step_viewed`, `onboarding_step_completed`, `onboarding_abandoned`, `first_action_completed`, `activation_event`.
- Properties on each event that would let the team split cohorts (method, step name, step index, time_on_step_s, action_type).
- A sentence per event on which funnel it participates in.

### Part 5 — AI-specific design pass (~20 min)

Walk the funnel once more through the four AI-specific first-session failure modes from chapter 02:

- **Streaming latency.** For any LLM-generated response in the first session, design the streaming state — partial tokens appearing, the "thinking" indicator, what the user can do while they wait.
- **First-prompt paralysis.** If the aha requires a prompt, design 3–4 one-click prompt suggestions on the empty state. The suggestions must point at low-risk, high-success tasks.
- **Hallucination fences.** The first-session surface shows confidence / citation / source signals per [mod-104](../../mod-104-ai-specific-ux-patterns/) <!-- needs-research: confirm mod-104 slug -->. Call out at least one signal in the design.
- **Consent and data-use disclosure.** Short, in-context, defaults to the most-conservative option. Design the disclosure moment; link to the DPA.

Each mitigation gets at least one Figma frame or annotation.

### Part 6 — write the critique memo (~20 min)

A 500–800 word memo arguing:

- Why this is the activation metric (summary of part 1).
- Where the funnel is likely leaking today (hypothesis based on the surfaces and the time budget).
- Which of the chapter 02 patterns the design deliberately applies and which it deliberately rejects (e.g., sample-data choice, onboarding-checklist yes/no).
- What the first two experiments you would run are if traffic supported it ([chapter 05 experimentation](../05-analytics-funnel-and-cohort-wire.md#feature-flag-aware-experimentation)).
- The one thing you are least certain about and would most want to validate.

## Starter guidance

- **Watch five sessions before you design.** Session replay is the cheapest, most honest way to find the aha moment. If you can't get five replays, two founder-recorded screen shares plus three narrated walk-throughs with trusted users is a workable substitute.
- **Design the sequence first, then the screens.** A flowchart of five boxes with transitions beats five pretty mock-ups that don't flow.
- **The empty state is a surface, not a placeholder.** Spend real design time on it.
- **The first action should be ridiculously close to the aha.** If your user has to do 4 things to get the first value, the first value needs to be 2 things away, not 4.
- **Prompt suggestions are the easiest win in AI-product onboarding.** Three suggestions, chosen for high success rate, dominate blank-text-box onboarding.
- **Don't design a 15-minute tutorial.** No one does them. Dismissable tour or none.
- **Check the funnel against the time-to-value budget before signing off.** 90 seconds of mandatory setup is the founding-stage ceiling; any screen pushing over 60 s needs a note.
- **Pair the design with instrumentation from day one.** Design + wire is one PR; design without wire is a hope.

## Acceptance criteria

The exercise is complete when:

- An activation-metric document (300–500 words) names the event, the window, the hypothesis, and the aha moment.
- A Figma file with the full first-session funnel (≥ 5 surfaces) in light and dark themes, each with a one-line "why this screen exists" note.
- A time-to-value budget table with per-step seconds and a total p50 under 5 minutes, with "why these seconds" notes on any step over 60 s.
- An instrumentation contract listing events, properties, and funnel membership for every surface.
- The AI-specific design pass covers streaming, first-prompt paralysis, hallucination fences, and consent disclosure — each with a Figma annotation.
- A critique memo (500–800 words) covering activation metric, likely leaks, pattern choices, candidate experiments, and remaining uncertainty.
- Every surface meets the WCAG 2.2 AA floor from [mod-109](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->.
- The deliverable is cross-referenced to exercise 01 — if the pricing page says "Pro has 2,000 messages", the activation surfaces show that limit honestly.

## Stretch goals

- **A matching lifecycle-email draft** for the "welcome" email and the "you haven't been back in 3 days" email (chapter 06 flags both as shared surfaces). HTML template (or React Email); copy aligned with [mod-106](../../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug --> voice.
- **A founder co-design session memo.** Walk the funnel with the founder (or a stand-in); capture the three pushbacks and how you responded.
- **A sample-data content set.** If you chose sample-data or hybrid, write the actual sample content the new user will see — a sample project, a sample conversation, a sample workspace. Content as design.
- **A measurement-ready prototype** in [Figma Make](https://www.figma.com/make/) <!-- needs-research: confirm Figma Make URL --> or [v0](https://v0.dev/) <!-- needs-research: confirm v0 URL --> — a clickable first-session walkthrough. From [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/) <!-- needs-research: confirm mod-108 slug -->'s toolkit.
- **A re-onboarding design** for dormant users returning after 14 days. Chapter 03's reactivation pattern — not the same as a new-user onboarding; shows the user's own content.
- **A cohort analysis plan.** Write down the 3 cohorts you would track once the funnel is instrumented (new-signup, returned-after-14-days, upgraded-in-first-week) and what question each one answers.
