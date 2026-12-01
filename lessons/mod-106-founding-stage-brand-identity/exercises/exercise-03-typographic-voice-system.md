# exercise-03: Typographic Voice System

**Estimated effort:** 2 hours

## Objective

For the product you have been building across exercises 01 and 02, author the type system: pick a typeface (or pair) with licensing documented, build a 6–8-token type scale with line-height and tracking baked in, encode a hierarchy pattern across five page types, draft the one-page voice-and-tone principles doc, and ship the system as CSS variables plus a minimal `/typography` specimen page.

## Prerequisites

- Exercise 01 complete (direction board with type pairing and tone-of-voice sample).
- Exercise 02 complete (wordmark set in the chosen family).
- Read [chapter 03 — Typographic Voice](../03-typographic-voice.md).
- A code editor and a running web preview (CodePen, CodeSandbox, a local dev server — any works). You will ship the type system as actual CSS.

## Problem statement

The type system is the surface that carries the product between the brand's other decisions. A well-tuned scale, hierarchy, and voice can make a product feel thoughtful with no logo, no illustration, no symbol — Stripe and Linear are the demonstration. The exercise is to produce that quality of type system in ~2 hours.

## Requirements

### Part 1 — licensing audit and family selection (~15 min)

Write down, for every typeface in the system:

- **Family name.**
- **Licence type** (OFL / Apache / commercial-web / commercial-embed / Adobe Fonts subscription).
- **Source** (Google Fonts, Fontshare, foundry URL, Adobe Fonts).
- **Weights used** (list the specific weights the product ships with).
- **Variable axis availability** (weight / width / optical-size / slant).
- **Any licensing conditions** (attribution requirement, page-view cap, domain limitation, max-user count).

The output is a 3–6 line table, embedded in `brand.md`. If any entry has unclear licensing, flag it and pick an unambiguously-licensed alternative before continuing.

For this exercise, prefer OFL / Apache-licensed families — Inter, IBM Plex Sans, Geist, Space Grotesk, Fraunces, Fontshare's catalogue. If a commercial family is the right design decision for the product, record it with the correct licence tier; you do not have to purchase it for the exercise but the licence awareness is part of the deliverable.

### Part 2 — the 6–8-token type scale (~30 min)

Author a scale with eight tokens: `display-xl`, `display-lg`, `display-md`, `heading-lg`, `heading-md`, `body-md`, `body-sm`, `label-xs`. For each token, specify:

- **Size in rem** (author in rem, show the px equivalent for reference).
- **Line-height** (unitless multiplier).
- **Letter-spacing** (em or %).
- **Weight** (one weight per token; emphasis / semibold variations are separate utility).
- **Intended use** (one line — "primary page title", "body paragraph default").

Produce a second, mobile-breakpoint set for the two or three tokens that change (`display-xl`, `display-lg`, `display-md` collapse; body tokens usually stay).

Chapter 03 gives a workable reference table; adapt it rather than copy it, with changes tied to your direction. A direction that calls for a tighter / denser feel probably wants slightly smaller display sizes and tighter line-heights; an airier / warmer direction wants larger and looser.

### Part 3 — the hierarchy pattern (~30 min)

Encode the hierarchy pattern across five page types from the product:

1. **The marketing-site hero** (biggest display, longest body paragraph).
2. **A product dashboard / list page** (page title, section titles, dense tabular body).
3. **A product form page** (field labels, inline help text, button labels).
4. **An empty state** (one short display, one short paragraph, one CTA — the voice-forward surface).
5. **An error / destructive-dialog state** (precise verb-forward title, short body, two button labels).

For each page type, write the elements with their token assignments. Example:

```
Dashboard page:
  Page title:        heading-lg / semibold / fg-primary
  Section title:     heading-md / semibold / fg-primary
  Column header:     label-xs  / medium   / fg-secondary / uppercase
  Row body:          body-sm   / regular  / fg-primary
  Timestamp (meta):  body-sm   / regular  / fg-tertiary
```

The pattern is encoded as a mapping from element type to (token, weight, colour, spacing). Keep it minimal — if two elements use the same combination, either they really are the same, or one of them is under-indexed and the pattern needs a tweak.

### Part 4 — one-page voice-and-tone principles (~20 min)

Draft the voice-and-tone document. Four sections:

- **Primary voice principle (1 sentence).** The sentence that describes how the product talks. Not three principles — one. Reference examples: "Terse and operator-coded" (Linear-adjacent); "Warm, plainspoken, confident" (Stripe-adjacent); "Enthusiastic, light-touch, approachable" (consumer-adjacent).
- **Three or four tonal modifiers.** What shifts in different contexts — onboarding, error messages, empty states, confirmation dialogs. One sentence each.
- **A do / don't list of 10–20 examples.** Specific phrasings — "Say X, not Y" — grounded in the product's actual copy from exercises 01 and 02. If you only have five, write five; the number is less important than the specificity.
- **Product vocabulary list.** 10–20 terms that have specific meaning in the product (named concepts, UI elements, actions). For each, write the canonical phrasing and any terms to avoid. Example: "Workspace — the top-level tenant. Avoid: organisation, account, team."

Reference anchors (useful shapes, not templates): [Mailchimp Content Style Guide](https://styleguide.mailchimp.com/), [GOV.UK style guide](https://www.gov.uk/guidance/style-guide), [Shopify Polaris content guidelines](https://polaris.shopify.com/content/).

### Part 5 — ship it as CSS + a specimen page (~25 min)

Produce a `typography.css` file with:

- `@font-face` declarations for each family (self-hosted or using [`next/font`](https://nextjs.org/docs/app/api-reference/components/font) <!-- needs-research: confirm current Next.js /font docs URL --> / [Fontsource](https://fontsource.org/) if your stack supports it), with `font-display: swap`.
- CSS custom properties for every size, line-height, tracking, and weight token.
- A root `html { font-size: 100% }` and body set in `body-md` with the correct line-height, as the base.
- Utility classes or component-ready selectors for each token (e.g., `.text-display-md`, `.text-body-md`).

Produce a `/typography` specimen page (a single HTML page) that renders:

- Each size token with its name, px equivalent, line-height, and tracking labelled.
- Each weight the product uses, labelled.
- One sample of each page-type hierarchy from part 3.
- A short sample paragraph in the product's voice (reuse the exercise-01 tone-of-voice sample).

The specimen page is both a design-system reference (for future designers) and a QA surface (can you see the type in the running product shell, not only in Figma?).

## Starter guidance

- **Variable fonts save setup time.** One variable font covers a range of weights with a single asset download. Prefer them where available.
- **Author in `rem`, not `px`.** Users with a modified browser font-size should get a correspondingly-scaled product. `px` breaks this.
- **Test the scale at the actual sizes.** A 60 px hero looks fine in a 24-inch monitor Figma file; at 40 px on mobile it may be too dense. Test both.
- **Hierarchy is a budget.** Use the smallest hierarchy move that still reads. A section header that is `heading-md + semibold` in a different colour already reads as a header; the additional size step is often wasted.
- **Voice-and-tone examples should be from the actual product.** A generic "do say 'sign in' not 'log in'" is weaker than a product-specific "do say 'Resume workspace' not 'Restore workspace', because 'restore' implies recovery from loss, and the user's workspace was only paused". Specificity is the thing.
- **Do not skip the specimen page.** It is the single page a future designer or engineer visits to answer "what does our type look like now?". Building it once is cheap; building it later from a partially-drifted codebase is expensive.

## Acceptance criteria

The deliverable is complete when:

- The licensing audit table is written and every typeface has a clear licence.
- The eight-token type scale is authored with size, line-height, tracking, weight, and intended use for each.
- A mobile scale exists for the display tokens.
- The hierarchy pattern is written for five page types, with explicit token assignments.
- The voice-and-tone document is one page, with a primary principle, three or four tonal modifiers, a do/don't list, and a product vocabulary list.
- `typography.css` exists and ships (not just Figma styles — actual CSS variables).
- A `/typography` specimen page renders and is linkable.
- The whole system is consumable by a new engineer or designer without opening Figma.

## Stretch goals

- **Pressure-test the scale against accessibility.** Resize the browser to 200%; verify the specimen page is still fully readable with no horizontal scroll or overlap. Trigger the user font-size of 20 px (Chrome / Firefox settings) and verify the scale cascades.
- **Produce a one-paragraph *voice-off* sample.** Write a piece of copy in a voice that is deliberately wrong for your product. This is a useful specimen for the team ("here is what we should not sound like") and clarifies the right voice by contrast.
- **Add a monospace family** (if the product displays code, data, or logs). Pick a stylistic cousin to the primary family (Inter + JetBrains Mono; IBM Plex Sans + Plex Mono; Geist + Geist Mono) and add two tokens for monospace body.
- **Author the type tokens in the W3C Design Tokens Format Module JSON** shape (preview of [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/)). Transform through Style Dictionary into the same `typography.css` as a dry run of the cross-platform shape.
