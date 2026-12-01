# shadcn + Radix + Tailwind — The Pragmatic Default Stack

## Why this chapter

The three previous chapters established the brief, the Figma library, the token file, and the pipeline. This chapter is about the code primitives: **the specific component library the Founding Designer should reach for by default, how it composes, and when to deviate.**

The answer, at time of writing (late 2026), is well-converged for TypeScript / React web applications:

- **[Tailwind CSS](https://tailwindcss.com/)** for styling.
- **[Radix Primitives](https://www.radix-ui.com/primitives)** for the unstyled, accessible, state-correct component behaviours (dialog, popover, dropdown, select, tooltip, tabs, menu, slider, switch, toast, etc.).
- **[shadcn/ui](https://ui.shadcn.com/)** as the code-sharing convention on top of Radix and Tailwind — a set of copy-paste component files, not an npm dependency, that assemble Radix + Tailwind into opinionated defaults the Founding Designer then owns and edits.

The shape of the stack is deliberate. Radix handles the behaviour, Tailwind handles the styling, shadcn provides the opinionated starting point, and **the code lives in your repo**, not in a vendor package. That last property is what makes the stack appropriate at founding stage — the designer can edit the Button component directly, without a PR to an upstream library, and without a dependency-upgrade risk.

This chapter covers four things.

- **Why this stack.** The alternatives (Material UI, Chakra, Headless UI, Ant, custom-from-scratch) and the specific trade-offs that push the Founding Designer toward shadcn / Radix / Tailwind.
- **How the three compose.** The division of responsibility between Radix behaviour, Tailwind styling, and shadcn opinion; the shape of a shadcn component file.
- **Adoption at founding stage.** How to bring the stack into an empty repo, wire it to the tokens from chapter 04, and build the first ten components without accumulating future tech debt.
- **When to deviate.** The specific cases where a component should *not* be shadcn / Radix / Tailwind — rich text editing, data grids, charts, 3D, iOS / Android native, bespoke canvas interactions — and what to reach for instead.

## Why this stack — the trade-off map

Several component libraries can plausibly be the founding-stage default. Two axes matter:

- **Behaviour vs. styling separation.** Can you change the look without fighting the library?
- **Code ownership vs. dependency.** Does the component code live in your repo (editable, grep-able, versionable with the product) or in an npm package (upgradable, but a version pin away from drift)?

The common options, scored against those axes:

| Library | Behaviour / styling | Code ownership |
| --- | --- | --- |
| **[Material UI (MUI)](https://mui.com/)** <!-- needs-research: confirm current MUI URL --> | Behaviour and styling fused; theming overlay is deep but hard to escape. | npm dependency. |
| **[Chakra UI](https://chakra-ui.com/)** <!-- needs-research: confirm current Chakra URL --> | Opinionated styling; good primitives but theme system is its own abstraction. | npm dependency. |
| **[Ant Design](https://ant.design/)** <!-- needs-research: confirm current Ant Design URL --> | Highly opinionated enterprise styling. | npm dependency. |
| **[Mantine](https://mantine.dev/)** <!-- needs-research: confirm current Mantine URL --> | Behaviour + CSS-in-JS styling; theming is reasonable. | npm dependency. |
| **[Headless UI](https://headlessui.com/)** <!-- needs-research: confirm current Headless UI URL --> | Unstyled behaviour; pairs with Tailwind. | npm dependency. |
| **[Radix Primitives](https://www.radix-ui.com/primitives)** | Unstyled behaviour; style with anything. | npm dependency. |
| **shadcn/ui** | Opinionated Tailwind styles on Radix behaviour. | **Copy-paste; code lives in your repo.** |
| **Hand-built** | Full control. | Full ownership; full cost. |

The founding-stage pick is **shadcn on Radix with Tailwind** because it is the only option that gives:

- **Fully accessible, state-correct component behaviours out of the box** (Radix has done the WAI-ARIA work).
- **Styling that reads as your product, not a library's product** (Tailwind utility classes against your tokens; no CSS-in-JS runtime).
- **Component code you can edit directly** (shadcn copy-paste; no upstream dependency).
- **No lock-in** — the moment a component needs to diverge significantly, you have the full code in-repo and you edit it. There is no "fight the library" step.

The headline reason: **a component library at founding stage is a liability the day its opinion disagrees with yours.** shadcn makes that liability tractable by making the component yours from day one.

### When the stack is wrong

Two founding-stage scenarios where this stack is not the right pick.

- **Deeply enterprise-shaped product.** If the product's aesthetic is intentionally a vertical-SaaS enterprise look (Jira-shaped, Salesforce-shaped), [Ant Design](https://ant.design/) or [Blueprint](https://blueprintjs.com/) <!-- needs-research: confirm current Blueprint URL --> may actually save you time by giving you the look you want in a single library. The cost is lock-in; the win is time.
- **React Native or native-first.** If the primary surface is iOS or Android native, shadcn is irrelevant. [React Native Paper](https://callstack.github.io/react-native-paper/) <!-- needs-research: confirm current RN Paper URL -->, [Tamagui](https://tamagui.dev/), or platform-native components (SwiftUI for iOS, Jetpack Compose for Android) are the right picks, and the token system from chapter 04 is consumed via the Swift / XML outputs instead of CSS.

Everything in this chapter below assumes the web / React / TypeScript default.

## How the three compose — the division of responsibility

The stack has three layers, each with a different job.

### Radix — the behaviour layer

[Radix Primitives](https://www.radix-ui.com/primitives) is a collection of unstyled React components that handle the state and ARIA concerns of common interface patterns. The library covers roughly:

- **Overlays:** Dialog, AlertDialog, Popover, DropdownMenu, ContextMenu, HoverCard, Tooltip.
- **Form:** Select, Checkbox, RadioGroup, Switch, Slider, Toggle, ToggleGroup, Label.
- **Layout and navigation:** Tabs, Accordion, Collapsible, NavigationMenu, Separator, ScrollArea, AspectRatio.
- **Feedback:** Toast, Progress.
- **Utility:** VisuallyHidden, Portal, Slot, Presence (motion-aware mount / unmount).

What Radix handles that you do not want to re-implement:

- **Keyboard handling.** Every component has the right keyboard interactions (arrow keys in a menu, `Escape` closes a dialog, `Tab` moves focus correctly).
- **Focus management.** Dialog traps focus. Popover returns focus to its trigger on close. Menu moves focus with arrow keys. All correct by default.
- **ARIA roles and relationships.** `role`, `aria-labelledby`, `aria-describedby`, `aria-expanded`, `aria-selected` — all set correctly. The accessibility tree reads the way a screen reader expects.
- **Portal rendering.** Overlays render into a DOM portal at the end of `<body>` to avoid z-index and clipping problems.
- **Controlled / uncontrolled patterns.** Every component works both ways.

What Radix does NOT do:

- **It does not style.** Every Radix primitive renders unstyled or minimally-styled DOM. Giving it a visual identity is your job (via Tailwind, in this stack).
- **It does not compose above primitives.** `Dialog` + `Button` composition is up to you; Radix provides the pieces.
- **It is not every component.** Table, Form, DataGrid, Chart, Calendar — these are out of scope. Use other libraries for those (see "when to deviate" below).

### Tailwind — the styling layer

[Tailwind CSS](https://tailwindcss.com/) is a utility-first CSS framework. Each utility class corresponds to one CSS declaration (`.p-4` = `padding: 1rem`; `.bg-neutral-900` = `background-color: #18181B`). The design system's tokens from chapter 03/04 are exposed as the Tailwind theme values, so `className="bg-bg-primary text-fg-primary rounded-md px-4 py-2"` resolves to a correctly-token-driven set of styles.

Two things Tailwind buys at founding stage:

- **The styling lives next to the markup.** No separate `.module.css` file to hunt down; no CSS-in-JS runtime cost. The component's visual identity is readable on the component's own file.
- **The Tailwind theme is the contract with tokens.** Only token-backed values are legal (no magic numbers); if a value is not in the theme, Tailwind rejects it or requires the explicit `arbitrary` syntax (which is a design-review flag).

Three Tailwind-specific conventions worth adopting at founding stage:

- **Use [`clsx`](https://www.npmjs.com/package/clsx) or [`cn`](https://ui.shadcn.com/docs/installation) (shadcn's helper that combines `clsx` with [`tailwind-merge`](https://www.npmjs.com/package/tailwind-merge))** <!-- needs-research: confirm clsx / tailwind-merge current package URLs --> for conditional class composition. `cn('base classes', isActive && 'active classes', className)` handles the merge-last-wins semantics tailwind-merge enforces.
- **Set `darkMode: 'class'`** (or `'selector'` in newer versions) in `tailwind.config.ts` so dark mode is controlled by a `[data-theme="dark"]` attribute, matching the token output from chapter 04.
- **Discourage arbitrary values (`[16.5px]`)** in code review. An arbitrary value is a token the product does not have; the right move is to add it to the token file or pick an existing token, not to inline the magic number.

### shadcn — the opinion layer

[shadcn/ui](https://ui.shadcn.com/) is not a library in the traditional sense — it is **a convention and a set of component files you copy into your repo**. The shadcn CLI (`npx shadcn@latest add button`) drops a `components/ui/button.tsx` file into your codebase. The file uses Radix primitives, Tailwind utility classes against the configured theme, and `cn()` for class composition. After the file lands, it is **yours**. You edit it directly.

A typical shadcn component looks like:

```tsx
// components/ui/button.tsx
import * as React from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-focus-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default:     'bg-accent text-fg-on-accent hover:bg-accent-hover',
        destructive: 'bg-danger text-fg-on-accent hover:bg-danger-hover',
        outline:     'border border-border-strong bg-transparent hover:bg-bg-secondary',
        ghost:       'bg-transparent hover:bg-bg-secondary',
        link:        'bg-transparent text-accent underline-offset-4 hover:underline',
      },
      size: {
        sm:      'h-8 px-3 text-xs',
        default: 'h-10 px-4',
        lg:      'h-12 px-6 text-base',
        icon:    'h-10 w-10',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
);

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
        ref={ref}
        className={cn(buttonVariants({ variant, size, className }))}
        {...props}
      />
    );
  }
);
Button.displayName = 'Button';
```

Three things to notice about the file:

- **It uses [`class-variance-authority`](https://cva.style/docs) (CVA)** to define the variant → classes mapping. The `cva()` helper produces a function that takes variant props and returns the right class string. This is the standard shadcn pattern and worth adopting for every variant-bearing component.
- **The classes reference token-backed Tailwind theme entries** (`bg-accent`, `text-fg-on-accent`, `ring-focus-ring`). When the token value changes in `tokens/semantic.light.tokens.json`, the Button re-renders with the new colour; no component change needed.
- **`asChild` + Radix `Slot`** lets a consumer polymorph the Button to a different element (common pattern: `<Button asChild><Link href="/foo">Go</Link></Button>` renders a link styled as a button). This is a Radix pattern worth learning.

The Dialog component looks similar — it composes `@radix-ui/react-dialog` primitives, wraps them in styled divs with Tailwind classes, exports `Dialog`, `DialogTrigger`, `DialogContent`, `DialogHeader`, `DialogFooter`, `DialogTitle`, `DialogDescription`. The file is 60–100 lines; the entire thing is readable in ten minutes. **That is the point.**

### How the three work together — one call site

```tsx
// Somewhere in the product
<Dialog>
  <DialogTrigger asChild>
    <Button variant="destructive">Delete project</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Delete project?</DialogTitle>
      <DialogDescription>This action cannot be undone.</DialogDescription>
    </DialogHeader>
    <DialogFooter>
      <DialogClose asChild>
        <Button variant="ghost">Cancel</Button>
      </DialogClose>
      <Button variant="destructive" onClick={handleDelete}>Delete</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

Behind this JSX:

- **Radix** is managing the dialog's open/close state, trapping focus inside when open, restoring focus to the trigger on close, closing on `Escape`, rendering into a portal, setting the right ARIA roles.
- **Tailwind + tokens** are styling every element; the Dialog's surface is `bg-bg-elevated` with `shadow-md`, the title is `text-fg-primary` with `text-lg font-semibold`, the destructive button is `bg-danger`. Dark mode flips every colour via `[data-theme="dark"]` without any component change.
- **shadcn's code in your repo** is composing the whole thing — the Dialog file in `components/ui/dialog.tsx` wraps Radix primitives into the `DialogHeader` / `DialogFooter` sub-components that are slot-based rather than prop-drilled.

The whole stack cost at the call site: a handful of imports and a readable JSX tree. The total LOC in `components/ui/` for the ten or so components a founding-stage product needs: usually under 2000 lines. All of it yours.

## Adoption at founding stage — the first week

Concrete sequence for standing up the stack in an empty Next.js (or Vite) + TypeScript project:

1. **Install the stack.** `pnpm add tailwindcss postcss autoprefixer`, `pnpm dlx tailwindcss init -p`, then `pnpm dlx shadcn@latest init`. shadcn's init walks through the config: Tailwind set-up, `tsconfig` path alias (`@/*`), the `cn()` helper, the directory for `components/ui`. Accept the defaults; override only if a token-structure conflict needs it.
2. **Wire the Tailwind theme to the tokens.** The chapter-04 pipeline produced `src/styles/tokens.css` and (Pattern A) a Tailwind theme that references the CSS variables. Confirm the `content` glob in `tailwind.config.ts` covers your component paths.
3. **Import `tokens.css` once** in the app's root CSS (Next: `app/globals.css`; Vite: `src/index.css`) so the custom properties are set on `:root`.
4. **Add the first five components:** `pnpm dlx shadcn@latest add button input label dialog toast`. These are the universal primitives; everything else is downstream.
5. **Verify the dark-mode toggle.** A `[data-theme="dark"]` attribute on `<html>` should flip every colour. Build a quick toggle component that writes the attribute and persists to `localStorage`.
6. **Commit the whole thing** in one PR titled "Add design-system stack (shadcn + Radix + Tailwind + tokens)". Thirty minutes of work for someone who has done it before, three hours for someone doing it first.

Then, as components are needed, add them one at a time with `shadcn add`. The CLI will refuse to overwrite a file that has been edited (which is correct — once you own the file, the generator does not get to touch it); treat the `shadcn add` step as a seed, then edit the file to match the product's needs.

### The `components/ui/` vs `components/app/` split

The split from chapter 01 maps directly to the stack:

- **`components/ui/`** holds the shadcn-seeded primitives (`button.tsx`, `dialog.tsx`, `input.tsx`, `select.tsx`, `tabs.tsx`, `toast.tsx`, etc.). These are the ~15–25 files that are mostly shadcn-shaped, with your token classes.
- **`components/app/`** holds the product-specific compositions (`MessageBubble.tsx`, `AgentToolCard.tsx`, `DashboardHeader.tsx`, `SettingsForm.tsx`). These reference `components/ui/` primitives but are not themselves general-purpose.

Keep the two folders separate. A UI primitive can be used by any feature; an app component belongs to one feature. Mixing them erodes the primitive layer over time.

### The accessibility floor the stack gives you

A founding-stage system shipping shadcn + Radix inherits the following accessibility baseline, at zero additional cost:

- **Focus-visible rings** on every interactive element, visible against both light and dark mode (if the `focus-ring` token is set correctly — see mod-106 chapter 04).
- **Keyboard interaction** on every Radix-backed component — menus navigate with arrows, dialogs trap focus, `Escape` closes overlays.
- **ARIA roles** correctly set on every Radix component.
- **Reduced-motion support** — Radix's `Presence` primitive respects `prefers-reduced-motion` and the Tailwind `motion-reduce:` modifier lets you bypass animations when the user asks.

That is not a complete accessibility story — contrast, screen-reader labelling, form-error semantics, and much more are still your job — but it is a meaningful head start. [`mod-109`](../mod-109-accessibility-and-inclusive-design/) picks up the rest.

## When to deviate — the specific exceptions

Four categories of surface where shadcn / Radix / Tailwind is not the right pick, and what to reach for instead.

### Rich text editing

Textareas and simple inputs are fine with shadcn. The moment the product needs **formatted editing** — bold, italic, headings, links, slash commands, mentions, image embeds — Radix has no answer and shadcn has no equivalent. Reach for:

- **[Tiptap](https://tiptap.dev/)** <!-- needs-research: confirm current Tiptap URL --> — the modal choice for structured editing on top of ProseMirror. Headless, extensible, Tailwind-styleable.
- **[Lexical](https://lexical.dev/)** <!-- needs-research: confirm current Lexical URL --> (Meta) — a performance-focused alternative; good for very large documents or heavy custom extension needs.
- **[Plate](https://platejs.org/)** <!-- needs-research: confirm current Plate URL --> — a Slate-based React toolkit with many pre-built plugins; good for a shortcut when you need a lot of editor features fast.

The editor is its own component world; it does not fit the Radix primitive shape. Treat it as a planned exception: one dedicated `components/editor/` folder, one of the three libraries above, Tailwind for styling the chrome around it.

### Data tables and grids

Sortable, filterable, resizable, virtualised data tables are not in the Radix catalogue. A simple read-only table is fine with shadcn's `Table` wrapper around plain HTML `<table>`; anything beyond that reaches for:

- **[TanStack Table](https://tanstack.com/table)** <!-- needs-research: confirm current TanStack Table URL --> — headless table logic (sorting, filtering, pagination, grouping). You own the markup and styling; pair with Tailwind. The right default at founding stage.
- **[AG Grid](https://www.ag-grid.com/)** <!-- needs-research: confirm current AG Grid URL --> — a mature commercial data-grid library with virtualisation, pivoting, enterprise features. The right pick if the product's core UX is a spreadsheet-like grid.
- **[Material React Table](https://www.material-react-table.com/)** <!-- needs-research: confirm current Material React Table URL --> — if the product has already committed to Material, this is the shortest path.

For a founding-stage product that needs a sortable table but not a spreadsheet, TanStack Table + a shadcn-styled `Table` is the pragmatic default.

### Charts and data visualisation

Radix does not do charts. Four options, roughly in order of founding-stage fit:

- **[Recharts](https://recharts.org/)** <!-- needs-research: confirm current Recharts URL --> — simple React charting with sensible defaults; styleable via the `theme` prop and your tokens.
- **[Nivo](https://nivo.rocks/)** <!-- needs-research: confirm current Nivo URL --> — richer set of chart types on D3; more opinionated styling.
- **[Visx](https://airbnb.io/visx/)** <!-- needs-research: confirm current Visx URL --> — Airbnb's set of low-level primitives on top of D3. Full control; more code to write.
- **[D3](https://d3js.org/)** directly — maximum control; also maximum cost. Reach for when the visualisation is central to the product's value.

Recharts is the founding-stage default unless the product's charting needs are either trivial (use shadcn + a small SVG) or central (invest in Visx / D3).

### iOS / Android native

If the product has native apps, the whole web-stack assumption breaks. Design tokens still flow through (chapter 04 covered the native outputs); components are platform-specific.

- **iOS:** use **SwiftUI** with a design-system-matching color-asset catalog generated from the Style Dictionary iOS output. UIKit for anything SwiftUI doesn't cover yet.
- **Android:** use **Jetpack Compose** with Material 3 as the base library, overridden with your token palette. XML / View-based UI is legacy on modern Android projects.
- **Cross-platform React Native:** [Tamagui](https://tamagui.dev/) is the token-system-adjacent choice; it has its own token syntax that can be bridged to DTCG via Style Dictionary with some glue.

Native is enough of a separate discipline that a founding-stage team with both web and native usually has distinct designers for each, or at minimum a distinct token-consumption path for each.

### Everything else

- **Form validation and state management** — Radix's form components handle presentation; validation is a separate concern. [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) is the modal pair for TypeScript React, and shadcn provides a `Form` wrapper that integrates them.
- **Date and time inputs** — Radix has no date picker. [React Day Picker](https://daypicker.dev/) <!-- needs-research: confirm current React Day Picker URL --> is the lightweight founding-stage default; shadcn's own "Date Picker" is built on it.
- **Drag and drop** — [dnd-kit](https://dndkit.com/) <!-- needs-research: confirm current dnd-kit URL --> is the modern founding-stage default. Radix has no primitive here.
- **Command palette** — [cmdk](https://cmdk.paco.me/) <!-- needs-research: confirm current cmdk URL --> is paco's library; shadcn's `Command` component wraps it and is the right default for a `⌘K`-style launcher.

Each exception is its own small `components/<name>/` folder or a thin wrapper in `components/ui/`. The pattern stays the same — token-driven, Tailwind-styled, your code.

## What NOT to carry at this chapter's altitude

- **Public-DS compare-points** (Polaris, Atlassian, GitLab Pajamas, Lightning, GOV.UK, M3, HIG) — chapter 06.
- **Scope-defence and the Series-A handoff** — chapter 07.
- **Deep accessibility treatment** — [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- **Prototyping in code, Storybook, visual regression** — [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/).
- **Marketing-site design-system variants** — [`mod-111`](../mod-111-marketing-site-and-content-design/).

## Summary

- **Default stack: shadcn/ui + Radix Primitives + Tailwind CSS.** Radix handles behaviour and accessibility, Tailwind handles styling against tokens, shadcn provides copy-paste component files that live in *your* repo.
- **Three layers, three jobs.** Radix = state, keyboard, ARIA, portal, focus. Tailwind = utility classes against tokens. shadcn = the opinionated composition seeded by a CLI and then owned by you.
- **The `cva()` + `cn()` pattern** is the convention for variant-bearing components. Variants reference role-based tokens (`bg-accent`, `text-fg-on-accent`), not primitives (`bg-brand-600`).
- **Keep `components/ui/` (primitives) and `components/app/` (product-specific compositions) separate.** Primitives are shadcn-shaped; app components compose primitives.
- **Deviate for a handful of specific surfaces** — rich text editing (Tiptap / Lexical / Plate), data grids (TanStack Table / AG Grid), charts (Recharts / Nivo / Visx / D3), native (SwiftUI / Jetpack Compose / Tamagui), forms (React Hook Form + Zod), date pickers (React Day Picker), drag-and-drop (dnd-kit), command palette (cmdk). Each is a planned exception, not a wholesale rejection of the stack.
- **The whole `components/ui/` folder at founding stage is usually under 2000 lines of code.** All of it readable, editable, grep-able, in your repo. The founding-stage trade-off is: own the component code; keep the system small; defer library-vs-library arguments.

Chapter 06 picks up the compare-points: **the mature public design systems worth studying** — Polaris, Atlassian, Pajamas, Lightning, GOV.UK, Material 3, Apple HIG — and what to borrow, what to leave alone, at founding-stage altitude.
