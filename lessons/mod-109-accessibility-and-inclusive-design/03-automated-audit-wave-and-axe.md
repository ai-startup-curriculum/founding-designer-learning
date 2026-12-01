# Automated Audit — WebAIM WAVE and Deque axe DevTools

## Why this chapter

Automated accessibility tools catch an estimated **30–50% of WCAG failures** <!-- needs-research: confirm Deque's published "axe catches ~57% of WCAG issues automatically" figure and current percentage and source URL -->. That percentage is not a failure of the tools; it is the honest limit of what a static-analysis pass can catch without a human walking through the UI. The remaining 50–70% is manual — screen-reader behaviour ([chapter 04](04-manual-screen-reader-test.md)), cognitive flow, content clarity, inclusive-design judgement ([chapter 06](06-inclusive-design-beyond-compliance.md)).

But the automated 30–50% is **the cheap half**. It catches missing alt text, missing form labels, bad heading order, insufficient contrast on real-rendered tokens, invalid ARIA attributes, keyboard traps that are statically detectable. These are the issues the founding team should never ship past, because they are both easy to find and expensive to fix a quarter later.

The chapter covers the two tools a founding designer runs on every critical surface before marking the handoff complete:

- **[WebAIM WAVE](https://wave.webaim.org/)** <!-- needs-research: confirm current WAVE URL --> — browser-overlay audit, visual results on top of the live page.
- **[Deque axe DevTools](https://www.deque.com/axe/devtools/)** <!-- needs-research: confirm current axe DevTools URL --> — DevTools-panel audit, structured issue list with severity and WCAG citation.

The chapter is practical: tool setup, running the scan, reading the results, triaging into "fix now / fix later / accept".

Chapter 04 is the manual-pass companion; chapter 07 ties the audit into the handoff checklist.

## The two tools and why you run both

WAVE and axe overlap in coverage — they both check contrast, alt text, labels, ARIA — but they differ in **surface**.

- **WAVE** renders results as **annotations on the live page**. Red icons where errors exist, yellow for alerts, green for features (things done right). You see the DOM region the error is in and can inspect it in context.
- **axe DevTools** renders results as **a list in a DevTools panel**. Each issue has a severity, a WCAG success-criterion citation, the failing element, a "how to fix" note, and a highlight-in-page button. Better for triage; worse for first-pass orientation.

The founding-stage pattern: **WAVE for orientation, axe for triage**. WAVE on the page gives you the visual map of "where is the accessibility bleeding". axe DevTools in the panel gives you the structured list you work through.

Both tools are free. The audit flow below assumes both are installed.

### Installation and setup

- **WAVE browser extension.** [Chrome / Edge / Firefox extensions](https://wave.webaim.org/extension/) <!-- needs-research: confirm current WAVE extension URL -->. 2-minute install. Open on any page.
- **axe DevTools browser extension.** [Chrome / Firefox / Edge](https://www.deque.com/axe/devtools/chrome-browser-extension/) <!-- needs-research: confirm current axe DevTools Chrome extension URL -->. 2-minute install. Opens in a tab in browser DevTools.
- **axe-core library in CI.** [axe-core](https://github.com/dequelabs/axe-core) <!-- needs-research: confirm current axe-core GitHub URL --> is the underlying engine; wrapped by [jest-axe](https://github.com/nickcolley/jest-axe) <!-- needs-research: confirm current jest-axe URL --> for unit tests, by [@axe-core/playwright](https://playwright.dev/docs/accessibility-testing) <!-- needs-research: confirm current Playwright accessibility-testing URL --> for e2e. The DevTools extension is the interactive surface; the library is the CI surface. Both are the same engine, so results are consistent.
- **ESLint plugin for a11y in the code editor.** [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) <!-- needs-research: confirm current eslint-plugin-jsx-a11y URL --> catches class-of-issues at write-time — missing `htmlFor`, `<img>` without alt, click-without-key handlers. Any shadcn / Next.js starter includes this by default; verify it is on.

## What WAVE catches — a concrete list

WAVE's result categories:

- **Errors (red).** Definite WCAG failures. Fix before ship.
  - Missing alt text on `<img>`.
  - Missing form label (no `<label htmlFor>` or `aria-labelledby`).
  - Empty link or empty button.
  - Very low contrast.
  - Broken same-page link.
- **Contrast Errors (red-and-C).** Text or UI non-text falling below 4.5:1 / 3:1 (see [chapter 01](01-wcag-22-aa-baseline.md)).
- **Alerts (yellow).** Potentially broken but requires judgement.
  - Redundant link (same link text used multiple times).
  - Skipped heading level.
  - `<a>` with `target="_blank"` (not an error but worth reviewing).
  - Suspicious alt text ("image", "picture", "chart").
  - Very small text.
- **Features (green).** Things the page is doing right — present `<main>` landmark, alt text present, labels linked. Reassuring and orienting; no action.
- **Structural elements (blue).** Visualises the heading tree, landmarks, lists. Useful for sanity-checking semantic structure.
- **ARIA (teal).** ARIA attributes in use; worth inspecting to confirm each is doing something real.

### A WAVE audit on a product page — the five-minute pass

1. **Load the page in a normal, signed-in state.** WAVE cannot audit a surface you cannot see. If the page requires login, be logged in; if it needs a specific empty state, drive it there first.
2. **Open WAVE.** The extension toggles an overlay on top of the page.
3. **Scan the Errors tab first.** Read every red marker. Click each to highlight the DOM region.
4. **Scan the Contrast Errors tab.** These are typically the longest list; most token files have one or two bad pairings. Note the tokens involved, not just the specific element.
5. **Scan the Alerts tab.** Skipped headings and redundant link text are the common hits.
6. **Glance at the Structure tab.** Check the heading tree matches what you'd expect (`<h1>` present, no skipped levels, `<main>` landmark present).

Five minutes per page is the typical cost. A new page should always get this pass before it goes to handoff.

## What axe DevTools catches — and how to triage

Axe's issue list is organised by **severity** (Critical / Serious / Moderate / Minor) and tagged with **WCAG success criterion** (e.g., "WCAG 2 Level AA, 1.4.3 Contrast (Minimum)"). This is the shape you want for triage: a prioritised list with citations.

### A typical issue entry

```
Element does not have a visible focus indicator
Impact: Serious
Element: <button class="btn-ghost">…</button>
WCAG: 2.4.7 Focus Visible (Level AA)
Issue description: The element can receive keyboard focus but there is no
visible focus indicator.
How to fix: Add focus styles with sufficient contrast.
```

### The triage flow

For each issue in the axe list:

1. **Is it a false positive?** axe is conservative; some rules fire on edge cases that are not actual failures. The rules documentation at [dequeuniversity.com/rules/axe](https://dequeuniversity.com/rules/axe/) <!-- needs-research: confirm current Deque University axe rules URL --> lets you check. False-positive rate is low but nonzero.
2. **If real, is this an "always ship with it fixed" issue or an "accept for now" issue?** Serious or Critical issues should be always-ship-fixed. Moderate and Minor issues can be filed as backlog if they touch the structural product shape rather than a single surface.
3. **Fix the issue in the DOM or token file, not the audit output.** The correct fix for a missing label is `<label htmlFor="email">Email</label>`; the wrong fix is to add a rule that silences the finding.

### axe severity and the founding-stage ship bar

A pragmatic founding-stage ship bar:

| Severity | Ship bar |
|---|---|
| Critical | Fix before merging. No exceptions. |
| Serious | Fix before shipping to production. Rare exceptions only, documented. |
| Moderate | Fix within the sprint. Backlog if low-traffic surface. |
| Minor | Backlog unless cheap. |

"Critical" is axe's label for things that completely block a user — a page with no landmarks, a form with no labels, a modal that traps focus and never releases. "Serious" is for things that significantly degrade — missing alt on meaningful images, insufficient contrast, invalid ARIA roles. Both bars are above "ship it".

## Running axe in CI — the regression guard

The browser-extension audit catches issues at authoring time. The CI audit catches issues **the next person introduces without running the extension**. Without a CI check, every improvement in accessibility is one engineering commit away from being undone.

### The two CI shapes

- **Component-level checks with jest-axe or @axe-core/react.** Each component's catalog / Storybook entry is loaded under a jsdom-like environment, axe runs, the test fails on any violation. Fast, catches primitive-level regressions. Good for the design system.
- **Page-level checks with @axe-core/playwright or @axe-core/puppeteer.** The end-to-end test navigates to each critical surface, axe runs against the rendered DOM, the test fails on violations. Catches integration-level regressions (missing landmarks, duplicate `<h1>`s, orphan form fields).

The founding-stage sweet spot: **one axe-check per primitive and one axe-check per critical surface**. Critical surfaces include signup, pricing, dashboard, settings, and the chat / agent interaction page. Together these are usually 5–10 checks, running in under a minute in CI.

### The pass bar in CI

Set the CI bar at **zero critical and serious violations**. Moderate and minor violations as *warnings* (not failures) is a credible stance — the signal stays visible without blocking the queue.

The trap: setting the bar at "zero violations of any severity" and then burying warnings under `ignore` entries. That collapses to "zero violations, lots of exceptions, nobody looks". Fewer `ignore` entries, higher bar on the ones you enforce.

## Triage categories — what gets filed, fixed, or accepted

Not every finding is a "fix now". The triage shape:

- **Fix now (block the merge / PR / handoff).** All critical and serious issues on the surface about to ship.
- **Fix this sprint (ticket + schedule).** Moderate issues on heavily-trafficked surfaces, contrast issues that need token changes, systemic issues that show up across multiple components.
- **Backlog (ticket, visible).** Minor issues, issues on low-traffic admin surfaces, issues whose fix requires a dependency upgrade.
- **Accepted (documented, noted in the VPAT).** Rare. A conscious decision that a specific failure stands — e.g., a chart library with a known contrast issue scheduled for upstream fix — logged in the Accessibility Statement with a timeline.

The last bucket, **Accepted**, is load-bearing. An honest VPAT (Voluntary Product Accessibility Template) includes the known exceptions. A VPAT claiming "fully conformant" that any audit can falsify in five minutes is worse than no VPAT; enterprise procurement teams read these.

The [VPAT 2.5 template from the Information Technology Industry Council (ITI)](https://www.itic.org/policy/accessibility/vpat) <!-- needs-research: confirm current ITI VPAT URL and version --> is the standard shape; the Accessibility Conformance Report (ACR) is the output document you share.

## The audit on the marketing site vs the product

Marketing site and product application have different audit shapes.

### Marketing site

- **Each top-level page gets its own audit.** Homepage, pricing, product sub-pages, blog index, blog post, contact, legal pages, careers. 8–15 pages for a founding-stage site.
- **Embedded video is a common failing surface.** YouTube embeds without captions, hero video loops without reduced-motion handling, autoplay without pause controls.
- **Forms** (waitlist, contact, newsletter) need labels and error handling verified.
- **Marketing copy** often skips heading levels (big display `<div>` text rendered as a visual heading but not semantic); WAVE catches this.

### Product application

- **Audit by critical surface, not by page.** A SPA may have one URL that renders fifteen different states; each state needs auditing in situ (empty, populated, loading, error, success). WAVE and axe will audit whatever the current rendered DOM is; drive the state before scanning.
- **Repeated patterns audit once, inform many.** If the Button primitive is clean, every surface using it inherits that. If the Button primitive has a contrast issue, every surface inherits that too.
- **Edge-case states (error toasts, success dialogs, confirmation modals) are often skipped.** Drive the flow into those states and audit them explicitly.

### Audit coverage checklist

A founding-stage audit coverage matrix looks like:

| Surface | WAVE | axe | CI check | Notes |
|---|---|---|---|---|
| Marketing homepage | ✓ | ✓ | ✓ | Monthly re-run |
| Pricing page | ✓ | ✓ | ✓ | |
| Signup flow (each step) | ✓ | ✓ | ✓ | |
| Signin flow | ✓ | ✓ | ✓ | |
| Dashboard default | ✓ | ✓ | ✓ | |
| Dashboard empty state | ✓ | ✓ | | Drive state before audit |
| Settings — all tabs | ✓ | ✓ | ✓ | |
| Chat / agent surface — idle | ✓ | ✓ | ✓ | |
| Chat / agent surface — streaming | ✓ | ✓ | | Drive state before audit |
| Chat / agent surface — tool-call proposal | ✓ | ✓ | | Drive state before audit |
| Error state (4xx / 5xx page) | ✓ | ✓ | | |
| Design system catalog | ✓ | ✓ | ✓ | Every primitive |

12–20 scans for a typical founding-stage product plus marketing. Running the full matrix is a 2-hour task once set up; re-running it monthly or per major release is proportionate.

## The "accessible by inspection" fallacy

Two things the automated audit cannot tell you:

- **Whether the component is actually usable by a keyboard user.** axe will flag the absence of ARIA; it will not tell you that your dialog traps focus but never releases it, that your menu arrow keys land on hidden items, that your tabs panel `role="tab"` has the wrong `aria-controls` target. Chapter 04 is the manual pass.
- **Whether the screen-reader experience is good.** axe will flag missing `aria-label` on an icon button; it will not tell you that the label you added is "Press Enter to submit the form that saves the current draft of the document that the user is editing" (true, but useless). Writing good labels requires reading them aloud ([chapter 04](04-manual-screen-reader-test.md)).

The automated audit is **necessary and insufficient**. A product that passes all WAVE and axe checks and has never been walked by a screen reader is a product with discoverable but unmeasured accessibility gaps. Chapter 04 closes the measurement gap.

## What NOT to carry at this chapter's altitude

- **The keyboard / screen-reader manual walkthrough** — chapter 04.
- **The legal baseline that makes the audit load-bearing** — chapter 05.
- **The handoff checklist** — chapter 07.

## Summary

- **Automated tools catch 30–50% of WCAG issues** — the cheap, mechanical half. The remaining 50–70% is manual and belongs in chapters 04 and 06.
- **Run both WAVE and axe.** WAVE is the visual orientation layer on the live page; axe is the structured triage list in DevTools. They overlap; both are useful.
- **Set up axe in CI.** The browser pass catches at authoring time; the CI pass catches when the next person undoes the fix. Component-level jest-axe plus page-level @axe-core/playwright is the typical founding-stage shape.
- **Set the CI bar at zero Critical and Serious.** Minor and Moderate as warnings. Fewer `ignore` entries and a higher bar beats "zero of any severity with exceptions everywhere".
- **Triage into four buckets** — fix now, fix this sprint, backlog, accepted. The Accepted bucket goes into the VPAT; be honest.
- **Audit by surface, not by page.** SPAs render many states per URL; drive the state before scanning. Edge-case states (error, empty, success toast, dialog) get audited explicitly.
- **The audit is necessary and insufficient.** Passing axe is a prerequisite, not a conclusion. The manual pass in chapter 04 is where real screen-reader quality is assessed.

Chapter 04 picks up the **manual screen-reader walkthrough** — a critical-journey test with NVDA / VoiceOver that finds the issues axe cannot.
