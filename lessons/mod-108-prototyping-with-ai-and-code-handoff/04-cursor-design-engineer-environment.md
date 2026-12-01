# Cursor as the Design-Engineer-Hybrid Environment

## Why this chapter

Chapters 02 and 03 covered the five prompt-to-prototype tools. This chapter is about the move past prototype — the moment the designer opens the real repo, writes a real component, and lands it on `main`.

The tool that enables that move in 2026 is [Cursor](https://cursor.com/) <!-- needs-research: confirm current Cursor URL --> (and the generation of AI-native IDEs behind it, including [Zed](https://zed.dev/) <!-- needs-research: confirm Zed URL -->, [Windsurf](https://codeium.com/windsurf) <!-- needs-research: confirm current Windsurf / Codeium URL -->, and the AI features in VS Code itself). Cursor is a code editor with a model inside it — Claude, GPT, or the user's choice — that understands the whole repo, can edit multiple files at once, and that lets a Founding Designer author real production code at a velocity that was not possible before.

The chapter is about **when** that is the right move, **how** to do it without becoming a mediocre engineer, and **how** to decide — per task — whether the designer ships the code or engineering owns it. The design-engineer-hybrid boundary is a *contract*, not a title; this chapter gives the contract's shape.

This chapter covers four things.

- **What Cursor is**, concretely, as a tool the designer can use without a CS degree.
- **The design-engineer-hybrid role and its risks** — role drift, craft dilution, bad-code debt.
- **The decision rules** — per-component, per-surface, per-session; when the designer owns the code and when engineering does.
- **A worked Cursor session** — the shape of a 90-minute component ship that ends with a merged PR.

The companion chapter on the quality-audit stance and role-drift signals is [chapter 07](07-ai-prototype-quality-audit-and-role-drift.md); this chapter is about the *mechanics* of designer-written code, not the *politics*.

## What Cursor is — the short version

Cursor is a fork of VS Code with three features that matter for the Founding Designer.

- **Whole-repo context.** The model reading your prompt has access to every file in the repo (subject to the ignore rules you configure). "Change the `Button` variant from `destructive` to `danger`" updates the component definition, every import, and every call site in one shot.
- **Multi-file edits with review.** The model proposes changes across many files; you review each change in a diff view before accepting. Nothing is written without your explicit accept.
- **Agent mode (variously named across releases).** For longer-running tasks, you can let Cursor work through a series of edits with its own planning loop, under supervision. Useful for "add a new primitive to `components/ui/`, wire it into the index, add a Storybook story, and update the inventory table in `DESIGN_SYSTEM.md`".

Cursor is **not**:

- **A fire-and-forget code generator.** The model is wrong often enough that every proposed edit needs review. "Accept all" is a bug factory.
- **A substitute for understanding.** If you accept a diff you cannot read, you have shipped code you cannot defend. See the anti-patterns section.
- **A replacement for git discipline.** Commit often, review your diffs, push to a branch, open a PR. The model's velocity is a reason to be *more* disciplined about version control, not less.

### The alternatives worth knowing

- **[Zed](https://zed.dev/)** — a fast, collaborative editor with AI features. Lighter than Cursor; good if the repo is small.
- **[Windsurf](https://codeium.com/windsurf)** <!-- needs-research: confirm current Windsurf URL --> — a direct Cursor competitor, backed by Codeium, with similar whole-repo features.
- **[Claude Code](https://www.anthropic.com/claude-code)** <!-- needs-research: confirm Claude Code URL --> — Anthropic's terminal-shaped coding agent that runs against a repo.
- **[GitHub Copilot in VS Code](https://github.com/features/copilot)** <!-- needs-research: confirm current Copilot URL --> — the incumbent; gaining agent-style features but historically more completion-focused.

The specific product changes; the shape of the work does not. A Founding Designer who learns Cursor deeply can switch to Windsurf or Zed in a weekend.

## The design-engineer-hybrid role — why this exists and what the risks are

### The pressure producing the role

In 2024 a "Founding Designer" shipped Figma and a spec, and engineering shipped the code. In 2026, that boundary has partly dissolved for three reasons.

- **AI-native IDEs have made coding accessible.** A designer who can read JSX can, with Cursor's help, write JSX that passes code review. The skill gap narrowed from "a year of study" to "a weekend of practice" for the specific 80% of tasks that constitute shipping a component.
- **Founders want shorter loops.** The round-trip from "the designer draws it" to "it's in the product" dropped from days to hours with Figma-to-code tools, and from hours to minutes when the designer skips the handoff entirely and commits directly.
- **The design-engineer title is proliferating.** Job posts at well-known AI startups increasingly list "Design Engineer" or "Design Engineer (Founding)" as the role, with an explicit expectation that the hire ships components to `main`. Some of these posts are essentially "Founding Designer with Cursor skills"; some are "Senior React engineer with a good eye".

See [chapter 07](07-ai-prototype-quality-audit-and-role-drift.md) for the role-drift analysis. The short version: the design-engineer label is both a real role and a trojan horse for "we don't want to hire a real designer, we want an engineer who can pick colours". A Founding Designer in 2026 has to be able to carry the design-engineer work when it is warranted and defend the design-mandate when it is not.

### The risks of becoming a design-engineer

Three specific ways this can go wrong.

- **Craft dilution.** The hours spent writing React are hours not spent on discovery, product strategy, design-system stewardship, and brand work. A designer who ships 40 hours of React a week has effectively stopped being a designer.
- **Mediocre code debt.** Designer-authored code is often correct-looking but off-pattern — awkward prop APIs, inconsistent naming, missing tests, unclear responsibility between hooks and components. One component: forgivable. Fifty components: a serious codebase-shape problem the first engineering hire will spend their first month cleaning up.
- **Role drift.** A Founding Designer who establishes themselves as "the person who ships components" may struggle to hire the first designer under them — the role shape in the company's head is "engineer who draws", not "designer who writes specs". The company's design maturity ceiling is capped at the Founding Designer's level.

The contract this chapter is about is precisely the mitigation: **designer-owned code is a scoped tool**, not an operating model. The scope has to be deliberate.

## The decision rules — when the designer ships the code

Four questions. Each one is a yes/no that moves the component toward designer-ships or engineering-ships.

### Question 1 — Is the component strictly presentational?

- **Yes → designer can ship.** A `Card`, a `Badge`, a `Button` variant, a visual tweak to an existing primitive, a new layout component. These are design decisions rendered as code.
- **No → engineering owns.** Anything that talks to the backend, manages real state across the app, handles authentication, calls AI inference, touches billing — these are not design-only components. The designer can prototype in v0 or Lovable, but the real component is engineering's.

### Question 2 — Is the surface in the design-system layer or the application layer?

- **`components/ui/` (primitives) → designer often ships.** The primitives *are* the design system; the designer is the right owner. (See [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/).)
- **`components/app/` (product-specific compositions) → mixed.** Simple compositions (an `EmptyState`, a `PageHeader`) the designer can ship. Composed product components that know real data shapes (a `ConversationList`, a `BillingUsageGraph`) are usually safer for engineering to own.
- **Routes, pages, server-side code → engineering owns.** Even if the designer writes the JSX, the page is engineering's.

### Question 3 — Is the change reversible?

- **Yes → designer can ship.** A new component file, a Tailwind class change, a new variant in an existing component. Revertable in one commit if the choice is wrong.
- **No → engineering owns.** A change to the prop API of a component with 30 call sites; a change to the token file that ripples across the whole app; a rename that breaks every import. These are *refactors*, and refactors are engineering's bread and butter — they know the tooling (codemods, `ts-morph`, etc.) and they are responsible for the migration if it fails.

The rule of thumb: the designer can ship anything that can be reverted in one commit. Everything else is engineering's.

### Question 4 — Does the designer have the next-24-hours capacity?

- **Yes → designer can ship.** If the designer has a quiet block, the cost of shipping is only the designer's time.
- **No → engineering ships, designer writes the spec.** If the designer is in the middle of a research cycle, a brand sprint, or a hiring loop, the right move is the handoff ([chapter 05](05-handoff-contract-dev-mode-and-done-done.md)), not the designer-ships path. The velocity win from designer-ships is only a win if it does not come out of the design time that was the thing the designer was hired for.

### The worked table

| Component | Q1 presentational | Q2 layer | Q3 reversible | Q4 capacity | Decision |
| --- | --- | --- | --- | --- | --- |
| New `Badge` variant | Yes | `ui/` | Yes | Yes | Designer ships |
| `EmptyState` composition | Yes | `app/` | Yes | Yes | Designer ships |
| `ConversationList` (fetches, paginates) | No | `app/` | Yes | — | Engineering ships; designer specs |
| `Button` prop-API rename | — | `ui/` | No (40 call sites) | — | Engineering ships (codemod) |
| New marketing hero | Yes | `app/` (marketing) | Yes | — | Designer ships |
| Billing checkout page | No | route | No | — | Engineering ships |
| Token value change (`accent`) | — | tokens | No (ripples everywhere) | — | Engineering ships (review impact first) |

A founding designer's week is usually two or three "designer ships" items and five or six "engineering ships" items. The split is healthy at that ratio; imbalanced in either direction is a flag.

## A worked Cursor session — 90 minutes to a merged PR

The scenario: the inventory from [mod-107 exercise 01](../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-01-component-inventory-and-naming.md) says the product needs an `EmptyState` composition in `components/app/`. The designer has chosen the layout in Figma Make; now it's time to ship the code.

### Minute 0–10 — set up

- Open the repo in Cursor. Pull latest from `main`. Create a branch: `feat/empty-state-component`.
- Open the designs (Figma Make output or a screenshot) in a side panel.
- Open the component inventory in `DESIGN_SYSTEM.md` — confirm the component name, variants, and intended usage.
- Open `components/app/PageHeader.tsx` or a sibling for pattern reference.

### Minute 10–30 — generate the first draft

- In Cursor's chat, paste the Figma screenshot and prompt:

  > Generate `components/app/EmptyState.tsx`. Props: `title: string`, `description?: string`, `icon?: ReactNode`, `cta?: { label: string; onClick: () => void }`, `variant?: 'default' | 'error'`. Layout matches the attached screenshot: icon centered, title below, description below (muted), CTA below (shadcn `Button`, `variant="default"` for default EmptyState, `variant="destructive"` for error).
  >
  > Follow the conventions in `components/app/PageHeader.tsx`: default export, `className` prop merged with `cn()`, `displayName` set, `cva()` for the variants.
  >
  > Use tokens from `tokens.css` via the Tailwind theme — do not use raw hex. Dark mode works via the `[data-theme="dark"]` toggle without any extra code.

- Cursor proposes a diff. Read every line. Check:
  - Does the prop API match the request?
  - Are the Tailwind classes using the token-backed theme values, not raw colours?
  - Does the component handle `variant="error"` correctly?
  - Is `cn()` imported from `@/lib/utils`?
  - Is the file formatted the way the rest of the repo is formatted?
- Accept the diff. Save the file.

### Minute 30–50 — render and iterate

- Render the component on a scratch page (the design-system catalog from [mod-107 exercise 05](../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-05-shadcn-radix-tailwind-stack-adoption-and-exceptions.md)):

  ```tsx
  <EmptyState
    title="No projects yet"
    description="Create your first project to get started."
    icon={<FolderPlus className="h-10 w-10 text-fg-secondary" />}
    cta={{ label: 'Create project', onClick: () => console.log('create') }}
  />
  ```

- Verify in the browser. Toggle dark mode. Verify. Click the CTA; confirm the onClick fires.
- Iterate on specifics — the icon colour is off, the CTA has too much top margin, the error variant looks too loud. Each iteration: a Cursor prompt, a small diff, read-and-accept, verify in the browser.

### Minute 50–70 — hardening

- **Keyboard and focus.** Tab to the CTA; confirm focus ring is visible and the correct colour. Enter / Space activates the CTA.
- **Screen reader.** Enable VoiceOver (macOS) or NVDA (Windows). Walk the component; the heading should announce as a heading, the description as prose, the CTA as a button.
- **Accessibility lint.** `pnpm lint` (eslint with `jsx-a11y`) should pass without warnings on the new file. `pnpm test` (if there are tests) should pass.
- **Visual check at widths.** Narrow the viewport to 360px. Does the layout survive? Does the icon remain centered? If it breaks, iterate.

### Minute 70–90 — commit, PR, and update the inventory

- Add `EmptyState` to the component inventory table in `DESIGN_SYSTEM.md`.
- Commit in a few named chunks: "feat(ui): add EmptyState component", "docs: inventory for EmptyState".
- Push the branch, open a PR with the following in the description:
  - A screenshot (light + dark).
  - A link to the Figma frame.
  - A list of the places this will replace existing ad-hoc `<div className="text-center ...">` blocks in the current codebase.
  - A ✓ for "keyboard-tested" and "screen-reader-tested".
  - A note on any decisions worth flagging to engineering ("I kept the CTA label as a prop rather than slotting a `<Button>`; we can revisit if we need two CTAs").
- Request review from the engineer who owns the UI layer. Expect the review to catch one or two things; fix them.

**Total time:** 90 minutes from branch-cut to PR-open. Previous-era equivalent: a Figma spec that takes an hour to write plus a 4-hour engineering ticket. The compression is real.

## The anti-patterns

### "Accept all" on big diffs

The temptation at Cursor's velocity is to let the model propose a 500-line change and click "accept all". Three ways this goes wrong.

- **Silent bugs.** The model will confidently write code that runs but does the wrong thing. "Accept all" ships them.
- **Pattern erosion.** Over weeks, the model will drift the code style away from the repo's conventions in ways you did not notice.
- **Loss of understanding.** When the bug report comes, you will not know what the code does because you did not read it.

The discipline: **read every diff**. Treat the model like a very fast junior engineer whose work you have to approve. Prefer many small diffs you review end-to-end over one big diff you skim.

### Prompting without the pattern reference

A prompt like "write me an EmptyState component" produces one shape. A prompt that references an existing sibling — "write me an EmptyState component following the pattern in `PageHeader.tsx`" — produces a shape consistent with the codebase.

The habit: **always point the model at the existing pattern you want followed**. It is a token-cheap way to keep the codebase stylistically coherent.

### Writing production features, not components

The designer-ships-code lane is for components, design-system changes, and visual polish. The moment the task is "implement the billing integration", "wire up the agent-run endpoint", "fix the authentication redirect loop", the designer is out of lane. Doing these things in Cursor is tempting (the model will cheerfully write them) and expensive (engineering has to clean them up).

The discipline: **re-run the four decision questions whenever a task gets bigger than you expected.** A task that started as "polish the sidebar" and turned into "add a resize handle that persists to user preferences" has crossed the line; stop and hand off.

### Skipping the acceptance review

Designer-authored code still goes through code review. The temptation is "I'm the designer *and* the reviewer, so I'll merge it". That is false. The review is partly about code quality (engineering's eye) and partly about design-system coherence (the designer's eye), and you cannot be both reviewers at once.

[Chapter 05](05-handoff-contract-dev-mode-and-done-done.md) treats the acceptance review in depth. The short version at this chapter: **designer-shipped code still gets reviewed by an engineer**, with the same bar as engineering-shipped code.

### Letting the model pick the design

A specific trap: prompting Cursor with "add a sidebar" without a design decision in advance. The model picks a layout; you accept it; now the sidebar is a model-picked layout and you have delegated the design to the IDE.

The fix: **the design decision is made by the designer, before the Cursor session**. Open Figma or sketch on paper; decide the layout; *then* describe that layout to Cursor. The IDE's job is to turn the decided design into code, not to decide the design.

## The design-engineer-hybrid contract — written down

In the first week of the engagement, write the contract into `DESIGN_SYSTEM.md` or a sibling file. A short, concrete version:

```markdown
## Design-engineer-hybrid contract

The Founding Designer (currently <name>) ships code directly for:

- New primitives in `components/ui/` (shadcn-seeded).
- New product-specific compositions in `components/app/` that are
  presentational only.
- Visual polish, Tailwind class changes, token value refinements.
- Marketing-site changes in the Framer project.

Engineering (currently <names>) ships code for:

- Anything that talks to the backend.
- Anything that manages non-trivial state.
- Any change that requires a migration (prop API rename, token key
  rename, etc.).
- Routes, pages, server-side code.

All designer-authored PRs are reviewed by an engineer before merge.
All engineering-authored PRs that touch `components/ui/` or
`components/app/` are reviewed by the designer before merge.

Revisit this contract at the Series A design hire.
```

The contract is one page. It is in the repo. New engineering hires read it on day one. It is the mechanism that keeps the designer-as-engineer lane bounded and the engineering-as-designer lane bounded, by name.

## What NOT to carry at this chapter's altitude

- **Dev Mode, spec docs, acceptance review** — chapter 05.
- **Plugins, Figma widgets, Vercel AI SDK UI reference** — chapter 06.
- **Mollick co-intelligence, prototype-quality audit, role drift** — chapter 07.
- **Deep React / TypeScript craft** — out of scope; the designer here is a competent-with-help author, not a staff engineer.

## Summary

- **Cursor is the Founding Designer's IDE** when the designer is shipping code. Whole-repo context, multi-file diffs with review, model-agnostic. Zed, Windsurf, Claude Code, and Copilot are reasonable substitutes.
- **Four decision questions pick designer-ships vs engineering-ships** per task: is it presentational, is it in the DS layer, is it reversible, does the designer have capacity.
- **A 90-minute Cursor session** ships a component from branch-cut to PR-open — generate, iterate, harden, commit, PR. Faster than the old Figma-spec-plus-ticket loop.
- **The anti-patterns are specific.** "Accept all" is a bug factory. Prompting without a pattern reference drifts the codebase. Writing production features is out of lane. Skipping the acceptance review is tempting and wrong. Letting the model pick the design is the fastest way to delegate the job.
- **Write the contract.** A one-page design-engineer-hybrid contract in `DESIGN_SYSTEM.md` names the lanes so the role does not drift.
- **The split is bounded, not permanent.** The designer carries this at founding stage; by Series A there is usually a real design engineer or frontend engineer, and the contract is renegotiated.

Chapter 05 picks up the counterweight to this one — **the design-to-engineering handoff contract** — for every task where engineering is shipping the code and the designer is specifying it: Figma Dev Mode, component tokens, spec docs, acceptance review, accessibility checklist, 'done-done' definition.
