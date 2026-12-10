# lab-02: Token-to-Pixel Round-Trip Dry Run

**Estimated duration:** 60–90 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Build the **smallest possible token-to-pixel round trip** end-to-end: a 15-ish-token `.tokens.json` file in the W3C Design Tokens Format Module (DTCG) shape → one [Style Dictionary](https://amzn.github.io/style-dictionary/) <!-- needs-research: confirm current Style Dictionary docs URL and current major version --> config emitting light and dark CSS → a single static HTML page that renders a Button, a Card, and a theme toggle; verify that **every colour on the page comes through a `var()` chain from the JSON**, and that flipping `[data-theme="dark"]` flips every colour without touching the HTML.

This lab is a **learning-scale dry run** of [exercise-04](../exercises/exercise-04-style-dictionary-pipeline-to-tailwind-and-css.md). Exercise 04 wires the pipeline into a real product repo with Tailwind, Tokens Studio GitHub sync, CI drift detection, and optional native targets. This lab strips all of that away so the reader can see the **chapter 03 → chapter 04 mechanism** — `$value` / `$type` / aliasing in JSON, `outputReferences: true`, the per-theme build, the `[data-theme="dark"]` selector — working in under an hour, with a visible pixel changing when a JSON value changes. Do this lab first if you have not yet seen Style Dictionary work; then run exercise-04 for the production setup.

## Prerequisites

- Read [chapter 03 — W3C Design Tokens Format](../03-w3c-design-tokens-format.md) and [chapter 04 — The Token Pipeline](../04-tokens-studio-and-style-dictionary-pipeline.md) in full.
- Node.js 18+ and either `pnpm`, `npm`, or `yarn` on your machine.
- A plaintext editor and a browser. No Figma, no Tokens Studio, no Tailwind, no React required for this lab — the whole point is to reduce the surface area to the pipeline itself.
- About 50 MB of disk for the Style Dictionary install.

## What you will produce

One directory at `~/mod-107-labs/lab-02/` containing:

- `tokens/core.tokens.json` — ~8 primitives (colour ramp, spacing, radius, font size).
- `tokens/semantic.light.tokens.json` — ~7 role tokens referencing primitives (bg / fg / accent / border / focus-ring).
- `tokens/semantic.dark.tokens.json` — the same 7 keys, different primitive references.
- `style-dictionary.config.mjs` — one config with two builds (light + dark) emitting CSS.
- `dist/tokens-light.css` and `dist/tokens-dark.css` — generated.
- `index.html` — a single static page with a Button, a Card, and a theme toggle button, using only the CSS variables.
- `README.md` — a 10-line note capturing the build command, the toggle mechanism, and the one-sentence conclusion ("every colour on the page comes through a `var()` chain from the JSON; flipping `[data-theme="dark"]` flips every colour without touching the HTML").

The whole deliverable is under 200 lines of JSON + config + CSS + HTML combined. **If it grows past that, something has been over-engineered — this lab is the minimum viable round trip.**

---

## Steps

### Step 1 — Scaffold the directory (5 min)

Create the working tree:

```bash
mkdir -p ~/mod-107-labs/lab-02/{tokens,dist}
cd ~/mod-107-labs/lab-02
```

Initialise the package and install Style Dictionary. The `mjs` (ESM) config shape is used below; this matches current Style Dictionary (v4+) <!-- needs-research: confirm Style Dictionary v4 ESM default and current major version -->:

```bash
pnpm init
pnpm add -D style-dictionary
```

(Or `npm init -y && npm install --save-dev style-dictionary`. Yarn is equivalent.)

Open `package.json` and add `"type": "module"` plus a build script:

```json
{
  "name": "token-round-trip-dry-run",
  "version": "0.0.1",
  "type": "module",
  "scripts": {
    "tokens:build": "node style-dictionary.config.mjs"
  },
  "devDependencies": {
    "style-dictionary": "^4.0.0"
  }
}
```

**Expected output:** `~/mod-107-labs/lab-02/` has `package.json`, `node_modules/`, `tokens/`, and `dist/`.

### Step 2 — Author `tokens/core.tokens.json` (~15 min)

The primitives file. Follow chapter 03's DTCG shape: every token has `$value`; `$type` is inherited from the group where possible; names are kebab-case; stop indices are string keys.

Keep it small — the lab's point is to see the mechanism work, not to re-author exercise 03. Target 8 primitives across four groups.

```json
{
  "$description": "Primitive tokens for the token-to-pixel dry run.",
  "color": {
    "brand": {
      "$type": "color",
      "500": { "$value": "#6E7CFF" },
      "600": { "$value": "#5968E8" },
      "400": { "$value": "#8291FF" },
      "300": { "$value": "#96A2FF" }
    },
    "neutral": {
      "$type": "color",
      "50":  { "$value": "#FAFAFA" },
      "100": { "$value": "#F4F4F5" },
      "900": { "$value": "#18181B" },
      "950": { "$value": "#09090B" }
    }
  },
  "space": {
    "$type": "dimension",
    "2": { "$value": "8px" },
    "3": { "$value": "12px" },
    "4": { "$value": "16px" }
  },
  "radius": {
    "$type": "dimension",
    "md": { "$value": "8px" }
  }
}
```

Three chapter-03 checks before continuing:

- **Every token has a `$value`** (directly).
- **`$type` is set at the group level** (`color` on the colour groups, `dimension` on the others) — no per-token `$type`.
- **Index names are string literals** (`"500"`, not `500`).

**Expected output:** `tokens/core.tokens.json` exists; opens as valid JSON (e.g., `node -e "JSON.parse(require('fs').readFileSync('tokens/core.tokens.json', 'utf8'))"` returns nothing — i.e., no parse error).

### Step 3 — Author the two semantic files (~15 min)

`tokens/semantic.light.tokens.json`:

```json
{
  "$description": "Role tokens for the light theme. Every $value is a reference.",
  "color": {
    "bg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.50}" },
      "elevated":  { "$value": "{color.neutral.100}" }
    },
    "fg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.900}" },
      "on-accent": { "$value": "{color.neutral.50}" }
    },
    "accent": {
      "$type": "color",
      "default": { "$value": "{color.brand.600}" },
      "hover":   { "$value": "{color.brand.500}" }
    },
    "focus-ring": {
      "$type": "color",
      "default": {
        "$value": "{color.brand.500}",
        "$description": "Must pass ≥3:1 against bg/primary in both themes (chapter 03)."
      }
    }
  }
}
```

`tokens/semantic.dark.tokens.json` — **same seven keys**, different primitive references per chapter 03's "dark mode is a second semantic layer, not a fork of the primitives":

```json
{
  "$description": "Role tokens for the dark theme. Same keys as light; different primitive references.",
  "color": {
    "bg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.950}" },
      "elevated":  { "$value": "{color.neutral.900}" }
    },
    "fg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.50}" },
      "on-accent": { "$value": "{color.neutral.950}" }
    },
    "accent": {
      "$type": "color",
      "default": { "$value": "{color.brand.400}" },
      "hover":   { "$value": "{color.brand.300}" }
    },
    "focus-ring": {
      "$type": "color",
      "default": { "$value": "{color.brand.300}" }
    }
  }
}
```

Three chapter-03 checks:

- **No raw hex in the semantic layer.** Run `grep '"#' tokens/semantic.*.tokens.json` — it should return nothing. (If it does, you have inlined a hex where you meant to alias; replace with `{color.*.*}`.)
- **Light and dark have identical key sets.** Eyeball the two files side-by-side; the groups and keys must match exactly. A key present in one but not the other is a bug chapter 03 warns about.
- **Every semantic value is a reference** using curly-brace path notation — `"{color.brand.400}"`, not `"#8291FF"`.

**Expected output:** both files exist and validate as JSON.

### Step 4 — Write the Style Dictionary config (~10 min)

`style-dictionary.config.mjs`:

```js
import StyleDictionary from 'style-dictionary';

const lightSd = new StyleDictionary({
  source: [
    'tokens/core.tokens.json',
    'tokens/semantic.light.tokens.json',
  ],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'dist/',
      files: [
        {
          destination: 'tokens-light.css',
          format: 'css/variables',
          options: {
            outputReferences: true,
            selector: ':root',
          },
        },
      ],
    },
  },
});

const darkSd = new StyleDictionary({
  source: [
    'tokens/core.tokens.json',
    'tokens/semantic.dark.tokens.json',
  ],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'dist/',
      files: [
        {
          destination: 'tokens-dark.css',
          format: 'css/variables',
          options: {
            outputReferences: true,
            selector: '[data-theme="dark"]',
          },
        },
      ],
    },
  },
});

await lightSd.buildAllPlatforms();
await darkSd.buildAllPlatforms();

console.log('✓ tokens built: dist/tokens-light.css and dist/tokens-dark.css');
```

Three chapter-04 checks before running:

- **Two Style Dictionary instances**, one per theme — not one build with a merged source. (Merging light + dark semantic files overwrites one with the other.)
- **`outputReferences: true`** on both. Without it, `--color-accent-default` is emitted as the resolved hex rather than as `var(--color-brand-600)` / `var(--color-brand-400)`, and the runtime `[data-theme="dark"]` flip stops working.
- **`selector: ":root"` on light; `selector: '[data-theme="dark"]'` on dark.** Both themes share the same CSS-variable names; the selector decides which values take precedence.

Run the build:

```bash
pnpm tokens:build
```

Open `dist/tokens-light.css`. Expect to see:

```css
:root {
  --color-brand-500: #6E7CFF;
  --color-brand-600: #5968E8;
  /* ... */
  --color-neutral-50:  #FAFAFA;
  --color-neutral-900: #18181B;
  /* ... */
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --radius-md: 8px;

  /* semantic */
  --color-bg-primary:      var(--color-neutral-50);
  --color-bg-elevated:     var(--color-neutral-100);
  --color-fg-primary:      var(--color-neutral-900);
  --color-fg-on-accent:    var(--color-neutral-50);
  --color-accent-default:  var(--color-brand-600);
  --color-accent-hover:    var(--color-brand-500);
  --color-focus-ring-default: var(--color-brand-500);
}
```

Open `dist/tokens-dark.css`. Expect to see:

```css
[data-theme="dark"] {
  /* primitives repeated — the same hexes */
  /* ... */

  /* semantic — different primitive references */
  --color-bg-primary:      var(--color-neutral-950);
  --color-bg-elevated:     var(--color-neutral-900);
  --color-fg-primary:      var(--color-neutral-50);
  --color-fg-on-accent:    var(--color-neutral-950);
  --color-accent-default:  var(--color-brand-400);
  --color-accent-hover:    var(--color-brand-300);
  --color-focus-ring-default: var(--color-brand-300);
}
```

**Expected output:** both files exist; the semantic blocks use `var()` references, not inlined hexes.

If the generated files show inlined hexes at the semantic layer, `outputReferences: true` is missing or set wrong — fix and rebuild.

### Step 5 — Write the HTML page (~10 min)

`index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Token round-trip — dry run</title>
  <link rel="stylesheet" href="dist/tokens-light.css" />
  <link rel="stylesheet" href="dist/tokens-dark.css" />
  <style>
    html {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--color-bg-primary);
      color: var(--color-fg-primary);
      transition: background-color 160ms ease, color 160ms ease;
    }
    main { max-width: 480px; margin: 48px auto; padding: var(--space-4); }
    h1 { margin-top: 0; }

    .card {
      background: var(--color-bg-elevated);
      padding: var(--space-4);
      border-radius: var(--radius-md);
      margin-top: var(--space-4);
    }

    .button {
      font: inherit;
      padding: var(--space-2) var(--space-3);
      background: var(--color-accent-default);
      color: var(--color-fg-on-accent);
      border: 0;
      border-radius: var(--radius-md);
      cursor: pointer;
    }
    .button:hover { background: var(--color-accent-hover); }
    .button:focus-visible {
      outline: 2px solid var(--color-focus-ring-default);
      outline-offset: 2px;
    }
  </style>
</head>
<body>
  <main>
    <h1>Token round-trip — dry run</h1>
    <p>Every colour on this page is a <code>var()</code> chain from the JSON.</p>
    <button id="toggle" class="button">Toggle theme</button>
    <div class="card">
      <p>A card. Its background is <code>--color-bg-elevated</code>, which
      resolves to <code>neutral-100</code> in light and <code>neutral-900</code>
      in dark — one key, two values.</p>
    </div>
  </main>
  <script>
    const toggle = document.getElementById('toggle');
    toggle.addEventListener('click', () => {
      const current = document.documentElement.getAttribute('data-theme');
      document.documentElement.setAttribute(
        'data-theme',
        current === 'dark' ? 'light' : 'dark'
      );
    });
  </script>
</body>
</html>
```

Open the file in a browser:

```bash
# macOS
open index.html
# Linux
xdg-open index.html
```

Or serve it with a quick static server (`npx serve` / `python3 -m http.server`) to avoid any `file://` quirks with CSS linking.

**Expected output:** a browser window showing the heading, the paragraph, the Card, and a Toggle theme button on a light background.

### Step 6 — Verify the round trip (~5 min)

Click the **Toggle theme** button. Every colour should flip at once — background from `neutral-50` to `neutral-950`, text from `neutral-900` to `neutral-50`, button from `brand-600` to `brand-400`, card from `neutral-100` to `neutral-900`. **No HTML change, no CSS change, no component change.**

Verify the mechanism in DevTools:

1. Open DevTools → Elements → `<html>`. Attribute is either absent (`light`) or `data-theme="dark"`.
2. Inspect the Card's `background-color`. The Computed pane shows the resolved hex (`#F4F4F5` in light, `#18181B` in dark). The Styles pane shows the chain: `.card { background: var(--color-bg-elevated); }` → `--color-bg-elevated: var(--color-neutral-100)` (or `neutral-900` in dark) → `--color-neutral-100: #F4F4F5`.
3. **The chain is three hops: component class → role token → primitive.** This is the chapter-03 two-layer + one-level-of-indirection shape, inspectable in DevTools.

Now exercise the pipeline. In `tokens/semantic.light.tokens.json`, change `color.accent.default` from `{color.brand.600}` to `{color.brand.500}`. Save, run `pnpm tokens:build`, reload the page.

- The button in **light** mode is now lighter (brand-500 instead of brand-600).
- The button in **dark** mode is **unchanged** (dark semantic file was not edited).

Revert the change (`color.accent.default → {color.brand.600}`), rebuild, reload. The button is back to the original shade.

**Expected output:** the theme toggle flips every colour; a JSON edit + rebuild + reload produces a visible pixel change in the matching theme only. The round trip is live.

### Step 7 — Write the 10-line README and checkpoint (~5 min)

`README.md`:

```markdown
# Token round-trip — dry run

The smallest possible token-to-pixel pipeline in the W3C DTCG shape.

## Build

```
pnpm install
pnpm tokens:build
open index.html
```

## What this proves

Every colour on `index.html` is a `var()` chain from the JSON. Flipping
`[data-theme="dark"]` on `<html>` flips every colour via the CSS variable
cascade — no HTML change, no CSS change, no component change.

Three chapters produced this lab:
- chapter 03: `$value` / `$type` / `{curly.brace.references}`, two-layer
  primitive-to-semantic discipline.
- chapter 04: two Style Dictionary builds (one per theme), sharing the
  primitives file, `outputReferences: true`, `:root` vs `[data-theme="dark"]`
  selectors.
- chapter 02 (indirectly): the Figma variable two-layer-and-two-modes
  shape matches the JSON shape, by construction.

## Not in this lab

Tokens Studio sync, Tailwind integration, CI drift detection, native
targets, pre-commit hook — all exercise-04.
```

Re-read the whole deliverable and verify the checkpoint:

- [ ] `tokens/core.tokens.json` validates as JSON and has primitives in four groups (colour × 2 ramps, space, radius).
- [ ] `tokens/semantic.light.tokens.json` and `tokens/semantic.dark.tokens.json` validate as JSON and have **identical key sets** (eyeball them side-by-side).
- [ ] `grep '"#' tokens/semantic.*.tokens.json` returns **nothing** — no raw hex at the semantic layer.
- [ ] `pnpm tokens:build` runs cleanly and produces `dist/tokens-light.css` and `dist/tokens-dark.css`.
- [ ] The generated CSS uses `var()` references at the semantic layer, not inlined hexes.
- [ ] `index.html` opens in a browser, the theme-toggle button flips every colour on click.
- [ ] A test edit in the JSON → rebuild → reload produces a visible pixel change in the matching theme only.
- [ ] `README.md` is present and describes the build command, the toggle mechanism, and what the lab proves.
- [ ] Total LOC across JSON + config + CSS + HTML is under 200 lines.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Add a shadow token.** Author a composite `shadow` token (chapter 03) with `color`, `offsetX`, `offsetY`, `blur`, `spread`, and add a shadow to the Card. Verify the Style Dictionary `css/variables` format emits a sensible `box-shadow` string. Chapter 03's composite-shadow section covers the shape.
- **Add a motion token pair.** Author `motion/duration/short: 160ms` and `motion/easing/out: [0, 0, 0.2, 1]` in the primitives, and wire the Card's hover state to a 160 ms transition using those variables. Verify DevTools shows the `cubic-bezier(0, 0, 0.2, 1)` string resolved from the array.
- **Add a `prefers-color-scheme: dark` fallback.** Append to `tokens-dark.css` (or a hand-written `theme.css`) a `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { /* dark values */ } }` block so OS preference wins when the user has not clicked the toggle. Chapter 04 touches on this handoff; test with DevTools → Rendering → `prefers-color-scheme: dark`.
- **Introduce a reference typo and watch the build fail.** In `tokens/semantic.light.tokens.json`, change `color.accent.default` to reference `{color.brand.650}` (a stop that does not exist). Rebuild; Style Dictionary should warn / fail on the unresolved reference. Fix the typo and rebuild. This exercises the chapter-04 CI pattern (`tokens:verify` as the drift check) by hand.
- **Diff the two semantic files.** Write a one-line `diff <(jq -S '.' tokens/semantic.light.tokens.json) <(jq -S '.' tokens/semantic.dark.tokens.json)` <!-- needs-research: confirm jq is the standard JSON canonicaliser for this check --> and verify only the `$value` lines differ, never the keys. Chapter 03's "light and dark have identical key sets" rule is enforceable this way; it is the lightweight founding-stage version of the key-parity script exercise 03 stretches to.
- **Run the HTML page through Lighthouse** in DevTools and record the accessibility score. Expect a near-perfect score (the page has one interactive button with a visible focus ring, high-contrast text / background pairs, and `prefers-reduced-motion` as a transition on a 160 ms `background-color` fade, which Lighthouse tolerates). The point is to observe that chapter-04's CSS variable approach is a21y-compatible by default; no extra accessibility code.

## What this lab is not

- **It is not [exercise-04](../exercises/exercise-04-style-dictionary-pipeline-to-tailwind-and-css.md).** Exercise 04 wires the pipeline into a real product repo — Tailwind theme consumer, Tokens Studio GitHub sync, CI drift detection, pre-commit hook, optional iOS Swift and Android XML outputs. This lab is the **learning-scale dry run** — see the mechanism work in 60–90 minutes, with 15 tokens and a plain HTML page. Do this lab first if the pipeline is new to you; run exercise 04 for the production setup.
- **It is not [exercise-03](../exercises/exercise-03-w3c-design-tokens-format-authoring.md).** Exercise 03 authors a full 100–150-token file for your actual product. This lab authors 15 tokens — deliberately too few to run a real product on, deliberately enough to exercise `$value` / `$type` / aliasing / two-layer / two-theme in one sitting.
- **It is not [exercise-02](../exercises/exercise-02-figma-variables-and-component-set-hygiene.md) or [exercise-05](../exercises/exercise-05-shadcn-radix-tailwind-stack-adoption-and-exceptions.md).** No Figma, no Tokens Studio, no Tailwind, no React, no shadcn. The entire lab is `.json` + `.mjs` + `.css` + `.html` — the smallest surface area that still produces a visible pixel from a JSON edit. The isolation is the lab's point: if a later exercise's pipeline misbehaves, this lab is the known-good reference to diff against.
- **It is not a design-token tutorial from scratch.** Chapter 03's shape, naming conventions, and `$description` discipline are prerequisites — the lab does not re-teach them. If a step feels under-specified, the chapter has the longer version.
- **It is not accessibility-complete.** The page passes WCAG 2.2 AA contrast on the two colour pairs it ships with (by construction — the primitives were picked with contrast in mind), but a real design system's contrast-audit discipline is [mod-106 chapter 04](../../mod-106-founding-stage-brand-identity/04-colour-and-contrast.md) and [`mod-109`](../../mod-109-accessibility-and-inclusive-design/).
