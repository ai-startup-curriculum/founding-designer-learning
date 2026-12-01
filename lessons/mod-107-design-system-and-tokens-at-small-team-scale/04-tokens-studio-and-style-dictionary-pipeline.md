# The Token Pipeline — Tokens Studio, Style Dictionary, and the Targets

## Why this chapter

Chapter 03 authored the token file in the W3C Design Tokens Format Module shape. This chapter is the pipeline that turns that file into the artefacts the product actually consumes: a CSS custom-properties stylesheet, the Tailwind theme, and (if the product has one) an iOS Swift palette and an Android XML resource set. The pipeline has two sides.

- **Figma side — [Tokens Studio](https://tokens.studio/) <!-- needs-research: confirm current Tokens Studio URL --> (the Figma plugin)** is where designers edit tokens in a UI that is friendlier than raw JSON, and where the same tokens drive the Figma library's variables. Tokens Studio reads and writes `.tokens.json` files in a format that is a close dialect of the DTCG spec.
- **Code side — [Style Dictionary](https://amzn.github.io/style-dictionary/) <!-- needs-research: confirm current Style Dictionary docs URL and current major version --> (Amazon's open-source token-build tool)** reads the `.tokens.json` files and transforms them into the target outputs — CSS, Tailwind config, Swift, XML, anything else via a custom format.

This chapter covers four things.

- **The round trip.** How Tokens Studio and Style Dictionary share a single source file, so a designer edit in Figma and an engineer edit in the repo both land in the same place.
- **The Style Dictionary configuration.** How the build is set up, transforms applied, outputs produced; the specific config for CSS variables, Tailwind theme, iOS, and Android.
- **Theming — light and dark.** How multiple themes are expressed in Tokens Studio ("sets") and in Style Dictionary (multiple builds, one per theme), and how they land in CSS as `[data-theme="dark"]` blocks.
- **Pipeline hygiene.** What to put in CI, how to catch drift, how to version the generated output.

The deliverable at the end of this chapter is a one-command build (`pnpm tokens:build` or similar) that regenerates every downstream artefact from the single source of truth, and a Tokens Studio setup that lets the designer edit the same source from Figma without stepping on the engineer's commits.

## The round trip — one file, two sides

The architecture a founding-stage system should default to:

```
                      ┌─────────────────────────────┐
                      │ tokens/*.tokens.json        │
                      │ (W3C DTCG, in the repo)     │
                      └─────────────────────────────┘
                              ▲             │
                              │             │  Style Dictionary
                              │             ▼  reads
                 Tokens Studio│          ┌──────────────────┐
                 reads/writes │          │ dist/            │
                 via GitHub   │          │   tokens.css     │
                 sync         │          │   tailwind.ts    │
                              │          │   Tokens.swift   │
                              │          │   colors.xml     │
                              │          └──────────────────┘
                              │
                      ┌─────────────────────────────┐
                      │ Figma — Tokens Studio UI    │
                      │ + Figma variables           │
                      └─────────────────────────────┘
```

The single source of truth is the `.tokens.json` files in the engineering repo. Tokens Studio pushes and pulls them via its GitHub (or GitLab, or Bitbucket) sync; Style Dictionary reads them directly. This makes designer and engineer edits commutative: either side can edit, commit, and the other picks up the change on the next sync / pull.

The *alternative* — Tokens Studio stores the canonical file in a cloud storage of its own (Supernova, or the plugin's own sync) and the engineering repo pulls from that — is also workable but adds an external dependency without benefit. Prefer repo-as-source. The exception is a team using [Supernova](https://supernova.io/) <!-- needs-research: confirm current Supernova URL --> or a similar DS-platform product as their canonical store; at founding stage that is usually overkill.

### Tokens Studio — the Figma plugin

[Tokens Studio for Figma](https://docs.tokens.studio/) <!-- needs-research: confirm current Tokens Studio docs URL --> is the editor on the Figma side. Three things to know for a founding-stage setup:

- **Tokens Studio reads and writes a dialect of DTCG.** It has some non-standard extensions (notably its own type names in some versions, and `$extensions.studio.tokens.*` metadata) but is close enough that files round-trip with Style Dictionary with no transformation.
- **The plugin applies tokens as Figma variables.** On "Apply", every token in the active sets is pushed to the matching Figma variable. If the variable doesn't exist, it is created. This is the mechanism by which the Figma library's variables stay in sync with the JSON.
- **Sets and themes are the plugin's abstractions for multi-theme systems.** A "set" is a group of tokens (e.g., `core`, `semantic-light`, `semantic-dark`). A "theme" is a named combination of sets that applies together (e.g., `theme/light = {core, semantic-light}`, `theme/dark = {core, semantic-dark}`). The plugin's UI lets the designer switch which theme is active in Figma to preview light / dark.

Founding-stage Tokens Studio setup, specific:

1. **Install the plugin in the Figma library file** (not the consumer product files).
2. **Enable GitHub sync** against the engineering repo's `tokens/` directory. Use a dedicated branch (`tokens/main` or a long-lived PR branch) if the team wants to review token changes like code; direct-to-`main` is fine at founding stage if the designer is also the only person editing them.
3. **Create three sets to start**: `core` (all primitives), `semantic/light` (role tokens pointing at primitives for light mode), `semantic/dark` (same shape, pointing at the dark-mode stops).
4. **Create two themes**: `theme/light = core + semantic/light`, `theme/dark = core + semantic/dark`.
5. **Author everything in the plugin once**, "Apply" to the file (which creates the Figma variables with the two modes), and push to GitHub.

From here, designer edits happen in the plugin; engineer edits happen in the JSON. Both commit; both pull; the file stays in one place.

## Style Dictionary — the build side

[Style Dictionary](https://amzn.github.io/style-dictionary/) is Amazon's open-source build tool for design tokens. It reads source files (any format, usually JSON), applies **transforms** (e.g., convert `#RRGGBB` to iOS's `UIColor(red:, green:, blue:)` initializer), and emits **outputs** (any target format, usually CSS / JS / Swift / XML).

At time of writing, the stable major version is v4; the API has changed across major versions, so confirm against current docs when setting up. <!-- needs-research: confirm Style Dictionary current major version and API shape; v4 introduced ESM support -->

### The minimal configuration

A Style Dictionary build is driven by a config file (`style-dictionary.config.ts` is the typical shape in a TypeScript project):

```ts
// style-dictionary.config.ts
import StyleDictionary from 'style-dictionary';

const sd = new StyleDictionary({
  source: ['tokens/core.tokens.json', 'tokens/semantic.tokens.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'src/styles/',
      files: [
        {
          destination: 'tokens.css',
          format: 'css/variables',
          options: { outputReferences: true },
        },
      ],
    },
    tailwind: {
      transformGroup: 'js',
      buildPath: 'tailwind/',
      files: [
        {
          destination: 'theme.ts',
          format: 'javascript/module',
        },
      ],
    },
    ios: {
      transformGroup: 'ios-swift',
      buildPath: 'ios/Tokens/',
      files: [
        {
          destination: 'Tokens.swift',
          format: 'ios-swift/class.swift',
          options: { className: 'Tokens' },
        },
      ],
    },
    android: {
      transformGroup: 'android',
      buildPath: 'android/res/values/',
      files: [
        { destination: 'colors.xml',     format: 'android/colors' },
        { destination: 'dimens.xml',     format: 'android/dimens' },
        { destination: 'font_dimens.xml', format: 'android/fontDimens' },
      ],
    },
  },
});

await sd.buildAllPlatforms();
```

- **`source`** is the list of input files. Style Dictionary merges them by deep-object merge.
- **`platforms`** is the set of outputs. Each platform picks a `transformGroup` (a bundle of transforms appropriate for that target), a `buildPath`, and `files`.
- **`format`** on each file is the output template — `css/variables` emits a `:root { --token-name: value; }` stylesheet; `javascript/module` emits a `module.exports = {...}` JS file; `ios-swift/class.swift` emits a Swift class with static properties; `android/colors` emits a resources XML.
- **`outputReferences: true`** on the CSS format tells Style Dictionary to preserve aliases as CSS `var()` references: `--color-accent-default: var(--color-brand-600)` instead of `--color-accent-default: #5968E8`. Preserving references makes the CSS theme-able at runtime (change `--color-brand-600` and `--color-accent-default` follows). Turn this on for the CSS platform.

### What CSS output looks like

With `outputReferences: true`:

```css
:root {
  /* Primitives */
  --color-brand-50:  #F0F2FF;
  --color-brand-500: #6E7CFF;
  --color-brand-600: #5968E8;
  --color-brand-700: #4553C7;
  --color-neutral-50:  #FAFAFA;
  --color-neutral-900: #18181B;
  --color-neutral-950: #09090B;

  /* Semantic / role — light theme (default) */
  --color-bg-primary:   var(--color-neutral-50);
  --color-fg-primary:   var(--color-neutral-900);
  --color-accent-default: var(--color-brand-600);
  --color-accent-hover:   var(--color-brand-700);

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;

  --radius-sm: 4px;
  --radius-md: 8px;

  --motion-duration-short: 160ms;
  --motion-easing-out: cubic-bezier(0, 0, 0.2, 1);
}
```

The CSS is the primary surface the Tailwind theme and the component styles consume. Everything downstream flows through this file.

### Theming — the second build

Light and dark are produced by **a second Style Dictionary build with a different source file**. The `core.tokens.json` (primitives) is shared; the semantic file is per-theme.

```ts
// Light theme — the default
const sdLight = new StyleDictionary({
  source: ['tokens/core.tokens.json', 'tokens/semantic.light.tokens.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'src/styles/',
      files: [
        { destination: 'tokens-light.css', format: 'css/variables',
          options: { outputReferences: true, selector: ':root' } },
      ],
    },
  },
});

// Dark theme — overrides the semantic layer
const sdDark = new StyleDictionary({
  source: ['tokens/core.tokens.json', 'tokens/semantic.dark.tokens.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'src/styles/',
      files: [
        { destination: 'tokens-dark.css', format: 'css/variables',
          options: { outputReferences: true, selector: '[data-theme="dark"]' } },
      ],
    },
  },
});

await sdLight.buildAllPlatforms();
await sdDark.buildAllPlatforms();
```

Concatenate `tokens-light.css` and `tokens-dark.css` into a single `tokens.css` (or import both in the Tailwind entry). The result:

```css
/* tokens-light.css */
:root {
  --color-bg-primary: var(--color-neutral-50);
  --color-fg-primary: var(--color-neutral-900);
  --color-accent-default: var(--color-brand-600);
  ...
}

/* tokens-dark.css */
[data-theme="dark"] {
  --color-bg-primary: var(--color-neutral-950);
  --color-fg-primary: var(--color-neutral-100);
  --color-accent-default: var(--color-brand-400);
  ...
}
```

A `prefers-color-scheme: dark` media query block applies dark-mode tokens when the user's OS preference is dark *and* no explicit `[data-theme]` override is set; the override takes precedence. This is the mod-106 chapter-04 handoff point.

### The Tailwind theme bridge

The Tailwind output format is slightly less obvious. Two reasonable patterns:

**Pattern A — the Tailwind theme reads CSS variables.** Tailwind supports arbitrary `theme()` values that reference CSS variables. The whole Tailwind theme is wired to the generated variables:

```ts
// tailwind.config.ts
import type { Config } from 'tailwindcss';

export default {
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    colors: {
      'bg-primary':   'var(--color-bg-primary)',
      'fg-primary':   'var(--color-fg-primary)',
      'accent':       'var(--color-accent-default)',
      'accent-hover': 'var(--color-accent-hover)',
      danger:  'var(--color-danger-500)',
      success: 'var(--color-success-500)',
    },
    spacing: {
      1: 'var(--space-1)',
      2: 'var(--space-2)',
      3: 'var(--space-3)',
      4: 'var(--space-4)',
    },
    borderRadius: {
      sm: 'var(--radius-sm)',
      md: 'var(--radius-md)',
    },
  },
} satisfies Config;
```

- **Pro:** dark mode is handled by the CSS variables, zero Tailwind config change needed. Any variable change rebuilds without touching Tailwind.
- **Con:** Tailwind's JIT can't compute at build time (because the values are resolved at runtime), so some `arbitrary` features and plugin ecosystems that introspect colours don't work as expected.

**Pattern B — Style Dictionary emits a Tailwind theme object directly.** Style Dictionary generates `tailwind/theme.ts` with the resolved hex values; `tailwind.config.ts` imports it.

```ts
// Generated by Style Dictionary — do not edit
export const theme = {
  colors: {
    brand:   { 50: '#F0F2FF', 500: '#6E7CFF', 600: '#5968E8', 700: '#4553C7' },
    neutral: { 50: '#FAFAFA', 900: '#18181B', 950: '#09090B' },
  },
  spacing: { 1: '4px', 2: '8px', 3: '12px', 4: '16px' },
};

// tailwind.config.ts imports the generated theme.
```

- **Pro:** Tailwind sees concrete values; JIT and plugins work fully.
- **Con:** dark mode requires a `darkMode: 'class'` setup and separate colour entries, which effectively doubles the theme definition.

**Tailwind v4 (released 2025)** changes some of this — the config is now authored in CSS using `@theme { ... }` blocks, which reference CSS variables directly and sidestep the pattern-A/pattern-B choice. <!-- needs-research: confirm Tailwind v4 release and @theme block behaviour --> Confirm against current docs when setting up.

**Founding-stage recommendation:** Pattern A for a quick start; Pattern B if the product leans heavily on Tailwind-specific tooling (CSS Modules introspection, plugin chains). Either way, the Style Dictionary build is the generator; the Tailwind config is downstream.

### Native targets — iOS Swift, Android XML

For products that have native apps at founding stage (increasingly common with AI mobile products), Style Dictionary's bundled formats cover the baseline:

- **`ios-swift/class.swift`** emits a Swift class with static properties:

```swift
import UIKit

public class Tokens {
    public static let colorBrand500 = UIColor(red: 0.431, green: 0.486, blue: 1.000, alpha: 1.000)
    public static let colorAccentDefault = Tokens.colorBrand600
    public static let space4: CGFloat = 16.0
}
```

- **`android/colors`** and **`android/dimens`** emit Android resource XML:

```xml
<!-- colors.xml -->
<resources>
  <color name="color_brand_500">#FF6E7CFF</color>
  <color name="color_accent_default">@color/color_brand_600</color>
</resources>

<!-- dimens.xml -->
<resources>
  <dimen name="space_4">16dp</dimen>
</resources>
```

Two founding-stage practicalities:

- **Dark mode on native is per-platform.** iOS uses `UITraitCollection.userInterfaceStyle` and `UIColor(dynamicProvider:)`; Android uses `values-night/colors.xml`. The Style Dictionary build can produce both the light and the night resource sets from the two semantic files.
- **Don't over-engineer the native output at day one.** If the product has an iOS prototype but no Android yet, generate only iOS; add Android when the Android app exists. Generating artefacts for platforms you don't have is dead weight.

## Pipeline hygiene — CI, drift, versioning

### The build command

A single entry point in `package.json`:

```json
"scripts": {
  "tokens:build":   "tsx style-dictionary.config.ts",
  "tokens:watch":   "tsx style-dictionary.config.ts --watch",
  "tokens:verify":  "tsx style-dictionary.config.ts && git diff --exit-code src/styles tailwind ios android"
}
```

- `pnpm tokens:build` regenerates everything.
- `pnpm tokens:watch` is useful during active token editing.
- `pnpm tokens:verify` runs in CI: it re-runs the build and fails if the generated output differs from what is committed. This is the drift check — it catches a designer editing `tokens.css` directly (which gets overwritten on the next build) or an engineer committing a token change without rebuilding.

### Generated output — commit or not

Two valid choices:

- **Commit the generated output** (`tokens.css`, `tailwind/theme.ts`, etc.). The output is readable in PR diffs, which makes token changes reviewable. This is the founding-stage default — the output size is small and the diff clarity is worth it.
- **Generate at build time, do not commit.** The output lives only in `dist/` / `build/`. This is cleaner but hides design changes from the code-review surface.

Pick one. Prefer committed output for founding stage (reviewability), and add a CI check (`tokens:verify` above) that catches drift between the source and the output.

### Versioning

The `DESIGN_SYSTEM.md` changelog entry calls out token changes:

```
## v0.5.0 — 2026-02-28
- Spacing scale extended to include `space-2.5` (10px) after the auth form needed it.
- Token file reshaped to match W3C Design Tokens Format (see migration note).
```

For additive changes (new token, new ramp stop), that is enough. For breaking changes (a token renamed or removed), the changelog entry includes the find-and-replace for consumer call sites, and the migration is done in the same PR.

### Pre-commit — small but worth it

A pre-commit hook (via `husky` or `lefthook`) that runs `tokens:build && tokens:verify` on staged commits that touch `tokens/*.tokens.json` catches the most common drift class (committing the source without rebuilding the output). It is a 20-second CI saver.

## The end-to-end example — a token change, round-tripped

Concretely, to see the whole pipeline in motion:

1. **The designer wants to tweak the accent-hover colour slightly.** They open Tokens Studio in Figma, navigate to the `semantic/light` set, change `accent/hover` from `{color.brand.700}` to `{color.brand.650}` (a new stop they'll add), click "Apply" to update Figma variables, click "Push" to commit the change to the `tokens/semantic.light.tokens.json` file on the configured GitHub branch.
2. **The engineer pulls.** `git pull`. The JSON file is updated with the new reference.
3. **The engineer runs `pnpm tokens:build`.** Style Dictionary reads the source files, resolves references, writes `src/styles/tokens-light.css` with the new value, writes `tailwind/theme.ts` (if pattern B), and (if applicable) `ios/Tokens/Tokens.swift` and `android/res/values/colors.xml`.
4. **The engineer sees the diff.** `git diff` shows the change in both the source JSON and the generated CSS. The designer can be tagged for review.
5. **The engineer commits the diff** and merges. The product picks up the change on the next deploy.

The round trip is: Tokens Studio edit → GitHub push → engineer pull → `tokens:build` → review → commit. Fifteen minutes end-to-end when nothing is unusual.

## What NOT to carry at this chapter's altitude

- **Custom Style Dictionary transforms and formats** — useful for design-system-specific output (e.g., a particular type-scale CSS shape); defer until the built-in formats are proven insufficient.
- **DS-platform products** (Supernova, Zeroheight, Specify / Specifyapp, Chromatic-as-DS-platform) — all serve a role at Series B+ and above; at founding stage, repo + Tokens Studio + Style Dictionary is enough.
- **CI token-contract tests** (visual regression gated on token changes) — Chromatic / Loki / Percy are good ideas; they're a chapter-05 adjacent topic and best deferred to the first time the system actually breaks on a token change.
- **The design-system package (npm) distribution** — a Series B pattern. See chapter 07 for the scope-defence reasoning.

## Summary

- **One source of truth: `tokens/*.tokens.json` in the engineering repo.** Tokens Studio reads/writes it via GitHub sync; Style Dictionary reads it to produce outputs.
- **Tokens Studio uses "sets" and "themes".** Set up `core`, `semantic/light`, `semantic/dark`; combine them into `theme/light` and `theme/dark`. Apply pushes to Figma variables; Push syncs to the repo.
- **Style Dictionary runs twice for theming** — once per theme, each producing a `:root` or `[data-theme="dark"]` CSS block. Both share the primitives file; only the semantic file differs.
- **CSS output uses `outputReferences: true`** so aliases are preserved as `var()` references and runtime theming works. The CSS is the primary downstream artefact; Tailwind reads it (Pattern A) or a separate theme file (Pattern B); native platforms get Swift / XML outputs.
- **Build hygiene:** one `pnpm tokens:build` command; a CI `tokens:verify` drift check; a pre-commit hook on `tokens/` changes. Generated output is committed so PR diffs are reviewable.
- **Round trip is 15 minutes on a normal day** — designer in Tokens Studio, engineer pulls and builds, the product deploys with the new value. No one is hand-editing `tokens.css`.

Chapter 05 picks up the code side of the components layer: **the shadcn / Radix / Tailwind default stack** and the specific cases where deviating from it is the right call.
