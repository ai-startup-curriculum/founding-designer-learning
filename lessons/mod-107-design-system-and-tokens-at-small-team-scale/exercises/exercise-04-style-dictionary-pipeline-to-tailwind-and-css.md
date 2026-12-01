# exercise-04: Style Dictionary Pipeline to Tailwind and CSS

**Estimated effort:** 3 hours

## Objective

Wire the token file from exercise 03 into a **working Style Dictionary build** that produces `src/styles/tokens.css` (with light / dark CSS variable blocks) and a Tailwind theme consumer. Optionally, add iOS Swift and Android XML outputs. The deliverable is a one-command build (`pnpm tokens:build`) that regenerates every downstream artefact from the single source of truth, plus a Tokens Studio Figma setup synced to the same files.

## Prerequisites

- Exercise 03 complete (three `.tokens.json` files in a `tokens/` directory).
- Read [chapter 04 — The Token Pipeline](../04-tokens-studio-and-style-dictionary-pipeline.md).
- Node.js 18+ and pnpm (or npm / yarn) installed.
- A Figma account with the [Tokens Studio](https://tokens.studio/) <!-- needs-research: confirm current Tokens Studio URL --> plugin installed in the library file from exercise 02.
- A GitHub (or GitLab) repo for the tokens sync; a personal access token with repo scope.

## Problem statement

The round trip is the thing: designer edits in Tokens Studio → push to GitHub → engineer pulls → `pnpm tokens:build` → `tokens.css` and Tailwind theme regenerate → product deploys. Setting this up once is the whole leverage of the token system; after this exercise, a token change is a 15-minute round trip instead of a day-long code change.

## Requirements

### Part 1 — install and configure Style Dictionary (~30 min)

In your repo:

```sh
pnpm add -D style-dictionary tsx
```

Create `style-dictionary.config.ts` matching the chapter-04 skeleton. Minimum viable config:

```ts
import StyleDictionary from 'style-dictionary';

const lightSd = new StyleDictionary({
  source: ['tokens/core.tokens.json', 'tokens/semantic.light.tokens.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'src/styles/',
      files: [{
        destination: 'tokens-light.css',
        format: 'css/variables',
        options: { outputReferences: true, selector: ':root' },
      }],
    },
  },
});

const darkSd = new StyleDictionary({
  source: ['tokens/core.tokens.json', 'tokens/semantic.dark.tokens.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'src/styles/',
      files: [{
        destination: 'tokens-dark.css',
        format: 'css/variables',
        options: { outputReferences: true, selector: '[data-theme="dark"]' },
      }],
    },
  },
});

await lightSd.buildAllPlatforms();
await darkSd.buildAllPlatforms();
```

Add `"tokens:build": "tsx style-dictionary.config.ts"` to `package.json`.

Run it. Verify `src/styles/tokens-light.css` and `tokens-dark.css` are produced. Open them and sanity-check:

- `:root { --color-brand-500: #...; --color-accent-default: var(--color-brand-600); ... }` in the light file.
- `[data-theme="dark"] { --color-accent-default: var(--color-brand-400); ... }` in the dark file.
- References are preserved (not resolved to hex) thanks to `outputReferences: true`.

### Part 2 — wire into the app (~30 min)

Create (or update) `src/styles/tokens.css` as a combined import:

```css
@import './tokens-light.css';
@import './tokens-dark.css';

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    /* re-apply dark tokens when OS preference is dark AND no explicit [data-theme="light"] */
    /* Simplest option: duplicate the dark declarations under this selector, or use PostCSS to inline. */
  }
}
```

Import `tokens.css` once in the app's root CSS entry (`app/globals.css` in Next; `src/index.css` in Vite).

Wire Tailwind to the CSS variables. In `tailwind.config.ts`:

```ts
import type { Config } from 'tailwindcss';

export default {
  content: ['./src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        'bg-primary':   'var(--color-bg-primary)',
        'bg-secondary': 'var(--color-bg-secondary)',
        'fg-primary':   'var(--color-fg-primary)',
        'fg-secondary': 'var(--color-fg-secondary)',
        'fg-on-accent': 'var(--color-fg-on-accent)',
        accent:         'var(--color-accent-default)',
        'accent-hover': 'var(--color-accent-hover)',
        'border-subtle': 'var(--color-border-subtle)',
        danger:         'var(--color-danger-fg)',
        success:        'var(--color-success-fg)',
        'focus-ring':   'var(--color-focus-ring-default)',
      },
      spacing: {
        1: 'var(--space-1)', 2: 'var(--space-2)', 3: 'var(--space-3)',
        4: 'var(--space-4)', 5: 'var(--space-5)', 6: 'var(--space-6)',
        8: 'var(--space-8)', 10: 'var(--space-10)', 12: 'var(--space-12)',
        16: 'var(--space-16)',
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
      },
    },
  },
  darkMode: ['class', '[data-theme="dark"]'],
} satisfies Config;
```

Build the app. Verify a Tailwind class like `bg-bg-primary` or `text-fg-primary` resolves to the expected colour. Toggle `[data-theme="dark"]` on `<html>` and verify dark mode flips every colour.

### Part 3 — Tokens Studio GitHub sync (~45 min)

In Figma, open the library file from exercise 02 and open the Tokens Studio plugin.

1. In the plugin settings, enable **GitHub sync** against your repo. Point it at the `tokens/` directory.
2. Provide the personal access token you created.
3. **Pull** from the repo. The plugin should read the three `.tokens.json` files and populate its sets (`core`, `semantic/light`, `semantic/dark`).
4. Create two **themes** in the plugin: `theme/light = core + semantic/light` and `theme/dark = core + semantic/dark`.
5. Apply `theme/light` and click "Apply to Figma variables". The plugin should create (or update) every Figma variable to match the tokens. Verify the Figma library's Variables panel now shows the primitives and semantics from the JSON.
6. Make a small test change in Tokens Studio (e.g., tweak `color.accent.default` to reference `color.brand.650` — a new stop you add temporarily). Click **Push to GitHub**. Verify the commit appears in the repo and the JSON file is updated.
7. Pull in the engineering repo. Run `pnpm tokens:build`. Verify the new value flows through to `tokens-light.css`.
8. Revert the test change.

The round trip is now live.

### Part 4 — (optional) native platform outputs (~30 min)

If your product has an iOS or Android app, extend the Style Dictionary config:

```ts
// Add to the lightSd config:
platforms: {
  css: { ... },
  ios: {
    transformGroup: 'ios-swift',
    buildPath: 'ios/Tokens/',
    files: [{
      destination: 'Tokens.swift',
      format: 'ios-swift/class.swift',
      options: { className: 'Tokens' },
    }],
  },
  android: {
    transformGroup: 'android',
    buildPath: 'android/app/src/main/res/values/',
    files: [
      { destination: 'colors.xml', format: 'android/colors' },
      { destination: 'dimens.xml', format: 'android/dimens' },
    ],
  },
},
```

Run `pnpm tokens:build`. Verify `Tokens.swift`, `colors.xml`, `dimens.xml` are produced. Open each; sanity-check the hex values match the JSON.

Dark mode on native requires per-platform work: on iOS, build a second `Tokens-Dark.swift`; on Android, emit a parallel `values-night/colors.xml`. Extend the config with a parallel `darkSd` block that writes to the right paths.

Skip this part if you do not have a native app yet — it is explicitly not required.

### Part 5 — CI and pre-commit hygiene (~30 min)

Add a `tokens:verify` script:

```json
"tokens:verify": "tsx style-dictionary.config.ts && git diff --exit-code src/styles ios android"
```

In CI (GitHub Actions / GitLab CI), add a job that runs `pnpm tokens:verify`. It should fail if a developer committed a token source change without rebuilding the output, or edited the generated output directly.

Add a pre-commit hook via [husky](https://typicode.github.io/husky/) <!-- needs-research: confirm husky current URL --> or [lefthook](https://github.com/evilmartians/lefthook) <!-- needs-research: confirm lefthook URL -->:

```sh
# .lefthook.yml or husky pre-commit
pre-commit:
  commands:
    tokens-drift:
      files: 'tokens/*.tokens.json'
      run: pnpm tokens:build && git add src/styles
```

This auto-rebuilds and stages the generated output whenever a `tokens/*.tokens.json` file is committed. Developers don't have to remember to rebuild.

Commit the whole pipeline — config, generated output, CI config, pre-commit hook — in one PR titled "Add Style Dictionary token pipeline with Tokens Studio GitHub sync".

## Starter guidance

- **The default `transformGroup: 'css'` is usually enough.** Custom transforms (e.g., to generate specific color-space outputs, or to prefix every CSS variable with the product name) are a chapter-07 scope-cap item. Keep the default until the default is proven insufficient.
- **`outputReferences: true` on CSS is non-negotiable** for theming. Without it, you lose the ability to swap primitives at runtime; the CSS becomes a static dump of resolved values.
- **The `selector` option is how you put dark-mode tokens under `[data-theme="dark"]`.** The chapter-04 walkthrough covers this; without it, both light and dark get `:root`, which breaks theming.
- **Commit the generated output.** Founding-stage default (reviewability over cleanliness). The alternative (git-ignore `tokens-light.css`, generate at build time) is cleaner but obscures design-token changes in PR diffs.
- **If Tokens Studio refuses to sync, check the file format.** The plugin expects specific metadata (`$metadata`, `$themes`) in the JSON. For a round-trip setup, the recommended move is to let Tokens Studio write the initial files (push an empty state from the plugin, then edit the JSON in the repo); alternatively, consult the [plugin's documentation on repo structure](https://docs.tokens.studio/sync-providers/github) <!-- needs-research: confirm Tokens Studio GitHub-sync docs URL -->.
- **The round trip is the test.** If editing in Tokens Studio → pushing to GitHub → pulling → `tokens:build` → opening the app in dev mode does not show the change, the pipeline is broken. Debug the pipeline until that round trip is reliable.

## Acceptance criteria

The deliverable is complete when:

- `pnpm tokens:build` runs cleanly and produces `src/styles/tokens-light.css` and `tokens-dark.css` (and any configured native outputs).
- The CSS files include `:root { ... }` and `[data-theme="dark"] { ... }` blocks respectively, with `var()` references preserved for aliases.
- `tailwind.config.ts` references the CSS variables; Tailwind classes like `bg-bg-primary` work in the app.
- Toggling `[data-theme="dark"]` on `<html>` flips every colour correctly.
- Tokens Studio is configured with GitHub sync, two themes (light, dark), and the round trip (plugin → GitHub → `tokens:build` → app) works end-to-end.
- `pnpm tokens:verify` exists and runs in CI; a pre-commit hook (or equivalent) auto-rebuilds on `tokens/*.tokens.json` changes.
- The whole pipeline is documented in `tokens/README.md` with the specific one-command build and the round-trip steps.

## Stretch goals

- **Add a typography composite output.** Produce a `type-scale.css` with named type classes (`.type-body`, `.type-h1`, etc.) from the typography tokens, so components can use the class instead of composing five Tailwind utilities.
- **Set up visual-regression smoke tests on the token file.** Build a minimal Storybook (one page per component), take baseline screenshots, fail CI if a token change produces a visual diff. [Chromatic](https://www.chromatic.com/) <!-- needs-research: confirm current Chromatic URL --> is the hosted default; [Loki](https://loki.js.org/) <!-- needs-research: confirm current Loki URL --> is the self-hosted alternative. Scope this to the five most-used components.
- **Produce an accessibility-contrast dashboard** as a side effect of the build. Write a Style Dictionary transform that, for every `color/fg/*` + `color/bg/*` pair, computes the WCAG contrast ratio and writes the result to a JSON report. Fail the build on pairs below 4.5:1 (or 3:1 for large text).
- **Multi-theme beyond light / dark** — add a `theme/high-contrast` or a `theme/brand-b` set in Tokens Studio and a parallel Style Dictionary build. Prove the pipeline scales beyond two themes. (Then, per chapter 07's scope-defence, actively defer shipping the extra theme to the product.)
- **Document the round trip as a video or screen recording.** Thirty seconds of "edit here in Figma, see it in the repo, see it in the app." Ship it with the PR as the artefact that convinces the founder the pipeline is worth the setup cost.
