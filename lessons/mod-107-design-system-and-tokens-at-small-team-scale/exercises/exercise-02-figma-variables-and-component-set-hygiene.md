# exercise-02: Figma Variables and Component-Set Hygiene

**Estimated effort:** 3 hours

## Objective

Author a **clean founding-stage Figma library file** for the product you inventoried in exercise 01. The deliverable is a single published Figma library with: a cover page, variables organised in two layers (primitives + semantic) across two modes (light + dark), the first 6–8 components from the inventory authored as slot-based component sets with CVA-style variant matrices, and every component carrying a description and a doc link. This exercise is the Figma side of the token-is-the-source-of-truth loop.

## Prerequisites

- Exercise 01 complete (inventory with naming rules).
- Read [chapter 02 — Figma Components and Variables](../02-figma-variables-and-component-hygiene.md).
- Access to [Figma](https://www.figma.com/) with permission to create a team library. A free Starter plan works for the exercise; publishing to a team library requires a paid seat on a team.
- The current colour / typography / motion tokens from mod-106 (chapters 03–05) if you did that module, or the primitive ramps authored on the fly for this exercise if not.

## Problem statement

The founding-stage Figma library is both the designer's working surface and the engineer's reference. It has to be legible to a second designer who opens it next week, and it has to round-trip with the token file (exercise 03 and 04). This exercise is the authoring-hygiene pass that makes both of those true.

## Requirements

### Part 1 — the cover page (~15 min)

Page 1 of the library is the cover. Required content:

- Library name: `<Product> UI`.
- Version: `v0.1.0` (or whatever matches your `DESIGN_SYSTEM.md`).
- Last updated: today's date.
- Owner: your name.
- One-line scope statement (chapter 01's two-sentence version is fine).
- A link to `DESIGN_SYSTEM.md` in the engineering repo.
- A table of contents listing the component pages in the file.

The cover is small on purpose. Figma's library browser surfaces the cover as the preview; a clear cover is the equivalent of a good package README.

### Part 2 — variables, two layers, two modes (~45 min)

Open the Variables panel. Author the two layers from chapter 02:

**Primitives (`color/brand/*`, `color/neutral/*`, `color/success/*`, `color/warning/*`, `color/danger/*`, `space/*`, `radius/*`, `font/size/*`, `font/weight/*`, `font/lineHeight/*`, `motion/duration/*`, `motion/easing/*`)**

- Colour: 5–11 stops per ramp (the 50..950 convention works well).
- Spacing: `1, 2, 3, 4, 5, 6, 8, 10, 12, 16` on a 4px base (= `4, 8, 12, 16, 20, 24, 32, 40, 48, 64`).
- Radius: `none, sm, md, lg, full`.
- Font size: `xs, sm, body, lg, h3, h2, h1`.
- Font weight: `regular, medium, semibold, bold`.
- Line height: `tight, normal, relaxed` as numbers (ratios).
- Motion duration: `micro, short, standard, emphasised` (in ms).
- Motion easing: `out, in, in-out` (as cubic-bezier curves).

**Semantic / role variables (`color/bg/*`, `color/fg/*`, `color/border/*`, `color/accent/*`, `color/focus-ring`, `color/success/*`, `color/warning/*`, `color/danger/*` at the role layer)**

- `bg/primary, bg/secondary, bg/tertiary, bg/elevated`
- `fg/primary, fg/secondary, fg/tertiary, fg/on-accent`
- `border/subtle, border/strong`
- `accent/default, accent/hover, accent/active`
- `focus-ring/default`
- `success/bg, success/fg, success/border, warning/bg, warning/fg, warning/border, danger/bg, danger/fg, danger/border`

**Two modes: `light` and `dark`.** Every semantic variable has both. Each semantic value is a **reference** to a primitive (`color/neutral/50`, `color/brand/600`) — never a raw hex. This is the critical property.

**Scope every variable** at creation (fill-only, stroke-only, text-only, etc.) so the picker shows only valid choices. An unscoped colour appearing in the radius picker wastes everyone's time.

### Part 3 — six to eight components (~75 min)

Pick six to eight primitives from exercise 01's inventory to author. A recommended minimum set:

- **Button** — variants (`default`, `destructive`, `outline`, `ghost`, `link`) × sizes (`sm`, `default`, `lg`, `icon`), boolean props for leading / trailing icon, instance-swap for icon slots, text prop for label.
- **Input** — single variant (default), boolean props for disabled, has-leading-icon, has-trailing-icon, text props for label and placeholder.
- **Dialog** — slot-based: `DialogHeader`, `DialogTitle`, `DialogDescription`, `DialogFooter` — each a swappable instance.
- **Card** — slot-based: `CardHeader`, `CardBody`, `CardFooter`.
- **Alert** — variants (`default`, `destructive`, `success`, `warning`), boolean props for icon and dismiss button.
- **Badge** — variants (`default`, `secondary`, `destructive`, `outline`).
- **(Optional) Tabs** — a `TabsTrigger` slot and a `TabsContent` slot, instance-swap.
- **(Optional) Toast** — variants (`default`, `success`, `destructive`), plus a dismiss affordance.

For each component:

- **Layout via auto-layout** with padding / gap / radius referencing role tokens (`space/3`, `radius/md`, `color/accent/default`). No raw hex, no magic numbers.
- **Variants** for structural differences; **boolean properties** for icon visibility, loading, disabled; **instance-swap** for icon slots; **text properties** for labels.
- **Set a sensible thumbnail crop** on each component.
- **Write a one-sentence description** in Figma's description field. Match the one-line description from the exercise-01 inventory.
- **Add a doc link** to the engineering repo location (`components/ui/button.tsx` or similar — the file does not have to exist yet; the link anchors the handoff).
- **Default state only** — do not author hover / active / focus as variants (chapter 02's guidance). Do author disabled and a focus-visible ring if the component is interactive.

### Part 4 — publish and verify (~20 min)

Publish the library with the message `v0.1.0 — <product> UI library, initial tokens and components`.

Open a consumer file (a quick mock of one surface from your product). Verify:

- Every token used is a role variable, not a primitive. (Inspect a frame; the fill reference should read `color/accent/default`, not `color/brand/600`.)
- Dark-mode switch works: toggle the frame's mode to `dark`; every surface's colour flips without any edits.
- Instance swap works on the slot components (Dialog, Card, Tabs).
- Component descriptions are visible in the Inspect panel.
- Doc links are clickable from Dev Mode.

### Part 5 — the hygiene audit (~15 min)

Walk the library and verify the chapter-02 hygiene list:

- Cover page present, with version + owner + scope + ToC.
- Each component or component-family has its own page.
- No orphan sub-components (every nested instance in a slot is itself published).
- No detached instances on published pages.
- No "WIP" or "scratch" pages on the published file.
- Thumbnails are sensibly cropped.
- The Figma file's title and the `DESIGN_SYSTEM.md` title agree on the version number.

Write a short audit note (3–5 bullets) in the cover page recording the state of the library. Flag anything you want to fix in the next publish.

## Starter guidance

- **Variables first, components second.** Finishing the primitive variables and the semantic/mode mappings before authoring any component means every component you draw is already token-backed. Starting with components and then "going back and tokenising" produces a library where half the components have raw hex and finding them later is painful.
- **Use Figma's own [Variables template](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) as a shape reference** <!-- needs-research: confirm current Figma variables template URL -->, not as a template to copy. Their examples are deliberately broad; yours should be minimal.
- **If you already have a token file**, author the Figma variables to match the JSON — same names, same hierarchy, same references. Tokens Studio (exercise 04) will keep them in sync; manual sync for this exercise is fine.
- **The slot pattern is the one worth practising.** Dialog and Card as slot compositions are the hardest components to get right the first time; they are also the ones that save the most work over the next twelve months.
- **Figma's Dev Mode is live for consumers.** As soon as you publish, an engineer can copy JSX stubs from the library. Spend 5 minutes checking what Dev Mode shows for your Button — if it reads sensibly, you are done; if it shows raw hex and missing variant names, revisit variable usage.
- **Resist authoring hover and active as variants.** The chapter's argument: these live in code, not Figma. Keep the matrix small; let the engineer handle pseudo-classes.

## Acceptance criteria

The deliverable is complete when:

- A single Figma library file exists with a cover page, variable panel populated with two layers and two modes, and 6–8 components authored as component sets.
- Every variable in the semantic layer references a primitive, not a raw hex; every component references semantic variables, not primitives.
- Dark mode works: toggling the mode on a consumer frame flips every colour correctly.
- Every component has a one-sentence description and a doc link.
- The library has been published once as `v0.1.0` with a changelog-matching publish message.
- A reader with no prior context can open the library and understand the token structure and the available components in under 15 minutes.
- The Figma library's version agrees with `DESIGN_SYSTEM.md`.

## Stretch goals

- **Add a `/design-system` page** inside the library (or in a consumer file) that is a swatch grid of every primitive and semantic variable with its name and resolved value. This is the Figma equivalent of mod-106 chapter 04's CSS specimen page.
- **Author one `app/` composition** (MessageBubble, AgentToolCard, or similar) using the primitives you authored. Verify it inherits dark-mode switching automatically.
- **Set up a shared team library consumer file** and link it to your library. Run the mode switch from the consumer file to confirm the round-trip works.
- **Document the migration** from any prior non-token Figma usage in the product's current Figma files. Produce a one-page migration note: what changes, what breaks, what the consumer teams (if any) need to do. This is a dry run of chapter 01's breaking-change discipline.
- **Produce a short screen recording** (Loom / QuickTime) walking a reader through the library's cover page, variables, and one component's anatomy. The recording is the "second designer's onboarding video" artefact for the chapter-07 handoff.
