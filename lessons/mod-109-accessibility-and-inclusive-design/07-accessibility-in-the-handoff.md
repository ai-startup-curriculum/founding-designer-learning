# Accessibility in the Handoff — the Checklist That Makes the Floor Durable

## Why this chapter

The previous six chapters produced a lot of practice — WCAG floor, Radix foundation, axe and WAVE audits, NVDA / VoiceOver walkthroughs, legal baseline, inclusive design. If any of it is going to survive the next six months, it has to live inside the mechanism the team already uses.

That mechanism is the **design-engineering handoff contract from [mod-108 chapter 05](../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md)** — Figma Dev Mode as the primary spec surface, the spec document for everything Dev Mode cannot carry, the acceptance review as the running-product session at the end of implementation, and the 'done-done' checklist as the shared bar.

This chapter is how accessibility and inclusion fold into that contract so that **every component shipping through the handoff carries its accessibility conformance with it**. Not an occasional audit sweep, not a Q3 "accessibility sprint" — an ongoing, built-into-the-mechanism discipline.

The chapter covers:

- **The accessibility checklist as a required field in the handoff spec.**
- **The acceptance-review additions** — what the designer tests in the running product.
- **The 'done-done' expansion** — the extra items on the checklist.
- **Who owns which part** — designer vs engineer vs shared.
- **The AI-specific extensions** — streaming, tool-call, confidence, refusal surfaces.
- **Keeping the mechanism alive** — regressions, cadence, and the Series A handoff.

The chapter closes the module and should be read against [mod-108 chapter 05](../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md) open in a second tab.

## The accessibility checklist as a required field

The mod-108 spec template has an **Accessibility** section. It is currently short — a handful of bullet points. For this module to be load-bearing, it becomes a structured required field with explicit items that the engineer and designer can both tick.

### The expanded spec Accessibility section

```markdown
## Accessibility

### Required (WCAG 2.2 AA floor — [chapter 01](../mod-109-accessibility-and-inclusive-design/01-wcag-22-aa-baseline.md))

- [ ] Every text-on-background and non-text-on-background pairing meets the
      contrast ratio (4.5:1 body, 3:1 large or non-text) in both themes,
      verified against real tokens.
- [ ] Every interactive element is keyboard-operable via Tab + Enter/Space
      (or the appropriate pattern for the widget).
- [ ] Focus-visible ring is present on every interactive element in both
      themes, with ≥ 3:1 contrast against adjacent background.
- [ ] Focus order matches reading order; no visually-reordered elements with
      diverging DOM order unless explicitly justified.
- [ ] Every form field has a programmatically-associated label.
- [ ] Every non-decorative image has meaningful alt text; decorative images
      use alt="".
- [ ] Every icon-only button has an accessible name via aria-label or
      visually-hidden text.
- [ ] Headings follow hierarchy; one <h1> per page; no skipped levels.
- [ ] Appropriate landmarks (<main>, <nav>, <header>, <footer>) present.
- [ ] Reduced-motion preference respected; no essential information
      conveyed by motion alone.
- [ ] Pointer targets ≥ 24 × 24 CSS px.

### Required (ARIA foundation — [chapter 02](../mod-109-accessibility-and-inclusive-design/02-aria-authoring-practices-and-radix.md))

- [ ] Every custom widget maps to a Radix primitive OR to a named APG
      pattern with implementation notes linked below.
- [ ] No DIY implementation of a widget Radix already covers (Dialog, Menu,
      Tabs, Select, Combobox, etc.).
- [ ] Any ARIA attributes used have matching behaviour implemented, not
      just annotations.

### Required (audit — [chapters 03](../mod-109-accessibility-and-inclusive-design/03-automated-audit-wave-and-axe.md) and [04](../mod-109-accessibility-and-inclusive-design/04-manual-screen-reader-test.md))

- [ ] axe DevTools scan on each state shows zero Critical and zero Serious
      findings.
- [ ] WAVE scan reviewed; any contrast-error and alert items triaged.
- [ ] The component has been walked once in NVDA (or VoiceOver) with the
      findings log attached to this spec.

### Required (inclusive-design — [chapter 06](../mod-109-accessibility-and-inclusive-design/06-inclusive-design-beyond-compliance.md))

- [ ] Consumer-facing copy at reading level ≤ grade 8 (technical ≤ grade 12).
- [ ] No baked-in text in images; lang attribute set where content is in
      a non-default language.
- [ ] CSS uses logical properties (margin-inline-*, padding-block-*); no
      hard-coded left/right that would break RTL.
- [ ] Route stays under the agreed bundle budget (default: 200 KB JS).
- [ ] Tested under "Slow 4G" throttling in Chrome DevTools.
- [ ] Content reviewed for ableist idiom; no gendered defaults where the
      user has not specified.
- [ ] Defaults respect OS preferences (dark mode, reduced motion, locale).

### AI-specific (where applicable — [chapter 02](../mod-109-accessibility-and-inclusive-design/02-aria-authoring-practices-and-radix.md) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/))

- [ ] Streaming message bubble uses aria-live="polite" with non-spammy
      update strategy; announcement tested in NVDA / VoiceOver.
- [ ] Tool-call card state transitions are announced via live region;
      silent-halt is not possible.
- [ ] Refusal / safe-completion content is announced like any other
      response, not styled as an AT-skipped aside.
- [ ] Confidence surfaces (indicators, citations) are AT-reachable and
      announced alongside the message content.
- [ ] Model-picker labels are human-readable; advanced model names are
      a disclosure, not the default label.

### Known exceptions (if any)

- Document any item above that is a Partially Supports / Does Not Support,
  with remediation plan and timeline. This content flows into the VPAT.
```

This expanded section is the **required field** the chapter title promises. A spec that does not have a filled-in Accessibility section is a spec that is not ready for acceptance review.

### Why structured, not freeform

The pre-module Accessibility section was short bullet points, which are easy to write and easy to lie to. Structured checkboxes are harder to lie to because unchecked items are visible gaps, and visible gaps go into the acceptance review.

### Not every item applies to every component

A primitive Button has no streaming surface; a chat MessageBubble has no form fields. The spec should **explicitly cross out N/A items** rather than silently skipping them. "Why is this unchecked?" is a conversation; "I didn't check it because it doesn't apply" with a strikethrough is a decision.

## The acceptance-review additions

The mod-108 acceptance review is a 15–30-minute running-product session at the end of implementation. The accessibility additions turn it into a **running-product accessibility session**:

### The accessibility-review loop inside the acceptance review

- **Open the rendered component in the browser.** All states, both themes.
- **Keyboard-only pass.** Unplug the mouse or turn off the trackpad. Tab through every interactive element, Enter / Space each. Does everything work? Does focus-visible show? Does focus return correctly after dialogs and menus?
- **Reduced-motion pass.** Toggle OS reduced-motion on. Does the component still work? Does any transition remain that violates the preference?
- **Screen-reader spot-check.** Not the full chapter-04 walkthrough — a 5-minute drive through the component with NVDA / VoiceOver. Does each element announce correctly? Are there "button, button, button" or "image, image, image" surprises?
- **Automated scan.** axe DevTools in the catalog / Storybook page. Zero Critical / Serious. Anything higher than Minor is a block.
- **Slow-network spot-check.** Chrome DevTools "Slow 4G". Does the component render before the user loses patience?
- **Content pass.** Read the microcopy aloud. Does it make sense without context? Is it grade 8? Is there any accidental ableist idiom?

The whole loop is 10–15 minutes per component — half the mod-108 acceptance-review budget. Combined with the functional acceptance review, the total session is 30–45 minutes.

### Who's in the room

- **Designer** — drives the accessibility pass, reads the spec checkbox-by-checkbox.
- **Implementing engineer** — runs the component on their machine, demonstrates each state.
- **Optionally, a second engineer** — code-review perspective, especially for shared primitives.

The accessibility pass is **not** a review-the-PR exercise. It is running-product; the designer drives, the engineer demonstrates.

### The three outcomes

Like the mod-108 acceptance review:

- **Pass.** All spec boxes ticked; component ships.
- **Block.** One or more required items unmet; cannot ship until fixed.
- **Pass with follow-up.** Minor or Moderate items filed as tickets, component ships.

Criticality of findings follows the chapter-03 severity ladder: **Critical and Serious block; Moderate and Minor can be filed**.

## The 'done-done' expansion

The mod-108 'done-done' definition is a 10-item checklist. Adding the accessibility + inclusive items:

```markdown
A component is 'done-done' when:

[from mod-108 chapter 05]
- [ ] All states listed in the spec render correctly in both light and dark
      mode.
- [ ] The component is keyboard-navigable; focus ring is visible.
- [ ] Screen-reader walked once; headings, labels, and interactions
      announce correctly.
- [ ] jsx-a11y lint passes; axe-core run against the component's catalog
      page shows no errors.
- [ ] The acceptance review has happened and every spec checklist item is
      ticked.
- [ ] The component is added to the inventory in DESIGN_SYSTEM.md.
- [ ] If a new primitive, a catalog entry exists showing all variants and
      states.
- [ ] Instrumentation events fire as specified; verified in dev console or
      analytics debug mode.
- [ ] No TODO comments left unless the spec names them as deferred.
- [ ] The PR has light and dark mode screenshots in the description.

[mod-109 additions]
- [ ] Spec Accessibility section is complete, with N/A items explicitly
      marked.
- [ ] axe DevTools scan on each state shows zero Critical and zero Serious.
- [ ] Every interactive widget is either a Radix primitive or a documented
      APG-pattern implementation.
- [ ] Reduced-motion toggle tested; component works both ways.
- [ ] If the component has AI-specific surfaces (stream / tool-call / refusal
      / confidence), those are AT-tested explicitly.
- [ ] Any Partially Supports / Does Not Support items are documented in the
      spec and flow into the VPAT pipeline.
```

Six items added. The checklist is now 16 items; still one page, still agreed with engineering, still the same every time.

### What's deliberately not on the list

Items a Series B team would include and a founding-stage team defers:

- **Full WCAG 2.2 AAA conformance.** AAA is per-surface stretch, not floor ([chapter 01](01-wcag-22-aa-baseline.md)).
- **Localisation / full i18n.** Unless shipped multilingual from launch; defer.
- **JAWS and TalkBack walkthroughs.** NVDA + VoiceOver at founding stage; JAWS + TalkBack at Series A for enterprise-sales readiness ([chapter 04](04-manual-screen-reader-test.md)).
- **Third-party audit report on every component.** Series A spend.
- **User research with blind / low-vision users on every component.** One session per critical journey around Series A readiness is the right cadence ([chapter 04](04-manual-screen-reader-test.md)).

The deferred items are not laziness; they are **scope discipline**. The 16-item 'done-done' list is the rigorous founding-stage bar.

## Who owns which part

A durable mechanism requires clear ownership. The accessibility handoff ownership map:

| Item | Designer | Engineer | Shared |
|---|---|---|---|
| Spec accessibility section | ✓ | | |
| Contrast and token decisions | ✓ | | |
| Visual focus-ring treatment | ✓ | | |
| Picking Radix primitive to use | | | ✓ |
| Implementing keyboard & focus | | ✓ | |
| ARIA attributes in markup | | ✓ | |
| Alt text content | ✓ | | |
| Alt attribute presence | | ✓ | |
| axe CI configuration | | ✓ | |
| Running axe at authoring | | | ✓ |
| Manual screen-reader walkthrough | | | ✓ |
| Inclusive-content review | ✓ | | |
| Reduced-motion handling | | | ✓ |
| Bundle-size budget | | ✓ | |
| Slow-network testing | | | ✓ |
| Accessibility Statement | ✓ | | |
| VPAT / ACR | ✓ | | ✓ (for technical rows) |
| Handling demand letters | | | ✓ (plus counsel) |

The default read: **designer owns the content, decisions, and standards. Engineer owns the implementation. Both share the review and verification.**

A founding team of two or three people has all of these on one calendar; a Series A team starts to specialise. The default ownership above is the explicit shape so that nothing silently falls between designer and engineer.

## The AI-specific handoff — a focused extension

AI products have handoff items a generic component does not. Each of the below is its own spec sub-section:

### The streaming message component

- **Spec includes**: the exact `aria-live` region strategy (polite, atomic, update cadence), the stop / cancel button position and keyboard shortcut, copy-while-streaming behaviour, scrolling behaviour (user scroll vs auto-scroll with override).
- **Acceptance review includes**: watching a response stream in with NVDA and with VoiceOver; verifying the announcement is readable, not spammy; verifying the cancel button is keyboard-reachable mid-stream.
- **Common failure**: `aria-live="assertive"` + `aria-atomic="true"` + updates every 50ms = every token re-announces the full message, which is assistive-tech agony.

### The tool-call card

- **Spec includes**: states (proposed, approved, running, complete, failed), the approval-gate keyboard interaction, the inspection panel (how the user reads what's being proposed), the live-region announcement for each transition.
- **Acceptance review includes**: proposing a tool-call with the mouse disabled; approving via keyboard; verifying that the agent's progress through the call is announced.
- **Common failure**: the proposal appears silently; the approval button is a click-only `<div>`; the completion state is announced only visually.

### The citation / confidence surface

- **Spec includes**: how citations are rendered (inline links vs cards vs footnote block), keyboard-reachability of each citation, screen-reader announcement of confidence levels, what "low confidence" sounds like to AT.
- **Acceptance review includes**: tabbing to each citation; opening the citation preview via keyboard; reading the confidence indicator with AT.

### The refusal / safe-completion surface

- **Spec includes**: how refusals are rendered (do they look different from regular responses, and if so is the difference announced?), keyboard interaction (can the user acknowledge, ask again?), what the refusal text looks like aloud.
- **Acceptance review includes**: triggering a refusal; reading it with AT; verifying the text is usable, not a muted aside.

The additions take an AI-aware component spec from ~1 page to ~1.5 pages. Fair cost for the surface area AI products add.

## Keeping the mechanism alive

A handoff checklist that is enforced in week 1 and forgotten by week 12 is a handoff checklist that is lying about the product. Three mechanisms to keep it alive.

### CI enforcement

The axe-core-in-CI from [chapter 03](03-automated-audit-wave-and-axe.md) is the always-on signal. When the CI check breaks, the PR cannot merge; the regression is visible immediately.

### Monthly critical-journey walkthrough

The [chapter 04](04-manual-screen-reader-test.md) monthly walkthrough is the always-on signal for the manual half. Rotating owner, published findings, scheduled fixes.

### Quarterly accessibility statement review

Once a quarter, the Accessibility Statement and VPAT are reviewed against reality. New Partially Supports items that have appeared get added; items remediated get upgraded to Supports; the "last reviewed" date gets refreshed.

### The Series A readiness bump

At Series A readiness, the founding-stage mechanism is upgraded with:

- **Third-party audit on the top 5 critical surfaces** ([chapter 05](05-ada-and-eaa-legal-baseline.md)).
- **1–2 user research sessions with blind / low-vision users** ([chapter 04](04-manual-screen-reader-test.md)).
- **JAWS and TalkBack added to the walkthrough rotation** ([chapter 04](04-manual-screen-reader-test.md)).
- **Dedicated accessibility owner in the team** (if the designer is scaling into Head of Design, the accessibility ownership partially transitions to the next design hire or the first-platform engineer).
- **Localisation pipeline** ([chapter 06](06-inclusive-design-beyond-compliance.md)) if the product is going multilingual.

The founding-stage mechanism is sufficient to reach Series A readiness. The Series A readiness bump is the next-chapter investment; the shape of the handoff does not fundamentally change.

## What NOT to carry at this chapter's altitude

- **The mechanical WCAG work** — chapters 01–04.
- **The legal baseline** — chapter 05.
- **The full inclusive-design treatment** — chapter 06.

## Summary

- **The accessibility checklist is a required field** in the mod-108 spec template. Structured, not freeform; N/A items explicitly crossed out, not silently skipped.
- **The acceptance review grows a 10–15-minute accessibility pass** — keyboard, reduced-motion, screen-reader spot-check, automated scan, slow-network, content read-aloud.
- **The 'done-done' checklist expands to 16 items** — the 10 from mod-108 plus 6 accessibility and inclusive items. Still one page, still agreed with engineering, still the same every time.
- **Ownership is explicit** — designer owns content and standards, engineer owns implementation, review is shared. Nothing falls between.
- **AI-specific handoff items** cover streaming, tool-call, citation / confidence, refusal — each with its own spec sub-section and acceptance-review pass.
- **The mechanism stays alive** through CI enforcement, monthly critical-journey walkthroughs, and quarterly Accessibility Statement reviews.
- **Series A readiness is a known bump**, not a redesign — third-party audit, user research with disabled users, JAWS + TalkBack, dedicated ownership, localisation pipeline where applicable.
- **The handoff is the surface where accessibility becomes a durable product property**, not a periodic retrofit. Baking it into the mechanism is the module's load-bearing outcome.

With chapter 07, mod-109 closes. The next module, [mod-110](../mod-110-pricing-onboarding-and-activation-design/), picks up pricing, onboarding, and activation design — surfaces where this module's floor is applied end-to-end to the moments the user decides whether to stay.
