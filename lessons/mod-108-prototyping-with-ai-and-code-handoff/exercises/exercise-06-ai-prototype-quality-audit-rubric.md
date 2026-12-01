# exercise-06: AI-Prototype Quality Audit Rubric

**Estimated effort:** 1 hour

## Objective

Produce **your own version of the eight-point audit rubric** from chapter 07, tune it to your product and codebase, and apply it to three real prototypes — one from Figma Make, one from v0 or Lovable, one hand-authored in Cursor. The exercise is the muscle-building for the daily discipline of *not shipping plausible-but-wrong output*. The rubric lives in your repo after this exercise; every prototype goes through it before leaving your hands.

## Prerequisites

- Read [chapter 07 — AI-Prototype Quality Audit and the Role-Drift Signal](../07-ai-prototype-quality-audit-and-role-drift.md).
- Three prototypes produced during this module — one from exercise 01 (Figma Make side), one from exercise 02 (Lovable) or exercise 01 (v0 side), one from exercise 04 (Cursor-shipped component). If any of these are not done yet, do a quick 20-minute version to produce the artefact.
- A design-system doc (`DESIGN_SYSTEM.md`) where the rubric will live.

## Problem statement

The chapter-07 rubric is a starting point, not the finished rubric. Your product's audit checklist should reflect your product's specific failure modes — a chat-shaped product needs a refusal-state check that a marketing-site product does not; a data-heavy product needs a large-realistic-data check that a lightweight-SaaS product does not. The exercise is to internalise the chapter-07 version, adapt it to *your* product, and run it against *your* prototypes.

## Requirements

### Part 1 — adapt the rubric (~15 min)

Start from the chapter-07 eight-point rubric. For your product, revise:

- **Distinctiveness.** Specify three screenshot comparisons that matter for your product. "Can a user tell this from [competitor A], [competitor B], [competitor C]?" Name the real competitors.
- **Interaction.** Add any product-specific interactions — voice input, drag-and-drop, long-press, canvas gestures, streaming cancel.
- **Content.** Reference your actual voice guide (or your [mod-106](../../mod-106-founding-stage-brand-identity/) outputs). "Does the copy sound like us?" is weak; "does the copy match the five voice rules in BRAND.md?" is strong.
- **Accessibility.** Keep the baseline. Add any product-specific requirements — a target of high-contrast mode, keyboard-only operation, screen-reader-tested at a specific depth.
- **State coverage.** List the states your product typically needs beyond empty/loading/error. For AI products: refusal, low-confidence, tool-call failure, degraded model, rate-limited.
- **Tokens.** Keep.
- **Scope.** Keep.
- **Ownership.** Keep.

Add a ninth or tenth item **only** if you've seen the same failure three times across your prototypes. "This product keeps shipping without an undo affordance" earns an item; "I feel bad about my prototypes" does not.

The tuned rubric lives in `DESIGN_SYSTEM.md` or `docs/prototype-audit.md`.

### Part 2 — audit prototype 1 (~10 min)

Pick a Figma Make prototype — the frame from exercise 01 is a good source. Run the rubric item by item. For each item:

- **Pass / fail / N/A.**
- **If fail**, name the specific gap. "State coverage — the loading state is missing" is a usable finding; "fail state coverage" is not.
- **If fail**, name the fix. "Add the loading state as a variant in the component set" is a usable fix; "fix it" is not.

Capture the result as a table or a bullet list under the prototype's name.

### Part 3 — audit prototype 2 (~15 min)

Pick a v0 or Lovable prototype. Same drill. Differences to watch for:

- **Code-shaped audit items** — is the prop API clean? Are the Tailwind classes using tokens? Is the component idiomatic in your codebase?
- **State coverage in code** — in v0 output, states are often conditional branches; are all branches reached and tested?
- **Instrumentation** — is any analytics / telemetry in place? v0 rarely adds it; Lovable sometimes does with the wrong events.

Capture the result in the same format.

### Part 4 — audit prototype 3 (~10 min)

Pick a Cursor-shipped component — the one from exercise 04 is ideal. Run the rubric.

Differences to watch for:

- **Pattern consistency.** Is the component shaped like the siblings in `components/ui/` or `components/app/`?
- **Code-review readiness.** Would an engineer approve this PR without comments?
- **Design-engineer boundary.** Did the component stay in the presentational / reversible lane, or did it drift?

Capture the result.

### Part 5 — the meta-audit (~10 min)

With the three audit results in hand, answer:

- **Which prototype had the most failures?** The expected answer is usually the AI-generated ones; verify the pattern in your case.
- **Which rubric item was most frequently failed?** The pattern tells you where to tune prompts next time — "I keep failing state coverage from AI outputs; my prompts need to spell out states explicitly".
- **Which rubric item was never failed?** If an item never fails, it might not earn its place. Consider removing it to keep the rubric lean.
- **What is the one change** you'd make to your prompting habits, your handoff template, or your Cursor workflow based on these three audits?

Save the meta-audit as a short note in `docs/notes/prototype-audit-log.md`. This log becomes a running record of your prototype-quality trajectory over the next quarter.

## Starter guidance

- **The rubric is a discipline, not a bureaucracy.** Ten minutes per prototype is the budget. If an audit is taking 30 minutes, either the prototype is more rework than production, or your rubric has too many items.
- **Write the rubric in your own words.** The chapter-07 phrasings are a starting point; your phrasing is what will survive. "Would this pass my own eye test?" is a legitimate rubric line if it's what you'd actually ask yourself.
- **Prefer short items with specific failures.** "Accessibility — focus-ring visible in both themes" beats "Accessibility — WCAG compliant". The first is answerable in 30 seconds; the second is a weeks-long audit.
- **The ownership item is non-negotiable.** "I shipped this and I can defend it" is the stance Mollick's framing exists to defend. Every prototype passes this item, or it doesn't ship.
- **Audit yourself and the AI.** Cursor-shipped components can fail the rubric too — pattern drift, over-scoped components, missing states. The rubric is tool-agnostic.
- **Build the audit into a ritual.** Pin the rubric in the Figma file's cover page; paste it into the PR template; tape it to the monitor. The rubric that lives in `DESIGN_SYSTEM.md` and nowhere else is the rubric that won't be run.

## Acceptance criteria

The deliverable is complete when:

- A tuned audit rubric (8–10 items) exists in `DESIGN_SYSTEM.md` or `docs/prototype-audit.md`, specific to your product.
- Three audit results exist — one per prototype — with pass/fail/fix per item.
- Each audit result identifies at least one real failure with a named fix (an audit with no failures is almost always an audit done too fast).
- A meta-audit note identifies the most-frequently-failed item, the never-failed item, and one change to your prompting / handoff / Cursor habits.
- The rubric is pinned somewhere ritualised — PR template, Figma cover page, or similar — so it will be run on future prototypes.

## Stretch goals

- **Run the rubric against three *older* prototypes** from before you internalised chapter 07. What did they miss at the time? Would running the rubric have caught the issues? The retrospective sharpens the rubric faster than prospective use.
- **Have a peer designer or engineer run the rubric** against the same prototype and compare results. Where did you disagree? The disagreements are the ambiguous items that need sharper wording.
- **Write the "when NOT to run the rubric" paragraph.** Not every prototype needs the full audit — a 60-second Artifact sketch inside a Claude conversation probably does not. Name the specific cases where the rubric is overkill, so you can safely skip it.
- **Build a small Figma widget or GitHub PR template** that renders the rubric as a checklist. Mechanical friction is lower when the checklist is one click away.
- **Add the rubric to the acceptance-review ritual** from exercise 05. The engineer and the designer run through the rubric together on the running component. The engineer learns the design-side bar; the designer learns the engineering-side bar.
- **Sketch the design mandate section** from chapter 07 — one page in `DESIGN_SYSTEM.md` or `README.md` naming what you own, what you share, what is not your job. The mandate and the rubric together are the two durable artefacts of this module.
