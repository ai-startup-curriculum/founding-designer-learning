# exercise-01: Component Inventory and Naming

**Estimated effort:** 2 hours

## Objective

For a real product (your own, a co-founder's, a product you work on, or a well-documented public product you can reason about), produce the **founding-stage component inventory** and the **naming convention** from chapter 01. The deliverable is a one-page section inside `DESIGN_SYSTEM.md` with a table of 15–40 components, each with `name | source | variants | used in | one-line description`, plus the naming rules that govern the table. This exercise is the discipline that keeps every other chapter from inventing components the product does not need.

## Prerequisites

- Read [chapter 01 — The Lightweight Design System](../01-lightweight-design-system-one-person-can-own.md).
- Access to a real product codebase (or a public one like [shadcn/ui's example apps](https://ui.shadcn.com/examples) <!-- needs-research: confirm current shadcn examples URL --> or [cal.com's open-source repo](https://github.com/calcom/cal.com) <!-- needs-research: confirm cal.com GitHub URL and that it uses shadcn --> if you do not have one of your own).
- A rough sense of the product's primary surfaces (3–6 pages or flows) — this is the input to the inventory audit.

## Problem statement

A design system that exists before the components are needed is almost always wrong. A design system that exists *after* the components have been built — authored by walking the product and seeing what is there — is almost always right. This exercise is that walk. You are not inventing components; you are counting them, naming them, and spotting the ones that should not exist.

## Requirements

### Part 1 — walk the product (~30 min)

Pick 3–6 of the product's primary surfaces (a dashboard page, a settings form, a modal workflow, an onboarding step, a marketing hero, a chat / agent interface — whichever applies). For each surface, write down every distinct UI element you see, in the shape it appears. Err on the side of **too many entries** at first; deduplication comes next.

Format each entry as `<surface> — <element description> — <current code location if known>`. Example:

```
Dashboard — primary CTA button (top right, "New Project") — src/app/dashboard/page.tsx
Dashboard — list of project cards with hover state — src/components/ProjectCard.tsx
Dashboard — empty state illustration + heading + CTA — src/app/dashboard/EmptyState.tsx
Settings — form field (text input, label, helper text, error state) — src/components/FormField.tsx
Settings — destructive confirmation dialog (delete account) — src/components/DeleteDialog.tsx
Settings — tabs across the top (Profile / Billing / Team) — inline markup in settings page
Chat — message bubble, user variant — src/components/MessageBubble.tsx
Chat — message bubble, assistant variant — src/components/MessageBubble.tsx
Chat — tool-call card (expandable, shows tool name + args + result) — src/components/ToolCard.tsx
```

Walk slowly. The entries that take longest to spot — the toast that appears for 3 seconds, the focus ring on the primary button, the loading skeleton — are often the ones most worth adding to the inventory.

### Part 2 — deduplicate and group (~20 min)

Walk the raw list and collapse duplicates. The same component in two surfaces is one row. Produce the deduplicated list; expect it to be roughly half the size of the raw walk.

Group the deduplicated list into two layers (chapter 01's `ui/` vs `app/` split):

- **`ui/` primitives**: Button, Input, Dialog, Tabs, Toast, Popover, Select, Checkbox, ... — components that are not product-specific and could be used by any feature.
- **`app/` compositions**: MessageBubble, ToolCard, EmptyState, DashboardHeader, SettingsForm, ... — components that know about this product's data shapes.

### Part 3 — write the inventory table (~30 min)

Produce the full table. Column format from chapter 01:

| Name | Source | Variants | Used in | One-line description |
|------|--------|----------|---------|----------------------|
| Button | shadcn | default, destructive, outline, ghost, link | 23 call sites | Primary action affordance. |
| Input | shadcn | default | 8 forms across Settings, Onboarding | Single-line text input. |
| Dialog | Radix + shadcn | — | Delete flows, Create flows | Modal container; traps focus, Escape to close. |
| MessageBubble | app | user, assistant, system | Chat page | A single chat-message surface; wraps streaming text. |
| ... | ... | ... | ... | ... |

Rules:

- **`Name`**: PascalCase single noun. If sub-components exist, put them in a sub-row (`Dialog`, then `DialogHeader`, `DialogFooter`, `DialogContent`, etc., indented by two spaces in the Name cell).
- **`Source`**: `shadcn`, `Radix`, `app` (hand-built), or a specific library (`tiptap`, `tanstack-table`, `cmdk`). "Source" matters because it signals how much custom work has been put in.
- **`Variants`**: a comma-separated flat list, or `—` if there are no variants. If the list exceeds five, that is a code smell — flag the component in part 5.
- **`Used in`**: the top 1–3 places or a count. Empty = flag for deletion.
- **One-line description**: 10–15 words. "Primary action affordance" not "A button component that is used to let the user do things."

Target 15–40 components. If you are at 10, you are probably missing some (likely the primitives — Label, Separator, Skeleton, Avatar, Badge). If you are at 60, you are over-counting — look for near-duplicate `Button` variants that should be one component.

### Part 4 — name the naming convention (~20 min)

Write a one-paragraph naming convention under the inventory table. Minimum content:

- **Component names**: PascalCase single nouns, sub-components as `<Name><Part>`. Example: `Dialog`, `DialogTrigger`, `DialogContent`.
- **Variant names**: lowercase role words (`default`, `destructive`, `outline`, `ghost`, `link`). Not appearance (`red`, `transparent`).
- **Prop names**: camelCase; booleans named for the positive case (`loading`, not `notLoading`); event handlers as `on<Event>`.
- **Where names come from**: match Radix / shadcn conventions where applicable so engineers' muscle memory from docs is not wasted.
- **What is banned**: internal codename names (`BoltButton`, `NovaCard`); surface-baked names (`HeroButton`, `SubscribeCTAButton`); appearance variants (`BlueButton`, `RedButton`).

### Part 5 — the audit notes (~20 min)

For every row in the inventory, apply the four-question audit from chapter 01:

1. **Is it used?** (If zero consumers, mark `DELETE`.)
2. **Is it a unique shape?** (If duplicative with another row, mark `MERGE WITH <other>`.)
3. **Is the variant list sane?** (If >5 variants, mark `SPLIT` with a suggestion for how.)
4. **Is the "used in" list consistent with the component's assumptions?** (If the Button is used in the marketing hero, the data-table toolbar, and a mobile sheet, something is drifting — mark `REVIEW ASSUMPTIONS`.)

Write 1–2 sentences per flagged row explaining the finding and the proposed resolution. Example:

```
Button — REVIEW VARIANTS: 7 variants is one too many. Suggest merging
`subscribe` and `default` (they differ only in copy) and removing
`heroCTA` (should be `default` at a bigger size, not its own variant).

LegacyModal — DELETE: 0 consumers after Dialog refactor in PR #234.
File still in repo; remove.

MessageBubble — MERGE WITH AgentToolCard: both wrap a surface with
header + body + metadata. Consolidate into `MessageBubble` with a
`variant` prop `user | assistant | tool`.
```

Expect 3–8 flags on a healthy founding-stage inventory. More than 15 flags means the system has drifted and a cleanup pass is warranted.

## Starter guidance

- **Walk the product in a real browser, not Figma.** The point is to catch the components the designer actually ships, which is sometimes different from what is in Figma. Figma lies more than code.
- **Count by rendering, not by file.** Two files that render near-identical markup are one component, not two. Two variants rendered by the same file are two rows in the variants column, not two rows in the table.
- **If you cannot describe a component in one sentence, the component is probably two components.** The description is a real test of whether the row earns its place.
- **The `Used in` column is a signal, not a metric.** A component used everywhere (`Button`) is load-bearing — changes need care. A component used nowhere (`LegacyModal`) is dead — delete. A component used twice (`OnboardingStep`) is probably not yet a primitive — leave it in `app/` for now.
- **Do not try to clean the system up in this exercise.** The point is to **see** the system; cleanup is a separate pass. Write the flags down; defer action to a later PR.
- **Resist naming debates until the end.** Collect the raw list, deduplicate, and *then* write the naming rules. Naming-by-committee at the start produces either paralysis (two hours of arguing about `Button` vs `Btn`) or premature standardisation (you ship a rule that breaks against a component you have not spotted yet).

## Acceptance criteria

The deliverable is complete when:

- A written inventory table exists with 15–40 components across `ui/` primitives and `app/` compositions.
- Each row has name, source, variants, used-in, and one-line description.
- A naming convention is written as a short paragraph, naming the component / variant / prop / sub-component rules and what is banned.
- The audit column flags at least 3 rows for DELETE, MERGE, SPLIT, or REVIEW, with a proposed resolution for each.
- The whole deliverable fits on roughly one page (or screen) of `DESIGN_SYSTEM.md`.
- A reader who has never seen the product can scan the table and understand what UI the product has.
- The audit flags are triaged into "do this week", "do next sprint", "defer until Series A" — a prioritisation call, not just a list.

## Stretch goals

- **Run the same audit against a public open-source product** (shadcn examples, cal.com, Dub.co, Plane, PostHog). Compare the inventory shape to your own; identify two components you are missing and two you have that they do not.
- **Produce the `components/` directory structure** matching the inventory: `components/ui/` populated with the shadcn-seeded primitives you don't yet have, `components/app/` populated with the product compositions. Do not implement them — just make the empty files with the correct names.
- **Produce the Figma cover page** (chapter 02 preview) with the inventory table transcribed. The Figma side and the code side now agree on what exists.
- **Interview the engineer who maintains the code** (or yourself, if that is you) about which components are "load-bearing" — the ones a change ripples through. The load-bearing list is the one where breaking changes are expensive; annotate the inventory with ★ or similar.
- **Write the first three decision-log entries** (chapter 07 preview) for the non-obvious decisions you made in this exercise — e.g., "merged ToolCard and MessageBubble because [reason]"; "kept Dialog as Radix + shadcn rather than custom because [reason]".
