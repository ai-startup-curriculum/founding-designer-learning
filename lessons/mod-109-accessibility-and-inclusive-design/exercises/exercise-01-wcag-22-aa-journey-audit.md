# exercise-01: WCAG 2.2 AA Journey Audit

**Estimated effort:** 2 hours

## Objective

Walk a single critical user journey in your product end-to-end, auditing it **by hand against the WCAG 2.2 AA floor from [chapter 01](../01-wcag-22-aa-baseline.md)**. Produce a structured findings log with severity, WCAG citation, and a fix hypothesis for each gap.

The exercise is scoped to one journey to fit two hours. The pattern then scales to the full critical-surface audit matrix.

## Prerequisites

- Read [chapter 01 — The WCAG 2.2 AA Baseline](../01-wcag-22-aa-baseline.md).
- A built, running product (local dev or staging) with at least one journey you can drive from unauthenticated entry to a value-delivering state (signup → first action, or marketing-site → form submit).
- A WCAG 2.2 Level AA reference open in a tab — the W3C's [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) <!-- needs-research: confirm current Understanding WCAG 2.2 URL --> or the shorter [WebAIM WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist) <!-- needs-research: confirm current WebAIM WCAG checklist URL -->.
- The [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) <!-- needs-research: confirm URL --> bookmarked.
- A spreadsheet or markdown file for the findings log.

## Problem statement

The founder asked "are we accessible?" at an investor dinner. You said "yes, to WCAG 2.2 AA". It is an honest answer only if you can back it up with a finding-level audit. This exercise is you backing it up on the single most important journey, before anyone asks to see the evidence.

The specific question: **does the critical journey in the product currently meet the WCAG 2.2 AA floor at every step, under every state the user might encounter?**

## Requirements

### Part 1 — define the journey (~15 min)

Write down the journey you will audit. Nine steps or fewer. Example:

> **Journey: new visitor to first prompt sent.**
>
> 1. Arrive at `/` (marketing homepage).
> 2. Click the primary CTA to `/signup`.
> 3. Fill the signup form (email, password) and submit.
> 4. Receive the verification flow (if applicable).
> 5. Land on onboarding step 1.
> 6. Complete onboarding (2–3 steps).
> 7. Land on `/dashboard`.
> 8. Click "New conversation".
> 9. Type and send a first prompt; see response arrive.

Capture the URL and the user-visible state at each step. If a step has multiple variants (empty, populated, error), note which you will audit.

### Part 2 — audit each step against the six categories (~75 min)

For each step, walk the six-category checklist from [chapter 01](../01-wcag-22-aa-baseline.md):

**Contrast**
- Spot-check 3–5 text-on-background pairs (body, button text, link text, error text, muted text) with the WebAIM Contrast Checker. Note pass / fail / ratio.
- Spot-check 2–3 non-text contrasts (form-field border, focus ring, meaningful icon) against adjacent background. Note pass / fail / ratio.
- Repeat for the other theme if the product has dark mode.

**Keyboard and focus**
- Press Tab from the start of the page. Can you reach every interactive element?
- Where does focus visibly land? Is the focus ring present on every element, in both themes?
- Press Escape in any modal; does it close? Does focus return to the trigger?
- For a sortable or drag-based UI, verify a keyboard alternative exists (WCAG 2.2 2.5.7).
- Measure the smallest pointer-target you can find; is it ≥ 24 × 24 CSS px (WCAG 2.2 2.5.8)?

**Labels, alternatives, and announcements**
- Every form field has a visible label and a programmatic one (inspect the DOM).
- Every icon-only button has an `aria-label` or visually-hidden text.
- Every non-decorative image has alt text; decorative images have `alt=""`.
- Heading hierarchy is intact: one `<h1>`, no skipped levels.
- `<main>`, `<nav>`, `<header>`, `<footer>` landmarks are present where appropriate.

**Motion, time, and media**
- Toggle OS reduced-motion preference. Does any animation persist that shouldn't?
- Any autoplay / auto-scrolling content > 5 s? Is there a pause control?
- Any time-limited interaction (session timeout, form expiry)? Is there an extend / adjust / disable option?
- Any video with audio? Captions present and reviewed (not just auto-captions)?

**Semantic structure** (covered under labels / landmarks; call out explicitly if the page uses many `<div>`s where semantic elements belong).

**Content and language** (quick pass — long-form in [exercise 06](exercise-06-inclusive-components-beyond-compliance.md); for this exercise, note any English-only content with no `lang` handling, and any obviously ambiguous microcopy).

### Part 3 — write up the findings log (~20 min)

The findings log is the deliverable. One row per finding. Use the structure:

```markdown
| # | Step | Element | Finding | Severity | WCAG | Fix hypothesis |
|---|------|---------|---------|----------|------|----------------|
| 1 | 1 — homepage | Primary CTA button | focus ring is invisible on dark mode; background and ring both #0B1220 | Serious | 2.4.7 Focus Visible (AA) | change focus-ring token to use --color-accent in dark theme |
| 2 | 1 — homepage | Hero video | autoplays with no pause control | Serious | 2.2.2 Pause, Stop, Hide (A) | add a pause button overlay; respect prefers-reduced-motion |
| 3 | 3 — signup | Password field | announces as "edit text" with no required indicator | Moderate | 1.3.1 Info & Relationships (A) | add `required` + `aria-required="true"` |
...
```

Sort by severity, step. Count totals at the end: `12 findings total: 2 Critical, 5 Serious, 4 Moderate, 1 Minor`.

### Part 4 — triage decisions (~10 min)

For each finding, write a one-sentence triage:

- **Fix now** (Critical and Serious usually).
- **Fix this sprint** (Moderate).
- **Backlog** (Minor; items that require a dependency upgrade).
- **Accepted** (a documented known gap; will flow into the VPAT).

Note any items that would require token-file changes rather than per-component fixes — those usually cascade across many surfaces.

## Starter guidance

- **Audit real tokens, not isolated colours.** A `#0B1220` on `#FFFFFF` is fine; the question is whether the actual tokens you ship meet contrast in the pairs you actually render.
- **Stress the edge states.** A page in its empty state, error state, or validation-failing state often has findings the default state does not.
- **Keyboard-only is not "almost keyboard-only".** Disconnect the mouse. If your palms are hitting the trackpad, you're cheating.
- **Do not fix in-session.** The point is to catalogue the gaps, not to burn the two hours on one fix.
- **Severity is a judgment call.** A Critical finding is one that blocks a user cold ("can't submit the form"); a Serious one is "can't easily complete without sighted help". Minor is "it works but roughly".
- **"Focus not obscured" (WCAG 2.2 2.4.11)** is easy to miss. Sticky headers, cookie banners, chat widgets can hide focused elements on narrow viewports; test at 1024 × 600.
- **Dark mode is a separate audit.** Not "I'll trust light mode". Most contrast failures hide in theme inversion.
- **If the journey has 20+ findings, that is normal on a first audit.** The point is to see them, not to be ashamed of them.

## Acceptance criteria

The exercise is complete when:

- A named, step-numbered critical journey is captured in the log.
- Each step has been walked through the six-category checklist.
- A findings log exists with severity, WCAG citation, and fix hypothesis for every finding.
- Findings are counted by severity at the end of the log.
- Each finding has a one-sentence triage decision.
- Any finding whose fix is a token-file change (not component-by-component) is flagged.
- The log is saved in a durable location (`docs/accessibility/journey-audit-<date>.md`) in the product repo.

## Stretch goals

- **Repeat for the opposite theme.** If the main audit was in light mode, run the same pass in dark mode. Different findings will surface.
- **Audit a second journey.** The marketing-site "pricing → contact form" journey is often different from the product's signup-to-first-action.
- **Draft the matching VPAT rows.** For each distinct WCAG criterion with a finding, draft the Partially Supports / Does Not Support row that will land in the VPAT ([chapter 05](../05-ada-and-eaa-legal-baseline.md)).
- **Produce a one-page "accessibility state of the product" memo** for the founder — findings by severity, which are shipping fixes, which are deferred, where the next quarter's investment goes. This is the memo you want ready before the next investor dinner.
- **Add a token-file reconciliation.** Walk the design-token file and list every pairing that is used in the product; score each against contrast thresholds. Token-level fixes cascade.
- **Set a repeatable cadence.** Decide whether this journey audit happens monthly, per major release, or per feature-flag flip, and write the cadence into `docs/accessibility/cadence.md`.
