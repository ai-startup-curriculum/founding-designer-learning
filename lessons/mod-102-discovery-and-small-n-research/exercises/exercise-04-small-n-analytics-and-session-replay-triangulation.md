# exercise-04: Small-N Analytics And Session-Replay Triangulation

**Estimated effort:** 3 hours

## Objective

Design the **analytics-plus-replay instrumentation** for a single AI product surface, run a mock triangulation on a seeded dataset (or a real one if you have access), and produce a one-page finding-or-question verdict that follows [chapter 04](../04-small-n-analytics-and-session-replay.md)'s three-leg discipline (quant + replay + qualitative).

This exercise is primarily about *instrumentation discipline and interpretation at small N*, not about SQL / analytics-tool virtuosity. Pick the tools you have access to; where you do not, sketch the instrumentation on paper.

## Prerequisites

- Read [chapter 04 — Small-N Analytics and Session-Replay Triangulation](../04-small-n-analytics-and-session-replay.md).
- Create a free account on either [PostHog Cloud](https://posthog.com/) or [Mixpanel](https://mixpanel.com/) (both have usable free tiers). PostHog is the recommended default because its session replay and feature flags are in the same SKU.
- Read [PostHog's event-naming conventions](https://posthog.com/docs/data/events) or [Amplitude's event taxonomy guide](https://amplitude.com/blog/event-taxonomy-guide).
- Optional: have access to a **working AI product you have built or helped build** with real user traffic (any volume). If you do not, you will run the exercise on a seeded dataset you construct.

## Problem statement

Pick a specific **AI product surface** — for example, the first-time onboarding flow of an AI meeting-notes tool, the search-to-answer flow of an AI Q&A product, or the generate-regenerate loop of an AI writing tool. Design the instrumentation for that surface and then demonstrate triangulation on a specific finding.

The deliverable is a Markdown write-up that contains:

1. The instrumentation plan (events, properties, session-replay triggers, privacy masking).
2. A seeded or real small-N data snapshot (counts for a one-week window, roughly 20–100 weekly active users).
3. A triangulation of **one apparent funnel drop** against the replay and qualitative evidence.
4. A verdict: **finding** (all three legs agree) or **question** (they disagree) — with the next step for each.

## Requirements

### 1. Instrumentation plan

- **5–10 named events** following a consistent `[Noun]_[Verb]_[Modifier]` or similar convention. Each event has:
  - A name.
  - A one-sentence description of when it fires.
  - 1–3 properties that capture the relevant context (user id, surface id, output length, confidence tier, refusal reason, etc.).
  - A note on whether it is user-triggered or system-triggered.
- **One primary funnel** defined as a sequence of 3–5 of those events (e.g., `signup_completed` → `first_prompt_submitted` → `first_output_accepted`).
- **Two AI-specific events** from chapter 04's list (output acceptance / rejection, time to first value, refusal reaction, confidence click-through) with their property schemas.
- **One cohort definition** that is more useful than "all users" for the current surface (e.g., "users whose first session included a refusal").
- **Session-replay trigger list**: 2–3 trigger events that should flag a session for review (e.g., refusal fired, output regenerated >3 times in a session, user rage-click detected). Note the tool's native name for each ([PostHog session replay triggers](https://posthog.com/docs/session-replay), [FullStory frustration signals](https://help.fullstory.com/hc/en-us/articles/360020828113)).
- **Privacy masking plan**: at least two input fields that must be masked and a one-sentence consent approach for session replay.

### 2. Data snapshot

Produce a single table (Markdown table or screenshot of the analytics tool) showing the funnel over the past 7 days (or a seeded dataset simulating 20–100 weekly actives). Requirements:

- **Counts, not percentages.** Show `N of M at each step`, per chapter 04's small-N discipline.
- A **rolling 4-week comparison** (real or seeded) next to the weekly number so a reader can see whether the week is noisy.

If seeding: construct the dataset so the funnel shows a plausible **~40% drop at one specific step**. Note explicitly that it is seeded.

### 3. The triangulation

For the apparent funnel drop in (2):

- **Quant leg.** What the analytics number is and how confident the small-N signal is (which users, which browser slice, which cohort).
- **Replay leg.** Watch (or construct, if seeded) 3 session replays of users who hit the drop. Summarise what you saw. Attach short clips or timestamps if real; narrate if seeded.
- **Qualitative leg.** Pair the quant and replay against at least one piece of qualitative evidence — an exercise-02 JTBD quote, an exercise-03 usability finding, a support ticket, a hypothetical Dovetail highlight. If none exists in your context, note what evidence *would* corroborate and how you would collect it next week.

### 4. The verdict

A clearly-written one-paragraph verdict:

- **Finding**: all three legs agree. Name the finding, propose the design change, and link it to the next-week design brief slot (per [chapter 06](../06-evidence-to-decision-handoff.md)).
- **Question**: the legs disagree. Name the disagreement specifically. Say what investigation would resolve it. Do *not* propose a design change.

## Starter guidance

- The temptation is to over-instrument. Resist. Five clean events beat fifty messy ones; you can always add events later, but you cannot un-pollute an event taxonomy that started sloppy.
- **Name events as past-tense verbs on the user's action**, not product features. `summary_generated` beats `summary_feature_used`. The user "did" the event; events are not features.
- Build the dataset with **one user who is a visible outlier** — for a founding-stage analytics instinct, you need to see one power user skewing a metric and decide what to do about it. The right answer is usually to exclude them from the aggregate and look at them separately.
- When you watch replays (real or construct them), look specifically for **AI-UX signals**: hovering a confidence pill, editing an output before pasting, regenerating three times in a row, bouncing after a refusal. Those are the behaviours that will keep showing up in [`mod-104`](../../mod-104-ai-specific-ux-patterns/).

## Acceptance criteria

The deliverable is complete when:

- An instrumentation plan is submitted with 5–10 named events, 2 AI-specific events, 1 cohort definition, and 2–3 session-replay triggers, plus a privacy masking plan.
- A data snapshot shows counts (not percentages) over 7 days with a 4-week rolling comparison.
- The funnel contains at least one visible drop that becomes the triangulation subject.
- The triangulation addresses all three legs (quant + replay + qualitative) with concrete artifacts or seeded narrations.
- The verdict is explicitly labelled **finding** or **question** and includes the next step.
- The deliverable can be read by someone who does not know the product and they can tell you (a) what the instrumentation claims to measure, (b) what the apparent problem is, and (c) whether the evidence supports a design change.

## Stretch goals

- Set up the instrumentation **for real** on a side project or a sandbox app. Ship it, generate your own test traffic (ideally with 3–5 real users over a week), and run the triangulation on actual data. The learning value is much higher than the seeded version.
- Build a **Slack notification** that pings when any session-replay trigger fires and includes a direct link to the clip. This is the founding-stage version of an alert system.
- Pair with a classmate who tested the same surface; compare instrumentation plans. Where you chose different event names, discuss why — event taxonomy is a design decision worth debating.
- Write a one-paragraph **anti-finding**: a specific metric you expected to move after a change and that did not. Attribute whether the non-movement is the design's fault, the measurement's fault, or the small-N's noise floor. This is the hardest judgement call in founding-stage analytics.
- Connect the triangulation output to [exercise-05](exercise-05-evidence-to-design-brief-handoff.md) — the finding (or the question) becomes the evidence section of a design brief.
