# The Lightweight Design System — What One Person Can Actually Own

## Why this chapter

Chapters 02–05 of this module are about *craft* — Figma hygiene, W3C design tokens, Style Dictionary pipelines, shadcn / Radix / Tailwind. Chapter 06 is about *compare-points* — Polaris, Atlassian, Pajamas, Lightning, GOV.UK, Material 3, Apple HIG. Before any of that, there is a scope decision: **what does the design system at a seed-stage AI startup actually need to be, so that one Founding Designer can own it and the second designer can inherit it without a rebuild?**

This chapter is the brief. It covers four things.

- **What a founding-stage design system *is*** — one Figma library, one token file, one component inventory, one short changelog, and one migration playbook. Everything beyond that is almost always premature.
- **The inventory and the naming** — what components exist, what they are called, and what the naming convention is. The two most expensive mistakes to make early (because they are the most expensive to change later).
- **The version policy and release notes** — how changes ship, how consumers find out, and how the Founding Designer defends "I just need another week on the button" against a founder who wants the dashboard shipped today.
- **The migration-cost thought** — the thing a founding-stage system does differently from a Series B one: it assumes every change will cost real dollars to roll out through the product, and it is designed to keep that cost minimal.

This is the version of a design system that **a single person authors, maintains, and defends for twelve months**, and that the Series A hire can read in a day and extend without throwing out. The rest of the module is the craft underneath it.

## What a founding-stage design system is — and is not

A mature design system — Polaris at Shopify, Pajamas at GitLab, Lightning at Salesforce — is a cross-team product with its own team, its own backlog, its own release cadence, its own docs site, its own linter, and often its own accessibility, research, and content practices. [Shopify Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm current Shopify Polaris URL --> has all of these; so does [Atlassian Design System](https://atlassian.design/). That is the right shape of a system for a 200-designer organisation.

A founding-stage system is a different artefact. The useful mental model: it is **the smallest visual-and-interaction contract** that lets a single designer and one or two engineers ship a product consistently, with an audit trail of what was decided and a clear way to change decisions later. Nothing more.

The concrete shape of a founding-stage design system — the deliverables one person can actually produce and keep current — is five files and one Figma library.

- **One Figma library** with components, variants, and variables (chapter 02).
- **One token file** in W3C Design Tokens Format Module JSON (chapter 03).
- **One Style Dictionary build** that compiles the tokens to the targets the product actually uses — CSS variables, Tailwind theme, and (if applicable) iOS / Android (chapter 04).
- **One component inventory** — a flat list of every component, who it wraps (Radix, shadcn, hand-built), and the one-line description of what it is for. Covered below.
- **One `DESIGN_SYSTEM.md`** — usually in the engineering repo — that is the changelog, migration notes, and version policy in one file. Covered below.

The implementation primitives (chapter 05) are usually [shadcn/ui](https://ui.shadcn.com/) on top of [Radix Primitives](https://www.radix-ui.com/primitives) with [Tailwind CSS](https://tailwindcss.com/) for styling. That stack is the *default*; the module covers when to deviate and why.

What a founding-stage system is **not**:

- A separate repo for the design system code. One product, one repo, one `components/` folder. The design-system-as-separate-package move is a Series B+ pattern and almost always wrong at founding stage — see chapter 07.
- A separate docs site. The Figma library is the designer's docs; shadcn / Radix docs are the engineer's. The founder does not read docs sites.
- A "usage" doc for every component. The code is the usage doc. A component without consumers in the product does not need a usage doc — it needs to be deleted.
- A linter or governance tooling. One person is the governance.
- A research or accessibility programme. Accessibility is a floor baked into tokens and components ([`mod-109`](../mod-109-accessibility-and-inclusive-design/) treats it in depth); research is `mod-102`. A design-system research programme is a later-role artefact.

The two sentences that usually get a founding-stage system right:

> This design system is one Figma library, one token file, one build, one component inventory, and one `DESIGN_SYSTEM.md`. Everything else — separate repo, separate docs site, versioned package, linter, governance meeting — is deferred to the first design-system hire at Series A or later.

Keep the two sentences in `DESIGN_SYSTEM.md`. They are the scope defence.

## The component inventory — the list that keeps you honest

Every design system — at every scale — has a component inventory. At founding stage, the inventory is almost always one of the most useful artefacts, because it is the thing that most often shows the designer that they have **too many components** or **the wrong components** for the product they are shipping.

The inventory is a flat list, usually in `DESIGN_SYSTEM.md` or at the top of the Figma library's cover page. For each component, record:

- **Name** — the canonical name (`Button`, `TextField`, `Dialog`). Naming conventions are covered in the next section.
- **Source** — Radix, shadcn, hand-built, or vendor (e.g., a specific chart library). "Source" is a useful column because it signals to the next designer which components can be replaced wholesale with little pain (shadcn — just re-run the generator) and which carry real bespoke work (hand-built).
- **Variants** — the set of variants the component ships with, as a flat list (`default | destructive | outline | ghost | link`). If the variant list exceeds about five, the component is probably two components in a trench coat.
- **Used in** — the top 1–3 places it is used (`DashboardHeader`, `SettingsForm`, `DataTable toolbar`). If the "used in" column is empty, the component is unused and should be deleted; if it has 20+ entries, the component is load-bearing and any change needs a migration plan.
- **One-line description** — what it is for. Not how it works; what it is for.

A **good** founding-stage inventory has somewhere between 15 and 40 components. Below 15 is usually a sign that the product's surface is underspecified and components are being invented ad hoc per screen. Above 40 is almost always a sign of inventory bloat — the designer has created a `BlueButton` and a `GreenButton` and a `SubscriptionCTAButton` instead of a `Button` with variants, or has shipped three nearly-identical `Dialog` variants that should have been one.

The [Brad Frost atomic-design decomposition](https://atomicdesign.bradfrost.com/chapter-2/) <!-- needs-research: confirm current Atomic Design chapter-2 URL for the atomic/molecular decomposition --> (atoms → molecules → organisms → templates → pages) is the classical frame for inventory structure. At founding stage the frame is useful as *conceptual* scaffolding — primitives, then compositions, then layouts — but a rigid atoms/molecules/organisms hierarchy in the file tree is usually overkill. A flatter structure is fine:

```
components/
  ui/          # primitives from shadcn / Radix — Button, Input, Dialog, Popover, Tooltip, ...
  app/         # product-specific compositions — DashboardHeader, MessageBubble, AgentToolCard, ...
```

Two folders, two layers. A new designer or engineer can grok the whole surface in ten minutes, which is the right founding-stage target.

### The inventory audit — a thing to do every six weeks

Walk the inventory and ask of each component:

1. **Is it used?** Grep the codebase for the import. If zero consumers, delete.
2. **Is it a unique shape?** If `AgentToolCard` and `MessageBubble` are visually and structurally 90% identical, they are probably one component with two variants.
3. **Is the variant list sane?** More than five variants is a code smell — the component is doing more than one job.
4. **Is the "used in" list consistent with the component's design assumptions?** If `Button` is used inside the marketing hero and also inside a data-table toolbar and also inside a mobile sheet, the design is making three contradictory assumptions about padding and the component will drift.

The audit is 30–60 minutes every six weeks. It is the cheapest thing a Founding Designer does to keep the system from bloating into a Series-B-sized artefact.

## Naming — the convention and why it matters now

Naming is the second-most-expensive design-system decision to change later. (The first is token structure, which chapter 03 picks up.) A good naming convention at founding stage has three properties:

- **Composable.** The name tells you how the component is built up. `Dialog`, `DialogTrigger`, `DialogContent`, `DialogHeader`, `DialogFooter` is a composable family; `Modal`, `ModalDialog`, `OpenModalButton`, `ModalBody`, `PopupHolder` is not.
- **Surface-neutral.** The name does not bake in *where* the component appears. `PrimaryButton` is fine; `HeroButton` is not (what if the button moves off the hero?); `SubscribeCTAButton` is actively wrong (buttons do not know what action the user takes).
- **Role-driven, not appearance-driven.** `destructive` is a variant name a reader can act on; `red` is not (what about dark mode? what about the brand palette shifting?). The variant encodes the role; the role maps to a token; the token resolves to a colour. This is the same principle chapter 03 covers for tokens.

### The components layer

For components, the industry-converging convention is **PascalCase single nouns** with **sub-component suffixes** in the same family:

```
Button
TextField           // or Input — pick one, do not ship both
Checkbox
Switch
Select
  SelectTrigger
  SelectContent
  SelectItem
Dialog
  DialogTrigger
  DialogContent
  DialogHeader
  DialogTitle
  DialogDescription
  DialogFooter
Popover
Tooltip
Toast
Table
  TableHead
  TableBody
  TableRow
  TableCell
```

This is the shape [Radix Primitives](https://www.radix-ui.com/primitives) uses, and the shape [shadcn/ui](https://ui.shadcn.com/) inherits on top of it. Adopting it has a real benefit: it means your codebase names are the same as the external library names an engineer will search for on Stack Overflow, which keeps onboarding cost low.

Two naming conventions to **avoid** at founding stage:

- **Material-style** names (`FilledTonalButton`, `ElevatedCard`, `OutlinedChip`, `PrimaryIconButton`). Material 3's names are precise but assume a Material-shaped design language; dropping them into a non-Material product is confusing. The Material shape is a reference (chapter 06) not a template.
- **Internal-codename** names (`BoltButton`, `NovaCard`, `AuroraDialog`). A naming scheme that relies on a company codename ages badly — the second designer has to learn the codenames before they can learn the system. Keep the component names generic and let the brand live in the tokens and copy.

### The variants layer

For variants, the convention is **lowercase single words**, named after **role** or **intensity**:

```
Button
  variant: default | destructive | outline | ghost | link
  size:    sm | default | lg | icon
Alert
  variant: default | destructive
Badge
  variant: default | secondary | destructive | outline
```

Again, this is the shape shadcn / Radix converge on. Three guardrails:

- **Role, not colour.** `destructive` (role — this button destroys data), not `red`. The token system renders `destructive` as the right red in both light and dark mode.
- **Intensity, not appearance.** `ghost` (less visually assertive than `default`), not `transparent`. The appearance is an implementation detail; the intensity is the contract.
- **Short.** `sm | default | lg` beats `small | medium | large` by a few characters and reads cleanly in JSX.

### The props and slots layer

Chapter 02 (Figma components) and chapter 05 (shadcn) both lean on **slots** — the pattern where a component accepts its children as a composition rather than a fixed data shape. The naming convention for slots is **PascalCase sub-components**, as in the `Dialog` family above. The alternative — a single component with prop drilling — is often simpler for the first version and almost always wrong once you need a third variant:

```tsx
// Slot-based — scales. Each sub-component owns its slot.
<Dialog>
  <DialogTrigger asChild><Button>Open</Button></DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Delete project</DialogTitle>
      <DialogDescription>This cannot be undone.</DialogDescription>
    </DialogHeader>
    <DialogFooter>
      <Button variant="ghost">Cancel</Button>
      <Button variant="destructive">Delete</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>

// Prop-drilling — breaks at the third variant.
<Dialog
  title="Delete project"
  description="This cannot be undone."
  cancelLabel="Cancel"
  confirmLabel="Delete"
  confirmVariant="destructive"
  onCancel={...}
  onConfirm={...}
/>
```

The slot form is longer. It is also the form that survives the week you need to add an inline input, a secondary button, a confirmation checkbox, a warning banner above the footer, or any of the other things a dialog eventually accrues. Prefer slots; add props only for things that cannot sensibly be slotted (open/closed state, accessible labels, size).

### The token-naming layer

Token names get their own treatment in chapter 03. The headline: **role tokens**, not appearance tokens. `--color-bg-primary`, not `--color-white`. The Button variant `destructive` does not reference `--color-red-500`; it references `--color-accent-danger`, which resolves to a red that passes contrast against the surrounding surface in both light and dark mode.

## The version policy and release notes — the discipline for one person

A mature design-system team ships semver releases with migration notes, deprecation windows, and a six-month rollout plan. A founding-stage system does not have the audience for that, but it does need **a lightweight version of the same discipline**, because changes to shared components can and do break consumers, and "I quietly changed the Button padding" is the thing that erodes a founder's trust in the design system the fastest.

The founding-stage version is three artefacts: a **version number**, a **change log**, and a **three-tier change classification**.

### The version number

Pick one of two approaches:

- **Date-stamp.** `v2026.03.14`. Simple, always sortable, no semantic claim being made. Fine for a system that is pre-Series-A and has no external consumers.
- **Semver-lite.** `v0.X.Y` — `X` increments on breaking change, `Y` increments on additive or fix. Never go to `v1.0.0` at founding stage; staying on `v0.*` is an honest signal that the system is still finding its shape.

Pick one, write it at the top of `DESIGN_SYSTEM.md`, and put the current version in the Figma library's cover-page title too so the two stay in sync.

### The change log

A single-file changelog at the top of `DESIGN_SYSTEM.md`, in reverse chronological order, each entry three lines or fewer. Example:

```
## v0.6.0 — 2026-03-14
- BREAKING: Button no longer accepts `color` prop. Use `variant`. Migration: find `color="primary"` → `variant="default"`; `color="danger"` → `variant="destructive"`. 12 call sites.
- Added `Alert` component (shadcn), used on billing errors and rate-limit notices.
- Dark-mode `--color-border-subtle` lifted from `neutral-800` to `neutral-700` for visibility.

## v0.5.0 — 2026-02-28
- Added `Toast` component, replaces ad-hoc `<div className="snackbar">` in four places.
- Spacing scale extended to include `space-2.5` (10px) after the auth form needed it.
- Token file reshaped to match W3C Design Tokens Format (see migration note).
```

Three things worth noting:

- **Breaking changes are called out as `BREAKING:`.** Nothing else. The one word is enough; the migration text in the entry does the work.
- **The migration is concrete.** "12 call sites" is more useful than "existing usages need to be updated". If a migration is trivial, say so. If it is not, write the find-and-replace command.
- **The rationale lives in the entry.** "lifted from `neutral-800` to `neutral-700` for visibility" is one phrase that will stop the next designer from asking "why is this `700`?" six months from now.

### The three-tier change classification

Not every design-system change needs the same level of discipline. A rough tiering:

- **Tier 1 — additive.** A new component, a new variant, a new token, a new primitive in the Figma library. Low risk. Ship, add to the changelog with a one-line note. No migration needed.
- **Tier 2 — refinement.** A visual tweak to an existing component (spacing, radius, colour), a token value change. Medium risk — may ripple visually across the product. Ship, add to the changelog with a before/after screenshot in the PR, and spot-check the surfaces listed in the "used in" column of the inventory.
- **Tier 3 — breaking.** A component renamed, a variant removed, a prop API changed, a token key renamed. High risk. The changelog entry includes the migration (find-and-replace, codemod, or explicit call-site list). Do the migration *in the same commit* as the change — do not leave the two in separate commits. A design-system change that breaks the product on `main` for two days is a trust-destroying event.

The classification is for the designer and the one or two engineers; it does not need to be formalised in CI or governance tooling. It does need to be in the designer's head every time a change is made.

## The migration-cost thought — the founding-stage discipline

A Series B design system assumes a change can be rolled out gradually: ship v2.1.0, email the product teams, deprecate the old API for six months, chase the stragglers. That rollout plan has staff — a dedicated DS engineer who answers questions, a quarterly office hours, a linter that fails CI on the deprecated API.

A founding-stage system has none of that. **Every change the Founding Designer makes to a shared component is paid for immediately in the same codebase.** That constraint produces a specific discipline that is foreign to how mature-system designers work:

- **Prefer additive changes over breaking changes, always.** Add a new variant alongside the old one; migrate call sites one by one; delete the old variant when its "used in" column is empty. The order is: add, migrate, verify, delete. Not: change, break, scramble.
- **A breaking change needs a migration done in-session.** Do not leave `v0.5.0`-pattern call sites in the codebase after shipping `v0.6.0`. The founding-stage system has no capacity to carry both old and new simultaneously; the drift becomes permanent.
- **Measure cost in real call sites, not in abstract risk.** "This refactor would make the system cleaner" is not a reason to do it. "This refactor would make the system cleaner and there are 6 call sites to update, which I can do in an hour" is a reason to do it. "This refactor would make the system cleaner and there are 73 call sites to update across forms the founder launched last week" is a reason to defer it until Series A.
- **Scope changes to windows where product is not shipping.** A dashboard redesign is bad timing for a token-name refactor. A quiet week between feature cycles is good timing.

### The one-hour rule

A useful heuristic at founding stage: **if the migration cost of a design-system change exceeds about an hour, it has to pay for itself with a tangible product or accessibility improvement in the same quarter.** "It is cleaner" is not the tangible improvement. "The new shape unblocks the checkout redesign" or "the new token system fixes the contrast failure on the dashboard" is.

The one-hour rule is not literal — some migrations take three hours and are clearly worth it. The rule is *discipline against gold-plating*: the founding-stage designer is constantly tempted to clean up the system, and the cleanup frequently costs more than the cleanup saves. Deferring until the cleanup unlocks something concrete is almost always the right move.

### Deprecation at founding stage — usually a bad idea

Mature systems deprecate components on a six-month clock. At founding stage, deprecation is almost always a signal that the system is pretending to be bigger than it is. If a component should go away, **go away now**: do the migration in the same session as the deletion. The alternative is a codebase with three Button variants, two of which are "deprecated but still in use", and a Figma library that does not match. The deprecation period does not save you work; it moves the work from now to later, by which point you have forgotten the context and the migration is harder.

The exception is **a change to a primitive that affects an external consumer** — a public marketing site, an open-source embed, a customer integration. At that point you do have a real deprecation window and real migration notes. That exception is rare at founding stage and worth flagging explicitly.

## Putting it together — the hour-zero `DESIGN_SYSTEM.md`

The artefact the Founding Designer should be able to produce in the first week of the engagement:

```markdown
# Design system — <product>

**Current version:** v0.1.0 (2026-01-15)

## Scope (what this is and is not)

This design system is one Figma library, one token file, one Style
Dictionary build, the component inventory below, and this
`DESIGN_SYSTEM.md`. Everything else — separate repo, separate docs
site, versioned package, linter, governance meeting — is deferred to
the first design-system hire at Series A or later.

## Stack

- Figma library: `<product> UI` (link in Figma).
- Tokens: `tokens/*.json` in this repo (W3C Design Tokens Format).
- Build: `pnpm tokens:build` runs Style Dictionary → `src/styles/tokens.css`
  and the Tailwind theme in `tailwind.config.ts`.
- Primitives: Radix + shadcn/ui. Styling: Tailwind. See
  `components/ui/` for the primitives, `components/app/` for
  product-specific compositions.

## Component inventory

| Name       | Source  | Variants                                   | Used in               |
|------------|---------|--------------------------------------------|------------------------|
| Button     | shadcn  | default, destructive, outline, ghost, link | 23 call sites          |
| TextField  | shadcn  | default                                    | SignIn, Settings, ...  |
| Dialog     | Radix   | —                                          | Delete, Rename, ...    |
| MessageBubble | app  | user, assistant, system                    | Chat                   |
| ...        | ...     | ...                                        | ...                    |

## Naming

- Components: PascalCase single noun, sub-components as `<Name><Part>`.
- Variants: lowercase role words (`destructive`, `outline`, `ghost`).
- Tokens: role names (`--color-bg-primary`), not appearance (`--color-white`).

## Changelog

## v0.1.0 — 2026-01-15
- Initial release: tokens, Button, TextField, Dialog, MessageBubble.
```

That is the brief. The rest of the module is the craft underneath each section of this one file.

## What NOT to carry at this chapter's altitude

- **Figma hygiene** — slots, variants, variables, component-set rules. Chapter 02.
- **Token structure, types, aliasing, groups** — the W3C DTCG shape. Chapter 03.
- **The build pipeline** — Tokens Studio → JSON → Style Dictionary → CSS / Tailwind / iOS / Android. Chapter 04.
- **The shadcn / Radix / Tailwind default stack and its exceptions.** Chapter 05.
- **The public-DS compare-points** (Polaris, Atlassian, Pajamas, Lightning, GOV.UK, M3, HIG). Chapter 06.
- **The scope defence and the Series-A handoff.** Chapter 07.

## Summary

- A founding-stage design system is **five artefacts and one Figma library**: tokens, build, inventory, `DESIGN_SYSTEM.md`, and the components folder. Nothing else.
- The **component inventory** is a flat list of 15–40 components with name, source, variants, "used in", and a one-line description. Audit every six weeks; delete unused components without ceremony.
- **Naming** is PascalCase for components, lowercase-role for variants, role-not-appearance for tokens. Match Radix / shadcn conventions so the ecosystem's docs become your docs.
- The **version policy** is lightweight — date-stamp or `v0.X.Y`, a single-file changelog, three-tier change classification (additive / refinement / breaking). No formal deprecation windows at founding stage.
- The **migration-cost thought** is the thing the founding-stage system does differently: every change is paid for in the same codebase, immediately. Prefer additive over breaking; do breaking migrations in-session; use the one-hour rule to defer gold-plating.
- The whole thing fits in a single `DESIGN_SYSTEM.md` that the second designer can read in a day.

Chapter 02 picks up the first discipline downstream of this brief: **Figma components and variables cleanly authored** — slots, variants, tokens-via-variables, component-set hygiene.
