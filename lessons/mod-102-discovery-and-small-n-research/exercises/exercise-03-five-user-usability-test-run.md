# exercise-03: Five User Usability Test Run

**Estimated effort:** 4 hours (plan + run 3+ sessions + synthesise). Longer if running the full round of five.

## Objective

Run **at least three sessions of a five-user usability test** on a prototype or live AI product surface, score the sessions against a pre-written rubric, and produce a short synthesis that would feed directly into next week's design brief ([chapter 06](../06-evidence-to-decision-handoff.md)). The point of the exercise is the *discipline of pre-written success criteria and in-session scoring*, not the volume of participants — you can run more than three if logistics allow.

## Prerequisites

- Read [chapter 03 — Five-User Usability Tests](../03-five-user-usability-tests.md) and [chapter 05 — The Research-Tool Stack](../05-research-tool-stack.md).
- Review Nielsen's [*Why You Only Need to Test with 5 Users*](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) and [Severity Ratings for Usability Problems](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/).
- Pick a prototype or product surface. Options:
  1. **Your own prototype** — a Figma prototype or a working build you have access to.
  2. **A live AI product** — pick a specific flow (e.g., first-time onboarding for a public AI product like Claude.ai, ChatGPT, Perplexity, Cursor, v0) and treat it as the surface under test. If using a competitor as the surface, note it in the deliverable so a reader knows the context.
  3. **A paired prototype** — pair with a classmate / colleague and test each other's prototypes.
- Line up **3–5 participants.** Direct-recruit from your network for the exercise; in a real engagement you would use the mix from [chapter 05](../05-research-tool-stack.md).

## Problem statement

Design a 45-minute usability session with **three to six tasks** for the chosen surface. Run the session with at least three participants. Score every task × user cell against a pre-written rubric. Produce a synthesis note that could be filed in a research repository and cited in a design brief.

The session structure follows chapter 03: 0–5 context / consent, 5–10 background, 10–40 tasks (think-aloud), 40–45 debrief. Record (with consent) using Zoom, Lookback, or OBS.

## Requirements

### Pre-session artifacts (produced before you run session 1)

- **Task cards.** 3–6 tasks, each with the four components from chapter 03: context, goal, starting state, success criteria. At least one task must be an **AI-specific task** from chapter 03's catalogue (trust, refusal, source-check, streaming, memory).
- **Scoring rubric** (one shared Google Sheet / Dovetail board). Columns: task, participant, completion (success / partial / failure / abandoned), time on task, assists, severity (cosmetic / minor / major / catastrophic), AI-specific behaviour (accept / edit / reject / regenerate / N-A), notes.
- **Consent script** and **recording plan.** One paragraph you will read at the start of each session.
- **Prediction row.** For each task, your written prediction of what you expect to happen (completion rate, time on task). This is the falsifiable commitment that distinguishes the test from a demo.

### During the sessions

- Score the rubric in real time or within 15 minutes of the session. A rubric written 24 hours later is partially invented.
- Note at least one **quote** per session that you would tag in Dovetail — the participant's own words, verbatim.
- When a participant gets stuck, keep the facilitator discipline from chapter 03: *do not solve the task for them*; reflect ("what would you do if I weren't here?"). If you break the discipline and help, note it in the rubric's assists column.

### Post-run synthesis (one page)

- **Pass / fail summary.** For each task, how many of N participants completed. Shown as `N of M` counts, not percentages (per [chapter 04](../04-small-n-analytics-and-session-replay.md)'s small-N discipline).
- **Top three problems** found across the sessions, ranked by severity. For each: the task it occurred on, the number of participants affected, a representative quote, the proposed design change.
- **AI-specific findings.** For your AI task(s), what did participants do? Did they verify? Edit? Trust the output unconditionally? One short paragraph.
- **Prediction audit.** For each task, compare prediction vs. actual. Which were right? Which were wrong? *Wrong predictions are the most valuable finding* — they are the places your mental model needs updating.
- **Next design brief inputs.** Two or three concrete items from the findings that you would hand to engineering next sprint. Linked format: *problem (evidence)* → *proposed change*.

## Starter guidance

- **Write the success criteria before the first session.** This is non-negotiable. If you cannot write a success criterion, the task is probably too vague — rephrase it until you can.
- Keep the task cards on a **separate artifact** (not read from your laptop). A printed card or a shared doc the participant can read themselves prevents you from unconsciously re-reading the task differently each session.
- The hardest in-session discipline is *silence while the participant struggles*. Practice counting to five silently before you intervene; most participants will self-recover inside those five seconds and the finding is stronger.
- When writing the synthesis, resist the pull to **average** across participants. "3 of 5 users could not find the export button" is a finding; "users had moderate difficulty with export" is noise.
- If you only manage 3 participants instead of 5, say so; do not pretend you have 5. Three is enough for this exercise; five is the *production* target.

## Acceptance criteria

The deliverable is complete when:

- Task cards (3–6 tasks) are submitted, each with context, goal, starting state, and success criteria.
- At least one task is from chapter 03's AI-specific catalogue.
- Each task has a pre-written prediction of outcome.
- A completed scoring rubric covers every task × participant cell for at least 3 participants.
- A one-page synthesis includes: `N of M` pass / fail counts, top three problems with severity + quote + proposed change, AI-specific findings paragraph, prediction audit, and 2–3 next-brief inputs.
- At least one quote per session is captured verbatim.
- The synthesis is readable in under 5 minutes by someone who did not watch the sessions.

## Stretch goals

- Run the **full five-user round** instead of three. Compare: did users 4 and 5 produce any genuinely new problems, or did Nielsen's "diminishing returns" curve hold on your surface?
- Run a **second round** of five after a redesign addressing the top problem. Compare round-1 and round-2 outcomes for the same task. This is the compounding pattern chapter 03 argues for.
- Run one session **unmoderated via Maze** (recruit through User Interviews or your network) for the same task set and compare the signal quality to the moderated sessions. Write a one-paragraph note on where Maze's data was sharper and where it was weaker than Lookback's.
- Convert the synthesis into a **Dovetail-structured** write-up with tagged clips, even if the clips live only in a Google Drive folder referenced by timestamp. Practice the tag taxonomy from [chapter 05](../05-research-tool-stack.md).
- Pair with a peer for a **moderation review** — watch 10 minutes of each other's session recordings and give each other three specific pieces of feedback on moderation technique (silence, leading questions, task re-reads).
