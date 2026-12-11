# Small-N Analytics and Session-Replay Triangulation

## Why this chapter

At founding stage, analytics tooling lies to you. You install PostHog, define a funnel, look at it on a Tuesday, and see "activation is 42%". You change the onboarding, look again on Friday, and it is 38%. You revert, look again on Monday, and it is 47%. None of those numbers mean what a mature-product instinct would tell you they mean, because the N is too small for any single metric to have resolved out of the noise. A 20-user week in which two users had a bad day moves your "activation funnel" by ten points.

The failure mode is not that analytics is useless at small N — it is that *analytics-alone* is misleading at small N. The response is to **triangulate**: pair every analytics signal with (a) the user's actual behaviour as captured in session replay and (b) the qualitative evidence from your usability and discovery work (chapters 01–03). When the three agree, you have a finding; when they disagree, you have a question. This chapter teaches that triangulation discipline and the specific role each tool plays.

## What "small N" actually means for an AI startup

Rough thresholds the practice literature uses (loose, not universal — the exact cutoffs depend on effect size, but the shape is consistent):

- **< ~50 weekly active users:** every individual user is visible in the data. A single power user can be 20% of total "session time". A funnel percentage is a toy. The right primary signal is *qualitative, with analytics as a second-check*.
- **~50–500 weekly active users:** funnels are directionally useful but any single-week comparison is noisy. Rolling 4-week averages and *behavioural cohorts* ("users who did X in their first session") beat raw counts. Session replay is still essential.
- **500+ weekly active users:** funnels and A/B tests start to be statistically meaningful; cohort retention curves are stable. This is where standard product-analytics practice (as taught in [Mixpanel's Product Analytics Certification](https://mixpanel.com/learn/certifications/), [Amplitude Academy](https://academy.amplitude.com/), [PostHog's product-analytics tutorials](https://posthog.com/tutorials/product-analytics)) becomes the primary reading, and this chapter's "small-N" advice stops applying.

Most pre-seed and seed AI startups sit in the first band for the first 6–18 months and in the second for the following 6–12 months. Design your analytics discipline for those two bands, not for the mature-product third band. When you cross into the third, the practice flips: you can trust the funnel, and the qualitative work reverses from primary to secondary.

## The four-tool stack and what each is for

### PostHog / Amplitude / Mixpanel — product analytics

The three are substitutable in the feature set that matters at founding scale. Pick one and commit; running two is a time sink nobody will pay you to do. Rough default:

- **[PostHog](https://posthog.com/docs)** — open-source, self-hostable, has first-party session replay and feature flags in the same SKU. The founding-stage default for cost reasons and because the session-replay-plus-funnel integration reduces the number of SaaS tabs.
- **[Amplitude](https://amplitude.com/docs)** — the deepest analysis UX, best "Pathfinder" / funnel exploration. Pay-per-event pricing at scale.
- **[Mixpanel](https://docs.mixpanel.com/)** — strong at retention cohorts and user-level profiles. Historically strong Slack / notification integrations.

At founding stage you are using any of these for:

- **Event tracking.** Which events users perform, in what sequence. Keep an [explicit event-naming convention](https://posthog.com/docs/data/events) — `[Noun]_[Verb]_[Modifier]` (e.g., `summary_generated_from_meeting`). A sloppy event taxonomy in month one is a research debt you pay for every month after.
- **Funnel analysis.** Sequential conversion from step A to step B to step C. Useful for activation, onboarding, specific feature adoption.
- **Retention / cohort analysis.** Did users from week 3 come back in week 4, week 5, week 8? The retention curve shape is the most load-bearing single analytics artifact at founding stage.
- **Feature-flag-gated instrumentation.** Ship a change behind a flag, instrument both arms, compare — but see the small-N caveat below.

The founding-stage mistake is to install the tool, enable autocapture, and treat whatever shows up as the dataset. Autocapture is useful for session replay; it is noise for event analysis. **Define the five to ten events that matter, instrument them deliberately, and ignore the rest.**

### FullStory — session replay

[FullStory](https://www.fullstory.com/) (and PostHog's built-in session replay, and alternatives like [Hotjar](https://www.hotjar.com/) and [LogRocket](https://logrocket.com/)) records actual user sessions — rage clicks, dead clicks, time on element, error events — and lets you watch them. At founding scale this is the single most undervalued research tool, because it is the only way to see how your five live users actually use the thing without bringing them into a Lookback session.

What session replay is good at:

- Watching a user hit the exact funnel step your analytics says is dropping, and *seeing why* they dropped.
- Catching bugs that are invisible to analytics ("the save button is covered by the chat widget on 1366-wide screens").
- Noticing confused behaviour on AI-specific surfaces — the user hovers the confidence pill for three seconds then clicks away, the user edits the AI output before pasting, the user re-generates three times in a row.
- Building up a **replay library** — a small Dovetail collection of five to ten canonical session replays per feature that the team references, like code review comments.

What session replay is not good at:

- Statistical claims. Watching three sessions does not tell you what the population does.
- Private-input flows (always mask PII — see the privacy section below).
- Replacing usability tests. The participant did not know they were being observed; they were not thinking aloud; you cannot ask them what they were trying to do. The replay is a *clue*, the test is a *measurement*.

### The research repository — Dovetail

[Dovetail](https://dovetail.com/) is where the triangulated evidence lives. The replay clip, the funnel screenshot, the interview quote, the usability session recording — all linked and tagged against the same opportunity on the OST from chapter 01. More on Dovetail-specifically in [chapter 05](05-research-tool-stack.md); here, the point is that your analytics and your replay work are only useful if they get *written down* somewhere the team reads.

## The triangulation discipline

For any decision that would otherwise be made on analytics alone, require all three legs before you ship:

1. **Quantitative signal.** From PostHog / Amplitude / Mixpanel — funnel number, retention curve, feature-adoption rate, specific event count.
2. **Behavioural corroboration.** From FullStory / replay — can you *watch* at least three users exhibiting the behaviour the quant says is happening?
3. **Qualitative frame.** From a JTBD interview, a usability test, or a customer-support conversation — do you have at least one user *saying in words* something that matches the quant and the replay?

When all three agree, you have a *finding*. When they disagree, you have a *question*, and the question goes on the OST under an opportunity (not into a design brief).

Example: the funnel shows a 40% drop at the "connect calendar" step. Session replay shows three of five users clicking a non-button element that *looks* like a button, and then leaving. One user in last week's usability test said "I couldn't tell what to click." That is a finding. Design response: the non-button either becomes a button or stops looking like one.

Counter-example: the funnel shows a 40% drop at the same step. Session replay shows nothing unusual. No user has mentioned the step in any session. That is a question, not a finding — maybe the funnel definition is wrong, maybe the event is missing on one browser, maybe the drop is a side-effect of a background process. Do not redesign; investigate.

## Small-N analytics instincts — three specific habits

### 1. Numerators, not percentages

A funnel step that shows "42%" when five users entered and two completed is dishonest; it looks like a precise measurement. Write "2 of 5" instead. Percentages are appropriate when the denominator is large enough that the *next user* would not visibly move it; below that, show the counts.

This is not a cosmetic change — it is how you resist the instinct to over-interpret small differences. "2 of 5 completed last week, 3 of 5 this week" is what the data says. "Completion rose from 40% to 60%, a 50% relative improvement" is what the same data looks like when you let percentages do the talking, and it leads to shipping decisions the data does not support.

### 2. Rolling 4-week views, not weekly comparisons

A single-week number is almost always too noisy to compare against another single-week number. Instead, roll it across the last four weeks and compare rolling-to-rolling. [Amplitude](https://amplitude.com/docs) and [Mixpanel](https://docs.mixpanel.com/) both support this natively; [PostHog](https://posthog.com/docs) does via the "last N days" filter. If the rolling view does not move, the weekly jump was noise.

### 3. The one metric per week

Pick one metric for the week that the whole founding team watches. Not a dashboard of thirty — one. The default at founding stage is almost always **activation** (did a new user hit the first-session success state) or **weekly retention of the prior-week cohort** (did last week's new users come back). Everything else is context.

This is the same discipline the [Linear Method](https://linear.app/method)'s "momentum over process" section argues for in general terms. It also matches [Lenny Rachitsky's extensive writing on startup metrics](https://www.lennysnewsletter.com/) — one number the team actually looks at beats ten nobody checks.

## AI-specific analytics you actually need

Standard product-analytics education assumes a deterministic product. An AI product has a handful of additional measurements worth instrumenting in week one; they do not exist by default and the tools do not know to ask for them.

- **Output acceptance / rejection.** For every AI output, did the user accept it unchanged, edit it, or reject / regenerate? This is the most important single AI-specific metric. Instrument it as an event with the edit distance or the regenerate count.
- **Time to first value.** Time from the user's first authenticated action to the first AI output they *accepted*. For an onboarding flow, this is the activation metric.
- **Refusal frequency and user reaction.** How often does the model refuse? When it refuses, does the user retry, rephrase, or leave? Refusal is a feature, not a bug — but if 20% of users bounce after a refusal, the refusal UX is the problem, not the refusal itself.
- **Session-replay triggers for AI-specific events.** Configure FullStory / PostHog to flag sessions that contain a model error, a refusal, or a user regeneration — these are the sessions worth watching, not a random sample.
- **Confidence-threshold click-through.** When your UI shows a low-confidence indicator or a citation, do users actually interact with it? This is the signal that your AI-UX investment (see [`mod-104`](../mod-104-ai-specific-ux-patterns/)) is paying off or not.

## Privacy caveats you cannot defer

Session replay and detailed event logging intersect with real user-privacy obligations. The two load-bearing rules at founding stage:

- **Mask sensitive input.** By default, session-replay tools [mask inputs](https://www.fullstory.com/blog/privacy-first-session-replay/) ([PostHog masking docs](https://posthog.com/docs/session-replay/privacy), [FullStory privacy](https://help.fullstory.com/hc/en-us/articles/360020828113)); turn masking **on** for anything that could contain personal data, trade secrets, or AI inputs that reflect confidential customer context. Masking is on by default in most tools; verify it is on for your text areas and chat inputs.
- **Honour consent.** If you are operating in a region covered by GDPR / CCPA, session-replay recording usually requires explicit user consent (not implied). This is a product question with a legal answer; the consent flow itself defers to [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) at the backend and to [`mod-109`](../mod-109-accessibility-and-inclusive-design/) at the UX.

The founding-stage mistake is to install the tool, assume defaults, and discover six months in that you have been recording customer-confidential PDFs in plaintext. Set masking in week one.

## Three anti-patterns

### 1. The dashboard nobody looks at

You spend a day building a dashboard with twelve tiles. Everyone says it is great. Nobody opens it again. If the team is not opening the dashboard every Monday, the dashboard is shelfware and the metrics are not actually guiding decisions. Default to one metric in a Slack notification, not twelve tiles in a Looker board.

### 2. A/B testing at small N

With 40 weekly active users, an A/B test on a UI change has approximately no statistical power. You will get a "winner" that is 90% noise. [Evan Miller's A/B testing calculators](https://www.evanmiller.org/ab-testing/) and the [Netflix experimentation literature](https://netflixtechblog.com/tagged/experimentation) are useful references for when A/B testing *is* appropriate — mostly when N is in the thousands, not the tens. Below that, ship the change for everyone, instrument it, triangulate with replay and qualitative; do not pretend to run experiments you cannot power.

### 3. "The user did X" from a single replay

You watch one session. You tell the team "users are doing X." No. *A* user did X; that is a hypothesis, not a finding. Session replay evidence is strongest when you find the *same* behaviour in multiple replays, and strongest-still when the quant and the qualitative agree. One replay is a prompt to look for more replays, not a conclusion.

## Summary

- At small N, analytics alone is misleading. The response is to **triangulate**: PostHog / Amplitude / Mixpanel (quant) + FullStory or PostHog replay (behaviour) + JTBD / usability (qualitative). All three agree = finding; disagreement = question.
- Pick **one** product-analytics tool; instrument **5–10 named events**, not autocapture; show **counts, not percentages** below ~50 weekly actives; roll weekly comparisons into **4-week averages**; pick **one** metric the whole team watches.
- Instrument the AI-specific events analytics tools do not know about: output acceptance, time-to-first-value, refusal reactions, confidence click-through.
- Mask PII in replay, honour consent, defer backend consent to [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning).
- Do not run A/B tests at small N; do not conclude from single replays.

[Chapter 05](05-research-tool-stack.md) steps back from "what is the evidence" to "what tool do I reach for" — the research-tool stack of Dovetail, User Interviews, Maze, and Lookback, and which question each one answers.
