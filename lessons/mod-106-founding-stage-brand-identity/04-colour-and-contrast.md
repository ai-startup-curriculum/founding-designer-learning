# Colour and Contrast — Brand, Semantic, Dark Mode, and WCAG 2.2 AA from Day One

## Why this chapter

A colour system is one of the few brand decisions a Founding Designer makes in week one that will almost certainly survive to Series A unchanged. Typography can be re-set in a sprint; motion signatures can be re-worked; wordmarks can be refreshed. Colour is persistent: it is encoded in tokens that propagate through components, invoices, marketing pages, loading states, app-store screenshots, and — critically — the user's memory of what the product looks like. Getting colour right at the start is both cheaper and higher-leverage than fixing it later.

Getting it right at founding stage means four interlocking decisions:

- **Brand colour** — the one or two anchors that signal the product.
- **Semantic colour** — the conventional palette (success / warning / error / info, text / background / border / surface) that every component consumes.
- **Dark mode** — not an afterthought; designed in parallel with the light palette, not translated after.
- **Contrast and accessibility** — WCAG 2.2 AA contrast ratios baked into every pair from day one, not patched on at the pre-launch accessibility review.

Getting any one of these wrong produces a colour system that works on the marketing page and breaks everywhere else. This chapter is the discipline for getting all four right at founding stage.

## The brand colour — one anchor, not six

The modal founding-stage colour-system mistake is over-palette: 12 brand colours, each with 10 tints, authored in the Figma file before anyone knows which ones will actually appear in the product. The modal correct move is the opposite — **one brand colour, chosen deliberately, with a single supporting accent at most**. Everything else is semantic.

The one-colour frame:

- **A single brand hue** that owns the primary call-to-action, the key link treatment, the brand-moment surfaces (marketing hero accent, onboarding success state, logo), and — importantly — **nothing else**. The brand colour's job is to be scarce; if it is on every button, chip, icon, and chart segment, it stops meaning *brand* and starts meaning *generic highlight*.
- **A full tint / shade ramp of that hue** (usually 10 or 11 stops: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950 — the [Tailwind CSS colour scale convention](https://tailwindcss.com/docs/customizing-colors) <!-- needs-research: confirm current Tailwind docs URL for customising colors --> is a reasonable default even if you do not use Tailwind). Each stop is tested for contrast against both light and dark backgrounds before shipping — see the WCAG section below.
- **A neutral grey ramp** of 10–11 stops that carries all the non-brand surfaces (backgrounds, borders, body text, secondary text, disabled states). The neutral ramp often has a slight tint of the brand hue (a cool grey for a blue brand; a warm grey for an orange brand) so it reads as integrated, not generic.
- **No secondary brand colour unless there is a specific reason.** The need for a secondary almost always arrives later, when the product adds a second category or a sub-product. Resist adding it earlier.

A rule that helps: **the brand colour should be identifiable from a 100 ms glance at a browser tab favicon**. If a user looking at the tab can say "yes, this is [product]" before reading, the brand colour is doing its job; if the tab is indistinguishable from any other software product, the brand colour is under-committed.

### Choosing the brand hue

Hue selection is one of the few places where a Founding Designer should run a small amount of competitive-landscape research before committing. The fastest version:

1. **List the 5–10 competitor / adjacent products.** Capture their primary brand colour.
2. **Plot the hues on a colour wheel.** A visible cluster (e.g., most AI products sit in the purple–blue 240–280° range as of 2025) is a *negative* signal — picking from the cluster makes the product harder to tell apart.
3. **Pick from the under-represented regions.** Warm hues (reds, oranges, pinks, warm yellows) are currently under-represented in AI tooling and over-represented in consumer products; the reverse is true in developer tooling. Use the asymmetry.
4. **Stress-test the chosen hue against the positioning.** A warm red for a mental-health product reads as alarm; a bright green for a meditation product reads as nausea; a bright yellow for a serious-financial product reads as construction-warning. Colour has cultural weight, and the positioning has to survive the hue.

Formal colour-theory grounding, if you want to go deeper: [Josef Albers's *Interaction of Color*](https://yalebooks.yale.edu/book/9780300179354/interaction-of-color/) <!-- needs-research: confirm current Yale Books URL for Albers's Interaction of Color --> is the long-running foundation reference; [NN/g's practical colour articles](https://www.nngroup.com/topic/visual-design/) are usable at founding-stage altitude.

### The accent colour, if there is one

A single accent beyond the brand colour is sometimes justified for:

- **Warning / destructive surfaces** when the brand colour is close to the semantic-warning hue (a product with an orange brand needs a distinct warning red; a product with a blue brand can usually use blue for primary actions and red for destructive without conflict).
- **A contrasting illustration / hero accent** when the marketing surface needs a second colour for layout contrast. Pick a complementary or split-complementary hue; test it as much as the brand colour.
- **A distinct "AI" or "assistant" surface colour** when the product has an AI feature that lives in a persistent sidebar or chat. A specific colour for the AI surface (often a gradient from the brand hue to an adjacent hue) is a current convention. Use sparingly.

At most two brand-adjacent hues at founding stage; three or more is Series B.

## Semantic colour — the pattern every system needs

Alongside the brand palette, every product needs a semantic palette: the colours that encode state and meaning across components. Shipping without a semantic palette is a classic founding-stage brand defect — the brand colour creeps onto success states, every destructive-dialog is a slightly different red, and the surface starts to feel like a Dribbble shot rather than a product.

A minimally-sufficient semantic palette:

| Token name          | Role                                                    | Typical hue                       |
|---------------------|---------------------------------------------------------|-----------------------------------|
| `success`           | Successful operation, positive confirmation             | Green                             |
| `warning`           | Non-blocking caution, "proceed carefully"               | Amber / yellow                    |
| `danger` / `error`  | Destructive action, error state, blocking problem       | Red                               |
| `info`              | Informational callout (optional)                        | Blue (often the brand hue)        |
| `neutral`           | Non-semantic chips, default badge, inactive state       | Grey                              |

Each semantic token needs a **ramp** (the same 10-stop structure as the brand palette) so components can pick the correct stop for their context: a success-banner background is typically `success-50` with `success-700` text, while a success-icon in a button might be `success-500`.

Alongside the semantic hues, the UI needs a **surface palette**:

| Token name           | Role                                                    |
|----------------------|---------------------------------------------------------|
| `bg-primary`         | Main app background                                     |
| `bg-secondary`       | Card / panel / elevated surface                         |
| `bg-tertiary`        | Nested surface, hover background                        |
| `fg-primary`         | Main body text                                          |
| `fg-secondary`       | Secondary / caption text                                |
| `fg-tertiary`        | Disabled / placeholder / microcopy                      |
| `border-primary`     | Default border                                          |
| `border-secondary`   | Stronger / focused / separator border                   |

The naming above follows a *role-based* convention (what the colour does) rather than a *value-based* one (what the colour is). A role-based system survives a rebrand (change the token value, components do not change); a value-based system (`grey-700`, `blue-500` referenced directly in components) is cheap at first and expensive at Series A, when every component that referenced `grey-700` has to be audited to decide whether it should now reference `fg-primary`, `border-primary`, or `bg-tertiary`.

[Radix Colors](https://www.radix-ui.com/colors), [Tailwind CSS default palette](https://tailwindcss.com/docs/customizing-colors), [Material Design 3 colour system](https://m3.material.io/styles/color/system/overview), and [IBM Carbon colour tokens](https://carbondesignsystem.com/elements/color/overview/) <!-- needs-research: confirm current Carbon colour URL --> are usable references for role-based colour systems to study before authoring your own.

## Dark mode — designed in parallel, not translated after

Dark mode is table-stakes for most AI products in 2025–2026 — developer-tool and operator-coded products are overwhelmingly dark-primary; consumer products that do not support dark mode read as incomplete. The common failure is to design a light palette, ship it, then "add dark mode" six months later by inverting values. Inversion does not work — a light palette with a #0070F3 blue inverted produces a dark-mode blue that is unreadably bright on a dark surface.

The discipline is to **author both modes in parallel** from day one:

- **Each role token has two values** (`fg-primary` in light mode = near-black; `fg-primary` in dark mode = near-white). Components consume the token and the theme switcher resolves it.
- **Hue is often adjusted, not just lightness.** The light-mode brand colour at, say, 50% lightness may need to shift slightly in hue in dark mode to maintain the same *feel* against a dark surface. Test visually, don't trust the inversion.
- **Contrast is re-tested per mode.** A `fg-secondary` that passes AA against light-mode `bg-primary` may fail against dark-mode `bg-primary`. The ramps are not symmetric.
- **Surface elevation reverses direction.** In light mode, "elevated" surfaces are typically *lighter* than the base (card above background). In dark mode, "elevated" surfaces are typically *lighter still* — the base is darker, the card is one step up toward grey. This is counter-intuitive on first encounter but is the convention Material and most dark-mode design systems use.
- **Pure black and pure white are usually wrong.** `#000000` backgrounds produce contrast too strong against pure-white text and can feel like a hole in the screen; `#FFFFFF` light-mode text at AAA contrast can feel harsh. Dark mode typically uses a very-near-black like `#0A0A0A` or `#111111`; light mode text often uses `#1A1A1A` or similar.
- **System sync vs. explicit toggle.** Products should respect the OS-level colour-scheme preference by default (`prefers-color-scheme: dark` in CSS) and offer an explicit override toggle. Respecting the system is non-negotiable for operator-coded products.

Implementation notes:

- **CSS custom properties with a class-based or `data-theme`-based switch** is the common web shape: author `--fg-primary` once at `:root` and once under `[data-theme="dark"]`, let components reference the variable. The theme-switch JS changes the `data-theme` attribute; no component code changes.
- **Tailwind's `dark:` modifier** works for small projects but produces component-authored dark mode (every component redeclares its dark variant) that drifts over time. Prefer role-based tokens that resolve themselves.
- **Media / SVG assets need both-mode treatment**. A logo in a dark `.svg` that is placed on a dark background becomes invisible; the solution is usually `currentColor` SVGs that inherit text colour, or two asset variants with a media-query swap.

[`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/) picks up the token engineering (W3C Design Tokens, Tokens Studio, Style Dictionary) in detail. At this chapter's altitude, the point is that dark mode is a **design decision taken on day one**, not an engineering retrofit at Series A.

## WCAG 2.2 AA contrast — the minimum from day one

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) is the current W3C accessibility standard (replacing WCAG 2.1 as of October 2023). The contrast requirements have not changed between 2.1 and 2.2, but the broader set of success criteria has grown; this chapter sticks to the contrast ones.

The four success criteria that every founding-stage colour decision has to meet:

- **[SC 1.4.3 (Contrast — Minimum), AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).** Text and images of text must have a contrast ratio of at least **4.5:1** for normal text and **3:1** for large text (18 pt / 24 px regular, or 14 pt / 18.66 px bold).
- **[SC 1.4.11 (Non-text Contrast), AA](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).** User-interface components (buttons, form inputs, focus indicators) and meaningful graphical objects must have a contrast ratio of at least **3:1** against adjacent colours.
- **[SC 1.4.1 (Use of Color), A](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).** Colour is not used as the only means of conveying information. (Error states have both a colour and an icon / text; required-field asterisks are not colour-only.)
- **[SC 1.4.6 (Contrast — Enhanced), AAA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html)** — **7:1** normal text, **4.5:1** large text. AA is the mandated baseline; AAA is the stretch target for critical surfaces (long-reading text, legal copy, accessibility-forward products).

Three practical rules for day-one compliance:

- **Every text / background pair in the token system is contrast-tested before ship.** [WebAIM's Contrast Checker](https://webaim.com/resources/contrastchecker/) and [APCA (the newer research prototype)](https://www.myndex.com/APCA/) <!-- needs-research: confirm current Myndex APCA page URL; APCA is the perceptual-uniformity-based proposed successor to WCAG contrast ratios, not yet formally adopted --> are the two tools in current practice. WebAIM gives you the WCAG 2.2 ratio; APCA gives you a perceptually-tuned score that correlates better with actual readability but is not yet part of the WCAG spec.
- **Focus indicators at ≥ 3:1 against adjacent colour.** A thin light-grey focus ring on a near-white background is a common accessibility defect. Use the brand colour or a high-contrast neutral for focus; test the pair.
- **Hover and active states still meet contrast.** A primary button that darkens on hover must keep text contrast; it is easy to design a hover state that fails even though the resting state passes.

A specific anti-pattern worth naming: **using the brand colour for body-text links at a stop too light to meet 4.5:1**. A pale blue link on a white background that looks "modern" in the Figma file typically fails AA; the common fix is to use a *darker* stop of the brand colour for links (brand-700 or brand-800 rather than brand-500).

### Contrast tooling for the workflow

- **[Stark](https://www.getstark.co/)** <!-- needs-research: confirm current Stark URL and plugin availability --> — Figma / web plugin suite for contrast and accessibility checking directly in the design tool.
- **[Contrast Finder (Tanaguru)](https://contrast-finder.tanaguru.com/)** <!-- needs-research: confirm current Contrast Finder URL --> — suggests the nearest passing colour to a failing pair.
- **[Leonardo (Adobe)](https://leonardocolor.io/)** — a tool for authoring entire palettes to WCAG contrast targets; produces full ramps that pass by construction.
- **[Chroma.js](https://gka.github.io/chroma.js/)** <!-- needs-research: confirm current Chroma.js URL --> — a colour-manipulation JavaScript library, useful for generating token ramps programmatically.
- **Browser DevTools** — [Chrome DevTools](https://developer.chrome.com/docs/devtools/) <!-- needs-research: confirm current Chrome DevTools accessibility pane URL --> and [Firefox DevTools](https://firefox-source-docs.mozilla.org/devtools-user/accessibility_inspector/) <!-- needs-research: confirm current Firefox accessibility-inspector URL --> both report contrast in the computed-style inspector. Use them on the running product, not only on the Figma mocks.
- **[axe DevTools](https://www.deque.com/axe/devtools/)** — automated accessibility scans including contrast; useful in CI as a regression guard.

The workflow that ships compliant from day one looks like: Leonardo (or equivalent) to author the ramp → tokens in code → Stark / DevTools check in Figma and browser → axe in CI. The alternative (design first, test accessibility later) produces a palette that is 40% non-compliant on the day of the accessibility audit.

## Semantic use of colour — not the only channel

[SC 1.4.1 (Use of Color)](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) makes an orthogonal point from contrast: colour must not be the only channel carrying information. Several specific moves:

- **Errors use both colour and an icon** (and often a label). A red border alone on an input is not accessible to a colour-blind user.
- **Required fields are marked with an asterisk** (or a label), not just a coloured marker.
- **Charts use shape and pattern, not only hue**, to differentiate series. A dashed line vs. a solid line; a circle marker vs. a square.
- **Status chips include text**: "Success", "Error", "Pending" — not just green / red / amber circles.

Approximately 8% of men and 0.5% of women have some form of colour-vision deficiency ([Colour Blind Awareness statistics](http://www.colourblindawareness.org/colour-blindness/types-of-colour-blindness/) <!-- needs-research: confirm current Colour Blind Awareness URL and statistics -->); shipping colour-only state encoding is shipping a product that is unreadable to a meaningful fraction of users.

Tools to pressure-test: [Sim Daltonism (macOS)](https://michelf.ca/projects/sim-daltonism/) <!-- needs-research: confirm current Sim Daltonism project URL -->, [Color Oracle](https://colororacle.org/) <!-- needs-research: confirm current Color Oracle URL -->, and [Chrome DevTools's vision-deficiency rendering mode](https://developer.chrome.com/docs/devtools/rendering/apply-effects/) <!-- needs-research: confirm current Chrome Rendering pane URL for CVD simulations -->.

## Encoding the system — tokens, not hex values

The colour system should ship as **design tokens**, not as hex values scattered across components. A workable founding-stage shape:

```css
/* tokens.css */
:root {
  /* Brand — the hue ramp */
  --brand-50:  #f5f3ff;
  --brand-100: #ede9fe;
  --brand-200: #ddd6fe;
  /* ... through --brand-950 */

  /* Semantic — role tokens that reference the ramps */
  --fg-primary:     var(--neutral-900);
  --fg-secondary:   var(--neutral-700);
  --fg-tertiary:    var(--neutral-500);
  --bg-primary:     var(--neutral-50);
  --bg-secondary:   var(--neutral-100);
  --border-primary: var(--neutral-200);
  --accent-primary: var(--brand-600);
  --accent-hover:   var(--brand-700);

  --success-bg:   var(--green-50);
  --success-fg:   var(--green-700);
  --danger-bg:    var(--red-50);
  --danger-fg:    var(--red-700);
  /* etc. */
}

[data-theme="dark"] {
  --fg-primary:     var(--neutral-100);
  --fg-secondary:   var(--neutral-300);
  --fg-tertiary:    var(--neutral-500);
  --bg-primary:     var(--neutral-950);
  --bg-secondary:   var(--neutral-900);
  --border-primary: var(--neutral-800);
  --accent-primary: var(--brand-400);
  --accent-hover:   var(--brand-300);

  --success-bg:   /* ... */;
  --success-fg:   /* ... */;
  /* etc. */
}
```

Two layers: **primitive tokens** (the ramps, `--brand-600`, `--neutral-900`) and **role tokens** (`--fg-primary`, `--accent-primary`) that reference the primitives. Components reference *only the role tokens*; primitives are an implementation detail. A rebrand then changes a dozen role-token assignments, not every component.

[`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/) picks up the W3C Design Tokens Format Module shape, which authors the same structure in JSON and transforms to CSS variables, SwiftUI colours, and Android XML through [Style Dictionary](https://amzn.github.io/style-dictionary/) <!-- needs-research: confirm current Style Dictionary docs URL -->. At this chapter's altitude, CSS custom properties are enough; the structure is what matters.

## Common anti-patterns

- **Shipping without dark mode because "it's not MVP".** It is. Add it on day one; retrofitting at Series A is painful.
- **Role-free colour usage.** Components referencing `#5B6FEE` or `grey-700` directly. By month six, nobody remembers which uses are brand and which are neutral, and a rebrand costs weeks.
- **The brand colour on every interactive element.** Dilutes the brand colour's meaning. Reserve it for primary action and brand moments.
- **Contrast-failing links in body text.** Brand-500 on white usually fails AA; shift to brand-700 or brand-800 for text contexts.
- **Pure black backgrounds in dark mode.** Too harsh. `#0A0A0A` to `#111111` is the current convention.
- **Accessibility checked only at launch.** Each component should be contrast-checked at the token-definition stage; tools in-flow (Stark, Leonardo, DevTools) prevent regression.
- **Colour-coded state without text.** Red / green status dots with no label are inaccessible to colour-blind users and ambiguous to everyone else.

## What NOT to carry at this chapter's altitude

- **The motion-signature colour move** — gradients, ambient-glow transitions, loading-state hues. Chapter 05.
- **Multi-brand or theming at platform scale** — the token engineering for a product that themes per customer. [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).
- **Deep accessibility audits** — beyond the AA-contrast floor. [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- **Colour decisions for data visualisation at scale** — categorical / sequential / diverging palettes for charts. A real discipline; out of scope at this altitude. [ColorBrewer](https://colorbrewer2.org/) is the usual starting reference.

## Summary

- **One brand colour, deliberately chosen against the competitive landscape, with a 10-stop ramp.** At most one accent; secondary brand colours are a Series B concern.
- **A role-based semantic palette** — `fg-primary`, `bg-secondary`, `accent-primary`, `success`, `warning`, `danger` — so components consume meaning, not hex.
- **Dark mode designed in parallel** with light mode, not translated after. Hue shifts, not just lightness; surfaces elevate *lighter* in dark mode; avoid pure black.
- **WCAG 2.2 AA contrast from day one** — 4.5:1 for body text, 3:1 for large text and non-text components, focus indicators ≥ 3:1. Author with Leonardo / Stark / APCA; test with axe and DevTools.
- **Colour is not the only state channel** — pair with icons, text labels, and shape so colour-blind users and screen readers can parse state.
- **Encode as design tokens** (primitive + role two-layer) in CSS custom properties (and later W3C Design Tokens JSON — see [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/)).

Chapter 05 picks up the motion signature — the entrance / exit / loop vocabulary, timing curves, and primitives that give the colour system kinetic life without making the product noisy.
