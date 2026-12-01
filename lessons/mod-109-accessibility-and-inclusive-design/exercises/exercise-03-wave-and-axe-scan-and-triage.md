# exercise-03: WAVE and axe Scan and Triage

**Estimated effort:** 2 hours

## Objective

Install and run **both WAVE and axe DevTools** against the critical-surface matrix from [chapter 03](../03-automated-audit-wave-and-axe.md). Produce a triaged findings list, file the fixes into your tracker, and set up **axe-core in CI** so the regressions are caught automatically from here on.

The exercise builds the mechanical audit discipline that every future handoff will rely on.

## Prerequisites

- Read [chapter 03 — Automated Audit](../03-automated-audit-wave-and-axe.md).
- A product repo with CI (GitHub Actions, CircleCI, or similar) and at least one existing test runner (Jest, Vitest, Playwright).
- A browser with permissions to install extensions (Chrome, Edge, or Firefox).
- 5–10 critical surfaces in the product identified (see audit coverage checklist in [chapter 03](../03-automated-audit-wave-and-axe.md)).

## Problem statement

Your team ships features weekly. Every ship can quietly undo accessibility work you did last month. You are tired of catching the regressions by running the extension yourself the week before an investor demo. This exercise is you installing the always-on signal: an audit you run manually once a month, and a CI check that fails on any Critical / Serious regression.

The specific question: **can you reach a state where accessibility regressions are caught automatically within 24 hours of commit, without relying on manual vigilance?**

## Requirements

### Part 1 — install and orient (~15 min)

- **Install the WAVE browser extension.** [WAVE Chrome / Firefox / Edge](https://wave.webaim.org/extension/) <!-- needs-research: confirm WAVE extension URL -->.
- **Install the axe DevTools browser extension.** [axe DevTools Chrome / Firefox / Edge](https://www.deque.com/axe/devtools/browser-extension/) <!-- needs-research: confirm current axe DevTools extension URL -->.
- **Confirm `eslint-plugin-jsx-a11y` is active** in your repo — grep for it in `package.json` and verify the config in `.eslintrc.*` or `eslint.config.*`. If not present, install and configure with the recommended ruleset.
- **Open each on a known-clean page** (a public well-known accessible site — [webaim.org](https://webaim.org/) <!-- needs-research: confirm URL --> or [a11yproject.com](https://www.a11yproject.com/) <!-- needs-research: confirm URL --> are reasonable starters) to familiarise with the interfaces.

### Part 2 — scan the critical-surface matrix (~45 min)

Open your product in the browser. For each surface in the chapter-03 critical-surface matrix that applies to your product (adjust as needed):

- Marketing homepage.
- Pricing page.
- Signup flow (each step).
- Signin flow.
- Dashboard default.
- Dashboard empty state (drive the user state to show it).
- Settings — each tab.
- Chat / agent surface — idle, streaming, tool-call-proposal (drive the states).
- Error state (4xx / 5xx page).
- Design system catalog, if one exists — each primitive.

For each surface:

- **Run WAVE first.** Visual orientation. Red errors, contrast errors, yellow alerts. Note counts.
- **Run axe DevTools second.** Structured triage. For each issue: Critical / Serious / Moderate / Minor, WCAG citation, failing element.
- **Capture the findings** in a running triage document (spreadsheet or markdown).

Structure:

```markdown
## Surface: /dashboard (default state)

### WAVE
- 2 Errors: missing form label (search input), empty link (recent-item row).
- 3 Contrast Errors: muted text in sidebar (3.9:1), chip border in card (2.1:1), timestamp (4.1:1).
- 4 Alerts: redundant link text (3 "View"); skipped heading (h3 under h1).

### axe DevTools
- 2 Serious: color-contrast (3 instances), button-name (icon-only button in sidebar).
- 1 Moderate: landmark-unique (two `<main>` elements).
```

### Part 3 — triage (~20 min)

Consolidate into a single triage document, deduplicated across surfaces. Each row:

| # | Surface(s) | Element / token | Finding | Severity | WCAG | Fix category | Owner | Ticket |
|---|------------|-----------------|---------|----------|------|--------------|-------|--------|
| 1 | dashboard, settings, chat | `--color-text-muted` on `--color-bg-base` | 3.9:1 fails 1.4.3 AA | Serious | 1.4.3 | token-file change | designer | A11Y-21 |
| 2 | dashboard sidebar | search-icon button | no accessible name | Serious | 4.1.2 | component fix | engineer | A11Y-22 |
| 3 | dashboard | recent-item row link | empty link (icon only, no label) | Serious | 2.4.4 | component fix | engineer | A11Y-23 |

Categories for "Fix category": `token-file change` (one fix cascades), `component fix` (targeted), `template fix` (page-level wrapper), `content fix` (copy change), `third-party` (upstream library issue).

For each finding, decide:

- **Fix now** (block the next deploy).
- **Fix this sprint**.
- **Backlog with ticket**.
- **Accept with documented plan** (flows to VPAT).

File tickets for every actionable item, with the WCAG citation and the fix hypothesis.

### Part 4 — wire axe into CI (~30 min)

Pick one of two shapes (both is better; one is the minimum):

**Component-level with jest-axe**
- Install [`jest-axe`](https://github.com/nickcolley/jest-axe) <!-- needs-research: confirm URL --> or `vitest-axe` as appropriate.
- Write a test that renders each design-system primitive's catalog page and runs axe against the output. The test fails on any violation.
- Wire the test into your CI job that already runs.

**Page-level with @axe-core/playwright**
- Install [`@axe-core/playwright`](https://playwright.dev/docs/accessibility-testing) <!-- needs-research: confirm URL -->.
- Add an e2e test that navigates to each critical surface in a headless browser and runs axe. The test fails on Critical / Serious.
- Wire into your CI e2e job.

Either way:

- **Set the bar at zero Critical and zero Serious.** Moderate and Minor can be warnings (reported but non-blocking).
- **Document any exclusions explicitly** in the axe configuration. An exclusion that lives in code and has a ticket is honest; a silent exclusion is debt.

### Part 5 — write the audit cadence (~10 min)

Write `docs/accessibility/audit-cadence.md`:

```markdown
# Accessibility audit cadence

- **Per PR**: axe-core in CI; zero Critical/Serious to merge.
- **Per feature**: WAVE + axe DevTools on the shipping surface(s); tracked in the handoff spec.
- **Monthly**: re-run the full critical-surface matrix (see audit-matrix.md).
- **Quarterly**: review and update the VPAT / ACR; refresh Accessibility
  Statement last-reviewed date.

## Owner rotation
- Current month: @<designer>
- Next month: @<next-owner>

## Triage escalation
- Critical / Serious block the deploy.
- Moderate: fix this sprint.
- Minor: backlog; pick up during quiet weeks.
- Accepted: VPAT entry.
```

## Starter guidance

- **Drive the state before scanning.** A SPA renders many states per URL; scanning only the default state will miss edge-case findings. Fill the form, trigger the error, open the modal, navigate to the empty state.
- **False positives exist in axe.** Rate is low but not zero. Check the [Deque rules documentation](https://dequeuniversity.com/rules/axe/) <!-- needs-research: confirm URL --> before accepting or dismissing.
- **Token-level findings deduplicate aggressively.** A single `--color-text-muted` failing contrast shows up across every surface using it; fix the token once, re-scan, watch 20+ findings disappear.
- **Set the CI bar once and don't move it.** Future-you is tempted to lower the bar when it starts failing. Resist; investigate the regression.
- **Exclude with intent.** `axe.configure` and `data-no-axe` attributes exist for the rare case where a scan hits a known safe exception; use them sparingly and tag each with a ticket.
- **Keep the triage doc checked into the repo** (`docs/accessibility/triage-<date>.md`). It becomes the paper trail for the VPAT ([chapter 05](../05-ada-and-eaa-legal-baseline.md)).
- **WAVE and axe disagree sometimes.** Usually they overlap; where they disagree, trust the one with a more specific WCAG citation.

## Acceptance criteria

The exercise is complete when:

- WAVE and axe DevTools are installed, available for repeat runs.
- `eslint-plugin-jsx-a11y` is configured and running on the repo.
- The critical-surface matrix has been scanned once; findings are in a triage document.
- Every actionable finding has a ticket, owner, and severity.
- Token-level and component-level fix categories are called out explicitly.
- axe-core is wired into CI — either jest-axe at component level, @axe-core/playwright at page level, or both.
- The CI bar is set at zero Critical and zero Serious; the configuration is committed.
- `docs/accessibility/audit-cadence.md` exists, names the owner rotation and the per-PR / monthly / quarterly rituals.

## Stretch goals

- **Add a VPAT draft.** For each distinct WCAG criterion with a finding, draft the Partially Supports row. First-pass VPAT is usually in under an hour once the audit is done.
- **Score the catalog / Storybook.** If your design system has a catalog page per primitive, running axe on each primitive page catches design-system issues that are the root cause of many surface findings.
- **Add Lighthouse to the mix.** [Lighthouse](https://developer.chrome.com/docs/lighthouse) <!-- needs-research: confirm URL --> is less focused than axe but adds performance + SEO + best-practices signals that reinforce the [chapter 06](../06-inclusive-design-beyond-compliance.md) slow-network concerns.
- **Add pa11y or axe-cli to pre-commit.** A pre-commit hook that runs axe-core against the component under change is a fast feedback loop that keeps "Critical / Serious" rare in CI.
- **Create a public-facing accessibility dashboard.** Some companies publish a quarterly accessibility report (findings open, findings closed, time to fix); it is a trust signal and an internal accountability mechanism.
- **Pair-run the audit with an engineer.** The second pair of eyes catches different things; the parallel run is also a mini-training session for the team.
