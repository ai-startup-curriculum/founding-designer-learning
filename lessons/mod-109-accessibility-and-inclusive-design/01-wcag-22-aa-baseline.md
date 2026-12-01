# The WCAG 2.2 AA Baseline — Operating Floor for Product and Marketing Site

## Why this chapter

Accessibility at a founding-stage AI startup is not a specialism and it is not a quarterly audit. It is **the operating floor every surface sits on, every day**. The surface the founding designer ships without that floor is the surface that will have to be rebuilt by the first accessibility hire at Series A, with sales deals waiting on the fix list and enterprise security questionnaires asking why there is no VPAT.

The floor the industry has settled on is the **[Web Content Accessibility Guidelines (WCAG) 2.2, Level AA](https://www.w3.org/TR/WCAG22/)** <!-- needs-research: confirm current WCAG 2.2 Recommendation URL and that 2.2 is still the operative version at time of authoring --> — a W3C Recommendation published in October 2023 that supersedes 2.1 (June 2018) and 2.0 (December 2008). WCAG 2.2 adds nine new success criteria at Levels A, AA, and AAA on top of 2.1 — most consequential for a product UI being around focus visibility, target size, drag alternatives, and consistent help.

This chapter is the **floor-level treatment**: the set of concrete WCAG 2.2 AA rules a founding designer is responsible for holding across every product screen and every marketing-site page, with the specific manifestation each takes in a shadcn + Radix + Tailwind + Next.js stack ([mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/), [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/)).

The chapter covers six sections.

- **Why AA and not A or AAA.** The tier that is the industry default and the reason.
- **The six-category map.** Perceivable / Operable / Understandable / Robust, condensed to the handful of categories a designer actually touches daily.
- **Contrast.** Text contrast, non-text contrast, the real-token workflow.
- **Keyboard and focus.** Full keyboard operability, visible focus, order.
- **Labels, alternatives, and announcements.** Screen-reader labelling for the surfaces a designer specifies.
- **Motion, time, and media.** Reduced motion, time limits, captions, transcripts, audio description.

Chapter 02 picks up WAI-ARIA and Radix as the component-level foundation. Chapter 03 is the automated audit; chapter 04 is the manual screen-reader test; chapter 07 ties the WCAG floor back into the mod-108 handoff contract.

## Why AA, not A or AAA

WCAG defines three conformance levels.

- **Level A** — the minimum: no keyboard traps, image alternatives, no information conveyed by colour alone. Satisfying only Level A is not conformance in any serious sense; it is "not actively broken".
- **Level AA** — the industry default. What procurement contracts, enterprise RFPs, government accessibility statements, and the US Department of Justice [ADA guidance](https://www.ada.gov/resources/web-guidance/) <!-- needs-research: confirm current DOJ ADA web-guidance URL --> all point to when they say "WCAG compliant".
- **Level AAA** — the aspirational tier. Required for some government and public-service contexts, but WCAG itself notes AAA "cannot be achieved for some content" — so Level AAA is a surface-by-surface goal, not a whole-product target.

The founding-stage answer is unambiguous: **hold AA across the whole product and marketing site, treat AAA as a per-surface stretch goal where feasible**. AA is the bar that European Accessibility Act regulators, US federal procurement under Section 508, and the ADA Title II rule all reference ([chapter 05](05-ada-and-eaa-legal-baseline.md)). Going below AA produces a product the first enterprise customer rejects; going above AA costs time the founding stage does not have.

One critical nuance: **the operating floor is the AA bar applied continuously**, not the AA-at-audit-time bar. A product that passes an audit in Q1 and then adds ten features without reapplying the floor is not "WCAG 2.2 AA conformant" in Q2 — it is "WCAG 2.2 AA conformant on the surfaces frozen at Q1". The job is not to pass an audit; the job is to hold the floor.

## The six-category map

WCAG organises its 50-plus success criteria under four principles — **Perceivable, Operable, Understandable, Robust** (POUR). A designer working day-to-day does not need the full criterion list in their head; they need a compressed six-category map that covers the daily decisions. The rest of this chapter walks through it.

- **Contrast** — colour and non-text contrast.
- **Keyboard and focus** — full keyboard operability, visible focus, order, no traps, target size.
- **Labels, alternatives, and announcements** — text alternatives, programmatic names, error identification.
- **Semantic structure** — headings, landmarks, lists, tables — the shape the assistive tech navigates by.
- **Motion, time, and media** — reduced motion, time limits, captions, transcripts.
- **Content and language** — reading level, consistent navigation, language attributes.

These six collapse the WCAG checklist into categories the designer touches. The full criterion-level mapping lives in chapter 03's audit flow and the resources list; the daily work happens in these six.

## Contrast

### Text contrast (WCAG 1.4.3 — AA)

- **Body text** (normal weight, < 24 px, or < 18.66 px bold) needs a **contrast ratio ≥ 4.5:1** against its background.
- **Large text** (≥ 24 px, or ≥ 18.66 px bold) needs **≥ 3:1**.
- **Logos and incidental text** are exempt.

Tokens, not raw values, are how you keep this honest. The token file from [mod-107 chapter 03](../mod-107-design-system-and-tokens-at-small-team-scale/03-shadcn-tailwind-and-tokens.md) <!-- needs-research: confirm mod-107 chapter 03 slug --> should pair each `color-text-*` token with the specific `color-bg-*` tokens it is designed to sit on, and the contrast must hold for *every* pair you ship. `--color-text-primary` on `--color-bg-surface` and on `--color-bg-muted` both need checking; a single bad pairing is the usual root cause of a surface failing audit.

Two tools in the daily loop:

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) <!-- needs-research: confirm current WebAIM Contrast Checker URL --> — paste two hex values, get the ratio and AA / AAA status.
- [APCA (Advanced Perceptual Contrast Algorithm)](https://www.myndex.com/APCA/) <!-- needs-research: confirm current APCA URL --> — the next-generation algorithm currently under review for WCAG 3.0; useful for sanity-checking but WCAG 2.2 AA is still measured with the 2.0-era contrast formula.

A token file with 24 colour tokens has roughly 24 × 6 = 144 potentially-bad pairings. You do not check them all; you check the pairings you actually use, which the real-token-usage audit catches ([chapter 03](03-automated-audit-wave-and-axe.md)).

### Non-text contrast (WCAG 1.4.11 — AA)

- **UI components and graphical objects** (borders of form controls, icons that carry meaning, chart elements that encode information) need **≥ 3:1** against adjacent colours.
- **Decorative** non-text does not need to meet this.

Where this bites in practice:

- **Form-field borders.** A 1 px `#E5E7EB` border on a `#FFFFFF` background is contrast ratio ~1.3:1 — well below 3:1. The field is harder to see for users with low vision; the fix is a darker border token.
- **Icon buttons.** A grey icon on a white background may meet text contrast but the surrounding button boundary needs to be perceivable; relying on hover state alone fails.
- **Chart lines.** A chart that encodes information as a pale line on a pale grid fails for low-vision users; the line colour needs ≥ 3:1 to the grid.
- **Focus rings.** The focus-visible ring must have ≥ 3:1 against the adjacent background ([keyboard section below](#keyboard-and-focus)).

### The theming trap

A product with light and dark themes is a product that has to meet contrast in both. A common failure: tokens are tuned in light mode, dark-mode values are generated by inverting, and the inverted set fails contrast on one or two surfaces. The audit catches this; the discipline is to **check both themes at token-definition time**, not after tokens ship.

## Keyboard and focus

### Full keyboard operability (WCAG 2.1.1, 2.1.2 — A)

Every interactive element — button, link, input, dropdown, dialog, menu, slider, tab, tooltip — must be operable **with the keyboard alone**, and the keyboard focus must never be trapped (user can always `Tab` out of a surface, with the specific exception of modal dialogs which trap intentionally and release on close).

The founding-designer failure modes:

- **Custom components built from `<div>`.** A `<div onClick={...}>` is not keyboard-operable; a `<button>` is. The Radix primitives from [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) do this correctly by default; a hand-rolled version almost never does ([chapter 02](02-aria-authoring-practices-and-radix.md)).
- **Click-but-no-key handlers.** `onClick` without the corresponding keyboard behaviour. An interactive `<div>` needs `role="button"`, `tabIndex={0}`, and `onKeyDown` for Enter and Space — or (better) it needs to be a `<button>`.
- **Dropdowns that only open on hover.** A menu that only opens on mouse-hover is not keyboard-reachable. Must open on focus or click as well.
- **Modal dialogs that do not trap focus.** A dialog that lets Tab escape to the page behind it breaks the interaction model; Radix Dialog does this correctly.
- **Modal dialogs that trap focus and do not release it.** On close, focus must return to the element that opened the dialog. Radix handles this; a hand-rolled modal rarely does.

### Focus visible (WCAG 2.4.7 — AA, strengthened in 2.2 by 2.4.11 Focus Not Obscured — AA)

The keyboard-focused element must be visibly indicated. In browsers' default styles this is the "focus ring" (usually a 2 px outline). The failure mode is `outline: none` without a replacement.

- **`:focus-visible`, not `:focus`.** The `:focus-visible` pseudo-class applies the focus style only when focus arrived via keyboard (not mouse click). Modern design systems — including shadcn/ui — use `:focus-visible` as the default. The Tailwind class is `focus-visible:ring-2`.
- **Ring colour has contrast.** The focus ring must have ≥ 3:1 against the adjacent background (non-text contrast rule). A pale blue ring on a pale blue button fails.
- **Ring survives on hover and selected states.** The focus ring should still be visible when the element is simultaneously hovered or selected; losing focus on hover is a common regression.

WCAG 2.2 adds **2.4.11 Focus Not Obscured (AA)**: the keyboard-focused element must not be entirely hidden by author-created content (sticky headers, cookie banners, chat widgets). The common failure: a sticky bottom bar that covers the Tab-focused input on short viewports. Fix is to pad the scroll container or shrink the bar.

### Focus order (WCAG 2.4.3 — A)

The order in which `Tab` moves focus through a page must match the **reading and logical order**. The failure mode: a visually-reordered layout (CSS `order`, `flex-direction: row-reverse`, `grid-template-areas` rearrangements) in which the DOM order and the visual order disagree. The screen reader and the keyboard both follow DOM order; the sighted user follows visual order; the two users see a different sequence.

The fix is DOM order first, visual order second. Where they must diverge, flag it in the spec doc and verify at acceptance ([chapter 07](07-accessibility-in-the-handoff.md)).

### Target size (WCAG 2.5.8 — AA, new in 2.2)

Pointer targets must be **at least 24 × 24 CSS pixels** (with some exceptions for inline links and user-agent controls). This is a weakened version of the AAA rule (44 × 44); AA is more permissive but still a floor.

Where it bites: icon buttons at 20 × 20 px; close buttons on toasts; chip-row "clear" buttons. The fix is usually to keep the icon at the smaller visual size and expand the hit area via padding (not visible background).

## Labels, alternatives, and announcements

### Non-decorative image alternatives (WCAG 1.1.1 — A)

Every non-decorative image needs text that conveys the same information.

- `<img alt="Chart showing MRR climbing from $5k to $12k across Q3">` — meaningful alt text describes what the image conveys, not "chart image".
- `<img alt="" role="presentation">` — decorative images (pure ornament) are hidden from AT.
- **Icons used alone as buttons** need an accessible name — either `aria-label` or visually-hidden text (`<span className="sr-only">`).

AI-generated visual content (hero illustrations from Midjourney / Flux, product shots from v0) still needs alt text. The AI did not write the alt text; you did.

### Form labels (WCAG 1.3.1, 3.3.2 — A)

Every form field needs a programmatically-associated label.

- `<Label htmlFor="email">Email</Label><Input id="email" />` — the shadcn-standard pattern.
- Placeholder text is not a label; a field with only a placeholder fails as soon as the user types.
- Required fields need both a visual indicator (asterisk) and a programmatic one (`aria-required="true"` or `required`).
- Errors need `aria-describedby` linking the field to the error message; "the field turns red" is not sufficient.

### Link text and button text (WCAG 2.4.4 — A)

- Links need **text that communicates their purpose** — "Learn more about pricing", not "Learn more" five times on a page.
- Buttons need labels; icon-only buttons need `aria-label`.
- The **programmatic name must contain the visible label text** (WCAG 2.5.3 — A, "Label in Name"). An icon button labelled visually as "Save" cannot have `aria-label="Submit"`; speech-input users saying "click Save" will not reach it.

### Headings and landmarks (WCAG 1.3.1, 2.4.1, 2.4.6 — A / AA)

- **Headings** follow the heading-level hierarchy. One `<h1>` per page; `<h2>` for top-level sections; `<h3>` nested; never skip levels (no `<h4>` directly under an `<h2>`).
- **Landmarks** — `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>` — let screen-reader users jump across the page structure. A product page with no `<main>` is a product page where the screen-reader user has to Tab from the logo to reach the primary content.
- The **page title** (`<title>`) describes the page. "Dashboard — Acme" beats "Acme" on every page.

## Motion, time, and media

### Reduced motion (WCAG 2.3.3 — AAA, but functionally required)

WCAG 2.3.3 is formally AAA, but respecting `prefers-reduced-motion` is widely treated as table-stakes — it is the floor the OS, browser, and most design systems are already converged on.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

A blanket reset like the one above is a starting floor. Parallax, auto-scrolling carousels, big hero transitions, and loading shimmer should respect the preference; subtle focus-ring transitions can stay.

Related: **WCAG 2.2.2 Pause, Stop, Hide — A**. Any auto-playing, auto-scrolling, or auto-updating content lasting > 5 seconds needs a user-accessible pause / stop / hide control. A hero that auto-rotates every 3 seconds fails; the fix is a pause control or a longer dwell.

### Flashing (WCAG 2.3.1 — A)

Content must not flash more than three times per second. A rare failure at founding stage (most SaaS surfaces do not flash), but AI-aware teams sometimes animate "thinking" indicators aggressively; keep them under the limit.

### Time limits (WCAG 2.2.1 — A)

If a user interaction has a time limit (session timeout, form expiry, auction bid), the user must be able to **turn it off, adjust it, or extend it** — with narrow exceptions (real-time events, 20-hour-plus limits).

The common founding-stage failure: aggressive session timeouts (15 minutes of inactivity logs out and dumps the form the user was filling). Fix: either extend the timeout, warn before logout with an extend-session dialog, or persist the draft.

### Captions and transcripts (WCAG 1.2.2, 1.2.3, 1.2.5 — A / AA)

- **Pre-recorded video with audio** needs synchronised captions (1.2.2 — A).
- **Pre-recorded audio-only** content needs a text transcript (1.2.1 — A).
- **Pre-recorded video** also needs audio description for information conveyed visually that is not in the audio track (1.2.5 — AA).
- **Live audio / video** needs live captions (1.2.4 — AA) if the content is a formal production (product launch livestreams qualify).

For a founding-stage startup, this bites on:

- **Product demo videos on the marketing site.** YouTube auto-captions are not "synchronised captions" for WCAG purposes; they are an assistive guess. Real captions require review. The common path is to generate captions with an auto-caption tool (YouTube, Rev, Descript) and then **review and correct every one** before publishing.
- **Podcast episodes** on the marketing site need a transcript.
- **Hero video loops with no audio** are not captioned (no audio to caption), but if they convey information (e.g., a feature demo), the information must be available in surrounding page text or as audio description.

### Captions quality

A caption that says "[inaudible]" every 30 seconds is not a WCAG-passing caption. A caption with timing off by two seconds and words transcribed wrong is worse than no caption. Budget the time: captioning a 3-minute marketing-site video with correction takes 20–30 minutes if you start from auto-captions and clean up.

## The WCAG 2.2 additions (what changed from 2.1)

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) <!-- needs-research: confirm current WCAG 2.2 URL --> added nine new success criteria. The AA ones a founding designer must add to the baseline since 2.1:

- **2.4.11 Focus Not Obscured (Minimum) — AA.** Keyboard focus is not entirely hidden by author-created content.
- **2.4.12 Focus Not Obscured (Enhanced) — AAA.** Entirely visible; AAA so aspirational, not floor.
- **2.4.13 Focus Appearance — AAA.** A specific size and contrast of the focus indicator; AAA.
- **2.5.7 Dragging Movements — AA.** Any drag operation must have a non-drag alternative (click, button). Consequential for sortable lists, kanban boards, drawing surfaces.
- **2.5.8 Target Size (Minimum) — AA.** Pointer targets ≥ 24 × 24 CSS px (with exceptions).
- **3.2.6 Consistent Help — A.** If a help mechanism (help link, contact form, chat) appears on multiple pages, it appears in the same relative order on each.
- **3.3.7 Redundant Entry — A.** Information the user has already entered within a process must either be auto-populated or available to select, not re-entered.
- **3.3.8 Accessible Authentication (Minimum) — AA.** Authentication cannot require a cognitive function test (remembering a password, solving a puzzle) unless an alternative is available — typically satisfied by supporting password managers, passkeys, email-link auth, or SSO.
- **3.3.9 Accessible Authentication (Enhanced) — AAA.** No cognitive-function test at all.

The two most likely to bite the founding-designer workflow: **2.5.7 Dragging Movements** (sortable kanbans need click-to-move alternatives) and **3.3.8 Accessible Authentication** (CAPTCHAs that only present a puzzle fail; password-manager-friendly inputs pass).

## What the AA baseline does not cover

The WCAG 2.2 AA bar is the floor, not the ceiling. It does not:

- **Address cognitive accessibility comprehensively.** The AA criteria for reading level (3.1.5 — AAA), consistent help (3.2.6 — A), redundant entry (3.3.7 — A) help, but cognitive accessibility is a richer surface area — covered in [chapter 06](06-inclusive-design-beyond-compliance.md).
- **Mandate inclusive content.** Plain-language writing, non-ableist terminology, non-English-user considerations — all inclusive-design territory, not WCAG.
- **Cover the AI-specific accessibility surfaces.** Streaming message bubbles that auto-scroll, tool-call cards that announce model actions, confidence indicators — [chapter 02](02-aria-authoring-practices-and-radix.md) and chapter 06.
- **Handle situational and temporary disability** — a parent holding a baby one-handed, a user on a bright train platform, a user with a sprained wrist. Inclusive-design territory ([chapter 06](06-inclusive-design-beyond-compliance.md)).

The floor is the floor. The job is to hold it and then build above it.

## Summary

- **WCAG 2.2 Level AA is the industry operating floor** for product and marketing surfaces; AAA is a per-surface stretch goal, Level A alone is not conformance.
- **Six categories compress the daily work** — contrast, keyboard and focus, labels, semantic structure, motion and time, content and language.
- **Contrast is a token-definition problem.** Every text-on-background and non-text-on-background pairing you ship must meet the ratio (4.5:1 body, 3:1 large or non-text) in both themes.
- **Keyboard operability is the default**, not the fallback — focus-visible with high-contrast ring, Tab order matches reading order, modal focus traps release on close, target size ≥ 24 × 24.
- **Labels and alternatives are non-optional** — form labels programmatically associated, icon buttons named, images alt-texted, headings hierarchical, landmarks present.
- **Motion, time, and media** — respect `prefers-reduced-motion`, give pause controls for autoplay, caption pre-recorded video, transcript pre-recorded audio.
- **WCAG 2.2's new AA criteria bite in specific places** — dragging alternatives, 24 × 24 pointer targets, focus-not-obscured, accessible authentication.
- **AA is the floor, not the ceiling.** Cognitive, inclusive, and AI-specific concerns live above it — in chapters 02 (ARIA + Radix), 06 (inclusive design), and the mod-108 handoff integration in chapter 07.

Chapter 02 picks up **the component-level foundation** — WAI-ARIA Authoring Practices and Radix UI primitives as the way a founding team gets the keyboard, focus, and labelling right without rebuilding each component from scratch.
