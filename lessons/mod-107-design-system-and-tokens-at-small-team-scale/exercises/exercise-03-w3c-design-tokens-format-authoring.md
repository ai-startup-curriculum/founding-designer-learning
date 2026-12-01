# exercise-03: W3C Design Tokens Format Authoring

**Estimated effort:** 3 hours

## Objective

Author the **full token file** for your product in the W3C Design Tokens Format Module (DTCG) shape. The deliverable is a set of `.tokens.json` files — primitives, light-semantic, dark-semantic — totalling ~100–150 tokens, correctly typed, correctly aliased, with role names and `$description` fields on the non-obvious tokens. This is the single file the next two exercises (Style Dictionary pipeline, shadcn stack) consume.

## Prerequisites

- Exercise 02 complete (Figma variables authored, so you know the shape your token file needs to match).
- Read [chapter 03 — W3C Design Tokens Format](../03-w3c-design-tokens-format.md).
- A code editor with JSON schema support (VS Code with the [DTCG JSON schema](https://github.com/design-tokens/tooling-schemas) <!-- needs-research: confirm current DTCG tooling-schemas GitHub URL --> installed is pleasant; any editor works).
- A `tokens/` directory in your engineering repo (or a scratch repo you will wire up in exercise 04).

## Problem statement

Design tokens are the single most-leveraged artefact in the system — they are referenced by Figma variables, by CSS, by Tailwind, by native platforms, and they are the mechanism by which design decisions survive a rewrite of the code. Authoring them in the W3C DTCG shape at founding stage costs about an hour more than inventing a bespoke JSON shape and saves the rewrite at Series A.

## Requirements

### Part 1 — `tokens/core.tokens.json` (primitives) (~60 min)

Produce the primitives file. Required content:

**Colour ramps** — one ramp per hue, 5–11 stops. Use the `50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950` convention (Tailwind, Radix Colors):

- `color.brand.*` — your brand hue (from mod-106 exercise 04 or a fresh pick).
- `color.neutral.*` — grey ramp (plain grey or tinted).
- `color.success.*` — green.
- `color.warning.*` — amber / yellow.
- `color.danger.*` — red.

Minimum 5 stops per ramp (50, 100, 500, 700, 900); 10–11 is cleaner.

**Spacing scale** — `space.*` on a 4px base (`1 = 4px`, `2 = 8px`, `3 = 12px`, `4 = 16px`, `5 = 20px`, `6 = 24px`, `8 = 32px`, `10 = 40px`, `12 = 48px`, `16 = 64px`).

**Radius** — `radius.none`, `radius.sm`, `radius.md`, `radius.lg`, `radius.full` (= `9999px` for pill shapes).

**Typography primitives** — `font.family.sans`, `font.family.mono`, `font.size.*` (xs, sm, body, lg, h3, h2, h1), `font.weight.*` (regular, medium, semibold, bold), `font.lineHeight.*` (tight, normal, relaxed).

**Motion primitives** — `motion.duration.*` (micro, short, standard, emphasised), `motion.easing.*` (out, in, in-out as cubic-bezier arrays).

**(Optional) Shadow** — if your system uses elevation, 2–4 shadow tokens as composite `$type: shadow`.

**Required formal properties** for each token:

- `$value` is required.
- `$type` is either declared on the token or inherited from the group. Prefer inheritance: `"$type": "color"` on the group, no `$type` on each token below.
- `$description` is **not** required on primitives but is useful for stops that are special-cased (e.g., `brand.500 — brand primary; the stop used by accent.default`).

### Part 2 — `tokens/semantic.light.tokens.json` (~45 min)

The semantic / role layer for light mode. Every token here **references a primitive** using `{group.path.token}` syntax. No raw hex at this layer.

Minimum set:

```
color.bg.primary       → color.neutral.50
color.bg.secondary     → color.neutral.100
color.bg.tertiary      → color.neutral.200
color.bg.elevated      → color.neutral.50

color.fg.primary       → color.neutral.900
color.fg.secondary     → color.neutral.700
color.fg.tertiary      → color.neutral.500
color.fg.on-accent     → color.neutral.50

color.border.subtle    → color.neutral.200
color.border.strong    → color.neutral.400

color.accent.default   → color.brand.600
color.accent.hover     → color.brand.700
color.accent.active    → color.brand.800

color.focus-ring.default → color.brand.500

color.success.bg       → color.success.50
color.success.fg       → color.success.700
color.success.border   → color.success.200

color.warning.bg       → color.warning.50
color.warning.fg       → color.warning.700
color.warning.border   → color.warning.200

color.danger.bg        → color.danger.50
color.danger.fg        → color.danger.700
color.danger.border    → color.danger.200
```

Every role token has `$description` if its role is non-obvious. Example:

```json
"focus-ring": {
  "default": {
    "$value": "{color.brand.500}",
    "$description": "Focus-visible ring. Must pass ≥3:1 against both bg/primary (light and dark)."
  }
}
```

### Part 3 — `tokens/semantic.dark.tokens.json` (~30 min)

Dark-mode semantic layer. Same keys as `semantic.light.tokens.json`; different primitive references.

```
color.bg.primary       → color.neutral.950
color.bg.secondary     → color.neutral.900
color.bg.tertiary      → color.neutral.800
color.bg.elevated      → color.neutral.900   (not pure black)

color.fg.primary       → color.neutral.100
color.fg.secondary     → color.neutral.300
color.fg.tertiary      → color.neutral.500
color.fg.on-accent     → color.neutral.950

color.accent.default   → color.brand.400     (lighter in dark mode)
color.accent.hover     → color.brand.300
color.accent.active    → color.brand.200
```

Reminder: **dark mode is not inverted.** Each dark-mode value is picked for contrast against the dark surface, not by flipping the light-mode value. Expect the brand hue to shift one or two stops lighter in dark mode.

### Part 4 — verify (~20 min)

Load the token file in an online DTCG validator or in Tokens Studio (exercise 04 covers Tokens Studio in depth; for this exercise, just open the plugin's file importer and verify it accepts the file).

Specific checks:

- **Every reference resolves.** `{color.brand.500}` must point to a real token in `core.tokens.json`. Typos in reference paths are the most common error.
- **Every token has a `$type`** (directly or via group inheritance).
- **No raw hex at the semantic layer.** `grep '"#[0-9A-Fa-f]' semantic.*.tokens.json` should return nothing.
- **Light and dark have the same keys.** A key present in light but not dark (or vice versa) is a bug — write a quick diff script or eyeball the two files side-by-side.

### Part 5 — a one-page README note (~15 min)

Add a short README to `tokens/` describing:

- The three files and their roles (primitives, semantic-light, semantic-dark).
- The naming convention (kebab-case, role names, no appearance names).
- How to add a new token (which file, which section, what `$type` and `$description`).
- How references work (`{group.path.token}`).
- A pointer to the Style Dictionary build (exercise 04).

This note is for the next engineer or designer who opens `tokens/` and needs to know what to do.

## Starter guidance

- **Start from the primitive values you already have.** Mod-106 exercise 04 produced CSS custom properties for colour; exercise 03 produced type tokens; exercise 05 produced motion tokens. Translate those to DTCG JSON — do not re-invent the palette.
- **Keep ramp stops at the Tailwind / Radix convention (50..950).** Future-you will be grateful not to have two different ramp conventions in the same system.
- **Resist authoring component-local tokens** (`button.bg.default`, `card.padding`). At founding stage, components reference the semantic layer directly. Component-local tokens are a chapter-07 scope-cap item.
- **Use `$description` sparingly and well.** Not every token needs one. Tokens that need one: `focus-ring/default` (why this stop — accessibility reason), `brand.500` (the role of this specific stop), `fg/tertiary` (if it intentionally fails contrast, name that).
- **Avoid camelCase keys.** DTCG accepts them, but kebab-case translates more cleanly to CSS variables (`--color-bg-primary`) and Tailwind theme keys.
- **Index names as strings in JSON.** `"500": {...}` not `500: {...}`. JSON object keys are strings anyway, and quoting makes the file portable to languages where numeric keys are awkward.
- **If you have shadows in the Figma library, use composite `shadow` tokens.** The composite form (`$value` is an object with `color`, `offsetX`, `offsetY`, `blur`, `spread`) round-trips cleanly through Style Dictionary.

## Acceptance criteria

The deliverable is complete when:

- Three files exist: `tokens/core.tokens.json`, `tokens/semantic.light.tokens.json`, `tokens/semantic.dark.tokens.json`.
- Primitives cover colour (5 ramps), spacing (10 stops), radius (5 stops), typography (7 size steps, 4 weights, 3 line heights, 2 families), motion (4 durations, 3 easings).
- Semantic layer covers `bg`, `fg`, `border`, `accent`, `focus-ring`, `success`, `warning`, `danger` at light and dark.
- Every semantic token is a reference to a primitive, not a raw hex.
- Every token has `$type` (directly or via group inheritance) and `$value`; non-obvious tokens have `$description`.
- Light and dark semantic files have identical key sets.
- The whole token file validates as JSON and loads without error in Tokens Studio (or a DTCG validator).
- A `tokens/README.md` exists with the four-point explainer and a pointer to the Style Dictionary build.

## Stretch goals

- **Author the composite `typography` tokens** in the DTCG draft shape — a `body` token with family + size + weight + line-height all composed. Compare to the separate-primitive approach; pick whichever reads better for your product and defend the choice in the README.
- **Add density tokens** for a compact variant (a second mode on `space.*` that shrinks every spacing step by one level). Only do this if your product has a clear density need (data-dense dashboard); otherwise skip.
- **Produce an [Oklch](https://oklch.com/) version of the brand ramp** <!-- needs-research: confirm current oklch.com URL --> alongside the hex version. Document both; note which is the current `$value`. This is a dry run of a modern-colour-space migration.
- **Set up a GitHub Actions / pre-commit check** that runs a DTCG validator against the token files and fails the build on validation errors. This is the chapter-04 CI hygiene preview.
- **Write a script that diffs light and dark key sets** and fails if they diverge. This prevents the "I added `color/accent/muted` to light but forgot dark" class of bug.
