# exercise-04: Cursor Design-Engineer Component Ship

**Estimated effort:** 3 hours

## Objective

Ship **one real component from design to merged PR** in Cursor — without delegating to engineering — following the 90-minute workflow from chapter 04. The exercise builds the design-engineer-hybrid muscle: the specific sequence of decisions that lets a Founding Designer land a presentational component on `main` with the same bar an engineer would apply.

This exercise is deliberately scoped to a *presentational, reversible, in-DS-layer* component. The decision-rule table from chapter 04 is the gate — if the component you pick does not pass all four questions, pick a different one.

## Prerequisites

- Read [chapter 04 — Cursor as the Design-Engineer-Hybrid Environment](../04-cursor-design-engineer-environment.md).
- [Cursor](https://cursor.com/) <!-- needs-research: confirm current Cursor URL --> installed (or [Windsurf](https://codeium.com/windsurf) <!-- needs-research: confirm current Windsurf URL --> / [Zed](https://zed.dev/) <!-- needs-research: confirm Zed URL --> / [Claude Code](https://www.anthropic.com/claude-code) <!-- needs-research: confirm Claude Code URL --> — name which you're using in the reflection).
- Your product's repo cloned locally, with a working dev environment — `pnpm install`, `pnpm dev` (or equivalent) runs.
- The design-system stack from [mod-107 exercise 05](../../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-05-shadcn-radix-tailwind-stack-adoption-and-exceptions.md) wired up — shadcn + Radix + Tailwind + tokens.
- Your component inventory from [mod-107 exercise 01](../../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-01-component-inventory-and-naming.md) — one of the "flag for add" or "TBD" rows is the candidate for this exercise.

## Problem statement

You have the Cursor skills to ship presentational components directly. The founder has asked for a new component this week. The choice is: (a) hand a spec to engineering and wait for implementation, or (b) author the component yourself in Cursor and open the PR.

Part of this exercise is **picking the right (a)/(b) call**, and part is doing the (b) work cleanly. The judgement is as important as the execution.

## Requirements

### Part 1 — pick the right component (~15 min)

From the inventory, pick a component that passes all four decision questions from chapter 04:

1. **Is the component strictly presentational?** (If no, hand to engineering.)
2. **Is it in `components/ui/` or `components/app/` presentational layer?** (If not, hand to engineering.)
3. **Is the change reversible — one commit revert?** (If no, hand to engineering.)
4. **Do I have 3-hour capacity today?** (If no, hand to engineering, write the spec.)

Good candidates: `EmptyState`, `PageHeader`, `Breadcrumbs`, `StatusBadge`, `Avatar`, `UsageQuotaBar`, `CitationChip`, `KeyboardHint`, `Separator`, `Spinner`. Weak candidates: anything that fetches data, manages app state, or touches authentication.

Write down the answer to each of the four questions and the chosen component. If this step takes more than 15 minutes, you're trying to defend a borderline component — pick a different one.

### Part 2 — design decision before Cursor (~20 min)

Do not open Cursor yet. Decide the design first, in Figma or on paper:

- **Draw the component in all its states.** Default, variants, hover, focus, disabled, loading (if applicable).
- **Name every token.** Every colour, spacing, type size should be a named token from your tokens file. Write them down next to each decision.
- **Spec the prop API.** What props does the component accept? What are their types? What are the sensible defaults?
- **Decide the accessibility story.** Is this a semantic `button`? A `region` landmark? A list? A heading? Which ARIA attributes?

The chapter-04 warning applies: **the designer makes the design decisions before the IDE opens**. If you prompt Cursor without a drawn design, you are delegating the design to the model.

### Part 3 — the 90-minute Cursor session (~90 min)

Follow the chapter-04 worked session:

**0–10 min — setup.** Clone the latest `main`. Create a branch: `feat/<component-name>`. Open the design in a side panel. Open a sibling component in the repo for pattern reference.

**10–30 min — generate first draft.** Paste the design decision and the pattern reference into Cursor's chat. Prompt specifically. Accept a diff only after reading it line-by-line. Save the file.

**30–50 min — render and iterate.** Add the component to your design-system catalog page. Verify in the browser; verify in both themes. Iterate on specifics.

**50–70 min — hardening.** Keyboard tests. Screen-reader tests. `pnpm lint` passes. `pnpm test` passes (if there are tests). Visual check at narrow viewport. Accessibility lint (`jsx-a11y`) and runtime check (`axe-core` on the catalog page).

**70–90 min — commit, PR, inventory.** Commit in a few named chunks. Add the row to `DESIGN_SYSTEM.md`'s inventory table. Push, open the PR with light + dark screenshots, a link to the Figma frame, a "keyboard-tested" and "screen-reader-tested" line.

Record the elapsed time per phase. If any phase runs over by more than 50%, note it.

### Part 4 — the acceptance review ritual (~20 min)

Even though you shipped the code, the acceptance review still happens — with an engineer, not with yourself. Request a review from the engineer who owns the UI layer. Walk them through:

- The running component in the catalog page, in both themes.
- The keyboard interaction (demonstrate `Tab`, `Enter`, `Space`, `Escape` as applicable).
- The screen-reader walk, briefly.
- The code diff (let them lead the review).

Expect feedback. Capture the feedback; implement it; push an update. The feedback step is the thing that keeps designer-authored code from drifting out of the codebase's conventions.

### Part 5 — the reflection (~15 min)

Write a short reflection:

- **The elapsed time** per phase, actual vs chapter-04 budget.
- **The three best Cursor moments.** Specific prompts or diffs where the tool meaningfully accelerated the work.
- **The three worst Cursor moments.** Specific places where the model's output was wrong, confusing, or off-pattern, and how you caught it.
- **One place I almost shipped a bug.** The specific line you almost accepted that turned out to be wrong. The bugs you catch at review time are the bugs that defend against the "accept all" anti-pattern.
- **Would I ship this component again this way?** Yes/no with a reason.
- **The design-engineer boundary check.** Was the component really in the lane? Did any part of it push the boundary? If so, how did you handle it?

Save the reflection in `docs/notes/design-engineer-log.md` — this log is the record of your hybrid-work practice over time. Future reflection weeks reference it.

## Starter guidance

- **Resist "accept all" on every Cursor diff.** Read every line. The velocity is worth it only if the quality holds; the quality only holds if you review every change.
- **Point Cursor at a sibling component.** "Follow the pattern in `components/app/PageHeader.tsx`" produces a shape consistent with the codebase. "Write me an `EmptyState`" produces a shape consistent with the median shadcn example on the internet.
- **Commit often.** Small commits are easier to review and easier to revert. Aim for 3–5 commits on a single-component PR.
- **Keyboard + screen-reader are not optional.** These are the tests that catch the specific accessibility regressions Cursor's output can produce. 10 minutes; always.
- **If the component grew during implementation, stop and reconsider.** A component that started as "an `EmptyState`" and is now "an `EmptyState` with configurable illustration, custom animation, and a mini-wizard" is out of lane. Scope-check mid-implementation, not just at the start.
- **Open the PR with everything the reviewer needs.** Screenshots in both themes, the Figma link, the keyboard-tested confirmation, the inventory update in the same PR. Make it easy to say yes.

## Acceptance criteria

The deliverable is complete when:

- The four decision questions are answered in writing, with the chosen component.
- The design is drawn in all states before Cursor opens — tokens named, prop API specified, accessibility story decided.
- The component file (`components/ui/` or `components/app/`) exists in the repo, renders correctly on the catalog page, works in both themes.
- Keyboard, screen-reader, and accessibility-lint checks pass.
- The inventory table in `DESIGN_SYSTEM.md` includes the new component row.
- A PR exists with light and dark screenshots, Figma link, keyboard/SR confirmation lines, and inventory update.
- An engineer has done an acceptance review; their feedback is incorporated.
- A reflection note documents elapsed time, best/worst Cursor moments, an "almost shipped a bug" entry, and a boundary-check.

## Stretch goals

- **Ship a second, slightly larger component.** Maybe `BreadcrumbNav` or `UserMenu`. The 90-minute budget gets tighter; find the places you save time on the second pass (prompt templates, sibling-pattern references, catalog-page scaffolding).
- **Record the Cursor session.** A 90-minute screen recording of your session (even at 4x speed) is a *dense* learning artefact. Review it; name three patterns you'd change next time.
- **Pair-program the acceptance review** with the engineer. Instead of them reviewing async, sit with them and walk the component. The real-time back-and-forth usually catches two or three things async review misses.
- **Write a brief "how I use Cursor" note** for your team's design-ops doc. Not a tutorial; a one-page account of the specific prompts, patterns, and guardrails that work in *your* codebase. The next designer on the team skips a week of trial-and-error.
- **Audit the component with the rubric from chapter 07** — distinctiveness, interaction, content, accessibility, state coverage, tokens, scope, ownership. Pass all eight before merging.
- **Update the design-engineer-hybrid contract in `DESIGN_SYSTEM.md`** with any new learnings. "After shipping six components this way, I've found that components with X characteristic should still go to engineering because Y."
