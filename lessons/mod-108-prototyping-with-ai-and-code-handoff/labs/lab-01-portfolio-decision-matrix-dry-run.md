# lab-01: Portfolio Decision-Matrix Dry Run — 10 Scenarios, Four Questions, One Rule

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end). No paid tool accounts required; the whole lab is paper-and-markdown.

## Objective

Rehearse chapter 01's **four decision questions** — *audience*, *fidelity*, *scope*, *survive* — across **ten realistic founding-designer scenarios** and produce a single `portfolio-decision-matrix.md` file that pairs each scenario with the right tool (or pair of tools, where the right answer is two artefacts for two audiences), the one-sentence justification, and the explicitly-named anti-pattern each scenario is most likely to fall into. Then compress the ten decisions into a **one-page personal decision rule** — the artefact you tape above your monitor so the picks take under sixty seconds in real life.

This lab is the **portfolio-decision-rehearsal companion** to chapters 01–03. Where [exercise-01](../exercises/exercise-01-figma-make-and-v0-side-by-side-prototype.md) runs Figma Make and v0 on one real component (comparing output quality), [exercise-02](../exercises/exercise-02-lovable-full-app-prototype-run.md) ships a real Lovable flow, and [exercise-03](../exercises/exercise-03-framer-ai-marketing-site-spike.md) ships a real Framer site, this lab trains the **pre-tool decision** — the thirty-second call that happens *before* the designer opens any of the five tools. That decision is the single highest-leverage habit in the chapter-01 portfolio skill, and it is almost never trained in isolation.

Doing this lab before the exercises means the exercises are run against the right tool from the start. Doing it after means the muscle-memory for "which tool, for which job" catches up to the hands-on work.

## Prerequisites

- Read [chapter 01 — The AI-Prototype Portfolio](../01-the-ai-prototype-portfolio.md) in full. Skim [chapter 02 — Figma Make and Vercel v0](../02-figma-make-and-vercel-v0.md) and [chapter 03 — Lovable, Framer AI, and Anthropic Artifacts](../03-lovable-framer-ai-and-artifacts.md) for the when-it-shines / when-it-fails sections.
- A plaintext editor and ~60 minutes of quiet time.
- **No** tool accounts required — the lab is paper-only.
- Optional: your own product's one-sentence positioning handy, so the scenarios can be adapted to your context in Step 7.

## What you will produce

One file: `portfolio-decision-matrix.md`, roughly 2–3 pages, with:

- A **10-row decision matrix** — one row per scenario, with columns for the four questions, the picked tool(s), a one-sentence "why", and the most-likely-named anti-pattern.
- A **synthesis** paragraph on which of the four questions did the most work across the ten scenarios, and which anti-patterns showed up most.
- A **one-page personal decision rule** — a compressed artefact of ~six lines that picks the right tool in under a minute on scenarios you have not seen before.
- A **two-item cross-check** list — two scenarios from the ten where you are *least* sure of the answer, flagged for the first time you actually run those tools on a real task.

---

## Steps

### Step 1 — Scaffold the file (5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-108-labs/lab-01 && cd ~/mod-108-labs/lab-01
touch portfolio-decision-matrix.md
```

Paste in the scaffold:

```markdown
# Portfolio Decision Matrix — 10 Scenarios

Chapter references: `01-the-ai-prototype-portfolio.md`,
`02-figma-make-and-vercel-v0.md`,
`03-lovable-framer-ai-and-artifacts.md`.

Decode date: <YYYY-MM-DD>.

## The four decision questions (chapter 01)

1. Who is the audience? (engineer / founder / investor / customer / self)
2. What is the fidelity target? (lo-fi / mid-fi / hi-fi)
3. What is the scope? (component / single screen / multi-screen flow / whole site)
4. Does the output need to survive?
   (yes, as production code / yes, as persistent Figma / yes, as live site / no, throwaway)

## Decision matrix

| # | Scenario (one-line) | Q1 audience | Q2 fidelity | Q3 scope | Q4 survive | Tool(s) picked | One-sentence why | Most-likely anti-pattern to avoid |
|---|---------------------|-------------|-------------|----------|------------|----------------|-------------------|-----------------------------------|
| 1 | | | | | | | | |
| 2 | | | | | | | | |
| 3 | | | | | | | | |
| 4 | | | | | | | | |
| 5 | | | | | | | | |
| 6 | | | | | | | | |
| 7 | | | | | | | | |
| 8 | | | | | | | | |
| 9 | | | | | | | | |
| 10 | | | | | | | | |

## Synthesis

- Which of the four questions did the most work across the ten scenarios?
- Which anti-patterns showed up most?
- Which scenarios required *two* tools (two audiences, two artefacts)?

## Personal decision rule (one page)

<six to eight lines you would tape above your monitor>

## Cross-check list

Two scenarios I am least sure of; flag for the first real-task use.

1.
2.
```

**Expected output:** `portfolio-decision-matrix.md` scaffolded with the ten blank rows.

### Step 2 — Decode scenarios 1–4 (the "founder this afternoon" cases) (15 min)

Paste the four scenarios below into the matrix, one row each. For each, answer the four questions, pick the tool(s), write the one-sentence why, and name the most-likely anti-pattern. Keep each cell to a short phrase; direct quotes from the chapters in quotes where useful.

> **Scenario 1.** Monday 09:00. Founder: "Can you have something I can look at by end of day for the new projects workspace — list view, detail view, create flow, three screens?"

> **Scenario 2.** Tuesday 11:00. You are deciding, for yourself, which of three dashboard-header layouts to commit to before any of them hit engineering. You want to compare them side-by-side inside the Figma file.

> **Scenario 3.** Wednesday 14:00. The founder messages on Slack: "Would the primary action on the settings page work better in the top-right or the bottom-right? Quick mockup?"

> **Scenario 4.** Thursday 10:00. Engineering is starting on the `AgentToolCard` component next sprint. You have a decided design in Figma; you want the engineering team to have JSX they can start from on day one of their sprint.

The chapter-01 answers for each (summarised; your matrix fills in the full why / anti-pattern):

- **Scenario 1** — **Lovable**. Multi-screen flow, founder audience, mid-to-hi fidelity, deliberately throwaway. The chapter 01 "worked example" is this scenario almost verbatim — note that the correct answer is actually **two artefacts**: Lovable for the founder *and* a separate v0 pass for the components engineering will merge, because "trying to ship one artefact to both audiences" is the named anti-pattern. If you wrote only Lovable in the "tool picked" cell, go back and add v0; if you wrote only v0, go back and add Lovable.
- **Scenario 2** — **Figma Make**. Self-audience, lo-fi-to-mid-fi, single-screen scope, persistent-in-the-file lifespan. The three-to-five-variant generate-pick-redraw loop (chapter 02) is the right habit here. Anti-pattern to flag: "accepting the first output" and "Figma Make is as good as drawing it myself".
- **Scenario 3** — **Artifacts**. Conversational, lo-fi-to-mid-fi, single-screen, throwaway in minutes-to-hours. The chapter-03 "quick mockup in Slack moment". Anti-pattern to flag: "I live in Artifacts now" is a *risk* if this becomes a habit, not a failure for this one-off.
- **Scenario 4** — **v0**. Engineer audience, mid-fi-to-hi-fi, component-scope, output survives as production code. The five-part v0 prompt (component scope, props, visual direction, interaction, stack) is the chapter-02 discipline. Anti-pattern to flag: "I'll just do the whole thing in v0" — scenario 4 is one component and stays one component; if the scope grows to "the whole workspace", reach for Lovable or hand to engineering.

**Expected output:** Rows 1–4 of the matrix filled in. Each row's "why" cell is one sentence; each "anti-pattern" cell names one of the five explicitly-named chapter-01-or-02 anti-patterns.

### Step 3 — Decode scenarios 5–7 (the "marketing, investor, and self" cases) (15 min)

> **Scenario 5.** Friday 09:00. The company needs a `yourstartup.com` landing page with a wait-list signup, published this week. Hero, two feature bands, pricing page with three tiers, FAQ, CTA footer.

> **Scenario 6.** Friday 15:00. An investor meeting is on Monday 10:00; the investor expects a browser URL they can click through, not a slide deck. The product's happy path — signup, onboarding, first-value — needs to feel real.

> **Scenario 7.** Saturday 11:00. You are sketching three alternative shapes for an `AgentToolCard` *for yourself only* — a "what if this were a compact inline chip" vs. "what if it were a two-row expandable card" vs. "what if it were a sidebar-pinned surface". No one else sees these for at least a day.

Decode:

- **Scenario 5** — **Framer AI**. User/prospect audience, hi-fi site-scope, persistent lifespan ("often the real marketing site until Series A"). Anti-pattern to flag: **"Framer is for everything, we don't need Next.js"** — Framer is the right pick for the marketing site; the moment anyone suggests shipping the *product* on the same Framer project, refer them to chapter 03 and the "we already have one site" trap.
- **Scenario 6** — **Lovable**. Investor audience, hi-fi flow-scope, lifespan is deliberately **throwaway after the Monday meeting** — the URL lives a demo window; the code is backup. Anti-pattern to flag: **"The Lovable code is the starting point for production"** — the Monday-afternoon temptation to "just keep building on this" is exactly the chapter-03 twelve-week trap.
- **Scenario 7** — **Figma Make** (or **Artifacts** if you are mid-conversation with Claude already). Self-audience, lo-fi-to-mid-fi, component-scope, lifespan hours-to-days. If the exploration is inside Figma anyway (because the design-system tokens are there and the sketch wants to use them), Figma Make wins. If the exploration is inside a Claude conversation (because the sketch is one of twenty back-and-forth ideas), Artifacts wins — but the surviving idea moves to Figma before the day ends.

**Expected output:** Rows 5–7 filled in.

### Step 4 — Decode scenarios 8–10 (the "edge cases and traps" cases) (15 min)

> **Scenario 8.** Monday 10:00. The engineering team needs to add a `ConversationList` component that fetches paginated conversation history, handles scroll-virtualisation for 10,000 items, wires into the existing WebSocket for live updates, and surfaces unread counts.

> **Scenario 9.** Tuesday 14:00. A user-research session is scheduled for Thursday with four small-law-firm prospects. You need a clickable three-screen prototype that actually saves state between sessions — so the prospect can upload a PDF, come back the next day in the session, and see their uploaded PDF still there.

> **Scenario 10.** Wednesday 16:00. The founder has read a blog post and says: "Let's just do all of our product work in Framer AI going forward — it's faster than Figma, and the engineers can migrate to Next.js later."

Decode:

- **Scenario 8** — **None of the five.** This is **engineering's component** per chapter 04's four-question decision rule — it fails Q1 (not presentational — fetches, paginates, virtualises, manages state), fails Q2 (application layer with data shape), and depending on the surface may fail Q3 (not reversible if the app's data model is extended). The designer **writes the spec** (chapter 05); v0 or Figma Make may produce a visual reference artefact in support of the spec, but the implementation is engineering's. Note the question's phrasing ("the engineering team needs to add") — the chapter-01 scenario is already engineering's. Anti-pattern to flag: **"I'll just do the whole thing in v0"** — v0 can produce the component shape per screen but not the real data model; the output becomes a wall of mocked-data JSX that is more effort to clean up than to re-author.
- **Scenario 9** — **Lovable**. Customer-in-research audience, hi-fi flow-scope, lifespan is **days** (Thursday's session plus a week of post-session review). The Supabase wiring is exactly what lets state persist between the prospect's uploads and the follow-up session; chapter 03 names "research-session prototypes" as a Lovable sweet spot. Anti-pattern to flag: **"The Lovable code is the starting point for production"** — the research artefact is a research artefact; it is not the real app.
- **Scenario 10** — **The founder is proposing an anti-pattern.** Chapter 03's named trap: **"Framer is for everything, we don't need Next.js"**. The specific response: "Framer is a site platform; the moment the product needs authenticated users, server-side logic, or a real database, Framer is the wrong platform." Separate the surfaces — Framer for marketing, Next.js (or the team's chosen app framework) for the product. The tool-picked cell in this row is **not a tool** — it is a **boundary call**: refuse the scope creep, defend the architecture, cite chapter 03.

**Expected output:** Rows 8–10 filled in. Row 10's "tool picked" cell explicitly reads something like "Refuse — Framer for marketing, Next.js for product" rather than naming a tool.

### Step 5 — Synthesis (5 min)

Fill in the three synthesis prompts in the scaffold.

**Which of the four questions did the most work?** For the ten scenarios above, usually **Q3 (scope)** and **Q1 (audience)** do the most work; Q2 (fidelity) tends to follow from them; Q4 (survive) is the decisive one for two scenarios (scenario 4 and scenario 6) and a wash for the rest. Your mileage may vary — write what *your* ten rows show, not what you expect.

**Which anti-patterns showed up most?** Across the ten, the most common tends to be **"I'll just do the whole thing in v0"** (scenarios 1 and 8 both tempt it) and **"The Lovable code is the starting point for production"** (scenarios 1, 6, 9 all tempt it). "Framer for everything" lands exactly once (scenario 10) but is the one that does the most damage when it happens, because it is architectural.

**Which scenarios required two tools?** Scenario 1 ("projects workspace this afternoon") is the clean two-artefact case — Lovable for the founder and v0 for engineering, named anti-pattern "trying to ship one artefact to both audiences". Scenario 4 can also be two if the engineering team wants a short visual reference alongside the v0 JSX (Figma Make frame linked from the PR); scenario 7 can also be two if the self-sketch moves from Artifacts to Figma Make on the same day.

**Expected output:** Three synthesis bullets or paragraphs. One paragraph each is enough; the point is to make the pattern explicit so Step 6 can compress it.

### Step 6 — Write the personal decision rule (10 min)

The point of the matrix is not the matrix — it is the compressed six-to-eight-line rule the matrix teaches you.

Write it in the scaffold's "Personal decision rule" section. It should be **short enough to tape above your monitor**, specific enough to resolve the next unseen scenario in under a minute.

A strong shape (yours will differ):

```markdown
## Personal decision rule (one page)

- Audience is **engineer, output lives as code** → **v0** (or **Cursor** if you are shipping it yourself per chapter 04).
- Audience is **founder, output is a flow for them to click through** → **Lovable** — URL to the founder, repo stays backup.
- Audience is **investor or customer, output is a clickable demo** → **Lovable**.
- Audience is **user/prospect, output is a marketing site** → **Framer AI**. Do **not** put product surfaces on Framer.
- Audience is **self, output is persistent-in-the-Figma-file exploration** → **Figma Make**. Generate 3–5, redraw the winner.
- Audience is **self, output is a sixty-second throwaway in a Claude conversation** → **Artifacts**. Move the survivor to Figma or v0 before the day ends.
- Two audiences (e.g., founder *and* engineering today) → **two artefacts**. Lovable for the founder, v0 for engineering; do **not** try to ship one artefact to both.
- If the scope grew mid-task from "a component" to "a flow" or "an app" → **stop, re-run the four questions**, hand off if the new scope fails the chapter-04 four-question decision rule.
```

Rules for writing yours:

- **No fewer than six lines, no more than ten.** If it is longer, you are listing exceptions, not rules; the rules go here, the exceptions live in the matrix and come back when they fire.
- **Each line names the tool and the one disqualifier** (what you would *not* use that tool for) in the same breath. "v0 for components, not flows" beats "v0 is good at components."
- **The two-audience rule gets its own line.** It is the single most-missed call in practice.
- **The scope-grew rule gets its own line.** Chapter 04's anti-pattern "the task grew during implementation" is the companion.

**Expected output:** Your personal decision rule filled in. Six to ten lines. You should be able to read it aloud in twenty seconds.

### Step 7 — The two-item cross-check list (5 min)

Pick **two** of the ten scenarios where, if you are honest with yourself, you are **least sure** of the answer — where you wrote the right thing on paper but would still feel uncertain the first time it came up in real work.

Common candidates:

- **Scenario 7** (self-sketch — Figma Make vs. Artifacts) — the two-tool case where either answer is defensible and the right call depends on where you *already* are.
- **Scenario 8** (engineering's component with mocked data — hand off vs. produce a v0 visual reference) — the four-question chapter-04 rule is the gate, but the temptation to "just produce a v0 of it anyway" is real.
- **Scenario 4** (one-component engineering handoff via v0) — the question is usually not *whether* v0, it is *whether the v0 output is handed off directly or paired with a short Figma Make frame and a spec doc*.

Write each of your two in the cross-check list with:

- **The scenario number and one-line summary.**
- **The two candidate tools or dispositions you flipped between.**
- **The condition under which the answer flips** — one sentence. "If I'm already in a Claude conversation when the sketch request comes up, Artifacts; if I'm already in Figma, Figma Make."

The cross-check list is the thing you check **after the first real task that matches** — "Did the call I wrote in lab-01 hold up when I actually did it?" The answer is the signal; if it did, the rule is sound; if it did not, the rule needs one line adjusted.

**Expected output:** Two cross-check items filled in at the bottom of the file.

### Step 8 — Checkpoint (5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All ten rows of the matrix have every column filled in — no blanks. Scenario 10's "tool picked" cell reads as a boundary call, not a tool, and that is correct.
- [ ] Every row names **one** chapter-01-or-02-or-03 explicitly-named anti-pattern in the final column. "Accepting the first output", "I'll just do the whole thing in v0", "The Lovable code is the starting point for production", "Framer is for everything, we don't need Next.js", "Figma Make is as good as drawing it myself", "I live in Artifacts now", and "trying to ship one artefact to both audiences" are the seven named in the chapters.
- [ ] The synthesis names which of the four questions did the most work, which anti-patterns showed up most, and which scenarios needed two tools.
- [ ] The personal decision rule is six-to-ten lines, specific, and readable aloud in twenty seconds.
- [ ] Two cross-check items are named with a specific condition under which each one's answer would flip.
- [ ] The whole deliverable fits in 2–3 pages of Markdown and reads in five minutes.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Add two scenarios from your own week.** The ten in this lab are chapter-shaped; your tenth client / your Thursday founder / your Friday-afternoon slack thread almost certainly produces a scenario the ten do not. Add rows 11 and 12 from your real life. Note any anti-pattern you almost fell into on the real task but caught because the rule was already written.
- **Run it against the role-drift signal.** For each of your ten rows, mark whether the *correct* answer is "designer ships the tool's output" or "designer hands the output to engineering". Count the split. If the count is seven-or-more "designer ships", you may be drifting toward chapter 07's *Concede* stance; if it is zero-or-one "designer ships", you may have under-used the chapter-04 Cursor lane. The healthy split is roughly 2:8 or 3:7 — "designer ships" is the smaller lane on most weeks per chapter 04.
- **Pair with a learner** — each of you fills the matrix independently and then compares. Where you disagree on the right tool for a scenario (especially scenarios 7 and 8), the disagreement is the lesson. One of you probably weighted Q3 (scope) more and the other weighted Q4 (survive) more; both are defensible; the question is *which one is the right weight in your actual week*.
- **Walk the matrix with a founder or a lead engineer** and ask them to pick the tool for each scenario. The gap between their picks and yours is a legibility artefact — if the founder picks Lovable for scenario 4 (where you picked v0), there is a conversation to have about what engineering actually wants from design handoff.
- **Rewrite the personal decision rule in your product's language.** "Audience is engineer" becomes "the audience is Rafa or Priya"; "output is a marketing site" becomes "the output lives at `brief.lawyers`". The specificity accelerates recall under pressure; the tape-above-the-monitor version should read like a note *to you*, not a rule book.
- **Audit the rule after thirty days.** Mark every time you consulted it in the thirty days after writing it, and whether the call it gave you was the right one. More than three misses in the month means a line of the rule is wrong; rewrite it. Fewer than three means the rule is sound and should be pinned in the design-ops doc for the next designer on the team.

## What this lab is not

- **It is not [exercise-01](../exercises/exercise-01-figma-make-and-v0-side-by-side-prototype.md).** Exercise-01 runs Figma Make and v0 on **one real component**, compares the outputs, and writes a decision rule for that component's kind. This lab decodes **ten scenarios across all five tools on paper** and writes a decision rule for scenario *shapes*, not component outputs. Doing both produces a per-component decision rule (exercise-01) and a per-scenario decision rule (this lab) that reinforce each other.
- **It is not [exercise-02](../exercises/exercise-02-lovable-full-app-prototype-run.md), [exercise-03](../exercises/exercise-03-framer-ai-marketing-site-spike.md), or [exercise-04](../exercises/exercise-04-cursor-design-engineer-component-ship.md).** Those run specific tools on specific real tasks. This lab is the pre-task call — picking which of those exercises' tools you reach for in the first place.
- **It is not a tool capability review.** The lab does not teach you how to prompt Figma Make, how to deploy a Framer site, or how to iterate in v0's chat. Those are the chapter-02-and-03 depth treatments. The lab trains the one habit *upstream* of all of them.
- **It is not research.** Ten scenarios are illustrative, not representative. Your actual week may produce a scenario distribution the chapter did not anticipate; that is a sign to add rows, not a sign the rule is wrong.
- **It is not the audit rubric** from chapter 07. Picking the right tool is a *pre-ship* decision; the audit rubric is the *before-ship* check. The two live at opposite ends of the prototyping workflow. See [exercise-06](../exercises/exercise-06-ai-prototype-quality-audit-rubric.md) for the audit side.
