# exercise-04: Design Ops Minimum Viable Workflow

**Estimated effort:** 3 hours

## Objective

Stand up the **minimum-viable design-ops system** for a 1–3 person design team at a seed-stage AI startup, grounded in [chapter 04](../04-design-ops-minimum-viable-workflow.md). The deliverable is a set of six concrete artefacts — file tree, library-versioning policy, naming conventions doc, acceptance-checklist card template, review-cadence calendar, and tools inventory — that collectively let a brand-new designer be productive on day one and onboarded within a week.

This exercise is explicitly about *restraint*. The goal is not to build the design-ops system a Series-C org would want; it is to build the smallest system that lets two designers ship coherent work without stepping on each other. Resist adding infrastructure beyond what [chapter 04](../04-design-ops-minimum-viable-workflow.md) names.

## Prerequisites

- Read [chapter 04 — Design Ops Minimum Viable Workflow](../04-design-ops-minimum-viable-workflow.md) in full.
- Read [chapter 03 — Design Review and Critique](../03-design-review-and-critique.md) for the review-cadence inputs to Part 5.
- A real Figma team you can create files in (free Starter or paid team plan). [Figma](https://www.figma.com/) <!-- needs-research: confirm URL -->.
- A workspace you can create a card template in — [Linear](https://linear.app/) <!-- needs-research: confirm URL -->, [Notion](https://www.notion.so/) <!-- needs-research: confirm URL -->, or [Asana](https://asana.com/) <!-- needs-research: confirm URL -->.
- Familiarity with the token system from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) and the handoff artefacts from [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/).
- A clear picture of the a11y pass criteria from [mod-109](../../mod-109-accessibility-and-inclusive-design/).

## Problem statement

You are the Founding Designer at a seed-stage AI startup. Designer #2 started last week. Both of you work across product and marketing surfaces (the "designer-1 owns product, designer-2 owns marketing" split is not real yet — in practice you are both touching everything). Shipping velocity is high, but you are already seeing the symptoms of no ops:

- Two Figma files called `Onboarding v2` live in two different places.
- Designer #2 renamed a library component; three product screens now have the wrong variant.
- A shipped flow had a contrast-ratio miss because nobody owned the a11y gate.
- Engineers are pinging both of you in Slack for handoff specs because there is no single place to look.
- There is no recurring design review. Critique happens ad-hoc in DMs.

The founder has asked you to "sort out how design works here" in the next sprint. You have **3 hours of focused time** — exactly enough to build the six artefacts in this exercise. The constraint is that the whole system must be lean enough that you are not spending more than ~2 hours/week maintaining it going forward.

**Default team shape (adapt if your real situation differs; name the differences at the top of your submission).**

- Founding Designer (you), ~80% of weekly cycles on product, ~20% on marketing.
- Designer #2 (hired 1–2 weeks ago), ~50/50 product and marketing.
- 4–8 engineers, 1 PM, 1 founder/CEO acting as product lead.
- Shipping weekly to a small design-partner cohort; public launch in ~2 months.
- Tooling budget cap: **< $500/month for the 2-designer team**, including everything (design tool, prototyping, project-tracking seats, handoff plugins, token pipeline).

## Requirements

### Part 1 — Figma file-tree (~30 min)

Create (or diagram if you cannot create in a real Figma team) the file-tree per [chapter 04](../04-design-ops-minimum-viable-workflow.md)'s suggested shape. At minimum:

- **7 top-level files/folders**, named per the `YYYY-QX` convention (e.g., `2026-Q1 — Onboarding Redesign`).
- Clear split between **product**, **marketing**, **brand/library**, **explorations**, and **archive**.
- Library file named explicitly and marked as the single source of truth (published library status visible in the screenshot).
- At least one file demonstrating the **explorations → active → archive** lifecycle from [chapter 04](../04-design-ops-minimum-viable-workflow.md).

Attach a screenshot of the file browser view. If you are diagramming (no live Figma team available), produce the tree in a Markdown bullet list *and* a visual diagram (any tool).

### Part 2 — Library-versioning policy (~20 min)

A **one-page** written policy (fits on a single screen, no scrolling at normal zoom) covering:

- Weekly release cadence — which day, what the release note looks like, where it is posted.
- Breaking-change heads-up — how far in advance, where announced, how acknowledged by consumers.
- Deprecated-component shape — how the component is marked, how long deprecation lasts before removal, what the migration path looks like.
- Named **library owner** — a specific designer (even if that is you). Include escalation path if the owner is on PTO.
- A sample **component deprecation note** (the exact copy a consumer sees on a deprecated component).
- A sample **breaking-change announcement** (the exact Slack / Linear message that goes out).

The one-page constraint is load-bearing. If it does not fit on one page, something is wrong — cut it.

### Part 3 — Naming conventions doc (~30 min)

A single doc covering naming for **components, variants, tokens, and files**, with:

- At least **3 worked examples per category** (so 12+ examples total) showing good names.
- Explicit **do / don't bullets** for each category (at least 2 do's and 2 don'ts per category).
- A short note on how the rules interact with the token pipeline from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) (e.g., Figma variable naming must map 1:1 to the CSS variable name in `tokens.css`).
- A note on how names survive export through the handoff pipeline in [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/) (e.g., frame names become the component-name hint for AI-assisted code generation).

Format: Markdown or a Notion doc. If Notion, export to PDF and attach.

### Part 4 — Acceptance-checklist card template (~45 min)

Build a real card template in [Linear](https://linear.app/) <!-- needs-research: confirm URL -->, [Notion](https://www.notion.so/) <!-- needs-research: confirm URL -->, or [Asana](https://asana.com/) <!-- needs-research: confirm URL --> with a checklist per workflow state:

- **Brief** (problem statement, success metric, scope, non-goals, stakeholder sign-off)
- **In-design** (explorations open, library components only, token compliance, variant coverage)
- **Craft-review** (critique signoff per [chapter 03](../03-design-review-and-critique.md), visual-polish pass, copy review)
- **Eng-reviewed** — this state **must** include:
  - **a11y pass** per [mod-109](../../mod-109-accessibility-and-inclusive-design/) (contrast ratios verified, keyboard flow checked, screen-reader labels present, focus states designed).
  - **handoff spec** per [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/) (component names match code, tokens referenced not inlined, interaction notes present, redlines where ambiguous).
- **Shipped** (release note drafted, analytics instrumented, rollback plan noted)
- **Retro** (what shipped vs. what was briefed, what to port back to the library, debt logged)

Each checklist must have **3–7 items** — never more. If a state has fewer than 3, you have under-specified it; more than 7, you are over-engineering.

Attach a screenshot of the template in the tool with the checklists expanded on at least two states.

### Part 5 — Review-cadence calendar (~20 min)

The **four recurring meetings** from [chapter 04](../04-design-ops-minimum-viable-workflow.md) placed on a sample week/month. For each meeting, specify:

- **Duration** (in minutes).
- **Attendees** by role (not by name).
- **Frequency** (weekly, bi-weekly, monthly — pick one per meeting).
- **Agenda template** — the fixed structure the meeting follows every time (3–6 bullets).
- **Owner** — who runs it.
- **Output artefact** — what gets written down after (a doc, a Linear ticket, a Figma comment, a decision log entry).

Deliverable format: a visual week-view or month-view (Google Calendar screenshot, Notion calendar, or a simple grid) **plus** the agenda templates listed out below the calendar.

Cross-reference [chapter 03](../03-design-review-and-critique.md) for how the critique meeting fits in; do not duplicate its content, just link.

### Part 6 — Tools inventory sheet (~25 min)

A single table of **6–8 tools** with columns:

| Tool | What it is for | Provisioning owner | Seat count | Monthly cost | Signup/doc link |

Rules:

- **Total monthly cost under $500** for the 2-designer team. Show the total at the bottom.
- Each row names a **specific person (or role)** as provisioning owner — not "the team."
- Each row has a **real signup / docs URL** (use `<!-- needs-research: confirm URL -->` where you're not sure of the exact URL or pricing tier).
- Cover at minimum: a design tool, a prototyping or AI-code tool per [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/), a project tracker, a doc/wiki tool, a handoff or token-pipeline tool, and an a11y audit tool per [mod-109](../../mod-109-accessibility-and-inclusive-design/).
- Flag any tool whose price scales dangerously past 3 seats (so you see the Series-A cliff coming).

If your inventory exceeds $500, cut until it fits. The budget is a forcing function — explain in one line per cut why you cut it.

## Starter guidance

- **The file tree is the single most important artefact.** It is what the next hire sees first and judges the design function on. Build it in a real Figma team, not a diagram, if at all possible. A diagram is a fallback, not the default.
- **Resist building design-ops infrastructure beyond what [chapter 04](../04-design-ops-minimum-viable-workflow.md) names.** You are building for a 1–3 person system, not a Series-C design-ops org. If you find yourself writing an RFC process, a Jira-to-Figma sync, or a weekly ops standup — stop. Those are future-you's problem.
- **Name a specific designer as "library owner," even if that designer is you.** The point of an owner is unambiguous responsibility. "The design team" is not an owner.
- **A checklist is cheaper than a meeting.** Design each state's checklist so a new hire could follow it alone without needing to ask. If a checklist item requires tribal knowledge, link to the doc that encodes the knowledge.
- **Tools inventory under $500/month is a forcing function.** Most teams default to "we need Figma + Linear + Notion + v0 + Mintlify + Loom + Maze + axe + Pitch + Framer + …". Pick the 6–8 that actually earn their seat cost. If it does not fit, something needs to go — and the exercise is to decide what.
- **Watch for the two failure modes.** (1) Over-engineering — you build a process that assumes a 5-designer team. (2) Under-specifying — you write "weekly review" with no agenda template, so the meeting decays in three weeks. Both are common; the chapter calls out the symptoms of each.
- **The "Eng-reviewed" checklist is where handoff coherence lives.** Treat the a11y and handoff-spec items as hard gates, not suggestions. A card does not move to Shipped without those checked.
- **Agenda templates are the difference between a ritual that sticks and one that dies.** Write them as if the owner is on PTO and someone else has to run the meeting from your template.

## Acceptance criteria

The exercise is complete when:

- The **file tree** exists in a real Figma team (or is evidenced by a diagram + screenshot) with the 7+ files/folders created and named per the `YYYY-QX` convention; the library file is marked as published.
- The **library-versioning policy** fits on one page and names a specific library owner, includes the sample deprecation note and the sample breaking-change announcement.
- The **naming-convention doc** covers components, variants, tokens, and files, with 3+ worked examples per category and explicit do/don't bullets.
- The **acceptance-checklist card template** exists in a real tool (Linear/Notion/Asana) with checklists per state (Brief → In-design → Craft-review → Eng-reviewed → Shipped → Retro), each with 3–7 items; "Eng-reviewed" explicitly includes the a11y pass per [mod-109](../../mod-109-accessibility-and-inclusive-design/) and handoff spec per [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/).
- The **review-cadence calendar** shows the four meetings from [chapter 04](../04-design-ops-minimum-viable-workflow.md) with durations, attendees, frequency, agenda templates, owner, and output artefact.
- The **tools inventory** has 6–8 tools, each with provisioning owner and monthly cost, totaling under $500/month for the 2-designer team.
- A new designer could be **onboarded in a day** using only these six artefacts, with no additional verbal walkthrough required beyond "read these in order."
- All six artefacts are screenshotted or linked in a single submission (a Notion page, a Markdown file with embedded images, or a shared folder).

## Stretch goals

- **Publish the `design-ops-kit` as a public template repo.** A Figma Community template for the file tree, a README with the policy + naming doc + cadence calendar, and the checklist card template as a Markdown file. Attribution-free so another founding designer can fork it.
- **Design and run a monthly design-system retro.** Write the agenda (what shipped, what regressed, what migrated, what to deprecate next month) and run it once with your real team. Attach the retro notes.
- **Build a Figma plugin or small script that enforces the naming rule on new frames.** Even a 50-line script that flags frames named `Frame 237` or `Untitled` is enough. Share the source.
- **Write the "what we are NOT building" list** from [chapter 04](../04-design-ops-minimum-viable-workflow.md) and defend each item in a 150-word note (e.g., "No design-system RFC process because at 2 designers the overhead exceeds the coordination benefit; we revisit at 4 designers.").
- **Build a short onboarding runbook** (first-day → first-week → first-month) for the next designer, grounded in the six artefacts above. The runbook should be a single doc that points at each artefact in the order a new hire needs them.
- **Produce a quarterly file-audit template** that checks for stale exploration files (last-edited > 60 days), triggers archive moves, and surfaces library components with zero instances. Run the audit once and attach the output.
