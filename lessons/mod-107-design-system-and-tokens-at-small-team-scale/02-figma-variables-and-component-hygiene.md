# Figma Components and Variables — Clean Authoring in a One-Person Library

## Why this chapter

Chapter 01 established that the founding-stage design system is one Figma library, one token file, one build, one component inventory, and one `DESIGN_SYSTEM.md`. This chapter is about the Figma library — specifically, the handful of authoring choices that determine whether the library is a durable artefact the second designer can inherit or a tangle of detached frames with inconsistent variants that has to be rebuilt.

The craft in Figma has shifted a lot in the past three years. The old shape — many detached components, lots of styles, duplicate variant combinations exploded into separate components — has been replaced by **variables**, **variants with mode-aware token references**, and **component properties** (text, boolean, instance swap). [Figma's Best Practices docs](https://help.figma.com/hc/en-us/sections/4403273388055-Best-practices) <!-- needs-research: confirm current Figma best-practices section URL and that it covers components and variables --> are the baseline reference; this chapter is the pragmatic subset a Founding Designer actually ships against.

Four things to decide:

- **Component structure.** Slots (nested-instance patterns) versus prop-drilled single components, and how both translate to code in chapter 05.
- **Variants.** When to use a variant, when to use a boolean property, when to use an instance swap, and how to keep the variant matrix from exploding.
- **Variables.** The two-layer token structure (primitives + semantic/role) authored as Figma variables, plus the mode set-up for light / dark (and anything else the product needs).
- **Component-set hygiene.** The conventions that make the library legible — cover pages, descriptions, naming, publishing discipline, and the "one source of truth" rule that keeps Figma and code in sync.

The deliverable at the end of this chapter is a library that one person can author in a week and a second designer can open and understand in under an hour.

## The "one source of truth" rule

Before any of the Figma authoring: **decide, once, where the canonical design decisions live.** There are three plausible answers:

- **Figma is the source of truth, code mirrors it.** Common for brand-forward consumer products. Designer owns the library; engineers consume via Figma dev-mode, generated exports, or hand-translation. Risk: if the Figma library drifts from what the product actually ships, a mismatch problem builds silently.
- **Code is the source of truth, Figma mirrors it.** Common for developer-tool / infrastructure products with a designer embedded in the engineering repo. Engineer and designer edit components side-by-side; the designer's Figma library is a *representation* of what's in the repo, not the authority. Risk: Figma diverges because no one updates it after a code refactor.
- **Tokens are the source of truth, both Figma and code consume them.** The pattern this module pushes. The token file in the engineering repo is authored collaboratively (designer in [Tokens Studio](https://tokens.studio/) <!-- needs-research: confirm current Tokens Studio URL --> — covered in chapter 04, engineer in the raw JSON), and both Figma variables and the code's CSS variables are generated from the same source. Risk: slightly more pipeline complexity; much less drift.

The third option — **tokens as source of truth** — is the recommended founding-stage default and the one the rest of the module is built around. Components can still live primarily in Figma (where designers edit them) or primarily in code (where engineers edit them); the tokens are the shared contract. The chapter-03 and chapter-04 chapters cover how to wire that up. For now: **choose, write the choice down in `DESIGN_SYSTEM.md`, and defend it.** The worst state is an unarticulated split where the designer believes Figma is authoritative and the engineer believes code is.

## Component structure — slots over props

Figma's modern component model supports two authoring patterns.

- **Single component with properties.** One component, with text properties, boolean properties, and variant properties. The designer sets the props to produce the variation; everything lives in one component.
- **Slot-based composition.** A parent component that accepts children via nested-instance slots. The "Dialog" parent has a slot for the header, a slot for the body, a slot for the footer; each slot is itself a component that can be swapped.

These map directly to the two code patterns from chapter 01. **The guidance is the same: prefer slots.**

The slot pattern wins because it survives the week the design needs to grow. A "Card" component with text properties `title`, `description`, `cta-label` is clean until someone needs a card with two CTAs, or a card with an inline icon in the title, or a card with a nested status badge. At that point the prop list balloons past what Figma or the code can gracefully handle, and the component either acquires a special-case variant for every new need or gets thrown out and rebuilt.

A "Card" authored as a slot-based parent — `CardHeader`, `CardBody`, `CardFooter`, each a swappable instance — does not have that problem. The parent provides the layout and spacing; the slots are composed per use case. It is a little more work to author initially and a lot less work to maintain.

Specific Figma mechanics:

- **Instance swap properties** are how slots work in Figma. The parent component exposes a property typed as "Instance swap"; the consumer of the parent picks which instance fills the slot from an allow-list of components.
- **Use "preferred values"** on instance-swap properties to constrain the swap list to compatible children (e.g., a Dialog footer can only swap in `DialogFooter` variants, not arbitrary components). Without preferred values, the swap list shows every published component in the library — unusable.
- **Keep slots unopinionated about layout where possible.** The parent lays out; the slot contributes content. If a slot has to know about its own position in the parent, something is fused incorrectly.

Variables and spacing tokens live on the parent, not on the slot contents — see the variables section below.

## Variants — the matrix discipline

Variants in Figma are a combinatorial device: a `Button` with `variant ∈ {default, destructive, outline, ghost, link}` and `size ∈ {sm, md, lg, icon}` and `state ∈ {default, hover, active, focus, disabled}` produces 5 × 4 × 5 = **100 variant combinations**. If every one is hand-authored, every token change cascades through 100 places.

The industry-converging practice — explicitly recommended in [Figma's component-properties documentation](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties) <!-- needs-research: confirm current Figma component-properties article URL --> — is to keep the variant matrix small by using **boolean properties** and **text properties** for everything that is not a true variant.

### What belongs as a variant

- A **variant property** is right when the change across values is structural, not just visual: different padding, different sub-components present, different layout. `size: sm | default | lg` is a true variant because padding and type sizes differ. `variant: default | destructive | outline | ghost | link` is a true variant because the colour role *and* in some cases the border treatment differ.
- Interaction states (`default | hover | active | focus | disabled`) are often authored as variants historically, but see the "state" discussion below.

### What does NOT belong as a variant

- **Boolean properties** (has leading icon, has trailing icon, is loading) are booleans, not variants. Adding an `icon: none | leading | trailing | both` variant doubles the matrix for no structural gain. Use two boolean props (`leadingIcon`, `trailingIcon`) each controlling the visibility of a slot.
- **Text properties** (label, placeholder, aria-label) are text, not variants. Never duplicate a variant for a text change.
- **Instance-swap properties** (which icon is used) are swap, not variants.

Applying this to Button:

- **Variant**: `variant` (`default | destructive | outline | ghost | link`) × `size` (`sm | default | lg | icon`) = 20 combinations.
- **Booleans**: `leadingIcon`, `trailingIcon`, `loading`.
- **Instance swap**: the two icon slots (if present).
- **Text**: the label.
- **States**: handled by the `:hover` / `:active` / `:focus-visible` pseudo-classes in the code, not by Figma variants. See below.

The 100-cell matrix collapses to 20 cells. Every token change cascades through 20 places, not 100.

### Interaction states — the recent shift

Figma historically encouraged authoring `hover`, `active`, `focus`, `disabled` as variants. The current best practice, consistent with how the components are actually built in code (pseudo-classes in CSS, not separate components), is to **author the default state in Figma and rely on code to render the interaction states**.

Reasons:

- Code handles states perfectly fine via `:hover`, `:active`, `:focus-visible`, `[data-state="open"]`, `[aria-disabled="true"]` and friends.
- Figma's interaction-state variants are usually only glanced at by a design reviewer and the engineer; they are not the implementation target.
- The variant matrix stays tractable (20 cells, not 100).
- The exception: if a hover state is doing something **the engineer can't guess** (a specific colour shift that isn't just `accent-hover`, a specific motion, a specific layout shift), author that one state explicitly and document it. Default to not authoring states, override when the engineer needs the picture.

Two minor exceptions where state-as-variant is still worth authoring:

- **Disabled** — it changes enough (reduced opacity + cursor) that a design review wants to see it.
- **Focus-visible** — the focus ring is one of the two most-missed accessibility details, and authoring it in Figma forces the designer to think about it. Chapter 09 on accessibility picks this up.

### The variant naming convention

- **Lowercase**, matching the code (`destructive`, not `Destructive`).
- **One word per value** where possible. Two words with a hyphen or no separator (`iconOnly`, `icon-only`) is a sign that the dimension is actually a boolean.
- **`default` is the default value**, not `primary` or `normal`. The reader understands `default` in any context.

## Variables — the token layer in Figma

Figma variables (introduced in 2023, matured since) are how the modern Figma library handles design tokens. [Figma's variables documentation](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) <!-- needs-research: confirm current Figma variables guide URL --> is the baseline reference. A variable is a named value (colour, number, string, boolean) that can be referenced from any component property that accepts that type. Variables support **modes**, which is how light / dark (and multi-brand, if ever needed) are expressed.

The two things that matter at founding stage:

### The two-layer structure — primitives and semantic

Author variables in two layers, matching the two-layer token structure chapter 03 covers in more detail.

- **Primitive variables** are the raw values: every stop of every ramp, every spacing unit, every radius, every type-size step. Named by composition and index: `color/brand/500`, `color/neutral/50`, `color/neutral/950`, `space/3`, `radius/md`, `font/size/body`. These do not reference anything; they are the leaves.
- **Semantic / role variables** are the names the components actually reference: `color/bg/primary`, `color/fg/primary`, `color/accent/default`, `color/accent/hover`, `color/border/subtle`, `color/success/bg`, `color/danger/fg`. Each role variable **references a primitive** (`color/bg/primary → color/neutral/50` in light mode, `color/neutral/950` in dark mode).

Components **only reference role variables**, never primitives. A Button's background is `color/accent/default`, not `color/brand/600`. This is the rule that makes the whole system theme-able; it is also the rule that gets broken most often, because referencing the primitive feels easier in the moment.

### Modes — light and dark (and maybe one more)

Variables ship with **modes**: a single variable can have different values per mode. The token file for colour declares two modes — `light` and `dark` — and every role variable has a value in each.

```
color/bg/primary
  light → color/neutral/50
  dark  → color/neutral/950

color/accent/default
  light → color/brand/600
  dark  → color/brand/400

color/accent/hover
  light → color/brand/700
  dark  → color/brand/300

color/fg/on-accent
  light → color/neutral/50
  dark  → color/neutral/950
```

The consumer (a frame, a page, or the whole file) selects a mode; every role variable in that frame resolves to the mode's value. This is the Figma counterpart of the `[data-theme="dark"]` override in CSS.

A founding-stage library usually ships two modes — light and dark — and defers everything else. Resist adding a "brand mode" or a "high-contrast mode" at founding stage; they are almost always premature. The one exception is a **compact / density mode** if the product has a clear density requirement (a data-dense dashboard product); that can be a mode on the spacing variables only.

### Other variable types

- **Number variables** for spacing, radius, type size, line height, duration. `space/1 = 4`, `space/2 = 8`, `radius/md = 8`, `font/size/body = 16`.
- **String variables** for font-family names and other text constants. Rarer, but useful.
- **Boolean variables** for feature flags inside the library (e.g., `isLoading` toggles applied uniformly across a page of mock screens).

### Scoping — the small discipline that saves hours

Each variable has a **scope**: colour variables can be restricted to "fill", "stroke", "text", etc., so they only appear in the picker for the right property. Scope every variable at the time of creation. An unscoped colour appearing in the radius picker is the kind of friction that accumulates silently.

### The `.local` vs published distinction

Variables (and components) can be **local** to a file or **published** to a library. The founding-stage default is a **single published library file** that holds all variables and all components, consumed by every other Figma file in the team. Multi-library setups (one library for primitives, another for components, a third for templates) are a Series B+ pattern and add real overhead; a single library keeps the whole surface in one place where one person can see it.

## Component-set hygiene — what the library looks like after a week

Beyond slots, variants, and variables, there are a dozen small conventions that make the difference between a library a second designer can navigate and one that reads as a graveyard. The specific list:

- **A cover page.** Page 1 of the library is a cover with the library name, version (matched to `DESIGN_SYSTEM.md`), last-updated date, library owner, and a one-line scope statement ("One Figma library for `<product>`. The design system brief is in `DESIGN_SYSTEM.md` in the engineering repo."). Nobody writes cover pages until they are forced to; write it in week one.
- **One component per page, or one family per page.** `Button` has a page; `Dialog` and its children (`DialogTrigger`, `DialogContent`, `DialogHeader`, `DialogFooter`) share a page; `Input` has a page. Pages are the unit of navigation; one giant "Components" page where everything lives wastes everyone's time.
- **Every component has a description.** The description is the one-liner from the inventory ("Primary action affordance; renders as `<button>` in code with the `variant` and `size` role set.") and it appears in Figma's Inspect panel as well as in the library browser. Set it; keep it one sentence.
- **Every component has a documentation link.** Figma's component description accepts a URL; link to the component in the engineering repo (the shadcn-generated file, the Radix docs for the primitive, or the component's own file). This closes the Figma-to-code loop.
- **No orphan nested components.** A Button has a `ButtonIcon` sub-component; make sure `ButtonIcon` is itself published so instance-swap works correctly. Orphan children (unpublished, only reachable through their parent) make instance swap unreliable.
- **No detached instances in published frames.** A detached instance is a design decision that has silently left the system. Audit the library every few weeks and either promote the detached shape into a new component (if it should be reusable) or restore the instance (if it was a mistake).
- **No "WIP" or "trash" pages in the published library.** Keep work-in-progress in a separate scratch file. Anything on a library page is published; anything published is contract.
- **Thumbnails.** Each component's thumbnail (the preview tile) is the component at its default size and variant. Figma picks a default; overriding it to a sensible crop makes the asset-browser scan vastly more useful.

### Publishing discipline

Figma's publish flow surfaces every change since last publish. Publish in **small, named releases** rather than a weekly dump:

- Each publish has a one-line description matching the changelog entry in `DESIGN_SYSTEM.md`: "v0.6.0 — Added Alert; Button variant rename `color` → `variant`".
- Breaking changes (a component removed, a variant deleted, a property renamed) are called out explicitly. Figma's "mark as deprecated" state is lightly useful here — mark the deprecated variant, publish, then delete it in the next publish once consumers have updated.
- **Avoid "cosmetic" publishes with no description.** Every publish is a fingerprint on the library's history; silent publishes erode trust.

### Dev Mode — the Figma-engineering contract

[Figma's Dev Mode](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) <!-- needs-research: confirm current Figma Dev Mode guide URL --> is where engineers consume the library. Three things worth doing to make Dev Mode useful at founding stage:

- **Set the Dev-Mode code snippet to the real component name** when it differs from the Figma name. Figma lets you override the code preview; make the preview show `<Button variant="destructive" />` not `<Instance of Button/destructive />`.
- **Expose role variables, not primitives, in the Inspect panel.** This is handled correctly if components reference role variables, as above. If engineers are inspecting and seeing `#6E7CFF` instead of `color/accent/default`, the component is not using the token layer.
- **Link to the engineering repo from Dev Mode.** Dev Mode supports per-component links out to GitHub / GitLab; use them. The round trip from design to code is a URL click, not a search.

## A worked walkthrough — authoring the Button

A concrete tour, because the abstract rules land better with one example.

**Step 1: primitives.** In the library's `Variables` panel, define the `color/brand/{50..950}` ramp, the `color/neutral/{50..950}` ramp, `color/success/*`, `color/danger/*`, `color/warning/*`, `space/{1..12}`, `radius/{none, sm, md, lg, full}`, `font/size/{body, label, h3, h2, h1}`, `font/weight/{regular, medium, semibold, bold}`.

**Step 2: role variables, two modes.** Create `color/bg/primary`, `color/bg/secondary`, `color/fg/primary`, `color/fg/secondary`, `color/fg/on-accent`, `color/accent/default`, `color/accent/hover`, `color/accent/active`, `color/border/subtle`, `color/border/strong`, `color/focus-ring`. Each has a `light` value and a `dark` value, both referencing primitives (not raw hex). Do the same for `success`, `warning`, `danger`.

**Step 3: the Button component.** Create a frame. Add the layout: horizontal auto-layout, padding from `space/3` (h) and `space/2` (v), gap of `space/2`, radius of `radius/md`, text size `font/size/label`, text weight `font/weight/medium`. Add an instance-swap slot for the leading icon (hidden by default) and the trailing icon (hidden by default). Add a text layer for the label. Apply the fill `color/accent/default` and the text colour `color/fg/on-accent`.

**Step 4: variants.** Create a component set with `variant: default | destructive | outline | ghost | link` and `size: sm | default | lg | icon`. For each variant, switch which role variables the fill and border reference:

- `default`: fill `color/accent/default`, text `color/fg/on-accent`, no border.
- `destructive`: fill `color/danger/default`, text `color/fg/on-accent`, no border. (A `color/danger/default` role variable, authored in the previous step.)
- `outline`: fill transparent, text `color/fg/primary`, border 1px `color/border/strong`.
- `ghost`: fill transparent, text `color/fg/primary`, no border.
- `link`: fill transparent, text `color/accent/default`, no border, underline on the text.

For `size`, change the padding and (for `lg`) the text size. `icon` is square: fixed width and height equal to the button's content-box height, no label.

**Step 5: properties.** Add component properties: `label` (text), `leadingIcon` (boolean, controls visibility of the leading slot), `trailingIcon` (boolean), `disabled` (boolean, controls a `0.5` opacity on the frame). The leading / trailing icon slots are instance-swap properties.

**Step 6: description and documentation.** Set the component description to one sentence: "Primary action affordance; renders as `<button>` in code." Add a doc link to the engineering repo's `components/ui/button.tsx`.

**Step 7: publish.** One-line message: "v0.1.0 — Button component."

This is the shape every other component in the library follows: variables first, role variables second, component with auto-layout and role-variable references, variants for the structural changes, properties for the rest, description and doc link, publish.

## What NOT to carry at this chapter's altitude

- **The W3C token structure and format** — `$value`, `$type`, aliasing, groups, references. Chapter 03.
- **The build pipeline** — Tokens Studio sync, Style Dictionary transforms. Chapter 04.
- **The code-side component implementation** (shadcn / Radix / Tailwind). Chapter 05.
- **Rich patterns like multi-brand or multi-tenant modes.** Deferred; chapter 07 discusses why.
- **Figma plugins and deep tooling** — Tokens Studio is covered in chapter 04; other plugins (Content Reel, Iconify) are useful but out of scope for this chapter.

## Summary

- **Decide the source of truth once.** Tokens-as-source is the founding-stage default; write the choice into `DESIGN_SYSTEM.md`.
- **Prefer slots over props.** Instance-swap slots scale with design growth; prop-drilled single components do not.
- **Keep the variant matrix small.** Variants for structural changes (variant, size); booleans for icon visibility, loading, disabled; text properties for labels; instance swap for icon slots. Interaction states live in code, not Figma, except for disabled and focus-visible.
- **Author variables in two layers** — primitives and semantic/role — with `light` and `dark` modes. Components reference role variables only. Scope every variable at creation.
- **One library, one source of truth, one cover page, one component per page (or per family).** Every component has a description and a doc link to the repo. Publish in small, named releases that match `DESIGN_SYSTEM.md` changelog entries.
- **Use Dev Mode as the Figma-to-engineering contract.** The Inspect panel shows role variables, not primitives; the code preview shows the real component name; doc links round-trip to the repo.

Chapter 03 picks up the token layer directly: **the W3C Design Tokens Format Module structure**, how to shape the JSON, and why `$value` / `$type` / aliasing are worth the small up-front cost at founding stage.
