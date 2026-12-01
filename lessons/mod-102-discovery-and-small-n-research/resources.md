# Resources — mod-102: Founding-Stage Discovery and Small-N Research

Curated reading and tooling for the six chapters of this module. Everything linked here is either a primary / authoritative source or the vendor documentation for a tool the chapter names. Use the groupings to find the right reference for the chapter you are working through. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — Continuous Discovery at Founding-Team Scale

Core references for continuous-discovery practice:

- Teresa Torres — [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/). The canonical source; the three-legged practice (weekly touchpoints + OST + assumption testing) is directly from this book.
- [Product Talk blog](https://www.producttalk.org/blog/) — Torres's ongoing writing, including specific posts on opportunity solution trees, assumption testing, and pre-trio adaptations.
- Marty Cagan — [*Inspired: How to Create Tech Products Customers Love*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and the [SVPG articles archive](https://www.svpg.com/articles/). The product-trio frame and the four-risk framework (desirability, viability, feasibility, usability) that chapter 01 extends with ethics / safety for AI.
- Marty Cagan — [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/). The organisational-shape companion to *Inspired*.
- [Eric Ries — *The Lean Startup*](http://theleanstartup.com/). The underlying "search not plan" frame for pre-PMF product work.
- Paul Graham — [Do Things That Don't Scale](https://paulgraham.com/ds.html). Referenced for the direct-customer-contact force and the hand-crafted first-user cadence.
- [18F Methods](https://methods.18f.gov/). A free catalog of lightweight discovery methods with clear write-ups; the methods that fit a single-operator cadence are especially useful.
- Peer curriculum: [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum). Where growth-loop and lifecycle research defer to.

## Chapter 02 — Jobs-to-be-Done for AI Products

JTBD canonical sources:

- Clayton Christensen, Taddy Hall, Karen Dillon, David Duncan — [*Competing Against Luck*](https://www.christenseninstitute.org/books/competing-against-luck/). The canonical JTBD-via-the-milkshake-study source.
- [Jobs-to-be-Done community](https://jobs-to-be-done.com/). An ongoing community site collecting JTBD case studies and interview examples.
- Alan Klement — [*When Coffee and Kale Compete*](https://www.whencoffeeandkalecompete.com/). The "jobs as progress" formulation that most JTBD interview guides derive from.
- Tony Ulwick — [Outcome-Driven Innovation](https://strategyn.com/outcome-driven-innovation-process/) and [*Jobs to be Done: Theory to Practice*](https://strategyn.com/jobs-to-be-done-theory-to-practice/). The outcome-mapping framework (minimise / maximise / reach) the chapter uses.
- Bob Moesta — [Rewired Group](https://www.rewiredgroup.com/). The "switch interview" methodology the chapter's four-phase structure derives from.
- Rob Fitzpatrick — [*The Mom Test*](https://www.momtestbook.com/). Short, practical book on keeping interviews honest and not pitching; essential reading.

AI-specific UX research for the jobs that only AI products create:

- [Nielsen Norman Group — AI Machine Learning topic](https://www.nngroup.com/topic/ai-machine-learning/). The applied-UX research on AI products, including trust and verification.
- [Google People + AI Guidebook (PAIR)](https://pair.withgoogle.com/guidebook). The most useful single AI-UX reference, covered more deeply in [`mod-104`](../mod-104-ai-specific-ux-patterns/).
- [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/). Human-AI interaction guidelines, also picked up in [`mod-104`](../mod-104-ai-specific-ux-patterns/).

## Chapter 03 — Five-User Usability Tests on Lo-Fi and Hi-Fi Prototypes

Core usability-testing references:

- Jakob Nielsen — [Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/). The original NN/g article the five-user heuristic comes from.
- Jakob Nielsen — [Severity Ratings for Usability Problems](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/). The four-level severity scale the chapter's scoring rubric uses.
- NN/g — [Task Success as an Indicator of Usability](https://www.nngroup.com/articles/task-success-indicator-of-usability/). The practical scoring guidance behind the rubric.
- Steve Krug — [*Rocket Surgery Made Easy*](https://sensible.com/rocket-surgery-made-easy/). The lightweight-usability-testing book; practical scripts and task-writing examples.
- Tom Tullis & Bill Albert — [*Measuring the User Experience*](https://www.oreilly.com/library/view/measuring-the-user/9780128023082/). The deeper treatment of usability metrics and small-N measurement.
- [Figma — Prototype with advanced interactions](https://help.figma.com/hc/en-us/articles/360040328193-Prototype-with-advanced-interactions). Figma's prototype-mode docs — the chapter's lo-fi default.
- [OBS Studio](https://obsproject.com/). Free session-recording for in-person or self-run sessions.

## Chapter 04 — Small-N Analytics and Session-Replay Triangulation

Analytics-tool documentation:

- [PostHog Docs](https://posthog.com/docs). Full product-analytics documentation; the recommended founding-stage default because of integrated session replay + feature flags.
- [PostHog — Product Analytics tutorials](https://posthog.com/tutorials/product-analytics). Short walkthroughs for funnels, cohorts, and retention.
- [PostHog — Session Replay](https://posthog.com/docs/session-replay) and [privacy / masking](https://posthog.com/docs/session-replay/privacy). The tool-specific replay and masking guidance.
- [Amplitude Docs](https://amplitude.com/docs) and [Amplitude Academy](https://academy.amplitude.com/). Deep funnel / behavioural analysis.
- [Amplitude — Event Taxonomy Guide](https://amplitude.com/blog/event-taxonomy-guide). Load-bearing for the chapter's "name events deliberately" discipline.
- [Mixpanel Docs](https://docs.mixpanel.com/) and [Mixpanel Product Analytics Certification](https://mixpanel.com/learn/certifications/). Retention and cohort analysis.
- [FullStory Docs](https://help.fullstory.com/hc/en-us/articles/360020828113). Session replay reference, including frustration signals.
- [Hotjar](https://www.hotjar.com/) and [LogRocket](https://logrocket.com/). Alternative session-replay vendors.

Statistical-literacy and A/B-testing references (for the "don't A/B test at small N" argument):

- [Evan Miller's A/B testing calculators](https://www.evanmiller.org/ab-testing/). Minimum-sample-size reasoning.
- [Netflix Technology Blog — experimentation tag](https://netflixtechblog.com/tagged/experimentation). What mature experimentation looks like; the gap is the point.

Metrics-at-startup references:

- Lenny Rachitsky — [Lenny's Newsletter](https://www.lennysnewsletter.com/). The one-metric-per-week discipline is a frequent theme.

## Chapter 05 — The Research-Tool Stack

Primary vendors (roles stable; vendors are substitutable):

- **Repository** — [Dovetail](https://dovetail.com/) ([pricing](https://dovetail.com/pricing)). Substitutes: [Condens](https://condens.io/), [EnjoyHQ](https://getenjoyhq.com/), a well-structured [Notion](https://www.notion.so/) database.
- **Recruitment** — [User Interviews](https://www.userinterviews.com/) ([pricing](https://www.userinterviews.com/pricing), [incentive benchmarks](https://www.userinterviews.com/blog/how-much-should-you-pay-research-participants)). Substitutes: [Respondent](https://www.respondent.io/), [UserTesting](https://www.usertesting.com/).
- **Unmoderated tests** — [Maze](https://maze.co/) ([pricing](https://maze.co/pricing)). Substitutes: [Useberry](https://www.useberry.com/), [Lyssna](https://www.lyssna.com/) (formerly UsabilityHub), [UserTesting](https://www.usertesting.com/).
- **Moderated remote sessions** — [Lookback](https://www.lookback.com/) ([pricing](https://www.lookback.com/pricing)). Substitutes: [UserTesting Live](https://www.usertesting.com/), Zoom or Google Meet with recording.

Ad-hoc survey tools (named as "don't use the repository for this"):

- [Typeform](https://www.typeform.com/).
- [Tally](https://tally.so/).

Sideways deferral for pricing / channels:

- [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum).

## Chapter 06 — From Evidence to Decision

Discovery-to-decision references:

- Marty Cagan — [*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/). The roadmap-as-bets framing.
- Teresa Torres — [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/). Explicit kill-criteria discipline.
- Shreyas Doshi — [Deliberate](https://www.deliberate.dev/). Decision-making writing specifically useful for the kill-note discipline and for the "prioritisation framework misuse" discussion.
- Julie Zhuo — [design leadership archive on First Round Review](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/). The leadership mechanics of writing decisions down.
- Shishir Mehrotra — [The Rituals Every Leader Needs to Adopt for Hypergrowth](https://review.firstround.com/the-rituals-every-leader-needs-to-adopt-for-hypergrowth-from-coda-ceo-shishir-mehrotra/). Ritual-as-cadence framing that the design-brief / roadmap-bet cadence inherits from.
- [The Linear Method](https://linear.app/method). "One concept per cycle" and "momentum over process" — directly informs the weekly design-brief shape.
- [Stripe Press — *Working in Public*](https://press.stripe.com/working-in-public). Writing-forward operations lens; design briefs and kill notes live in writing or they do not exist.

Peer curriculum for the handoff when a PM is hired:

- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning). The level-25 AI Workforce peer; the PRD and roadmap practices this role eventually transfers out to.

## Supplementary — background reading beyond this module

Not required for chapters 01–06 but the natural next readings:

- [Nielsen Norman Group — UX Research topic](https://www.nngroup.com/topic/user-research/). Broad UX research methodology — useful if your research background is lighter than the module assumes.
- Erika Hall — [*Just Enough Research*](https://abookapart.com/products/just-enough-research). Compressed, practical research-method book aligned with founding-stage constraints.
- [EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/). Transparency obligations that start to touch discovery notes when you store user-provided AI inputs. Picked up in [`mod-104`](../mod-104-ai-specific-ux-patterns/) and [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/). Accessibility baseline for the usability tests; deeper in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

See the top-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) for the full authoritative-references catalog this curriculum is grounded in.
