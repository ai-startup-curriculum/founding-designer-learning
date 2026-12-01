# exercise-05: Analytics Funnel and Cohort Wire

**Estimated effort:** 3 hours

## Objective

Ship the analytics wire that makes exercises 01–04 measurable — the event taxonomy, the three primary funnels (signup / activation / upgrade), the retention cohorts, a feature-flag scaffold, and the surface-wire doc that bridges the Founding Designer and the GTM operator. Grounded in [chapter 05](../05-analytics-funnel-and-cohort-wire.md).

This exercise is **the measurement contract, not a growth-strategy exercise.** The Founding Designer's job here is the wiring; the growth-loop decisions sit with [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL --> and the founders ([chapter 06](../06-ownership-boundary-with-gtm.md)).

## Prerequisites

- Read [chapter 05 — The Analytics Funnel and Cohort Wire](../05-analytics-funnel-and-cohort-wire.md).
- Exercises 01–04 complete (the surfaces the wiring instruments).
- An analytics tool account — [PostHog](https://posthog.com/) <!-- needs-research: confirm URL -->, [Amplitude](https://amplitude.com/) <!-- needs-research: confirm URL -->, or [Mixpanel](https://mixpanel.com/) <!-- needs-research: confirm URL --> — free tier is enough.
- Access to the product repo so the event-emission lines can be added. If the product does not yet exist, use [v0](https://v0.dev/) <!-- needs-research: confirm --> or [Figma Make](https://www.figma.com/make/) <!-- needs-research: confirm --> to generate a minimal next-14-app with the four pages (pricing, signup, dashboard, upgrade modal) and instrument that.
- Sample traffic — a seed script, a Playwright flow, or 5 real friends-and-family signups to produce a few hundred events.

## Problem statement

The founder asks in Wednesday's funnel review: *"Where is the funnel leaking?"* The current answer is "we don't know" because the events aren't wired, the activation metric isn't named in code, and there is no shared source of truth for "which surface emits which event".

Your assignment: **ship the event taxonomy, instrument the surfaces, build the three funnels and the retention cohort in the analytics tool, and write the surface-wire doc that lets any teammate answer the founder's question without pinging you.**

## Requirements

### Part 1 — pick the tool, document the choice (~15 min)

A short memo (200–300 words):

- Which tool — PostHog / Amplitude / Mixpanel — and why.
- The decision matrix from chapter 05 applied to your product (one-tool-for-everything vs. analytics-first vs. known-already).
- The things the chosen tool does *not* do well; what you accept giving up.
- Whether to put [Segment](https://segment.com/) <!-- needs-research: confirm URL --> or [RudderStack](https://www.rudderstack.com/) <!-- needs-research: confirm URL --> in front as a collector. Default is no at founding stage; justify if yes.

### Part 2 — ship the event taxonomy (~45 min)

A durable document at `docs/analytics/event-taxonomy.md` (or equivalent) in the product repo, covering:

- The four naming rules (`object_verb`, past-tense, lowercase, properties-not-events).
- The ~25-event founding-stage set from chapter 05, adapted to your product. Each event:
  - Name (`object_verb`).
  - One-sentence description.
  - Property list with types (`tier: string`, `time_on_step_s: number`, `method: 'email' | 'google' | 'github'`).
  - Which surface(s) emit it (pointer into exercises 01–04).
  - Which funnel(s) it participates in.
- **User properties** set via `identify()` — `plan`, `signup_source`, `role`, `activated`, `last_seen_at`.
- **Group / account properties** via `group()` — `account_id`, `account_tier`, `account_seat_count`, `account_created_at`, `account_mrr`.
- **AI-specific events** (minimum three of the six from chapter 05): `prompt_submitted`, `response_received`, `response_thumbs_up`, `response_thumbs_down`, `response_regenerated`, `memory_opt_in_accepted`, `tool_call_approved`, etc.

The taxonomy is a living doc; version it (`v0.1 — 2026-12`), and set a review cadence.

### Part 3 — instrument the surfaces (~45 min)

In the product (or the generated stand-in), add the event-emission calls to the surfaces from exercises 01–04. Minimum ten emission sites:

- `pricing_viewed`, `pricing_cta_clicked` on the pricing page.
- `signup_completed` on the signup form.
- `onboarding_step_viewed`, `onboarding_step_completed` on the onboarding surfaces.
- `first_action_completed`, `activation_event` on the first-action surface.
- `upgrade_prompt_shown`, `upgrade_prompt_clicked` on the contextual upsell.
- `checkout_started`, `checkout_completed` on the checkout surfaces (fire `checkout_completed` from the Stripe webhook listener, not the success-page redirect — flag this in the taxonomy).

Each call sends:

```js
analytics.track('event_name', {
  property: value,
  // ...
});
```

Properties are camelCase or snake_case per your tool's convention; names are consistent.

**Critical**: do not send cost / amount values from the client — pass them server-side via the webhook. Flag the two or three cost-bearing events in the code with a comment.

### Part 4 — build the three funnels (~30 min)

In the analytics tool UI, build the three funnels from chapter 05 as saved views:

- **Signup funnel.** `pricing_viewed → pricing_cta_clicked → signup_started → signup_completed`. Window: 1 hour. Owner: named.
- **Activation funnel.** `signup_completed → onboarding_step_completed(step=1) → onboarding_step_completed(step=2) → first_action_completed → activation_event`. Window: 24 hours (or whichever ceiling you picked in exercise 02). Owner: named.
- **Upgrade funnel.** `upgrade_prompt_shown → upgrade_prompt_clicked → checkout_started → checkout_completed → subscription_created`. Window: 7 days. Owner: named.

For each funnel:

- A "why this step exists" note per step (saved as a description or a sibling doc).
- An initial expected conversion rate per step based on chapter 02 / 03 benchmarks (acknowledge these are hypotheses at founding stage).
- A screenshot of the funnel view with sample data.

### Part 5 — build the retention cohort (~20 min)

Build one retention view that splits users by activation:

- **Activated-vs-not retention curve.** Day-0 cohort of signups in a given week; retention measured at day 1, 3, 7, 14, 30. Split by whether the user hit the `activation_event`.
- One or two slicing variants: by signup method (email vs. OAuth) or by acquisition source (if UTMs available).
- Screenshot + a 150-word read of the result. If the activated-vs-not curves are indistinguishable, note that your activation metric is probably wrong ([chapter 02](../02-activation-funnel-first-session.md#the-activation-metric)) and write the next iteration.

### Part 6 — the feature-flag scaffold (~15 min)

Set up two feature flags in the analytics tool (PostHog has this built in; Amplitude and Mixpanel pair with LaunchDarkly / Statsig):

- **A rollout flag** gating a surface change from exercise 01, 02, or 03 (e.g., `pricing_page_v2`). 100% rollout with a kill-switch for rollback.
- **A targeting flag** for one surface (e.g., `show_enterprise_banner`, targeted at accounts with `account_tier = enterprise_prospect`).

Document each flag:

- Name, purpose, which hat it wears (rollout / targeting / hold-out), kill criteria, review date.

### Part 7 — the surface-wire doc (~20 min)

The deliverable that ties exercises 01–05 together and serves the GTM collaboration contract from [chapter 06](../06-ownership-boundary-with-gtm.md#the-gtm-collaboration-contract). A markdown doc at `docs/analytics/surface-wire.md` with one row per surface:

| Surface | Path / component | Events emitted | Funnel(s) | Flag(s) | Design owner | Analytics owner |
|---|---|---|---|---|---|---|

Minimum rows: pricing page, signup form, onboarding step 1, onboarding step 2, first-action surface, contextual upsell (each trigger), usage meter (50/80/100%), cancel flow entry, checkout confirmation, billing settings page, failed-payment banner.

The doc is updated on every surface change; it's the contract the Founding Designer × GTM weekly sync runs against.

### Part 8 — privacy pass (~10 min)

A short paragraph noting:

- Whether analytics loads before or after consent in the target jurisdictions.
- IP anonymisation on.
- User-deletion handler on the `user_deleted` event (API calls to the analytics tool).
- The rule that prompt text is never sent as an event property — only metadata (length, model, latency).

Flag counsel review if unsure. Coordinate with [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) <!-- needs-research: confirm peer repo URL --> if the team has one.

## Starter guidance

- **Taxonomy first, code second.** A naming decision made in code without a doc becomes the schema; change it later and you pay in rewriting. Write the doc first; code reads from it.
- **Resist the urge to send every event.** 25 events that matter beats 200 events that don't. The analytics bill scales with volume; so does the "which event is the right one" paralysis.
- **The server-side cost rule is non-negotiable.** Client-side `amount_usd` is forgeable; webhook-emitted `amount_usd` is the truth.
- **Pre-register experiments.** Writing the hypothesis + stop rules before the flag ships is the single easiest way to avoid lying to the team later.
- **The retention curve lies most on week 1.** The day-0 cohort is small; the day-7 bump feels bigger than it is. Wait three weeks before reading curves as signal.
- **Peeking at a running test is the classic founding-stage mistake.** Set the window up front; stop looking.
- **If the funnels disagree with intuition, trust the funnels.** Founder "this must be where it's broken" + data "actually it's broken here" = the data wins and the design shifts.
- **The surface-wire doc is the handoff artefact.** Future teammates read it. Write it so.

## Acceptance criteria

The exercise is complete when:

- The tool-choice memo is written (200–300 words) and the tool is set up with a working SDK in the product (or its stand-in).
- The event taxonomy doc exists at `docs/analytics/event-taxonomy.md` with the ~25-event founding-stage set adapted to your product, properties typed, user and group properties specified.
- Ten or more event-emission sites instrumented in the product with code; the three cost-bearing events are server-side-stamped and flagged.
- Three funnels built in the tool with "why this step exists" notes per step, expected conversion rates as hypotheses, and screenshots.
- One retention view — activated-vs-not — built with a 150-word read of the first result.
- Two feature flags scaffolded (one rollout, one targeting) with documentation of hat, kill criteria, review date.
- The surface-wire doc at `docs/analytics/surface-wire.md` with ≥ 12 rows covering the surfaces from exercises 01–04.
- The privacy paragraph covers consent, IP anonymisation, deletion, prompt-text exclusion.
- All deliverables cross-reference exercises 01–04 (pricing surfaces, onboarding surfaces, upgrade surfaces, checkout surfaces are all represented).

## Stretch goals

- **Pre-register three A/B tests** per the chapter 05 pattern — pricing-page copy, onboarding-step order, upgrade-prompt copy. For each: hypothesis, primary metric, secondary metrics, minimum detectable effect, expected window given your traffic, stop rules. Note which (if any) actually clear the traffic bar to be worth running.
- **A weekly funnel digest** — a scheduled view / email / Slack message that shows the three funnels' conversion rates week-over-week. Chapter 06 names this as the "funnel weekly" artefact GTM owns; design the template.
- **A reverse-ETL pipeline** from the analytics tool to the product DB — the `account_tier` and `activated` properties flowing back so in-product personalisation (contextual upsell targeting) can use them. Research-only; write the architecture sketch.
- **AI-specific cohorts.** Design two additional cohorts per [chapter 05](../05-analytics-funnel-and-cohort-wire.md#ai-specific-measurement): "users who mostly use the cheap model" vs. "users who mostly use the smart model"; "users who got ≥ 3 refusals in week 1" vs. "users who got 0". Hypotheses and expected retention differences.
- **A session-replay hookup.** If using PostHog, wire session replay to the activation and cancel-flow surfaces. Three replays watched → three notes on what you learned.
- **A one-page funnel-diagnosis protocol** — the runbook for "the funnel moved; what do we do?" Three steps: isolate the step, check for same-day deploys, check for cohort shift. GTM-owned once a hire lands; designer-owned pre-hire.
- **A "what we won't track" list.** The 5–10 events that it would be easy to add and would add noise. Explicit choice; signed by designer and GTM.
