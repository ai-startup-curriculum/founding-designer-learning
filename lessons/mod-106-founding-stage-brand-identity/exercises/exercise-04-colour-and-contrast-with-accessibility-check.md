# exercise-04: Colour and Contrast System with Accessibility Check

**Estimated effort:** 2 hours

## Objective

For the product you have been building across exercises 01–03, author the full colour system: brand-hue 10-stop ramp, neutral ramp, semantic palette, role tokens for light and dark mode, and WCAG 2.2 AA contrast verification on every text / background pair. Ship as CSS custom properties with a `prefers-color-scheme` / `[data-theme]` switch.

## Prerequisites

- Exercise 01 complete (direction board with colour palette).
- Exercise 03 complete (type tokens, so colour pairs with specific size and weight).
- Read [chapter 04 — Colour and Contrast](../04-colour-and-contrast.md).
- Access to a contrast checker: [WebAIM Contrast Checker](https://webaim.com/resources/contrastchecker/), [Stark](https://www.getstark.co/) <!-- needs-research: confirm current Stark URL -->, [Leonardo (Adobe)](https://leonardocolor.io/), or [APCA (Myndex)](https://www.myndex.com/APCA/) <!-- needs-research: confirm current Myndex APCA page URL -->.

## Problem statement

Colour is the token-system decision most likely to survive unchanged to Series A. Getting it right on day one — with dark mode designed in parallel and WCAG 2.2 AA contrast baked into every pair — is both cheaper and higher-leverage than fixing it later. Produce the full system.

## Requirements

### Part 1 — the brand hue ramp (~20 min)

Produce a 10-stop (or 11-stop) ramp of the brand hue from exercise 01:

- Stops: `50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950`.
- Author in a perceptually-uniform colour space where possible — [Leonardo](https://leonardocolor.io/), [Radix Colors](https://www.radix-ui.com/colors), or [Oklch via CSS Color 4](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/oklch) <!-- needs-research: confirm MDN oklch page URL -->. The ramp should feel evenly stepped, not clumped at either end.
- Each stop is hex-labelled and named (e.g., `--brand-500: #6E7CFF`).
- The brand-primary colour (the one you use for the hero accent, the primary CTA, the wordmark) is typically between 500 and 700; name which stop plays that role.

### Part 2 — the neutral ramp (~15 min)

Produce a neutral grey ramp of the same 10–11 stops. Options:

- **Pure grey** (no hue shift) — safe, usable with any brand hue, slightly flat.
- **Tinted grey** (a subtle shift toward the brand hue) — a cool grey for a blue brand, a warm grey for an orange brand. Reads as integrated, slightly more effort.
- **Radix / Tailwind-provided neutral** — pick an off-the-shelf neutral (Radix's `slate`, `gray`, `mauve`, etc.) that matches the brand hue's temperature.

Note the choice in `brand.md`. Each stop hex-labelled and named (`--neutral-50`, `--neutral-100`, ... `--neutral-950`).

### Part 3 — the semantic palette (~20 min)

Produce ramps (or at least key stops) for:

- **`success`** — green hue.
- **`warning`** — amber / yellow hue.
- **`danger`** / **`error`** — red hue.
- **`info`** (optional) — blue, often the brand hue.

For each, generate the full 10-stop ramp or at least five stops (`50, 100, 500, 700, 900`) sufficient to cover the common roles — a `bg-success` (light background for success banner), a `fg-success` (text that reads on light success background), a `border-success`, and a `solid-success` (used in filled icons / badges).

[Radix Colors](https://www.radix-ui.com/colors) provides ramps for all of these with light and dark variants; starting from Radix and tweaking is usually faster than authoring from scratch at founding stage, and it gives you accessibility-tested starting points.

### Part 4 — the role tokens for light and dark (~30 min)

Author the role-token layer for both modes. Required tokens (minimum):

- **Backgrounds:** `bg-primary`, `bg-secondary`, `bg-tertiary`, `bg-elevated` (for cards and modals).
- **Foregrounds:** `fg-primary`, `fg-secondary`, `fg-tertiary` (for disabled / placeholder / microcopy), `fg-on-accent` (text that sits on the brand-primary surface).
- **Borders:** `border-primary` (default), `border-secondary` (stronger / focus), `border-subtle` (separators, dividers).
- **Accent:** `accent-primary`, `accent-hover`, `accent-active`.
- **Semantic (role-based):** `success-bg`, `success-fg`, `success-border`; and the same triple for `warning`, `danger`, `info`.
- **Focus ring:** `focus-ring` (typically the brand colour at a stop that passes 3:1 against both light and dark backgrounds).

Each role token references a primitive-ramp stop. Produce the full table for both light and dark mode. Example excerpt:

```
          Light             Dark
fg-primary       neutral-900       neutral-100
fg-secondary     neutral-700       neutral-300
fg-tertiary      neutral-500       neutral-500
bg-primary       neutral-50        neutral-950
bg-secondary     neutral-100       neutral-900
accent-primary   brand-600         brand-400
accent-hover     brand-700         brand-300
...
```

Note the dark-mode-specific shifts from chapter 04: hue often changes slightly (not pure inversion), surfaces elevate *lighter* in dark mode, pure black and pure white are usually wrong.

### Part 5 — WCAG 2.2 AA contrast audit (~25 min)

Audit every text / background pair against WCAG 2.2 AA. Produce a table with columns:

- **Pair** (e.g., `fg-primary on bg-primary`, `fg-secondary on bg-secondary`, `fg-on-accent on accent-primary`, `success-fg on success-bg`, etc.).
- **Light-mode ratio** (via WebAIM or an equivalent tool).
- **Light-mode AA pass?** (4.5:1 for normal body, 3:1 for large text and non-text).
- **Dark-mode ratio.**
- **Dark-mode AA pass?**
- **Notes** (e.g., "passes AA for 18 px+ only — use for headings, not body").

Every failing pair must either be fixed (adjust the ramp stop, shift the role mapping) or deliberately scoped ("fg-tertiary intentionally fails 4.5:1 and is restricted to large text labels").

Include the following non-text contrast checks:

- **Primary button border / background vs. page background** — ≥ 3:1.
- **Focus ring vs. adjacent background** — ≥ 3:1.
- **Form input border vs. background** — ≥ 3:1.
- **Danger icon vs. surface** — ≥ 3:1.

The audit table lives in `brand.md`; it is the day-one accessibility baseline the product is committing to.

### Part 6 — ship as CSS + a swatch specimen (~10 min)

Produce `colour.css` (or extend `tokens.css` from exercise 03) with:

- Primitive-token declarations under `:root` for every ramp stop.
- Role-token declarations under `:root` for light mode.
- Role-token overrides under `[data-theme="dark"]` for dark mode.
- A `prefers-color-scheme: dark` media-query block that applies dark-mode tokens when the user's OS preference is dark *and* no explicit `[data-theme]` override is set.

Produce (or extend) the `/typography` page from exercise 03 into a `/design-system` page with a swatch grid: every primitive-ramp stop at its hex value, every role token with a label, a working light/dark toggle.

## Starter guidance

- **Use Leonardo or Radix to author the ramps.** Both tools produce ramps that pass by construction — stops are picked at perceptually-uniform intervals that correlate with WCAG contrast thresholds. Authoring by eye-and-hex-value is slow and typically produces a ramp that clumps.
- **Dark mode is not inverted.** Do not take your light-mode `#6E7CFF` and invert it. Test each dark-mode variant against the dark surface at its intended role; expect to shift hue by 5–15% toward a lighter / more saturated variant.
- **Accent-hover is often one stop toward darker in light mode and one stop toward lighter in dark mode.** This is the default; verify it still passes 4.5:1 against its foreground.
- **Focus ring is one of the two most-missed accessibility cases.** A grey 1-px ring that passed Figma visual review almost always fails 3:1 against adjacent background. Use the brand hue (or a saturated accent), not a muted neutral.
- **Build the audit table as you go, not at the end.** Each role-token assignment is contrast-checked at the moment it is written. Retrofitting is slower and produces panic rewrites.
- **APCA is the forward-looking reference.** [APCA](https://www.myndex.com/APCA/) is the perceptual-uniformity-based proposed successor to WCAG's contrast ratios and correlates better with actual readability. It is not yet the mandated standard (WCAG 3.0 is not final <!-- needs-research: confirm WCAG 3 draft status; last check indicated Working Draft -->), so continue to use WCAG 2.2 AA as the compliance baseline and run APCA as an additional check on body-copy readability.

## Acceptance criteria

The deliverable is complete when:

- The brand-hue ramp (10–11 stops), neutral ramp, and the four semantic ramps are authored with hex values and stop names.
- The role-token layer exists for both light and dark modes, with a complete mapping from role token to primitive stop.
- The WCAG 2.2 AA audit table is complete: every text / background pair tested, every non-text contrast case tested (buttons, focus, borders, icons), every fail either fixed or deliberately scoped.
- `colour.css` ships with primitive tokens, role tokens, dark-mode override, and `prefers-color-scheme` handling.
- A `/design-system` swatch page renders with light/dark toggle.
- The `brand.md` note is updated with the colour decisions, the audit table, and the "deferred" / "killed" notes for anything explicitly not done (additional accent colours, dataviz palette, etc.).
- The system can be consumed by a new engineer without reading Figma — only the CSS and `brand.md`.

## Stretch goals

- **Run colour-vision-deficiency simulations.** Open the specimen page in [Chrome DevTools's vision-deficiency emulation](https://developer.chrome.com/docs/devtools/rendering/apply-effects/) <!-- needs-research: confirm current Chrome rendering-pane URL --> for protanopia, deuteranopia, and tritanopia. Verify the semantic palette still reads — does `success-bg` still look different from `danger-bg` to a deuteranope? Fix any failures.
- **Author the dataviz palette** (categorical, sequential, diverging) for a plausible chart in the product. Use [ColorBrewer](https://colorbrewer2.org/) as the reference. This is an explicit extension of the semantic palette.
- **Produce a one-paragraph *colour-off* sample.** Mock a page in deliberately-wrong colours for the brand. Clarifies the right palette by contrast.
- **Run APCA alongside WCAG 2.2.** Record the APCA score for every body-text pair. Flag pairs that pass WCAG but score poorly on APCA; these are usually hard-to-read but technically compliant.
- **Author the colour tokens in W3C Design Tokens Format Module JSON** (preview of [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/)). Transform through Style Dictionary into `colour.css` and an iOS Swift palette as a dry run of cross-platform tokens.
