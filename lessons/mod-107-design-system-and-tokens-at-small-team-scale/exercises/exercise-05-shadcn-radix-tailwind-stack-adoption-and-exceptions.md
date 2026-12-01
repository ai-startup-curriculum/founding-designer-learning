# exercise-05: shadcn + Radix + Tailwind Stack Adoption and Exceptions

**Estimated effort:** 2 hours

## Objective

Stand up the **shadcn + Radix + Tailwind stack** in your product's repo, wire it to the tokens from exercise 04, and ship the first 10 components from the exercise-01 inventory. Then, for one component the stack cannot cover cleanly (rich text editor, data grid, chart, native, drag-and-drop, or command palette), make the deviation decision explicitly and document it. The deliverable is a working `components/ui/` folder with 10 token-backed components plus a short `components/README.md` noting which deviations have been made and why.

## Prerequisites

- Exercise 04 complete (token pipeline working, Tailwind theme wired to CSS variables).
- Read [chapter 05 — shadcn + Radix + Tailwind Default Stack](../05-shadcn-radix-tailwind-default-stack.md).
- A Node.js + TypeScript + React app (Next.js 14+ or Vite + React). If you do not have one, [`npx create-next-app@latest`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) <!-- needs-research: confirm current Next.js create-next-app URL --> is a good starting point.
- Tailwind CSS installed and configured (exercise 04 covered this).

## Problem statement

The chapter-05 claim is that `shadcn + Radix + Tailwind` is the pragmatic founding-stage default, with a handful of planned exceptions. This exercise is the test of that claim against your actual product. You adopt the stack, ship the easy 90% of components as shadcn copies, and then explicitly handle the 10% where the stack is wrong — writing down the deviation so the next designer knows the pattern.

## Requirements

### Part 1 — initialise shadcn (~15 min)

In the repo:

```sh
pnpm dlx shadcn@latest init
```

Walk through the init wizard:

- **Style**: Default (or New York if you prefer tighter spacing).
- **Base color**: pick the brand neutral that matches your `neutral/*` ramp.
- **CSS variables**: Yes — this is the mode where shadcn uses CSS variables, which is what we want because the token pipeline already produces those.
- **tsconfig alias**: `@/*` (default; adjust if your repo uses something else).
- **Components directory**: `components/ui`.
- **Utilities directory**: `lib/utils`.
- **React Server Components**: Yes (if Next App Router); No (if Vite / SPA).

Confirm that `components/ui/` is created, `lib/utils.ts` holds the `cn()` helper, and `tailwind.config.ts` has the shadcn additions merged in.

**Important**: the shadcn init may overwrite parts of your `tailwind.config.ts`. Merge its colour variables with the ones you wired from exercise 04 — the shadcn convention uses CSS variables like `--primary` and `--background`, which you can either map onto your token names (via CSS variable aliasing: `--primary: var(--color-accent-default);` in `tokens.css`) or rename the shadcn references to match your tokens directly.

### Part 2 — add the first 10 components (~45 min)

Add the components from your exercise-01 inventory that are primitives:

```sh
pnpm dlx shadcn@latest add button input label select textarea \
                              checkbox radio-group switch \
                              dialog toast tabs badge alert
```

Each `add` drops a file into `components/ui/`. Open each file:

- Verify the imports resolve (`@/lib/utils`, `@radix-ui/react-*`).
- Verify the Tailwind classes reference your token-backed theme values (`bg-accent`, `text-fg-on-accent`, `ring-focus-ring`). If shadcn's defaults reference `--primary` and you have not aliased `--primary` to a token, either update the CSS aliasing or edit the component's class names.
- Run the app. Render each component in a scratch page (`app/design-system/page.tsx` or similar). Verify it looks correct in both light and dark modes.

Build a one-page "component catalog" at `app/design-system/page.tsx` that renders every primitive side-by-side: a Button in each variant, an Input with a Label, a Dialog that opens, a Toast that triggers, a Tabs set, a Badge in each variant, an Alert. This is the founding-stage equivalent of a Storybook.

### Part 3 — one `app/` composition (~20 min)

Pick one component from your exercise-01 `app/` list (MessageBubble, AgentToolCard, SettingsForm, etc.) and author it using the shadcn primitives.

Example: `components/app/MessageBubble.tsx`:

```tsx
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const bubbleVariants = cva(
  'rounded-lg px-4 py-3 text-sm max-w-prose',
  {
    variants: {
      variant: {
        user:      'bg-accent text-fg-on-accent self-end',
        assistant: 'bg-bg-secondary text-fg-primary self-start',
        system:    'bg-warning text-fg-primary italic self-center',
      },
    },
    defaultVariants: { variant: 'assistant' },
  }
);

export interface MessageBubbleProps
  extends React.HTMLAttributes<HTMLDivElement>,
    VariantProps<typeof bubbleVariants> {}

export function MessageBubble({ className, variant, ...props }: MessageBubbleProps) {
  return <div className={cn(bubbleVariants({ variant, className }))} {...props} />;
}
```

Render it in the component catalog. Verify dark mode works without any extra code.

### Part 4 — the deviation (~30 min)

Pick **one** component the stack cannot cover cleanly for your product. Choose from:

- **Rich text editor** — if your product has formatted-text input (e.g., a prompt composer with markdown or mentions).
- **Data table** — if your product has a sortable / filterable table beyond the shadcn `Table` wrapper.
- **Chart** — if your product has any data visualisation beyond simple progress bars.
- **Command palette** — if your product has a `⌘K` launcher.
- **Date / time picker** — if your product has date selection.
- **Drag-and-drop** — if your product has reorderable lists or kanban.
- **Native platform component** — if your product has an iOS or Android app.

For the chosen deviation:

1. **Pick the library.** Chapter 05 names the founding-stage defaults — Tiptap, TanStack Table, Recharts, cmdk, React Day Picker, dnd-kit, SF Symbols. Use the recommended default unless you have a specific reason.
2. **Install and integrate.** Add the library; wire it to your tokens (colour, spacing, radius) via its theming API or by applying Tailwind classes. Document any places where the library's theming does not align with your tokens.
3. **Build one real example.** Not a demo page; a real component in your product that uses the deviation. E.g., a `components/app/PromptEditor.tsx` using Tiptap with your type and colour tokens; a `components/app/ProjectsTable.tsx` using TanStack Table with shadcn-styled cells.
4. **Write the deviation note** in `components/README.md`: the specific component, the library chosen, why the stack couldn't cover it, any theming compromises made.

### Part 5 — `components/README.md` (~10 min)

Produce a short README at the top of `components/` with:

- **Stack**: shadcn/ui + Radix Primitives + Tailwind + tokens from `tokens/`.
- **Folders**: `ui/` (primitives, mostly shadcn-generated) and `app/` (product compositions).
- **Adding a component**: `pnpm dlx shadcn@latest add <name>`, then edit to match tokens.
- **Deviations** (list, one per planned exception):

```
- **Rich text editing** uses Tiptap in `components/app/PromptEditor.tsx`.
  Rationale: Radix has no editor primitive. Theming aligned to tokens
  via Tiptap's CSS classes.
- **Data tables** use TanStack Table in `components/app/ProjectsTable.tsx`
  with shadcn-styled cells. Rationale: shadcn's Table wrapper covers
  read-only; this surface needs sort / filter.
```

Keep the README short — one page. The point is to orient the next designer / engineer to what's in `components/` and why.

## Starter guidance

- **Let shadcn do its thing on the first pass.** The CLI's defaults are opinionated; use them as-is, then adjust per component as needed. Over-customising at init usually means you re-do the work after `add` runs.
- **If shadcn's colour conventions clash with yours**, alias at the CSS variable level rather than editing every generated component. In `tokens.css`:

  ```css
  :root {
    /* shadcn expects these; alias to your token names */
    --primary: var(--color-accent-default);
    --primary-foreground: var(--color-fg-on-accent);
    --background: var(--color-bg-primary);
    --foreground: var(--color-fg-primary);
    --muted: var(--color-bg-secondary);
    --muted-foreground: var(--color-fg-secondary);
    --border: var(--color-border-subtle);
    --ring: var(--color-focus-ring-default);
    --destructive: var(--color-danger-fg);
    --destructive-foreground: var(--color-fg-on-accent);
  }
  ```

  This makes the generated shadcn components work unchanged with your tokens.
- **The design-system catalog page is the fastest audit.** Looking at every primitive at once shows token inconsistencies that are invisible when looking at components one by one.
- **Deviations are not failures.** The chapter-05 argument is that `shadcn + Radix + Tailwind` is the default *because* it has clear exceptions. Writing the deviation note is engineering, not apology.
- **Resist authoring custom primitives.** If you find yourself writing a `Checkbox` from scratch because "shadcn's doesn't quite fit", stop. Figure out what specifically doesn't fit; either add a variant, adjust the token, or write down the actual requirement so you can argue it with the next designer. Writing custom primitives is a Series-A cost paid now.
- **Run the accessibility check.** Install [`eslint-plugin-jsx-a11y`](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) <!-- needs-research: confirm eslint-plugin-jsx-a11y GitHub URL --> and lint the component files. Install `axe-core` and run it against the catalog page. Both should pass cleanly on a shadcn-based stack; if they flag something, note it — it's one of the few real accessibility regressions you can catch at this stage.

## Acceptance criteria

The deliverable is complete when:

- `components/ui/` holds 10+ shadcn-generated primitives, each referencing your tokens (directly or via CSS aliasing).
- A `components/app/` folder holds at least one product-specific composition using the primitives.
- Both light and dark modes work on every primitive and composition (verify via `[data-theme="dark"]` toggle).
- A design-system catalog page at `/design-system` renders every primitive and composition in both themes.
- One deviation is implemented in `components/app/` using a non-stack library (Tiptap, TanStack Table, Recharts, cmdk, React Day Picker, dnd-kit, or similar), with the library styled to match your tokens.
- `components/README.md` documents the stack, folder structure, "how to add a component", and the current deviations with their rationale.
- `eslint-plugin-jsx-a11y` passes cleanly on the components folder; `axe-core` passes cleanly on the catalog page.
- The whole thing is behind a single PR titled "Adopt shadcn + Radix + Tailwind stack with [N] primitives and [deviation]".

## Stretch goals

- **Set up a lightweight Storybook or Ladle** that renders each primitive in a stories file. For founding stage this is optional; for teams that want shared documentation it is a day's work and saves many future back-and-forths.
- **Produce the Dev-Mode-friendly code snippets.** For each Figma component in the exercise-02 library, set Dev Mode's code preview to the real shadcn JSX (`<Button variant="destructive" size="sm">Delete</Button>`). This closes the Figma-to-code loop for the engineer.
- **Add a second deviation.** Pick a different kind of component from the deviation list and add it. Write up what changes about the pattern (what the library brings, what you still own).
- **Run the whole catalog page through Chrome DevTools's accessibility and vision-deficiency simulators** (protanopia, deuteranopia, tritanopia, blurred vision). Record any issues.
- **Write the first chapter-07 decision-log entry** for this exercise: "Chose shadcn + Radix + Tailwind over MUI / Chakra because code ownership beats library ergonomics at founding stage. Revisit at Series A if component count exceeds ~40."
