# Design Tokens to the W3C Format — $value, $type, Aliasing, and Why

## Why this chapter

Chapters 01 and 02 established the shape and the Figma side; this chapter is the token file itself. "Design tokens" is a term that has drifted — at various points it has meant "a JSON file of colours", "the output of Style Dictionary", "whatever Tokens Studio exports", or just "the CSS variables in the stylesheet". Since 2021 there has been a shared specification being drafted by the [W3C Design Tokens Community Group](https://www.w3.org/community/design-tokens/) <!-- needs-research: confirm current W3C Design Tokens CG home URL -->, and since 2023 enough of the industry has adopted it that a founding-stage system has one real answer to "what shape are our tokens?".

The answer is: **use the W3C Design Tokens Format Module shape**, because every tool that consumes tokens — Figma (via Tokens Studio), Style Dictionary, every design-system vendor — is converging on it, and authoring in the right shape now means no rewrite at Series A. The specification is still a Working Draft; that is not a reason to wait — the specification is stable enough and widely enough implemented that adopting it today is a small risk and a large return.

This chapter covers four things.

- **The token file structure.** How a `.tokens.json` file is shaped: groups, tokens, `$value`, `$type`, `$description`. The basic shape a Founding Designer actually types.
- **The eight token types that cover 95% of founding-stage use cases** — colour, dimension, font family, font weight, number, duration, cubic-bezier, shadow — and the structure of each.
- **Aliasing, references, and the two-layer structure.** How primitive tokens and semantic / role tokens are related via `{reference.path}`, and why this is the single most important token-system decision.
- **Groups, nesting, naming.** How `$description`, `$extensions`, and group-level `$type` keep the file navigable.

The chapter is deliberately code-heavy — token JSON is small and benefits from being read in full rather than described. The next chapter wires the file into Tokens Studio and Style Dictionary to produce the actual build output.

## The specification — in one paragraph

The W3C Design Tokens Format Module (DTCG format) describes tokens as JSON documents. A **token** is any object with a `$value` property. A **group** is any object that contains tokens or other groups. Tokens and groups both support `$description` and `$extensions`; tokens additionally support `$type` (or inherit it from the group). References between tokens use curly-brace path notation: `"$value": "{color.brand.500}"`. That is the entire shape. Everything in this chapter is consequence.

The authoritative reference is the [Design Tokens Format Module Working Draft](https://tr.designtokens.org/format/) <!-- needs-research: confirm current DTCG Format Module Working Draft URL -->. The format is still versioned — check the version your tooling supports — but the core shape above has been stable across drafts.

## The token file — the smallest useful example

A concrete file first. This is a complete `.tokens.json` for a founding-stage system's colour primitives and one role mapping:

```json
{
  "$description": "Primitive and semantic tokens for <product>.",
  "color": {
    "$description": "All colour tokens, primitive and role.",
    "brand": {
      "$type": "color",
      "500": {
        "$value": "#6E7CFF",
        "$description": "Brand primary mid-stop; used by accent.default."
      },
      "600": { "$value": "#5968E8" },
      "700": { "$value": "#4553C7" }
    },
    "neutral": {
      "$type": "color",
      "50":  { "$value": "#FAFAFA" },
      "100": { "$value": "#F4F4F5" },
      "900": { "$value": "#18181B" },
      "950": { "$value": "#09090B" }
    },
    "accent": {
      "$type": "color",
      "default": {
        "$value": "{color.brand.600}",
        "$description": "Role token. References a primitive; components use this."
      },
      "hover": { "$value": "{color.brand.700}" }
    }
  }
}
```

Three things to read out of the example:

- **`$type` is inherited from the group.** The group `color.brand` sets `$type: color` once; every token inside the group inherits it.
- **`$value` is required on every token.** Everything else is optional.
- **References use curly braces with dot-separated paths.** `{color.brand.600}` resolves to the token at `color.brand.600`.

There is no required file name, no required file layout beyond "valid JSON". A common founding-stage layout:

```
tokens/
  core.tokens.json       # primitives: colour ramps, spacing, radius, type sizes
  semantic.tokens.json   # role tokens: bg/primary, accent/default, fg/on-accent
  typography.tokens.json # composite type tokens (see "composite tokens" below)
```

Three files, split along primitive-vs-semantic-vs-typography lines. The chapter-04 build pipeline consumes all three.

## The eight token types that matter at founding stage

The DTCG format defines a set of built-in token types. The exact list has moved between drafts; the subset that covers virtually every founding-stage need:

### color

Hex (`"#6E7CFF"`), hex-with-alpha (`"#6E7CFF80"`), and the modern CSS colour spaces (`oklch(70% 0.14 270)`, `color(display-p3 ...)`) are all valid `$value` strings. Pick one representation per file and stay consistent. At founding stage, hex is the pragmatic default; Oklch is worth considering for a brand that wants perceptually-uniform ramps (see the mod-106 colour chapter).

```json
"color": {
  "brand": {
    "$type": "color",
    "500": { "$value": "#6E7CFF" }
  }
}
```

### dimension

Spacing, radius, type sizes, border widths, container widths. The `$value` has `value` and `unit` fields or (in the shorthand many tools accept) a string with the unit.

```json
"space": {
  "$type": "dimension",
  "1": { "$value": "4px" },
  "2": { "$value": "8px" },
  "3": { "$value": "12px" },
  "4": { "$value": "16px" }
}
```

Pick a base unit (4px is the common one; 8px if the product wants coarser spacing) and build a scale: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80`. Avoid half-stops (`10px`) unless the product genuinely needs them; they are usually the result of eyeballing a padding at an unusual size rather than a deliberate scale decision.

### fontFamily

```json
"font": {
  "family": {
    "$type": "fontFamily",
    "sans": { "$value": ["Inter", "system-ui", "sans-serif"] },
    "mono": { "$value": ["JetBrains Mono", "ui-monospace", "monospace"] }
  }
}
```

Note the array — font families are expressed as a fallback stack. Tooling resolves the array to a CSS string.

### fontWeight

```json
"font": {
  "weight": {
    "$type": "fontWeight",
    "regular":  { "$value": 400 },
    "medium":   { "$value": 500 },
    "semibold": { "$value": 600 },
    "bold":     { "$value": 700 }
  }
}
```

### number

Line-height ratios, letter-spacing-as-ratio, opacity. Dimensionless.

```json
"font": {
  "lineHeight": {
    "$type": "number",
    "tight":  { "$value": 1.25 },
    "normal": { "$value": 1.5 },
    "relaxed": { "$value": 1.75 }
  }
}
```

### duration

Motion timings, in ms or s.

```json
"motion": {
  "duration": {
    "$type": "duration",
    "micro":    { "$value": "80ms" },
    "short":    { "$value": "160ms" },
    "standard": { "$value": "240ms" },
    "emphasised": { "$value": "400ms" }
  }
}
```

### cubicBezier

Easing curves; expressed as a four-number array matching CSS's `cubic-bezier()` signature.

```json
"motion": {
  "easing": {
    "$type": "cubicBezier",
    "out":       { "$value": [0.0, 0.0, 0.2, 1.0] },
    "in":        { "$value": [0.4, 0.0, 1.0, 1.0] },
    "in-out":    { "$value": [0.4, 0.0, 0.2, 1.0] }
  }
}
```

### shadow

Composite type — a shadow has offset-x, offset-y, blur, spread, and colour fields. Composite types are the one place the DTCG format expands the simple `$value` scalar into a richer object.

```json
"shadow": {
  "$type": "shadow",
  "sm": {
    "$value": {
      "color": "#0000001A",
      "offsetX": "0px",
      "offsetY": "1px",
      "blur": "2px",
      "spread": "0px"
    }
  },
  "md": {
    "$value": [
      { "color": "#0000001A", "offsetX": "0px", "offsetY": "2px", "blur": "4px", "spread": "0px" },
      { "color": "#00000014", "offsetX": "0px", "offsetY": "4px", "blur": "6px", "spread": "0px" }
    ]
  }
}
```

A shadow token can carry a single shadow object or an array of them (for layered shadows). Tooling composes them to the CSS `box-shadow` string.

### The types a founding-stage system usually does NOT need

- **`transition`** — composite of duration + easing + delay + property; the founding-stage approach is usually to compose transitions in code from duration and easing primitives rather than token-ify the transition. Use if the product has a motion library that benefits from a named transition set.
- **`gradient`, `border`, `typography`** — all defined in the DTCG draft as composites. Of these, `typography` (composite of family + size + weight + line-height + letter-spacing + font-style) is sometimes useful for named type ramps (`body`, `h1`, `label`, `code`). The alternative is to keep the four primitives separate and compose them at the component level. Both are valid; the composite reads more declaratively, the separate form is easier to override for one part of the composition (e.g., same type but tighter line-height). Founding-stage default: separate primitives, compose in CSS.

## Aliasing and the two-layer structure — the most important token-system decision

The single most consequential structural decision in a design token file is the two-layer **primitive / semantic** split, connected by **aliasing**. Chapter 02 touched this; this section treats it in depth.

### Primitives — the raw values

Primitive tokens are the raw palette. They are named by composition and index; they encode no meaning about where they are used.

```json
"color": {
  "brand": {
    "$type": "color",
    "50":  { "$value": "#F0F2FF" },
    "100": { "$value": "#DCE1FF" },
    "500": { "$value": "#6E7CFF" },
    "600": { "$value": "#5968E8" },
    "700": { "$value": "#4553C7" },
    "900": { "$value": "#1E2458" }
  },
  "neutral": {
    "$type": "color",
    "50":  { "$value": "#FAFAFA" },
    "950": { "$value": "#09090B" }
  }
}
```

Every stop of every ramp lives in the primitive layer. The primitive layer should be **theme-agnostic**: there is only one primitive palette. The light-mode / dark-mode difference lives in the semantic layer, not here.

### Semantic / role tokens — the names components reference

Semantic tokens reference primitives. They encode the meaning (`bg/primary`, `accent/default`, `fg/on-accent`) that components actually consume.

```json
"color": {
  "bg": {
    "$type": "color",
    "primary":   { "$value": "{color.neutral.50}" },
    "secondary": { "$value": "{color.neutral.100}" }
  },
  "fg": {
    "$type": "color",
    "primary":   { "$value": "{color.neutral.900}" },
    "secondary": { "$value": "{color.neutral.700}" },
    "on-accent": { "$value": "{color.neutral.50}" }
  },
  "accent": {
    "$type": "color",
    "default": { "$value": "{color.brand.600}" },
    "hover":   { "$value": "{color.brand.700}" }
  }
}
```

The example above is one theme — light. Dark mode is expressed as a second file (or, in Tokens Studio, a second set) that overrides the semantic layer:

```json
"color": {
  "bg": {
    "$type": "color",
    "primary":   { "$value": "{color.neutral.950}" },
    "secondary": { "$value": "{color.neutral.900}" }
  },
  "fg": {
    "$type": "color",
    "primary":   { "$value": "{color.neutral.100}" },
    "secondary": { "$value": "{color.neutral.300}" },
    "on-accent": { "$value": "{color.neutral.950}" }
  },
  "accent": {
    "$type": "color",
    "default": { "$value": "{color.brand.400}" },
    "hover":   { "$value": "{color.brand.300}" }
  }
}
```

Critical: the dark-mode file **references the same primitives**, just at different stops. The primitive palette is one; the role mapping is per-theme. Chapter 04 covers how the build pipeline handles this (Style Dictionary "themes" / Tokens Studio "sets").

### Why the two-layer discipline matters

Three things fail if components reference primitives directly:

- **Dark mode becomes a fork, not a layer.** Every component would need two colour values, one for light and one for dark. The componentry becomes 2x harder to maintain.
- **Brand adjustments ripple through the component layer.** A decision to shift the brand accent one stop lighter (from `brand/600` to `brand/550`) becomes a 50-call-site find-and-replace rather than a one-line change in the semantic layer.
- **The semantic intent is lost.** A reader of the code sees `color: brand-600` and does not know *why* this element is that colour. A reader who sees `color: accent-default` can reason about the role: this is the default accent; if we change the accent, this follows.

A common founding-stage shortcut is to skip semantic tokens because "we only have a dozen components, I can rename later." The rename cost grows superlinearly; the save-later grows linearly. By the time the rename is painful, the system is too valuable to pause and refactor. Pay the semantic-layer cost on day one.

### Deep aliasing — when it is OK and when it is not

Aliases can chain: `accent.hover` can reference `accent.default`, which references `brand.600`. One hop is fine; two hops is tolerable; three or more is a sign that the layer boundary has broken down. If `button.bg.default` references `accent.default` which references `brand.600`, the first token is probably not a design token — it is a component-local value that should live in the component definition, not the shared token file.

The two-layer discipline (primitive → semantic) is enough for virtually every founding-stage use case. Three-layer systems (primitive → semantic → component) show up in mature systems where many brands share the same semantic layer. Resist the third layer at founding stage.

## Groups, nesting, and naming — keeping the file navigable

### Grouping

Groups are JSON objects. Group as deep as is helpful and no deeper. For colour, a common shape:

```
color
  brand       (primitives)
    50..950
  neutral     (primitives)
    50..950
  success     (primitives)
    50..950
  warning     (primitives)
  danger      (primitives)
  bg          (semantic)
    primary, secondary, tertiary, elevated
  fg          (semantic)
    primary, secondary, tertiary, on-accent
  border      (semantic)
    subtle, strong
  accent      (semantic)
    default, hover, active
  focus-ring  (semantic)
  success     (semantic — NOTE collision below)
    bg, fg, border
  ...
```

A naming-collision risk to notice: the primitive group `color.success` and the semantic group `color.success` can collide if you flatten the tree. Two ways to resolve this:

- **Prefix primitives.** `color.primitive.success.*` and `color.success.bg`. Reads clearly, nests deeper.
- **Prefix semantics.** `color.success.*` (primitives) and `color.role.success.bg` (semantic). Uglier but keeps primitives short.

Neither is wrong. Pick one and stay consistent. The Radix Colors convention (naming primitives as flat ramps like `blue1..blue12` and leaving semantic mapping to the component layer) is a third option that works if primitives are stable and small.

### Naming rules worth adopting

- **Kebab-case for multi-word tokens** (`focus-ring`, `on-accent`). Converts cleanly to CSS variable names (`--color-focus-ring`), Tailwind class names, iOS / Android identifiers.
- **Short and descriptive.** `bg/primary` not `background-color-primary-default`. The group tells you it is a colour background; "primary" tells you the role. Over-qualifying wastes characters in every single reference.
- **Avoid English-word reserved tokens.** `default`, `base`, `root` are all common; pick one and use it consistently for "the default value" across the file. Mixing `base`, `default`, and `primary` to mean the same thing is a readability tax.
- **No camelCase.** The DTCG format does not forbid it, but CSS variables and Tailwind classes convert cleanly from kebab-case and awkwardly from camelCase.
- **Index names as strings.** `"500"`, not `500`. JSON number keys are coerced to strings anyway, and using string literals keeps the JSON portable.

### `$description` — use sparingly, use well

Every primitive stop does not need a description (the ramp name and the stop number say what it is). Every role token *should* have a description if its role is non-obvious:

```json
"focus-ring": {
  "$value": "{color.brand.400}",
  "$description": "Focus-visible ring colour. Must contrast ≥3:1 against both bg/primary (light and dark). Verified in the mod-106 colour audit."
}
```

The `$description` is the primary vector for the token's rationale; use it where it saves the next designer a 5-minute hunt.

### `$extensions` — the place for tool-specific metadata

The DTCG spec reserves `$extensions` as a vendor-namespaced field for tool-specific metadata that doesn't belong in `$value` or `$description`:

```json
"accent": {
  "default": {
    "$value": "{color.brand.600}",
    "$extensions": {
      "com.tokens-studio.type": "color",
      "com.company.a11y-checked": true
    }
  }
}
```

At founding stage, most consumers don't need `$extensions` directly; Tokens Studio and Style Dictionary use it internally, which is fine.

## A complete founding-stage token file — annotated

Pulling it together into a realistic colour + spacing + typography file (abridged):

```json
{
  "$description": "Primitive and semantic tokens. Edit primitives in this file; edit semantics via Tokens Studio or directly.",
  "color": {
    "brand": {
      "$type": "color",
      "50":  { "$value": "#F0F2FF" },
      "100": { "$value": "#DCE1FF" },
      "200": { "$value": "#B9C2FF" },
      "300": { "$value": "#96A2FF" },
      "400": { "$value": "#8291FF" },
      "500": { "$value": "#6E7CFF" },
      "600": { "$value": "#5968E8" },
      "700": { "$value": "#4553C7" },
      "800": { "$value": "#333F9F" },
      "900": { "$value": "#1E2458" },
      "950": { "$value": "#0F1230" }
    },
    "neutral": {
      "$type": "color",
      "50":  { "$value": "#FAFAFA" },
      "100": { "$value": "#F4F4F5" },
      "200": { "$value": "#E4E4E7" },
      "300": { "$value": "#D4D4D8" },
      "400": { "$value": "#A1A1AA" },
      "500": { "$value": "#71717A" },
      "600": { "$value": "#52525B" },
      "700": { "$value": "#3F3F46" },
      "800": { "$value": "#27272A" },
      "900": { "$value": "#18181B" },
      "950": { "$value": "#09090B" }
    },
    "danger":   { "$type": "color", "500": { "$value": "#EF4444" }, "700": { "$value": "#B91C1C" } },
    "success":  { "$type": "color", "500": { "$value": "#10B981" }, "700": { "$value": "#047857" } },
    "warning":  { "$type": "color", "500": { "$value": "#F59E0B" }, "700": { "$value": "#B45309" } },

    "bg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.50}" },
      "secondary": { "$value": "{color.neutral.100}" },
      "tertiary":  { "$value": "{color.neutral.200}" },
      "elevated":  { "$value": "{color.neutral.50}", "$description": "Card / modal surface. Elevated via shadow; same hue as bg.primary in light mode." }
    },
    "fg": {
      "$type": "color",
      "primary":   { "$value": "{color.neutral.900}" },
      "secondary": { "$value": "{color.neutral.700}" },
      "tertiary":  { "$value": "{color.neutral.500}", "$description": "Disabled / placeholder / microcopy. Intentionally fails 4.5:1 AA; restricted to large text labels." },
      "on-accent": { "$value": "{color.neutral.50}" }
    },
    "border": {
      "$type": "color",
      "subtle": { "$value": "{color.neutral.200}" },
      "strong": { "$value": "{color.neutral.400}" }
    },
    "accent": {
      "$type": "color",
      "default": { "$value": "{color.brand.600}" },
      "hover":   { "$value": "{color.brand.700}" },
      "active":  { "$value": "{color.brand.800}" }
    },
    "focus-ring": {
      "$type": "color",
      "default": { "$value": "{color.brand.500}", "$description": "Must pass ≥3:1 against bg.primary in both themes." }
    }
  },

  "space": {
    "$type": "dimension",
    "1":  { "$value": "4px" },
    "2":  { "$value": "8px" },
    "3":  { "$value": "12px" },
    "4":  { "$value": "16px" },
    "5":  { "$value": "20px" },
    "6":  { "$value": "24px" },
    "8":  { "$value": "32px" },
    "10": { "$value": "40px" },
    "12": { "$value": "48px" },
    "16": { "$value": "64px" }
  },

  "radius": {
    "$type": "dimension",
    "none": { "$value": "0px" },
    "sm":   { "$value": "4px" },
    "md":   { "$value": "8px" },
    "lg":   { "$value": "12px" },
    "full": { "$value": "9999px" }
  },

  "font": {
    "family": {
      "$type": "fontFamily",
      "sans": { "$value": ["Inter", "system-ui", "sans-serif"] },
      "mono": { "$value": ["JetBrains Mono", "ui-monospace", "monospace"] }
    },
    "size": {
      "$type": "dimension",
      "xs":   { "$value": "12px" },
      "sm":   { "$value": "14px" },
      "body": { "$value": "16px" },
      "lg":   { "$value": "18px" },
      "h3":   { "$value": "20px" },
      "h2":   { "$value": "24px" },
      "h1":   { "$value": "32px" }
    },
    "weight": {
      "$type": "fontWeight",
      "regular": { "$value": 400 },
      "medium":  { "$value": 500 },
      "semibold":{ "$value": 600 },
      "bold":    { "$value": 700 }
    },
    "lineHeight": {
      "$type": "number",
      "tight":   { "$value": 1.25 },
      "normal":  { "$value": 1.5 },
      "relaxed": { "$value": 1.75 }
    }
  },

  "motion": {
    "duration": {
      "$type": "duration",
      "micro":      { "$value": "80ms" },
      "short":      { "$value": "160ms" },
      "standard":   { "$value": "240ms" },
      "emphasised": { "$value": "400ms" }
    },
    "easing": {
      "$type": "cubicBezier",
      "out":    { "$value": [0.0, 0.0, 0.2, 1.0] },
      "in":     { "$value": [0.4, 0.0, 1.0, 1.0] },
      "in-out": { "$value": [0.4, 0.0, 0.2, 1.0] }
    }
  }
}
```

~120 tokens. Enough to build a complete, accessible, dark-mode-capable product. Small enough that a second designer can read the whole file in ten minutes.

The *dark-mode counterpart* is a second file with the same `color.bg.*`, `color.fg.*`, `color.border.*`, `color.accent.*`, `color.focus-ring.*` keys and the primitives re-pointed at the appropriate stops. Primitives are *not* duplicated.

## What NOT to carry at this chapter's altitude

- **Tokens Studio UI and sync** — chapter 04.
- **Style Dictionary configuration, transforms, and output formats** — chapter 04.
- **Component-local tokens (`button.bg.default`, `card.padding`)** — rarely needed at founding stage; the two-layer discipline is enough. If they become necessary, add them in `semantic.tokens.json` as a third tier.
- **The deeper DTCG composite types** (`gradient`, `border`, `transition`, `typography`) — all are specified and all are useful eventually; most founding-stage systems ship fine without them. Add if a specific composite recurs across 3+ components.
- **Platform targeting** (iOS, Android specifics) — a chapter-04 topic once the build pipeline exists.

## Summary

- **Adopt the W3C Design Tokens Format Module shape** at founding stage. The format is stable enough that authoring in it now avoids a Series A rewrite; most tooling converges on it.
- **Every token has a `$value`; every token has a `$type`** (directly or inherited from its group). References use `{curly.brace.paths}`.
- **Eight token types** cover 95% of founding-stage work: `color`, `dimension`, `fontFamily`, `fontWeight`, `number`, `duration`, `cubicBezier`, `shadow`.
- **Two layers, no more.** Primitives (raw ramps, spacing units, type sizes) and semantic / role tokens (`bg/primary`, `accent/default`). Components reference semantic tokens only. Dark mode is a second semantic layer, not a fork of the primitives.
- **Name tokens for role, not appearance.** `focus-ring`, not `blue`. Keep names short and kebab-case; use `$description` for the non-obvious reasoning.
- **Keep the file small.** A good founding-stage token file is ~120 entries. A good one is readable in ten minutes. Resist adding composite types or component-local tokens until the pattern recurs.

Chapter 04 picks up the pipeline: **Tokens Studio on the Figma side, Style Dictionary on the code side, and the targets they build to** — CSS custom properties, Tailwind's theme object, and (for products that need it) iOS and Android.
