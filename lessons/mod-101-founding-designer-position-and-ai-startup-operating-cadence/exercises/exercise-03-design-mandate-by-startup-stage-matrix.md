# exercise-03: Design Mandate By Startup Stage Matrix

**Estimated effort:** 2 hours

## Objective

Build a **design mandate by stage matrix** for a specific AI startup — the six surfaces of the Founding Designer mandate, sequenced across its actual (or projected) stage trajectory, with the single stage-defining investment named at each stage and a defensible argument for the sequencing.

This exercise operationalises [chapter 04 — The AI-Startup Design Mandate, Sequenced by Stage](../04-design-mandate-and-startup-stage-matrix.md). It is the artifact you would bring to a strategy conversation with the CEO when discussing "what does good design look like through Series A."

## Prerequisites

- Read chapter 04 of this module in full.
- Read chapters 01 and 02 at skim level for context.
- Pick a target company for the exercise (same company as exercise 01 is fine; a different one is also fine). You need to be able to name or estimate its current stage (pre-seed / seed / Series A) and projected stage ~12 months out.

## Problem statement

Produce a single Markdown document, roughly 2 pages, titled `design-mandate-by-stage-matrix.md`, containing the three artifacts described in Requirements. Audience: CEO + Founding Designer; secondary audience: a recruiter or investor who may read the document when evaluating the design function.

## Requirements

### 1. The 6 × 3 stage-mandate matrix

Reproduce the matrix from chapter 04's "The stage-mandate matrix" section — **tailored to your target company**, not copy-pasted. Rows: the six surfaces (product surface, brand identity, marketing site, design system, pricing / onboarding / activation, hiring next designers). Columns: pre-seed, seed, Series A. Each cell is 1–3 bullet points of concrete, company-specific commitments or explicit non-commitments.

Where you deviate from the chapter-04 default (e.g. you pull a surface forward half a stage for a vertical B2B context), **mark the cell** with a short justification note (`*justified: regulated vertical requires refusal UX at pre-seed`).

### 2. Stage-defining investments

For each stage, write a one-sentence answer to the question *"what is the single thing design has to walk out of this stage having proven?"*. The answers should be sharp. Chapter 04 gives you the default framing (taste + feasibility / operating cadence / design function scales); your version should instantiate that framing on this specific company.

### 3. Risk and deviation notes

Write a short section (3–6 bullets) covering:

- Any surface where you deviated from the chapter-04 default sequencing. Justify.
- Any surface where you are at risk of a chapter-04 sequencing mistake (brand-first at pre-seed, premature design system, pricing-at-pre-seed, premature second-designer-hire, marketing-site-patching). Name the risk even if you are not currently making the mistake.
- Any surface where the target company's variant (dev-tool / consumer / vertical B2B) is explicitly reshaping your sequencing, per chapter 04's variants section.

## Starter guidance

- Resist filling in every cell. Some cells, by design, say "**not yet**" or "**explicitly deferred**" — those are valid entries and often the most load-bearing. A matrix where every cell is full is probably a matrix that is going to fail at all 18 cells.
- The matrix is strategic, not tactical. "AI-UX pattern catalog" is a correct seed-stage cell entry; "ship confidence-badge component" is not — that is a Linear ticket, not a mandate row.
- When in doubt about which stage a specific surface belongs at, ask *what does the fundraise this stage lands require to be true about design?* If the pre-seed pitch requires a brand book, you have made an error — pre-seed does not require a brand book.
- Assume the company will progress one stage every ~12 months. If the real trajectory is faster or slower, adjust the matrix dates accordingly and say so at the top.
- When a cell is "shared ownership" with a peer (e.g. pricing page with GTM; consent flow with privacy-eng peer), say so in the cell. That is where chapter 01's deferral contract starts to pay off.

## Acceptance criteria

Your document is complete when:

- It is a single Markdown file, roughly 2 pages, titled `design-mandate-by-stage-matrix.md`.
- The matrix has 6 rows (the six surfaces) and 3 columns (pre-seed, seed, Series A), fully populated.
- At least two cells are explicit "not yet" / deferred entries.
- The stage-defining investment per stage is named in one sentence each.
- At least one deviation from the chapter-04 default is explicitly marked and justified.
- The risk and deviation notes name at least two of the five chapter-04 sequencing mistakes.
- A reader who has not read chapter 04 could tell, from reading the document alone, what the design function will be doing in the next 12–18 months and what it explicitly will not be doing.

## Stretch goals

- **Hours budget.** Add an estimated hours-per-week budget to each cell, with the total per column adding up to one designer's realistic workweek (~35–40 focused hours after meetings, per chapter 02). If the total exceeds 40, the matrix is not yet honest; rebalance.
- **Hiring trigger.** Add a specific named trigger for when the second designer gets hired — the signals from chapter 04's premature-hire anti-pattern (PMF visible, design system v0.1 shipped, Founding Designer time-bound). Write this as a boolean the team can check.
- **Retro schedule.** Add dates for a planned retro on the matrix at each stage boundary — specifically the question "what surface did we under-invest in that we now need to repay" — so the document becomes a living artifact, not a one-off plan.
