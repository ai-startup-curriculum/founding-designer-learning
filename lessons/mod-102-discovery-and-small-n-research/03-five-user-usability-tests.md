# Five-User Usability Tests on Lo-Fi and Hi-Fi Prototypes

## Why this chapter

Chapters 01 and 02 give you the *discovery* loop — the opportunity-solution tree and the JTBD interview. Both are about *understanding the problem*. Once you turn an opportunity into a candidate solution, you need a separate research step that asks a narrower question: *can the user actually operate the surface we are proposing?* That is the *usability* test, and at founding scale it is almost always a five-user test on a prototype.

The five-user heuristic comes from Jakob Nielsen's [*Why You Only Need to Test with 5 Users*](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) — an argument that the marginal usability problem discovered by each additional user drops sharply after the first five, and that three rounds of five users is more valuable than one round of fifteen. The five-user shape is the default for a reason: it matches the weekly cadence from chapter 01 (one round fits inside one weekly cycle), it is cheap enough to run on both lo-fi and hi-fi prototypes, and it produces findings before an engineering commitment is irreversible.

This chapter covers the mechanics: what to test when (lo-fi vs. hi-fi), how to design and score tasks, what to do with a small sample for an AI product specifically, and how to triangulate the five-user findings with analytics ([chapter 04](04-small-n-analytics-and-session-replay.md)).

## When to run a usability test (and when not to)

A usability test answers *can-they-operate-it* questions: can the user find X, complete Y, recover from Z. It does **not** answer *should-we-build-it* questions ("do they want this feature") or *will-it-retain-them* questions ("would they pay for this"). Running a usability test as a proxy for a desirability test is a well-known failure mode — the user will be polite, complete the task, and tell you the feature is "useful", because they are inside a test session with the designer and that is the social expectation. Use JTBD interviews (chapter 02) or concept tests for desirability; use usability tests for usability.

Run a usability test when you have:

- A new flow that is not obvious from the existing product (new feature, new mental model, new AI capability).
- A changed flow where the behaviour under test is the *changed* behaviour (not an unchanged part of the surface).
- A specific prediction you can falsify: "users will complete task X in under 90 seconds without hitting the help page."

Skip a usability test when:

- The change is a copy tweak or a visual refinement with no new interaction — ship it, instrument it with analytics, learn from behaviour.
- The feature has not been scoped yet — you are testing a shape, not a surface. Do a concept test instead.
- You do not yet have a prediction — if you cannot say ahead of time what would count as a pass or fail, the test will produce ambiguous findings and you will interpret them to confirm the design.

## Lo-fi vs. hi-fi — test the right fidelity for the question

The fidelity of the prototype should match the question you are asking.

### Lo-fi — paper, wireframe, Figma skeleton

Appropriate questions:

- *Does the user understand what this surface is for?* (information architecture, labels, affordances)
- *Does the user know where to click first?* (initial affordance and sequence)
- *Does the mental model match the task?* ("this is a chat"; "this is a form"; "this is a dashboard")

Lo-fi tests let you change the design cheaply between sessions — a Figma prototype can be rewired between user 2 and user 3 if you discover something load-bearing. Nielsen's three-rounds-of-five recommendation is specifically designed to exploit this: you do not try to make the prototype perfect; you deliberately change it between rounds.

Appropriate tool at founding scale: [Figma prototype mode](https://help.figma.com/hc/en-us/articles/360040328193-Prototype-with-advanced-interactions) with click hotspots, run moderated over [Lookback](https://www.lookback.com/) or run unmoderated via [Maze](https://maze.co/) (covered in [chapter 05](05-research-tool-stack.md)).

### Hi-fi — the real build, or a near-pixel-perfect prototype

Appropriate questions:

- *Can the user complete the end-to-end task in realistic conditions?*
- *Do micro-interactions (hover, focus, loading, error states) support or break the flow?*
- *Does the AI-specific behaviour (streaming, confidence, refusal) land as intended?*
- *Is the perceived performance acceptable?*

Hi-fi is slower to iterate but it is the only way to test AI-specific behaviour honestly — a Figma prototype cannot stream, cannot actually produce a hallucination, cannot refuse. If the behaviour under test is an AI output, the test has to be on a working build (even a thin prototype build) or on a Wizard-of-Oz simulation that the user cannot distinguish from a real one. Microsoft's [HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) and NN/g's [AI UX research](https://www.nngroup.com/topic/ai-machine-learning/) both argue this point.

The founding-scale pattern: lo-fi tests for IA and mental model early in the cycle, hi-fi tests on the working build (gated behind a feature flag so you can run the test with five users and roll back) later in the cycle.

## Designing the tasks

A usability test session is three to six tasks, each phrased as a *user goal*, not a UI instruction.

- Weak task: *Click the "Summarise" button, then click "Export".* (tells the user what to do; measures nothing)
- Stronger task: *You just finished a meeting. Produce a summary you can forward to your boss.* (user has to find the surface, decide how to use it, deal with the output)

A task has four written components:

1. **Context.** What is the user's situation at the start of the task? "You are a customer-success manager. You just finished a 30-minute call with a priority customer and the next meeting is in 20 minutes."
2. **Goal.** What does the user want to achieve? "Send a summary of the call to your director with the three action items."
3. **Starting state.** What is on the screen when the task starts? (Logged-in user, meeting imported, clean inbox — write it down so the state is reproducible across the five sessions.)
4. **Success criteria.** What does completing the task mean? (A sent summary that includes the three action items and the customer name spelled correctly — and the user did not ask the facilitator for help.)

Writing the success criteria *before* the session is the single highest-leverage discipline in usability testing. It forces the prediction that distinguishes a test from a demo.

## Task-level scoring

Score every task on every user with a small, consistent rubric. The one below is a compressed version of common usability-scoring conventions (NN/g's [measuring usability](https://www.nngroup.com/articles/task-success-indicator-of-usability/), [Measuring the User Experience](https://www.oreilly.com/library/view/measuring-the-user/9780128023082/)).

For each task × user cell, record:

- **Completion.** *Success / partial / failure / abandoned.* A "partial success" means the user reached the goal but missed something in the success criteria (e.g., sent the summary but the client name was misspelled and they did not notice).
- **Time on task.** Seconds, measured from "user sees the task card" to "user says they are done".
- **Assists.** Number of times the facilitator had to intervene (nudge, re-read the task, answer a procedural question). High assists = the task framing is probably broken; re-frame before concluding anything about the surface.
- **Severity of problems encountered.** Nielsen's four-level scale ([Severity Ratings for Usability Problems](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/)): cosmetic, minor, major, catastrophic.
- **AI-specific behaviours (when applicable).** Did the user accept, reject, or edit the AI output? Did they verify the output against a source? Did they comment on confidence? These behaviours are the AI-UX signals [chapter 04](04-small-n-analytics-and-session-replay.md) will later cross-reference against session replays.

Keep the rubric on a shared Dovetail or Google Sheet open during the session. The facilitator fills it in in real time or immediately after. A score you wrote 24 hours later is already partially invented.

## Running the session — a 45-minute default

A single session is 45 minutes. Longer burns the participant out and the last 20 minutes becomes unusable; shorter and you cannot run three to six tasks.

- **Minutes 0–5 — context.** Thank, consent, record on, "no wrong answers", frame as *we are testing the surface, not you*.
- **Minutes 5–10 — background.** Short job-and-context questions (avoid turning this into a JTBD interview — the JTBD interview is a different session).
- **Minutes 10–40 — tasks.** Three to six tasks. Give the user the task card (physical or Figma frame) and *let them talk*. Think-aloud protocol: "say what you are looking at, what you are trying, what you expect to happen." Do not help unless they are fully stuck. If they ask what to do, reflect back: "what would you do if I weren't here?"
- **Minutes 40–45 — debrief.** Three questions max: *what frustrated you, what worked, what's one thing you'd change.* Thank, incentive, off.

Record (video + audio) when the participant consents. [Lookback](https://www.lookback.com/) handles the moderated remote case; for in-person sessions the free [OBS Studio](https://obsproject.com/) screen recorder works. Store recordings in [Dovetail](https://dovetail.com/) tagged by user and by task.

## Five users, three rounds — the compounding pattern

The point of Nielsen's five-user shape is not that five is a magic number; it is that *three rounds of five* reveals and fixes more usability problems than one round of fifteen, because you change the design between rounds. The pattern looks like this across a three-week discovery cycle (dovetailed with the weekly cadence from chapter 01):

- **Week 1 — lo-fi round, five users.** Figma prototype, Maze or Lookback. Find the major IA / mental-model problems. Prototype gets rewritten.
- **Week 2 — hi-fi round, five users.** Working feature-flagged build, Lookback. Find the remaining interaction / micro-state problems. Build gets fixed.
- **Week 3 — confirmation round, five users.** Confirm the changes landed. If a new problem shows up, you have the choice to ship-with-a-known-limitation or extend for another round. At founding scale, the honest answer is often *ship with a known limitation written down*, because the opportunity cost of another week is real.

This is a shape, not a mandate. For a surface with low risk, one round of five is enough; for a load-bearing new mental model, you might need four rounds. The discipline is to decide before the first round how you will know you are done.

## Five users at founding scale — the recruitment problem

Five users is cheap; finding the *right* five users at pre-PMF founding stage is not. Four sources, each with a caveat:

- **Existing design partners.** Closest to real users, but you are re-sampling the same 5–20 people and they get saturated fast. Rotate; log recent sessions in Dovetail so you do not call the same person two weeks in a row.
- **[User Interviews](https://www.userinterviews.com/) panels.** Fast recruitment, but you pay per participant and panel participants are over-exposed to the "test an AI product" stimulus — their reactions are less representative than a real customer. Use when you specifically need users who have not been primed by the CEO.
- **"Testing adjacent" users.** Users who do the same job but at a different company. They know the job but not your product; useful for the *mental model* test, less useful for the *flow* test since they do not yet have the context.
- **Yourselves.** Not a substitute for users. You can use dogfooding to catch *you-definitely-missed-this* bugs before the session. You cannot use it to measure usability, because you wrote the thing.

## AI-specific tasks worth designing

For an AI product, several task shapes are specific enough that they are worth naming explicitly. Each probes a different AI-UX dimension (see [`mod-104`](../mod-104-ai-specific-ux-patterns/) for the full catalogue).

- **The trust task.** The user is given an AI output that includes one subtle error (a wrong date, a misspelled client name, a fabricated citation). Does the user find the error? What do they do with it? This task measures whether the trust / verification UX is working.
- **The refusal task.** The user is asked to request something the AI should refuse (a hallucination-prone question, a policy-violating request, an action with real-world side effects the user has not authorised). Does the refusal land clearly? Does the user understand how to proceed?
- **The source-check task.** The user is given an AI output with citations. They are asked whether the citation supports the claim. Do they click through? Does the surface make the check easy?
- **The streaming / interruption task.** The user is in the middle of a long AI response. Can they stop it? Can they steer it? Can they resume it? Measures the agency UX.
- **The memory / handoff task.** The user comes back for a second session. Does the AI remember what matters? Does the user know what it remembers?

These task shapes are usually the ones that matter more than the "find the Export button" task. Design them first.

## Triangulation hook — small-N analytics and session replay

Five users in a test session are a *qualitative* measurement. Five users in the live product are a *quantitative* measurement, but one noisy enough that analytics-alone will mislead you — one user doing something unusual can swing a 20-percent "click rate". The response is to triangulate: cross-reference the usability findings with analytics (PostHog / Amplitude / Mixpanel) and session replay (FullStory). If the usability test shows the user struggling with a step, you should be able to find corroborating behaviour in the live analytics; if the analytics show a cliff in the funnel, you should be able to find corroborating struggle in the next five-user test. [Chapter 04](04-small-n-analytics-and-session-replay.md) is entirely about this triangulation.

## Three anti-patterns

### 1. The usability test that confirms desirability

"The users loved the feature." A usability test does not measure whether users love a feature; it measures whether they can operate it. If the only finding from a round of five is "they liked it", you did not run a usability test — you ran a demo. Go back to chapter 02 for the desirability question.

### 2. The unscored session

You run the session, nothing is written down during it, you review the recording a week later, you remember three big findings. You missed ten. Scoring in real time against a pre-written rubric is non-negotiable; the rubric is the thing that keeps the test honest.

### 3. One round of ten

"We only have budget for one round, so let's do a big one." No. The compounding happens between rounds. One round of ten is strictly worse than two rounds of five with a redesign in between. If there is only one round, do five and ship-with-known-limitations instead.

## Summary

- Usability tests answer **can-they-operate-it** questions, not should-we-build-it or will-it-retain-them.
- Match the fidelity to the question: **lo-fi** for IA / mental model, **hi-fi** (usually a feature-flagged build) for interaction and AI behaviour.
- Design tasks as user goals with a pre-written success criterion; score every task × user cell on completion, time, assists, severity, and AI-specific behaviours.
- Run **three rounds of five** across a three-week cycle, redesigning between rounds. One round of fifteen is strictly worse.
- For AI products specifically, design task shapes for **trust, refusal, source-checking, streaming, and memory**.
- Triangulate with analytics and session replay in [chapter 04](04-small-n-analytics-and-session-replay.md).

[Chapter 04](04-small-n-analytics-and-session-replay.md) moves to the quantitative side of founding-scale research — how to get useful signal out of PostHog / Amplitude / Mixpanel and FullStory when your N is small enough that the usual analytics instincts fail.
