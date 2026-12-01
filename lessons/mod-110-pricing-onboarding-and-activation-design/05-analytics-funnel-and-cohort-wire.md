# The Analytics Funnel and Cohort Wire — Measuring Activation, Upgrade, and Retention

## Why this chapter

Four chapters of design surface mean nothing if the team cannot tell whether any of it works. **This chapter is the measurement wire** — the funnel events, cohort shapes, feature-flag-aware experiments, and growth-loop instrumentation that make chapters 01–04 learn-able rather than hope-able.

The Founding Designer does not run the growth analytics strategy — that sits with the founders and peer [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL --> ([chapter 06](06-ownership-boundary-with-gtm.md) names the line). The Founding Designer *owns the surface contract*: every button, modal, and state in chapters 01–04 names the event it emits, the cohort it populates, and the flag it is gated behind. Wire the surface right and GTM gets honest numbers; wire it wrong and no analytics tool can rescue the story.

This chapter walks:

- **The three tools founding-stage AI SaaS picks from** — PostHog, Amplitude, Mixpanel — and a one-screen decision framework.
- **Event taxonomy.** How to name events so they survive the first product rewrite; the activation / upgrade / retention / churn event set.
- **The funnel wire.** What a funnel actually is, how to build the three that matter, how to read them without fooling yourself.
- **The cohort wire.** Cohorts as the retention lens; the day-0 cohort; retention curves vs. churn rates.
- **Feature-flag-aware experimentation.** A/B tests that do not lie; the pre-registration habit; the "statistically significant" trap at founding stage.
- **The growth-loop measurement collaboration.** The handoff to GTM; what the designer measures; what the operator measures.
- **AI-specific measurement.** Prompt quality signals, model-cost cohorts, confidence-and-correction surfaces, memory-opt-in rates.

Primary references: [PostHog product analytics documentation](https://posthog.com/docs) <!-- needs-research: confirm PostHog docs URL -->, [Amplitude Developer Center and Behavioral Taxonomy](https://amplitude.com/developers) <!-- needs-research: confirm Amplitude docs URL -->, [Amplitude North Star Playbook](https://amplitude.com/north-star) <!-- needs-research: confirm Amplitude North Star URL -->, [Mixpanel docs](https://developer.mixpanel.com/) <!-- needs-research: confirm Mixpanel docs URL -->, [Segment CDP docs](https://segment.com/docs/) <!-- needs-research: confirm Segment docs URL -->, [RudderStack docs](https://www.rudderstack.com/docs/) <!-- needs-research: confirm RudderStack docs URL -->, [Reforge growth courses](https://www.reforge.com/programs) <!-- needs-research: confirm Reforge programs URL and that a growth course exists at authoring time -->, the retention curve work most legibly captured in Dan Wolchonok's writing at Reforge <!-- needs-research: confirm Dan Wolchonok retention curve posts URL -->, and Ron Kohavi's [*Trustworthy Online Controlled Experiments*](https://experimentguide.com/) (Cambridge, 2020) <!-- needs-research: confirm experimentguide.com URL -->.

## The three tools — a one-screen decision

Any of the three works for a founding-stage team; they diverge on secondary shape.

- **[PostHog](https://posthog.com/)** <!-- needs-research: confirm URL -->. Open-source core, self-hostable, has analytics + feature flags + session replay + A/B testing in one SDK. Generous free tier (1M events/mo as of authoring <!-- needs-research: confirm current PostHog free-tier limits -->). The founding-stage default when the team wants one tool for everything.
- **[Amplitude](https://amplitude.com/)** <!-- needs-research: confirm URL -->. Deeper native analytics, strong cohort tooling, the "North Star Playbook" is the richest publicly-available guide to naming your activation metric. More expensive on scale. Founding-stage free tier tends to be limited; appropriate when the team is analytics-first.
- **[Mixpanel](https://mixpanel.com/)** <!-- needs-research: confirm URL -->. Historical founding-stage default; still solid. Strong funnel UI, retention chart is a reference pattern. Free tier generous for early-stage. Less all-in-one than PostHog; often paired with a separate feature-flag tool ([LaunchDarkly](https://launchdarkly.com/) <!-- needs-research: confirm --> or [Statsig](https://statsig.com/) <!-- needs-research: confirm -->).

A one-screen decision for most founding-stage AI startups:

| If… | Choose |
|---|---|
| Want one SDK for analytics + flags + replay + experiments | **PostHog** |
| Analytics is a first-class part of the product team's weekly cadence | **Amplitude** |
| Already-in-the-stack reasons (team familiarity, enterprise contract) | **Mixpanel** or whichever the team knows |
| Need cross-tool portability from day one | **Segment** or **RudderStack** as the collector, pipe to any of the above |

Pick one and commit. The cost of switching tools at 50k events/day is low; at 50M events/day it's three engineer-months. The **worst** founding-stage choice is "ship Mixpanel for product, GA4 for marketing, PostHog for session replay" — three event taxonomies, three dashboards, three sources of truth.

Below, "the analytics tool" is used generically; the patterns apply across the three.

## Event taxonomy — naming is the whole game

Event names are the *schema* the team is going to read in dashboards for the next two years. Change them cheaply now; change them expensively later. Ship a taxonomy on day one.

### Four rules that save pain

- **`object_verb` structure.** `project_created`, `message_sent`, `subscription_cancelled`. Not `createdProject`, not `New Project`, not `Create Project (success)`. Consistency is readable.
- **Past tense verbs.** Events describe things that happened. `signup_completed` not `complete_signup`. (`clicked`, `viewed`, `submitted` are the common ones.)
- **Lower-case with underscores.** Not CamelCase, not Title Case. Analytics tools mix these; a consistent one scans faster.
- **Properties, not more events.** `message_sent` has a property `message_type ∈ {text, image, voice}`. Do not ship `message_sent_text`, `message_sent_image`, `message_sent_voice` as three different events. You'll regret it when you add `video` in a sprint.

The canonical taxonomies: [Mixpanel's event naming guide](https://developer.mixpanel.com/docs/implementation-best-practices) <!-- needs-research: confirm URL -->, [Amplitude's behavioural taxonomy guide](https://amplitude.com/blog/taxonomy-playbook) <!-- needs-research: confirm Amplitude taxonomy playbook URL -->, [Segment's semantic events](https://segment.com/docs/connections/spec/semantic/) <!-- needs-research: confirm URL -->. Any of them is a starting template.

### Founding-stage event set for pricing / onboarding / activation

The baseline event set the chapters above generate. Shipped on day one; properties expand as the product does.

```
pageview                      { path, referrer, utm_source, utm_medium, utm_campaign }
pricing_viewed                { variant, tier_focused }
pricing_tier_hovered          { tier }
pricing_toggle_cycled         { from, to }   # monthly ↔ annual
pricing_cta_clicked           { tier, cta_label }

signup_started                { method }   # email / google / github
signup_completed              { method, email_verified }
onboarding_step_viewed        { step, step_name }
onboarding_step_completed     { step, step_name, time_on_step_s }
onboarding_abandoned          { last_step }

sample_data_dismissed         { }
first_action_completed        { action_type }
activation_event              { event_type, time_since_signup_s }   # the activation metric

upgrade_prompt_shown          { trigger, surface }
upgrade_prompt_clicked        { trigger, surface, target_tier }
upgrade_prompt_dismissed      { trigger, surface }

usage_limit_warning_shown     { metric, threshold, usage_pct }
usage_limit_reached           { metric }

checkout_started              { tier, interval }
checkout_completed            { tier, interval, amount_usd, currency }
checkout_abandoned            { tier, interval, step }
payment_failed                { reason_code, is_recurring }

subscription_created          { tier, interval, amount_usd, mrr_delta }
subscription_upgraded         { from_tier, to_tier }
subscription_downgraded       { from_tier, to_tier }
subscription_cancel_started   { }
subscription_cancel_reason    { reason }
subscription_cancelled        { tier, cancel_effective_date }
subscription_reactivated      { from_state }
```

That's ~25 events. A founding-stage product can ship the whole set in a week; it becomes the spine of every pricing / onboarding / activation discussion.

### User and account properties — identify well

Events are empty without user context. Set **user properties** on signup and keep them fresh:

- `plan` — current tier (`free`, `pro`, `team`, `enterprise`)
- `signup_source` — utm or referrer when first seen
- `role` — if captured during onboarding
- `activated` — boolean, set to true when the user hits the activation event

Set **group / account properties** if the product is multi-tenant:

- `account_id`, `account_tier`, `account_seat_count`, `account_created_at`, `account_mrr`.

Both are critical for cohort slicing. The analytics tool's `identify()` / `group()` calls — [PostHog](https://posthog.com/docs/product-analytics/identify) <!-- needs-research: confirm PostHog identify docs URL -->, [Amplitude](https://amplitude.com/docs/sdks/analytics-sdks/browser/browser-sdk-2) <!-- needs-research: confirm Amplitude identify docs URL -->, [Mixpanel](https://developer.mixpanel.com/docs/javascript) <!-- needs-research: confirm Mixpanel identify docs URL --> — all have a "set this on first signup, update on change" shape. Ship both from day one.

## The funnel wire

A funnel is an ordered sequence of events applied to a cohort of users. The analytics tool answers "of the users who did step 1, what fraction did step 2, step 3, step N, inside the time window?"

### The three funnels that matter at founding stage

- **The signup funnel.** `pricing_viewed → pricing_cta_clicked → signup_started → signup_completed`. Window: 1 hour (same session). Measures the top-of-funnel; this is where the pricing page and the signup form live.
- **The activation funnel.** `signup_completed → onboarding_step_completed(1) → onboarding_step_completed(2) → first_action_completed → activation_event`. Window: 24 hours (or whatever the activation ceiling is, [chapter 02](02-activation-funnel-first-session.md#the-n-day-ceiling)). Measures the critical first-session surface.
- **The upgrade funnel.** `upgrade_prompt_shown → upgrade_prompt_clicked → checkout_started → checkout_completed → subscription_created`. Window: 7 days (the user might come back to upgrade after thinking). Measures chapters 03 and 04.

Three funnels, not thirty. Each one answers a specific question; each is read weekly; each gets a single named owner (usually the Founding Designer or the one engineer / PM in the loop).

### Reading a funnel honestly

Three common misreadings.

- **Confusing drop-off with abandonment.** A step with 30% drop-off might mean the surface is bad, or it might mean the step is optional and the next step counts the users who skipped it too. Read the drop-off alongside the next-step count, not alone.
- **Ignoring the window.** A 7-day funnel that looks at 2 days of data is lying. The analytics tool must have waited the full window before the number is final.
- **Comparing funnels built on different cohorts.** A "signup funnel for US users" and "signup funnel for all users" can look very different; a comparison that mixes them is noise.

### Building each step with a "why" note

A good practice: alongside the funnel's event list, write one sentence per step on *why that step exists*. When a step shows 50% drop-off and the team doesn't remember why the step is there, the one-sentence note reminds you — and often reveals that the step is a legacy artefact you should cut. Live in the shared doc that holds the taxonomy.

## The cohort wire

Where a funnel is horizontal (step by step), a **cohort retention chart** is vertical (over time). Of the users who signed up on day 0, how many are active on day 1, day 7, day 30, day 90, day 180? The resulting **retention curve** is one of the clearest views of whether the product is actually working.

### The day-0 cohort

A **cohort** is "users who did event X in time window Y". The simplest cohort — "signed up this week" — becomes the first retention line. The analytics tool plots the N-day retention percentage across the following weeks. A healthy curve for consumer / prosumer products **flattens** after 4–8 weeks (the "retention smile"); one that doesn't flatten is leaking users and nothing is being retained.

Stacking cohorts across weeks shows whether the retention curve is improving. Week 1 cohort → Week 2 cohort → Week 3 cohort; each should match or exceed the prior one's curve shape. The first signal that a chapter 02 / 03 / 04 change is working is usually visible here, two to three weeks after the change ships.

### Activated vs. not-activated retention

The single most useful founding-stage cohort split: **users who hit the activation event vs. users who did not**. The two retention curves are almost always dramatically different; the gap is what names the activation metric's power. If they *aren't* different, the activation metric is wrong ([chapter 02](02-activation-funnel-first-session.md#the-activation-metric)) — iterate on which event defines activation.

### Cohort slicing

Beyond day-0, useful slice dimensions:

- **Acquisition source.** Users from `utm_source=hacker-news` vs. `utm_source=twitter` often retain differently; the content of the discussion shapes expectations.
- **Signup method.** Email signup vs. Google OAuth users; OAuth users often retain better because the friction barrier filtered them.
- **Plan at first week.** Free → free, free → paid, free → churn.
- **Feature exposure.** Users who used feature X vs. users who did not.

The Founding Designer does not need to run all these; the point is the slicing is available. The GTM operator uses it weekly.

### Retention chart types

- **N-day retention.** Fraction active on exactly day N (strictest). Good for products with a daily or near-daily use case.
- **Rolling / bounded retention.** Fraction active on day N or later (looser). Good for weekly / monthly use cases.
- **"Unbounded" retention.** Fraction who have done the action *ever since* day 0. Best read of true churn.

Amplitude and Mixpanel both ship all three as toggles; PostHog's retention view has the N-day and rolling. Know which one you are looking at; a casual read of the wrong one is a leading cause of confused founder meetings.

## Feature-flag-aware experimentation

An A/B test is *a change* gated by a flag, with half the users on the old version and half on the new, and the analytics tool comparing the funnel on both.

### The founding-stage use for A/B tests

**Narrow.** At <10k monthly signups, most A/B tests will not reach statistical significance within a reasonable window — the sample size needed to detect a realistic 10–20% lift is in the thousands per arm, and the window to accumulate it is weeks. Running a two-week test with 300 users per arm on a 15% lift question will almost certainly return "inconclusive" and the team will have to decide anyway.

The right founding-stage posture:

- **Use feature flags liberally.** They are the ship/rollback mechanism, not primarily an experiment tool. Every chapter-01-through-04 change ships behind a flag so the team can roll it back without a deploy.
- **Run A/B tests only where the test matters more than the ship date**, and only where the expected lift is big enough to detect with your traffic. Pricing-page copy changes, onboarding-step order changes, signup-form field reduction — fine candidates. Button-colour tests — a waste of time at founding stage.
- **Pre-register the test.** Before the flag ships, write down the hypothesis, the primary metric, the secondary metrics, the stop rules (minimum detectable effect × traffic → window). Avoids post-hoc rationalisation.
- **Don't peek and call it early.** Peeking at a running test and stopping when the number looks good is a well-studied way to ship a false positive. Pre-commit to the window.

Kohavi's book, cited in resources, is the practical treatment of these failure modes.

### The three hats a flag can wear

- **Rollout flag.** Ships the new thing to 100% over a week; roll back if the funnel craters. Default pattern for chapter-01-through-04 changes.
- **Hold-out flag.** Ships to 95%; the 5% holdout stays on old version indefinitely. The gap between the two is the long-run causal effect. Nice to have at Series A; overkill at founding stage.
- **Targeting flag.** Ships to one cohort (enterprise accounts, mobile users, a named beta). Not an experiment; a product decision instrumented as a flag.

The Founding Designer should know which hat a flag is wearing for every surface they ship.

## The growth-loop measurement collaboration

A growth-loop strategy — a named sequence of acquisition → activation → retention → re-acquisition — is [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm --> territory. The Founding Designer collaborates by implementing the surface and instrumentation that makes the loop measurable. The handoff shape:

- **GTM names the loop.** "Trial → Pro → referral → trial" is a loop; "signup → magic link → activation → paid" is a loop. Picking which the business is running is a business decision.
- **GTM names the surfaces in the loop.** Which pages, which emails, which product moments are in the loop; which are not.
- **Design ships the surfaces.** Chapters 01–04.
- **Design wires the events** per the taxonomy above so the loop is measurable.
- **GTM reads the loop metrics weekly.** Loop velocity, loop efficiency, loop leakage.

The Founding Designer does not own "is the growth loop working". The Founding Designer owns "every step the growth loop runs through is a surface we can see, measure, and change".

### The share-and-handoff deliverable

A one-page document that lives alongside the taxonomy. For each surface (pricing page, signup form, onboarding step N, upgrade prompt, checkout page, etc.):

- The surface name.
- The events it emits, with properties.
- The funnel(s) it participates in.
- The flag(s) it's gated behind.
- The design owner and the analytics owner.

Updated on every surface change. Lives in the repo (`docs/analytics/surface-wire.md` or similar). When the GTM operator opens a dashboard and the number is confusing, the first question is "which surface is this?" and this doc is the answer.

## AI-specific measurement

AI products have measurement surfaces generic SaaS does not. Six to wire.

- **Prompt-level events.** `prompt_submitted` with properties for `prompt_length_chars`, `model_tier`, `has_attachment`. `prompt_response_received` with `latency_ms`, `tokens_in`, `tokens_out`, `cost_usd_estimate`. These let cost cohorts emerge later.
- **Quality / feedback events.** `response_thumbs_up`, `response_thumbs_down`, `response_regenerated`, `response_edited_before_use`. The inline feedback events from AI-UX surfaces ([mod-104](../mod-104-ai-specific-ux-patterns/) <!-- needs-research: confirm mod-104 slug -->) become the quality signal.
- **Model-tier cohorts.** Users who mostly use the cheap model vs. the smart model retain and convert differently. Slicing cohorts on model-tier reveals pricing implications.
- **Error and refusal events.** `response_error`, `response_refused`, `response_safety_filtered`. The safety / refusal UX ([mod-104](../mod-104-ai-specific-ux-patterns/)) has conversion implications; if free-tier users see three refusals in their first session, activation plummets.
- **Memory / personalisation opt-in.** `memory_opt_in_shown`, `memory_opt_in_accepted`, `memory_opt_out`. The consent surface from [chapter 02](02-activation-funnel-first-session.md#consent-and-data-use-disclosure) emits these.
- **Agent / tool-call events.** For agent products ([mod-105](../mod-105-agent-interaction-and-tool-calling-ux/) <!-- needs-research: confirm mod-105 slug -->): `tool_call_proposed`, `tool_call_approved`, `tool_call_rejected`, `agent_run_completed`, `agent_run_errored`. Approval rates become a product-quality cohort.

The cost side of some of these is sensitive — do not send dollar amounts to a client-side analytics tool. Cost estimates should be computed server-side and attached to the event there, not in the browser.

## Privacy and the measurement surface

A note the Founding Designer should know even if counsel runs it. Analytics events contain PII under GDPR / CCPA scope; the instrumentation must respect:

- **Consent before loading analytics** in jurisdictions that require it (most EU, increasingly US state regimes). PostHog, Amplitude, and Mixpanel all ship consent-aware SDK modes; configure them.
- **IP anonymisation** on by default.
- **User-deletion handling.** When a user exercises a right-to-delete under GDPR, the analytics-tool user record is deleted too. Each tool has an API; the backend task runs on `user_deleted`.
- **No prompt content in event properties.** `prompt_submitted` carries metadata (length, model) not the prompt text. Prompt text is covered by the DPA, not the analytics event stream.

Peer coordination surface with [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) <!-- needs-research: confirm peer repo URL -->.

## Summary

- **Pick one tool — PostHog, Amplitude, or Mixpanel — and commit.** PostHog for all-in-one, Amplitude for analytics-first, Mixpanel for familiarity. Don't ship three overlapping stacks.
- **The event taxonomy is the schema the team reads for the next two years.** `object_verb`, past tense, lowercase, properties-not-events. Ship the ~25-event baseline on day one.
- **Identify users and groups properly** — plan, source, role, activation status on the user; tier, seat count, MRR on the account.
- **Three funnels matter at founding stage**: signup, activation, upgrade. Each with a named owner, a defined window, a "why" note per step.
- **Cohort retention is the vertical lens.** Day-0 cohorts, activated-vs-not split, slicing by source and plan. Retention smile flattens; if not, the leak is upstream.
- **A/B tests are narrow at founding stage.** Feature flags are the ship / rollback mechanism; experiments run only where the expected lift is big enough to detect with the traffic and the test matters more than the ship date. Pre-register, don't peek.
- **The growth-loop strategy sits with GTM**; the Founding Designer owns the instrumented surface and the shared surface-wire deliverable.
- **AI-specific measurement** adds prompt-level, quality-feedback, model-tier, refusal, memory, and agent events; be careful with cost and prompt-content PII.

[Chapter 06](06-ownership-boundary-with-gtm.md) picks up the ownership line — what the Founding Designer defers up to the founders and across to GTM, and what stays on this role's desk.
