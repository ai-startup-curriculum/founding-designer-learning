# Onboarding and Activation — The First-Session Funnel

## Why this chapter

Chapter 01 landed the visitor on a tier card and converted the click to a signup. **Everything between signup and the first moment of real product value is this chapter's surface.** It is the shortest, most important interval in the funnel, and the one most often under-designed at founding stage.

The industry framing is **"activation"** — not retention (longer window) and not acquisition (earlier funnel). The canonical operational definition is attributed to [Sean Ellis](https://en.wikipedia.org/wiki/Sean_Ellis_(entrepreneur)) <!-- needs-research: confirm Sean Ellis biographical page and whether he originated the 'aha moment' and 40% survey question -->: *the fraction of signups who reach the product's "aha moment" inside their first session (or within N days).* Teams that drive that fraction up above ~25–40% tend to retain; teams that do not, bleed out of the top of the funnel no matter how well pricing and marketing perform.

The Founding Designer's job here is to **identify the aha moment, design the shortest honest path to it, and wire the funnel so the team knows whether the path is working.** Pricing strategy and growth-model strategy sit with the founders and peer [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer curriculum repo URL --> ([chapter 06](06-ownership-boundary-with-gtm.md)); the activation *surface* — welcome state, empty state, sample data, first-session checklist, time-to-value — sits with design.

This chapter walks:

- **The activation metric.** What to measure; the first-session success metric; the N-day ceiling.
- **Time-to-value.** The t-to-first-value number; the budget it sets for every onboarding decision.
- **Identifying the aha moment.** What to look for; where the signal lives; how to pick it when data is thin.
- **The empty-state investment.** Why first-run screens earn more design time per pixel than any other surface.
- **Sample data vs. real data onboarding.** Two paths; when each wins; the hybrid.
- **The onboarding checklist and progressive disclosure.** When to ship it; when it becomes noise.
- **The AI-specific first session.** Streaming latency, first-prompt suggestion, hallucination fences, consent for data use.

Primary references: [Reforge's activation model](https://www.reforge.com/) <!-- needs-research: confirm current Reforge activation resources URL and whether gated -->, the *Lenny's Newsletter* body of work on activation benchmarks <!-- needs-research: confirm Lenny's Newsletter URL and specific activation/onboarding posts -->, the [Amplitude North Star Playbook](https://amplitude.com/north-star) <!-- needs-research: confirm Amplitude North Star Playbook URL -->, [Teresa Torres' *Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) <!-- needs-research: confirm Producttalk / Continuous Discovery URL --> as the discovery-into-activation link, and [Nir Eyal's *Hooked*](https://www.nirandfar.com/hooked/) <!-- needs-research: confirm nirandfar.com URL and whether /hooked/ is still accessible --> for the habit-loop framing. Public onboarding references: [Linear's new-workspace flow](https://linear.app/) <!-- needs-research: confirm Linear onboarding is still as described at time of authoring -->, [Figma's file-first onboarding](https://www.figma.com/) <!-- needs-research: confirm Figma onboarding URL --> , [Notion's templated welcome](https://www.notion.so/) <!-- needs-research: confirm Notion onboarding URL -->, and [Superhuman's narrated concierge onboarding](https://superhuman.com/) <!-- needs-research: confirm Superhuman onboarding URL and whether concierge is still default -->.

## The activation metric

The team cannot improve activation if the team has not named what counts as activated. The **activation metric** is a single, user-level, measurable event — the first moment a signup has done the thing that correlates with sticking around.

### Three qualities of a good activation metric

- **Specific.** Not "used the product" — "sent at least 3 messages to the assistant" or "created a project with 2+ files" or "invited one teammate". A precise event.
- **Causal, not vanity.** Correlates with 30-day retention or paid conversion. "Logged in" rarely is; "sent a message that got a response" usually is.
- **Reachable in one session.** The whole funnel-wiring point is to set a bar that a well-onboarded new user can clear in the first 20 minutes. "Used the product daily for a week" is not an activation metric — it is retention.

A widely cited public example is **Slack's "2,000 messages in a team"** threshold — the point at which retention curves flatten. <!-- needs-research: confirm original source for the Slack 2,000-messages number; attributed to Stewart Butterfield in First Round Review pieces but verify before citing in production work -->. The number is team-level not user-level; the design implication — every onboarding decision pushes toward getting a new team to 2,000 messages fast — is the pattern.

### Finding the number when data is thin

A founding-stage product with 300 signups and 40 retained users does not have the volume to fit a logistic curve. Pick the number by hand with the founders:

- **Walk the retained users.** Look at the 10–30 users who are still active after 30 days. What did they do in their first session? Was there a shared behaviour (e.g., "all 30 sent a prompt that cited at least one source" or "all 30 saved a draft")?
- **Walk the churned users.** The 10–30 who signed up and never came back. What did they *not* do? Where does the common drop-off sit?
- **Pick a threshold that splits them.** The behaviour that most of the retained group did and most of the churned group did not. Check your gut with the founders.

The founding-stage activation metric is a **hypothesis**, not a measurement. It will get rewritten in six months when there is more data. The point of naming it is that every design decision between signup and the activation event now has a shared target.

### The N-day ceiling

Pair the activation event with a **time ceiling**. Common ceilings:

- **First-session activation.** "Reached in the first 20–30 minutes." The strictest bar; the one founding-stage products aim for because first-session attention is almost free, re-engagement is expensive.
- **24-hour activation.** "Reached inside 24 hours including return visit." Looser; useful if the product has a natural re-engagement surface (email verification, approval queue).
- **7-day activation.** The retention community's default; looser still. Captures products with a natural weekly cadence.

Pick one explicitly. The design implications are different — 20-minute activation forces inline onboarding; 7-day activation lets you lean on lifecycle email, which is [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum)'s territory and a collaboration surface.

## Time-to-value — the budget for the funnel

Every onboarding decision costs time. The **time-to-value (TTV)** budget — minutes from signup to first value — is what you spend that time against.

### The 5-minute founding floor

A rough founding-stage target: **first value inside 5 minutes of signup, with less than 90 seconds of mandatory setup before the user is in the product.** Products that miss this bar bleed. Some concrete implications.

- **"Verify your email before you can start" is a 5–30 minute delay that costs 20–40% of signups** <!-- needs-research: confirm published benchmark; often cited by email-verification vendors but needs a primary source -->. Fine for products with a security-sensitive posture; not fine for a self-serve AI product. The pattern that works: let the user in immediately; verify email in the background; block only sensitive actions (payment, invites) until verified.
- **"Install the CLI / IDE extension / browser extension" is a 2–10 minute delay.** If your product ships through an extension, assume half of users never install it in-session. Ship a web fallback or a skip-for-now path.
- **"Fill 12 fields of profile before you can use the product"** is a conversion killer. Ask for the three fields the first session actually needs; collect the rest on demand later.

### Where time-to-value is budgeted

Every screen between signup and first value needs to justify its seconds. The rough shape of a founding-stage 5-minute funnel:

| Step | Seconds (p50) | What happens |
|---|---|---|
| Signup form | 20–40 | Email + password (or OAuth); workspace name if multi-tenant |
| Welcome screen | 0–15 | One-sentence "welcome", single CTA to the next step |
| Minimum setup | 30–60 | At most 2 fields the product genuinely needs now |
| Sample content or empty state | 15–45 | Pre-populated starter OR a prompt-to-create with a template |
| First action | 30–120 | User does the activation-metric-generating thing |
| First result | 5–60 | Product delivers value; the aha moment |

Total p50: ~2–5 minutes. Any single step that creeps past its budget will be where the funnel is leaking. [Chapter 05](05-analytics-funnel-and-cohort-wire.md) wires the funnel so you can see which step is over-budget.

### The TTV-vs-personalisation trade

A universal founding-stage design tension: **the more the onboarding personalises, the longer it takes.** A "pick your use case → tailor the dashboard" flow is valuable for the user once it works, but every branch costs eng time to build and every question costs the user seconds. The founding-stage answer: **ask 0–2 personalisation questions in the first session; no more.** Personalise from observed behaviour thereafter.

## Identifying the aha moment

The **aha moment** (sometimes "magic moment", sometimes "wow moment") is the single interaction where the new user understands what the product is for them. Aha is upstream of activation; activation is the measured proxy.

### Four common aha-moment shapes

- **The result.** "I typed a messy email and it came back polished." A single generated artefact that the user would not have been able to make this fast without the product.
- **The find.** "I asked a question across all my documents and got back the exact answer with citation." Retrieval-grounded aha; particularly common in [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning) <!-- needs-research: confirm peer repo URL --> product shapes.
- **The automation.** "I set up a trigger, it fired, and it did the thing without me." Agent-shaped aha; particularly relevant to [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning) <!-- needs-research: confirm peer repo URL --> products ([mod-105](../mod-105-agent-interaction-and-tool-calling-ux/)).
- **The team moment.** "A teammate commented on my work." Collaboration-driven aha. Requires at least a second human in the account, which often puts it past first-session.

Most founding products have one dominant shape and one or two secondary ones. The job is to design the first session around the dominant shape.

### How to find the aha moment at founding stage

- **Watch five sessions end-to-end.** Session replay (FullStory, PostHog, LogRocket) or scheduled 1:1s. Where did the user visibly brighten? Where did they lean in? Where did they say "oh, that's what it does"? That is the aha.
- **Ask retained users.** "What is the thing this product does for you that nothing else does?" The verbatim answers converge faster than a survey suggests.
- **Compare retained-to-churned first sessions.** Already covered in the activation metric section — the aha moment is usually the thing that happened in the retained group's first session and did not happen in the churned group's.

The aha moment can and will shift as the product evolves. Review it quarterly with the founders.

## The empty state — first-run as design surface

The **empty state** is what the user sees the first time they land in a part of the product with no content of their own. It is the single most under-designed surface at founding stage, and the one with the highest ROI per hour of design time.

### Why it matters

An empty state is **not a bug screen**. It is the surface that:

- **Teaches the user what this part of the product is for.** The dashboard-with-no-projects is an empty dashboard; the dashboard-with-one-helpful-empty-state is a pitch for what the user is about to build.
- **Carries the first action.** The strongest empty state has one CTA (plus one secondary) that creates the first content.
- **Sets the tone.** Voice, warmth, confidence — the empty state is where the brand ([mod-106](../mod-106-founding-stage-brand-identity/)) enters the product UI.

### A founding-stage empty-state pattern

```
┌────────────────────────────────────────────────────┐
│                                                    │
│            [simple illustration or icon]           │
│                                                    │
│          Your first project lives here             │
│                                                    │
│   Projects are how <product> organises your work.  │
│   Start with a template or create a blank one.     │
│                                                    │
│    [Create from template]   [Blank project]        │
│                                                    │
│    Or: [import from <competitor / file type>]      │
│                                                    │
└────────────────────────────────────────────────────┘
```

Observations.

- **Primary heading is a user-benefit statement**, not a label. "Your first project lives here" beats "No projects yet".
- **Two sentences of context** — what this is, what to do next.
- **Primary + secondary CTA** — the primary is the one that leads to the aha moment fastest.
- **An import-or-migrate affordance** earns its spot if the product has obvious adjacent tools the user is migrating from.

### Empty states that are dead ends

Anti-patterns to flag in design critique:

- **"No data" + no CTA.** The user is told they have nothing and offered no action.
- **CTA that starts a configuration wizard, not content.** The user wants to create a thing, not configure settings.
- **A single illustration with no copy.** Cute, uncommunicative.
- **The same empty state in every zero-content surface.** The inbox empty state and the dashboard empty state are different jobs; one copy template serves neither.

### Empty-state inventory

A founding-stage product has 10–20 places that go empty. Dashboard, inbox, project list, team member list, invite-queue, settings-section-with-no-value, search-with-no-results, filter-with-no-matches, notification-list, archive, log, trash. Walk the whole product in a single pass and spec every one. Most will share a pattern; the inventory is what makes sure none are forgotten.

## Sample data vs. real data

A universal first-session decision: does the new user **land in a pre-populated workspace with sample data**, or do they land in a blank workspace and have to create their first content?

### Sample-data onboarding

Pros: every user sees the product working immediately; the aha moment can happen in 30 seconds; no "cold start" problem.

Cons: the user's first content is not theirs; the "delete the sample stuff" moment is friction; the transition from sample-world to real-world is a cliff.

Works well for: products where the value is visible in a snapshot (dashboards, analytics, reports, presentations, dashboards). Figma works this way with the Figma file samples <!-- needs-research: confirm Figma's onboarding currently includes sample files -->; many analytics products populate a demo workspace.

### Real-data onboarding

Pros: the user's first content is theirs; no transition cliff; the first aha is on real data and therefore sticks.

Cons: cold-start problem — the first 30 seconds of a blank workspace feel empty; the user must actively create something before any value happens.

Works well for: products where the value is in the action, not the artefact (messaging, agents, writing assistants). ChatGPT's "just start typing" is the canonical real-data onboarding — zero sample data, one text field, aha happens on the user's first turn.

### The hybrid — sample data + prompt for real

The founding-stage default pattern is a hybrid:

1. New user lands in a workspace with **one or two sample items** visible but visibly labelled "Example".
2. A persistent card or banner says "Add your first real \<thing\> — here's how."
3. The sample items are explicitly dismissable, with no penalty for keeping them.

This gives the user something to look at (sample) *and* a clear path to real content (prompt). The transition is not a cliff; it is a gentle slope.

### The anti-pattern: locked tutorial

A tutorial that forces the user through 7 pre-scripted steps, blocking them from doing anything else, is a conversion sink. Users exit the tab. If the product needs explanation, overlay it with a dismissable tour (see [onboarding checklist](#the-onboarding-checklist-and-progressive-disclosure)) rather than a modal lock.

## The onboarding checklist and progressive disclosure

A lot of SaaS products ship an **onboarding checklist** — a persistent list of 3–7 steps the user is nudged to complete over their first few sessions.

### When it earns its space

- The product has **genuinely distinct activation steps** (connect data, invite teammate, run first automation, set up billing).
- The checklist is **dismissable** at any time.
- Each completed item **persists state across sessions**.
- The checklist has an **honest completion state** — when you finish, it disappears, not "congratulations you've completed 100% of nothing".

### When it is noise

- The product only has one activation step. (Just ship that one step; a checklist of one is theatre.)
- The checklist items are **vanity** — "Explore the dashboard" is not a step; it is a nothing.
- The checklist **blocks product UI** — a modal every session is a rage surface.

### Shape

Common pattern: a small floating widget (bottom-right) or a persistent card in the dashboard, with a progress bar and the checklist. Each item is clickable; clicking it takes you to the surface that lets you complete the step.

### Accessibility floor applies

The checklist is a navigable list, not a decoration. Screen-reader users must be able to Tab through it, hear the completion state, dismiss it with keyboard, and have the "congratulations, you completed it" state be announced via a polite live region ([mod-109 chapter 02](../mod-109-accessibility-and-inclusive-design/02-aria-authoring-practices-and-radix.md) <!-- needs-research: confirm mod-109 chapter 02 slug -->).

## The AI-specific first session

AI products have first-session failure modes generic SaaS does not. Four to design around.

### Streaming latency and perceived speed

The first prompt a user sends is the aha moment and also the first chance to feel slow. Latency chapter from [mod-104](../mod-104-ai-specific-ux-patterns/) <!-- needs-research: confirm mod-104 chapter on streaming/latency exists --> applies — show partial tokens as they arrive, show a thinking state that explains the delay, never show a generic spinner for a 15-second operation. **The first-session streaming moment sets the user's "this is fast / slow" impression for the whole product.**

### First-prompt suggestion

A blank text box with cursor-blink is the "what do I type?" problem that kills first-session conversion in LLM products. Mitigations:

- **Prompt templates on the empty state.** Three or four 1-line "Try: \<X\>" suggestions that are one click away from firing a real prompt.
- **A one-paragraph welcome prompt** from the product itself, demonstrating what it can do.
- **A saved "example" conversation** the user can open to see a canonical interaction before they type.

### Hallucination fences on the first turn

The first time a new user sees a wrong answer, most of them leave. Two founding-stage defences:

- **Pin the first-session prompt to a low-risk, high-success task.** Prompt suggestions should not be "Ask a hard medical question"; they should be "Summarise this paragraph", "Draft a short email", "Suggest three names". Set the user up for a visible win.
- **Transparency markers on confidence.** Confidence displays, citations, source links from [mod-104](../mod-104-ai-specific-ux-patterns/) <!-- needs-research: confirm --> apply hardest in the first session, where the user is calibrating.

### Consent and data-use disclosure

Most AI products ingest user data (prompts, uploads, context) that may or may not train future models. The first session must disclose this clearly (short, in context, linking to the DPA) and default to the most-conservative option. Coordination surface with peer [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) <!-- needs-research: confirm peer repo URL -->.

## Summary

- **Activation = signup → aha → measured event, inside a named time window.** Pick the event with the founders; name the window (first session, 24 hours, 7 days); the funnel is designed against that bar.
- **Time-to-value is the budget.** 5-minute founding target; < 90 seconds of mandatory setup; every screen justifies its seconds.
- **The aha moment is found by watching five sessions end-to-end**, asking retained users, and comparing retained-to-churned first behaviours.
- **Empty states earn more design per pixel than any other surface** — primary benefit heading, two sentences of context, one primary CTA, one secondary. Inventory every empty state in the product.
- **Sample data, real data, or hybrid — pick explicitly.** Hybrid (sample + prompt for real) is the founding-stage default.
- **The onboarding checklist earns its space only if** the product has 3–7 distinct activation steps, dismissable, state-persistent, with honest completion.
- **AI first sessions have four failure modes**: slow streaming, blank-box paralysis, hallucination-on-first-turn, consent not disclosed. Design against each.

[Chapter 03](03-in-product-upgrade-moment.md) picks up the surface that activates after activation — the moment where the user hits a wall (the plan limit, the feature behind the paywall) and the product asks them to upgrade.
