# Information Architecture, Flow Diagrams, and Full State Coverage

## Why this chapter

Even after scope has been compressed ([chapter 01](01-scope-compression-and-galls-law.md)), heuristics applied ([chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md)), signification audited ([chapter 03](03-affordances-signifiers-and-modern-saas-patterns.md)), and fidelity chosen ([chapter 04](04-the-fidelity-ramp.md)), three structural artifacts are what the engineering team actually builds from: the **information architecture (IA)** of the product, the **flow diagram** of the user journey, and the **state-coverage board** for each screen. Mid-stage orgs sometimes have IA specialists, service designers, and QA engineers who generate parts of these. At founding stage you are all three. If you do not produce them, they do not exist — the engineers infer them from the Figma file, miss a state, and ship the bug.

This chapter walks each of the three artifacts, grounds them in the platform HIGs ([Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) and [Material Design 3](https://m3.material.io/)) that dictate the surrounding conventions, and lays out the six-state coverage pattern that founding-stage teams most commonly under-ship: empty, loading, error, success, permission-denied, degraded.

## Information architecture — the organising structure

Information architecture answers: *what are the things on this product's surface, how are they grouped, and how does the user move between them?* The canonical reference is [Peter Morville & Louis Rosenfeld — *Information Architecture: For the Web and Beyond*](https://www.oreilly.com/library/view/information-architecture-4th/9781491913529/) (the "polar bear book"), of which the salient-at-founding-stage parts are:

- **Entities** — the nouns the product operates on (documents, projects, conversations, agents, runs, tool-calls).
- **Containers** — how entities are grouped (workspaces, teams, folders, collections).
- **Navigation** — how the user moves between entities and containers (top nav, side nav, breadcrumbs, search).
- **Search and filter** — how the user finds a specific entity when they know what they want.
- **Permissions** — who can see and act on what.

For a compressed MVP the IA is small by construction; frequently one entity type, one container type, and one or two navigation moves. The discipline is to name the entities and containers *in writing* and to use the names consistently in the UI, the code, and the support docs. [Jesse James Garrett — *The Elements of User Experience*](https://www.jjg.net/elements/) has a short, useful section on the vocabulary layer as a design artifact.

Three founding-stage IA decisions to get right from the beginning:

### 1. One entity, one plural

Decide the singular and plural name for every entity the user interacts with. "Project" / "Projects", not sometimes "project" and sometimes "workspace". The engineers will use whatever you ship; the support docs and the marketing site will follow. Renaming later is expensive. Pick in the first week.

### 2. No premature containers

Mid-stage SaaS products have workspaces inside organisations inside teams inside roles. An MVP often does not need workspaces at all — a user has a flat list of their own projects, and sharing can be per-project. Introducing a container layer (workspace, team, etc.) commits you to permissions work, invitation flows, and admin surfaces that may not belong in the MVP. Defer the container until the core bet demands it.

### 3. One primary navigation metaphor

A product has a primary navigation surface (a top nav, a side nav, or a command palette as primary), and the choice is largely platform-driven. Mixing two primary navigations (a top nav *and* a side nav of equal weight, each with navigation items) confuses the mental model. Pick one; the other, if present, is secondary or expert-only. [Material Design 3 navigation guidance](https://m3.material.io/foundations/layout/applying-layout/compact#88d47cdc-bc13-442a-8c6e-1e9d66df7c3b) and [Apple HIG navigation guidance](https://developer.apple.com/design/human-interface-guidelines/navigation-bars) both make the same point.

## Flow diagrams — the user journey across screens

A flow diagram is the map of how a user moves through the product to accomplish a job. For a founding-stage MVP it typically shows: the first-session flow (signup → first value), the primary workflow (the thing the user does repeatedly), and any high-stakes flow (billing, invite, delete account). The notation is informal — boxes for screens, arrows for transitions, labels for the user action that fires the transition — but the discipline is:

- **Every screen on the diagram corresponds to a Figma frame** in your IA. If a screen is on the flow but not in Figma, it does not exist.
- **Every transition is labelled with the action** that fires it. "Click Continue" is a valid label; "User decides" is not.
- **Branches are named explicitly.** When a flow has an "authenticated vs. not" split, both branches are drawn. A flow that silently assumes "and the user is signed in" hides a branch that will become a bug.
- **Terminal states are named.** Where does a flow end? "User sees success screen" is a terminal state; so is "user sees refusal screen".

For AI products specifically, flow diagrams get busier than their deterministic equivalents because AI responses *branch at the model*. A summary action can produce: success, partial success (summary missing a section), refusal, over-limit (context too long), server error, and user-cancelled. Each of those is a distinct terminal state, each needs its own designed screen, and the flow diagram should show all six. See [Google PAIR's "Feedback + Control" chapter](https://pair.withgoogle.com/guidebook/patterns) for a treatment of the model-branching problem.

### Flow-diagram tools at founding stage

- [FigJam](https://help.figma.com/hc/en-us/categories/5721554872215-FigJam) — defaults because it is already in your Figma file. Fine for 3–7 screen flows.
- [Miro](https://miro.com/) — slightly better for larger flows or when the team is already in Miro.
- [Whimsical](https://whimsical.com/) — purpose-built flowcharts; fastest for complex branching.
- [Mermaid](https://mermaid.js.org/) in Markdown — valuable when the flow belongs in a design brief or engineering doc (Linear, Notion, GitHub) rather than in a Figma file. Mermaid flowcharts render in most engineering surfaces and travel with the source doc.

The right choice depends on where the flow will *live*. A flow in Figma travels with the design file. A Mermaid flow in a Linear ticket travels with the engineering work. Both are legitimate; the discipline is to put the flow where the people who will act on it will find it.

## The six-state coverage pattern

Every non-trivial screen in a product surface has to cover six states. Founding-stage teams commonly ship only one — the "happy path" success state — and wait for users to find the rest, usually a week after launch. The six states are:

### 1. Empty

The state before any data has been created, generated, or received. The empty state is the single most load-bearing screen in a new product because it is the *first thing a user sees inside the surface*. It has three jobs:

- Tell the user what the screen is for.
- Show them what the populated version looks like (without faking data they did not create).
- Give them the one action that moves them to populated.

For AI products the empty state is especially important — it is the primary surface where you *teach the user what the model can do* via example prompts. See [Microsoft HAX guideline 1](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/) and [Google PAIR's "Onboarding" chapter](https://pair.withgoogle.com/guidebook/patterns). An empty-state screen that only says "No projects yet" with a "Create project" button fails this bar for AI products — the user has not been taught what a project is for.

### 2. Loading

The state while the data is being fetched or generated. Covers everything from a 200 ms database query to a 30-second AI generation. [Nielsen's response-time research](https://www.nngroup.com/articles/response-times-3-important-limits/) is the canonical reference for the thresholds:

- Under 100 ms: feels instant; no loading state needed.
- 100 ms – 1 s: perceived as a slight delay; a subtle cue (button disabled, cursor change) is sufficient.
- 1 s – 10 s: perceived as a real wait; show a progress indicator, ideally with a sense of progress or a streaming surface.
- Over 10 s: user attention drifts; stream what you can, provide an escape (cancel), communicate ETA where possible.

For AI generations, two sub-patterns:

- **Streaming**. The response appears token-by-token. The loading state is the growing response itself. Discussed in detail in [`mod-104`](../mod-104-ai-specific-ux-patterns/).
- **Non-streaming with progress**. For batch or non-streaming responses, show intermediate progress ("Reading document..." → "Extracting clauses..." → "Generating summary...") where you have signal; avoid indeterminate spinners for long operations.

### 3. Error

The state when something went wrong. Nielsen's heuristic 9 ([chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md)) requires plain-language description + proposed recovery. For AI products, the error state is often several distinct screens because the error taxonomy is richer:

- **Network / server error** — standard retry affordance.
- **Rate-limit error** — tell the user when retry is possible.
- **Context-window / length error** — tell the user what to do (shorten input, split, pick a different model).
- **Model refusal** — a separate state (see below).
- **Model hallucination detected** — if you have detection, a specific state telling the user; if not, the trust affordances in [`mod-104`](../mod-104-ai-specific-ux-patterns/) are the design response.

Do not route all errors through a single "Something went wrong" screen. Users who can distinguish "the model refused" from "my internet dropped" make different next decisions.

### 4. Success

The happy path. Easy to design; easy to forget there are also five other states.

### 5. Permission-denied

The state when the user is signed in but does not have access to this resource. Common at founding stage for shared surfaces (shared project where the share link has been revoked, teammate invited them to a workspace they haven't joined, etc.). The screen should:

- Tell the user what resource they tried to access.
- Tell them who to contact for access, or how to request it.
- Not expose any content from the resource itself.

For AI products with agent-memory or cross-user context, permission-denied is especially important because the surface may have been configured to show data the current user does not have access to. See [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) on agent-memory consent flows.

### 6. Degraded

The state when the system is partly working but not fully. The most common degraded state in AI products is *the model is slow / unavailable, but the rest of the app works*. A degraded state should tell the user what is affected, let them do what they can do, and offer a path to retry. A system that drops the whole surface into an error state when only one service is down fails this heuristic.

Google PAIR's work on [AI reliability patterns](https://pair.withgoogle.com/guidebook/patterns) treats this as a dedicated surface design concern. Mature products (Stripe, Linear, Vercel) all have degraded-mode UX that is explicitly designed and communicated via status pages.

## The state-coverage board as an artifact

The **state-coverage board** is a Figma board (or a section within the main file) that places all six states side-by-side for each screen. The recommended shape is:

- One row per screen (empty, loading, error-categories-as-columns, success, permission-denied, degraded).
- Every state is at hi-fi (see [chapter 04](04-the-fidelity-ramp.md)) because engineering has to build each.
- Any state you have not designed gets a bright "Not covered" placeholder with a comment on why (e.g., "Permission-denied: only applies once sharing is shipped — defer to v2"). Explicit deferral is honest; silently missing states is a bug waiting to ship.

A reviewer should be able to scan the board horizontally per screen and confirm that each state is covered or explicitly deferred. The board is the single most useful artifact for the weekly design critique ([chapter 06](06-async-design-critique-without-peers.md)) — it surfaces all the places the Figma file was not covering.

## Grounding in the platform HIGs

Both Apple and Google publish extensive guidance on how their platforms handle common patterns. For a Founding Designer building a web-and/or-mobile product, the reading-list map is:

### [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

Essential sections:

- [Foundations](https://developer.apple.com/design/human-interface-guidelines/foundations) — the top-level principles.
- [Navigation](https://developer.apple.com/design/human-interface-guidelines/navigation-bars) and [Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars).
- [Loading](https://developer.apple.com/design/human-interface-guidelines/loading) and [Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators).
- [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts) for destructive confirmations and error handling.
- [Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) — the AI-specific guidance published alongside Apple Intelligence; essential if shipping on an Apple platform.
- [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) — the Apple-platform baseline; richer discussion in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

### [Material Design 3](https://m3.material.io/)

Essential sections:

- [Foundations — Design principles](https://m3.material.io/foundations).
- [Components — Buttons, Cards, Dialogs, Navigation, Text fields, Snackbars, Progress indicators](https://m3.material.io/components).
- [Styles — Colour, Elevation, Motion, Typography](https://m3.material.io/styles). Material 3's colour system (dynamic colour / Material You) is the most deeply developed public design-system treatment of accessible contrast and theming.
- [States — Interactive states](https://m3.material.io/foundations/interaction/states/overview).

The two systems overlap substantially on first principles (hierarchy, feedback, affordance, consistency) and diverge on specific component anatomy and motion signature. For a web product your shadcn / Radix / Tailwind stack (see [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/)) aligns more closely with Material's component model but adopts platform-neutral styling; for a native iOS product Apple HIG is authoritative; for native Android, Material.

The founding-stage reading move is to *know both exist and refer to them when ambiguous*, not to memorise them. When a design decision comes up (what should the snackbar duration be? where does the destructive action sit in an alert?), the HIGs have the vetted answer.

## Three state-coverage anti-patterns

### 1. "We'll design the error states later"

The team ships the success path; QA finds the missing error states in the week before launch; the error screens are designed in a panic and look like it. The fix is to make the state-coverage board a part of the weekly review artifact, so missing states are surfaced before engineering starts building.

### 2. One "generic error" screen for all errors

Every error routes to the same "Something went wrong. Please try again." screen. Nielsen heuristic 9 fails; users who could have recovered specifically cannot. The fix is the error taxonomy above and a dedicated screen per category.

### 3. Empty states that are not empty

The team ships an empty state with example data pre-populated to look populated. Users assume someone else can see their data; the empty state does not teach the user what to do. The fix is honest empty states that are *visibly* empty but actively instructive.

## What NOT to carry at this chapter's altitude

- *The specific AI-UX patterns on confidence, refusal, streaming, hallucination, citation* — [`mod-104`](../mod-104-ai-specific-ux-patterns/).
- *Agent / tool-call interaction and memory UX* — [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).
- *WCAG compliance mapping and specific accessibility criteria* — [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- *Design-system token structure and component architecture* — [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).

## Summary

- **Information architecture** at founding stage is small by construction. Name entities and containers in writing, defer premature containers, pick one primary navigation metaphor.
- **Flow diagrams** map the user journey across screens. Every screen on the diagram must correspond to a Figma frame; every transition must be labelled; branches and terminal states must be named explicitly. AI flows have more branches than deterministic flows.
- **Six state-coverage states**: empty, loading, error (sub-taxonomy for AI), success, permission-denied, degraded. The state-coverage board puts all six side-by-side per screen as a hi-fi artifact.
- **Platform HIGs** — [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) and [Material Design 3](https://m3.material.io/) — are the vetted references for component anatomy, motion, and interaction states. Know they exist; refer to them when ambiguous.

[Chapter 06](06-async-design-critique-without-peers.md) picks up the review question: once the state-coverage board is drawn, how do you run the design critique that pressure-tests it, with no peer designers on the team?
