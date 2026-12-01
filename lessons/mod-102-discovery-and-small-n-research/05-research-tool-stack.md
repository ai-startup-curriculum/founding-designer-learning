# The Research-Tool Stack — Dovetail, User Interviews, Maze, Lookback

## Why this chapter

The previous chapters named *what* to do — continuous discovery, JTBD interviews, five-user usability tests, triangulated analytics. This chapter answers *with which tool*. The reason to care at founding stage is not that any individual tool is irreplaceable; it is that the wrong tool for the wrong question wastes a week you cannot get back. Running a desirability question in Maze (an unmoderated prototype tool) will produce a confident, confidently-wrong answer; running a quick clickthrough test in Lookback (a moderated-session tool) will burn an hour of your time per participant for a measurement you did not need to pay for.

The four-tool stack below — Dovetail, User Interviews, Maze, Lookback — is the de-facto founding-stage research stack in 2026. There are substitutes for each (named below); the *roles* each tool fills are the stable thing, not the vendor. Learn the roles, then pick the vendor your team can afford and operate.

## Four roles, four tools

Each tool fills a distinct role. Mixing roles between tools (e.g., using your research-repository tool as a survey tool) is tempting and almost always produces a worse outcome than keeping the tools in their lanes.

| Role | Primary tool | Substitutes |
|---|---|---|
| Research repository (where evidence lives) | [Dovetail](https://dovetail.com/) | [Condens](https://condens.io/), [EnjoyHQ](https://getenjoyhq.com/), a well-structured Notion database |
| Participant recruitment | [User Interviews](https://www.userinterviews.com/) | [Respondent](https://www.respondent.io/), [UserTesting](https://www.usertesting.com/) panel, your own waitlist |
| Unmoderated tests at scale | [Maze](https://maze.co/) | [UserTesting](https://www.usertesting.com/), [Useberry](https://www.useberry.com/), [Lyssna](https://www.lyssna.com/) (formerly UsabilityHub) |
| Moderated remote sessions | [Lookback](https://www.lookback.com/) | [Zoom](https://zoom.us/) + a shared screen, [Google Meet](https://meet.google.com/) + recording, [UserTesting Live](https://www.usertesting.com/) |

Pick one per row; resist the pull to install both Dovetail and Notion for the "repository" role, or Maze and Useberry for "unmoderated". Two tools for the same role is a research-ops job nobody at a founding team has budget for.

## Dovetail — the research repository

### What it is

Dovetail stores the *artifacts* of research: interview recordings, transcripts, tagged highlights, insights, usability session videos, session-replay clips. It is the single source of truth for "what evidence do we have about [opportunity X]?" and the system the team queries when the CEO asks "why do we believe this?"

### What to use it for

- Storing every interview and usability session recording, with transcript and tags.
- Tagging highlights against the opportunity-solution tree opportunities from [chapter 01](01-continuous-discovery-at-founding-scale.md). The tag taxonomy *is* the OST — every opportunity is a tag, every candidate solution is a tag, every assumption test has its result tagged.
- Building *insights* — short written synthesis cards that cite 3+ evidence highlights. An insight without multiple evidence highlights is an opinion.
- Linking from the OST / Linear tickets / design briefs to the evidence that justifies them. If a decision does not have a Dovetail link next to it, the decision is unsupported.

### What *not* to use it for

- As a participant panel / recruitment tool — use User Interviews for that.
- As a survey tool — Dovetail's templates are not good at this and you will fight the UX. Use [Typeform](https://www.typeform.com/) or [Tally](https://tally.so/) for ad-hoc surveys and import the results.
- As the live OST — the OST is a tree; Dovetail is a tag system. Keep the tree in [FigJam](https://www.figma.com/figjam/) or [Miro](https://miro.com/) and link each node to a Dovetail tag.

### Founding-stage tag taxonomy

A pragmatic starting taxonomy — adapt as evidence accumulates:

- `role::[role name]` — the user's role (e.g., `role::cs-manager`).
- `opportunity::[slug]` — matches an OST opportunity node.
- `job::functional`, `job::emotional`, `job::social` — JTBD job type.
- `emotion::[word]` — raw emotional language the user used.
- `ai-behaviour::accept`, `::edit`, `::reject`, `::regenerate` — AI output responses.
- `severity::cosmetic | minor | major | catastrophic` — usability problems (chapter 03).
- `assumption::[id]` — the assumption under test.

A good tag is a *claim about the evidence*, not a description of the clip. "User mentions pricing" is description; "`emotion::anxious`" is claim.

## User Interviews — the recruitment panel

### What it is

[User Interviews](https://www.userinterviews.com/) is a two-sided panel: you specify who you need (role, demographics, screening criteria), it finds participants, you pay them an incentive. Average time from request to a scheduled participant is a few days; typical incentive is $50–$150 for a 45-minute session, depending on role seniority. [Respondent](https://www.respondent.io/) is the leading alternative, more B2B-focused and more expensive per participant.

### When to use it

- You need participants outside your existing design-partner pool (to break confirmation bias — see [chapter 01](01-continuous-discovery-at-founding-scale.md)'s compression 1).
- You need a specific role that your founder network does not include ("procurement at a 500-person engineering org").
- You need to run a round of five for a usability test on a prototype where you cannot run the users through existing channels (e.g., the feature is still unannounced).

### When *not* to use it

- You already have 10–20 engaged design partners who match the study criteria — use them instead; they will be higher-signal and the relationship compounds.
- You are testing something extremely product-specific that requires significant onboarding context ("has used our product for at least four weeks") — panel participants have not; the session will mostly be onboarding.
- You are prospecting for sales. Panel participants are explicitly separated from a sales context by the terms of service of the panel. Do not confuse the two.

### Screener discipline

The quality of the session is set by the screener, not the interview. Three rules:

1. **Screen on behaviour, not identity.** "Has used an AI tool for work in the last 30 days" beats "works in marketing".
2. **Keep the screener short.** More than ~10 screening questions and you lose participants; participants who finish long screeners are different (and over-represent bored ones).
3. **Pay fairly.** Underpaying degrades the sample — the participants who take $25 for a 45-minute call are not the same as the ones who take $100. [User Interviews publishes incentive benchmarks](https://www.userinterviews.com/blog/how-much-should-you-pay-research-participants); use them.

## Maze — unmoderated tests at scale

### What it is

[Maze](https://maze.co/) takes a prototype (Figma most commonly) or a live URL, attaches tasks to it, and runs participants through the tasks *without a facilitator*. Output: task-level success rates, heatmaps of clicks, time-on-task distributions, aggregate drop-off analytics. [Useberry](https://www.useberry.com/) and [Lyssna](https://www.lyssna.com/) (formerly UsabilityHub) are the standard alternatives.

### When to use it

- You have a *narrow* usability question that can be answered without a facilitator reading the body language. "Where do users click first on this screen" or "can users find the export action without help" are Maze questions.
- You want to run larger N (20–50) on a specific flow — unmoderated tests scale better than moderated, because you are not spending an hour per participant.
- You want a quick quantitative read before investing in moderated sessions. A Maze run of 20 can tell you whether to bother with five moderated sessions on the same prototype.

### When *not* to use it

- You need to hear *why*. Unmoderated tests cannot follow up on a surprising answer. A user who fails the task in Maze is a data point; a user who fails the task in Lookback is a conversation.
- The surface is an AI output. An unmoderated tool cannot simulate a model response realistically; the user will react to a static screenshot, not to the actual experience. Run AI-output tests moderated or on a working build.
- The question is desirability. Maze can tell you if users can find something; it cannot tell you if they want to.

### Task design in Maze specifically

Maze tasks live or die on a single sentence of context before the prototype loads. Keep it under 30 words, written as a user goal (not a UI instruction), per [chapter 03](03-five-user-usability-tests.md)'s task-design discipline. Pre-test the task with one person before launching the Maze to 20 — a badly-phrased task produces a run of garbage data you have to pay for.

## Lookback — moderated remote sessions

### What it is

[Lookback](https://www.lookback.com/) is a remote-moderated session tool: you and the participant are on a video call, they share their screen, you can see their face and their actions side-by-side, and the whole session (including their face, screen, voice, and the clicks) is recorded in a single artifact you can send to Dovetail. [UserTesting](https://www.usertesting.com/) offers a similar moderated flow; Zoom + a shared screen works as a free substitute if you accept giving up the face-plus-screen double view.

### When to use it

- Moderated usability tests on hi-fi prototypes or working builds ([chapter 03](03-five-user-usability-tests.md)).
- JTBD switch interviews ([chapter 02](02-jtbd-for-ai-products.md)) where you need to watch the participant describe a workflow.
- Any test where the behaviour under study is an AI output — because you are on a working build and the participant can actually interact with the model.

### When *not* to use it

- Simple clickthrough tests — Maze does these better and cheaper.
- Large-N surveys — not what Lookback is for.
- Co-synchronous team-watch — Lookback supports observers, but at founding scale the honest practice is to record and distribute the clip in Dovetail. Team-watch sessions sound collaborative and are usually one hour of three people doing the job of one.

### Moderated-session discipline

- **Pre-session technical check.** Five minutes before the session, join and share screen. Most session failures at founding stage are a mic that does not work or a screen-share that fails on the participant's side.
- **One facilitator, one note-taker if possible.** The facilitator talks; the note-taker fills in the rubric in real time. If you are solo, record and come back to fill the rubric *immediately* after — not the next day.
- **Explicit consent for recording.** Spoken, at the top of the call, recorded in the artifact. Not a checkbox.

## Which tool for which question — the decision table

Use this as the first-pass answer when planning a research step. Second-pass: check the OST and pick the method whose risk-of-being-wrong is highest.

| Question type | Primary method | Primary tool | Secondary signal |
|---|---|---|---|
| Should we build this? (desirability) | JTBD switch interview | Lookback | Fake-door landing page + analytics |
| Do users understand the mental model? | Lo-fi usability test | Maze (quick) or Lookback (deep) | Dovetail tag `confusion` across prior sessions |
| Can users complete the flow? | Hi-fi usability test | Lookback on feature-flagged build | FullStory replay of pilot users |
| Where in the funnel are we losing users? | Analytics + replay | PostHog / Amplitude + FullStory | Lookback follow-up with 3 users |
| What jobs is the AI product actually hired for? | JTBD switch interview | Lookback | Dovetail insight synthesis |
| Is the AI confidence / refusal / citation UX working? | Moderated task + replay | Lookback on build | FullStory flagged sessions |
| Which copy variant wins? | Unmoderated A/B | Maze or Lyssna | PostHog event-level funnel at scale |
| Is pricing-page clarity acceptable? | Unmoderated five-second test | Lyssna / Maze | Session replay of signup-abandoners (bounded — see GTM below) |
| Will users pay / which price point / which packaging? | *Defer to GTM.* | — | [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) |
| Which acquisition channel works? | *Defer to GTM.* | — | [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) |

The last two rows are the sideways deferral. You *will* see data touching pricing and channels during your sessions — log the evidence in Dovetail tagged for the GTM peer and keep going on your scope.

## Budgeting the stack at founding stage

Rough 2026 monthly costs for the stack at seed stage; verify current pricing before committing:

- **Dovetail** — a team seat plan; see [Dovetail pricing](https://dovetail.com/pricing). <!-- needs-research: current Dovetail monthly cost per seat at founding stage -->
- **User Interviews** — pay-per-participant plus a monthly subscription for the panel; see [User Interviews pricing](https://www.userinterviews.com/pricing). Budget ~$500–$1,500 per round of five once incentives are added. <!-- needs-research: current UI subscription tier for a single-researcher founding team -->
- **Maze** — a team seat plan; see [Maze pricing](https://maze.co/pricing). <!-- needs-research: current Maze monthly cost -->
- **Lookback** — a team seat plan; see [Lookback pricing](https://www.lookback.com/pricing). <!-- needs-research: current Lookback monthly cost -->

The founding-stage posture: Dovetail and User Interviews on from day one (recruitment and repository are the always-on functions). Maze and Lookback on month-to-month, budget-matched to whether the current week has a usability study — both can be paused between studies.

## Three anti-patterns

### 1. The all-Notion stack

"We will use Notion for everything." Notion is a great general-purpose tool; it is a bad research repository because tagging highlights inside long recordings is painful and your team will stop doing it after week three. The point of Dovetail is specifically that it is designed around the tag-at-timestamp affordance. If you already have strong Notion muscle, use Notion for the *write-up* and Dovetail for the *evidence* — not the other way round.

### 2. Maze-then-nothing

A team runs an unmoderated Maze study, gets a confident-looking "72% task completion", and ships. They skipped the moderated follow-up. Six weeks later the feature is dead and nobody knows why — because Maze told them *they could complete the task* but not *they understood what the task was for*. Maze is one leg of a tripod; standing on one leg is unstable.

### 3. Recruiting from Twitter / Slack / LinkedIn

You post "hey, anyone want to test my AI product?" in a Slack community. You get five enthusiastic volunteers. They are all designers, all AI-enthusiasts, all in your network, and all primed. Their reactions are flattering and nearly useless. Volunteer recruiting is systematically biased toward friendly, product-sympathetic users; use it for a sanity check at most, and run the real round through User Interviews or your actual design-partner list.

## Summary

- The founding-stage research stack has **four roles**: repository (Dovetail), recruitment (User Interviews), unmoderated tests (Maze), moderated sessions (Lookback). The *vendors* are substitutable; the *roles* are stable.
- Keep each tool in its lane; the biggest waste is using the repository tool as a panel tool, or the unmoderated tool for a question that needs a conversation.
- Pick the tool from the **decision table** based on the type of question. Desirability → Lookback (JTBD) or fake-door. Mental-model → Maze or Lookback. Flow completion → Lookback on a working build. Funnel drop → Analytics + replay, triangulated.
- Pricing, packaging, channel questions **defer sideways** to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum). Log the evidence; do not own the strategy.

[Chapter 06](06-evidence-to-decision-handoff.md) closes the module by converting the evidence that now lives in Dovetail into the three artifacts that actually steer the company: the next-sprint design brief, the roadmap bet, and the kill-the-feature decision — all in a form the CEO can audit.
