# Figma Make and Vercel v0 — The Two Tools That Live Closest to Your Design File

## Why this chapter

[Chapter 01](01-the-ai-prototype-portfolio.md) sorted five AI prototyping tools into a portfolio and gave the decision rules. This chapter goes deep on the two tools that live **closest to the design file**: Figma Make (generative UI *inside* the Figma canvas) and Vercel v0 (prompt-to-React with shadcn/Radix/Tailwind JSX output). These are the two a Founding Designer reaches for daily — Figma Make for "what could this screen look like" within Figma, v0 for "what does this component look like as real code".

Why pair them in one chapter: they are the two tools where the Founding Designer's existing craft — layout, typography, token discipline, component thinking — most directly produces better output. The two prompting habits are sibling habits. Mastering one makes the other land cleaner on the first try.

This chapter covers four things.

- **Figma Make — what it is, when it shines, how to prompt it, where it fails.**
- **Vercel v0 — same four questions.**
- **The Figma-Make-then-v0 workflow** — the common pattern of exploring layouts in Figma Make, then turning the winner into real code via v0.
- **The anti-patterns to avoid for both tools**, including the "plausible but wrong" output that is the single biggest failure mode of AI prototyping.

## Figma Make — generative UI inside Figma

### What it is

[Figma Make](https://help.figma.com/hc/en-us/articles/23955406528279-Guide-to-Figma-Make) <!-- needs-research: confirm current Figma Make guide URL and that this is still the canonical Help Center article --> is Figma's generative-UI feature. Prompt-in, Figma-frames-out — the output is a real Figma frame with autolayout, variables, and often component instances already wired in. It sits in the Figma menu alongside the plugins you already use, and the output lands as an editable frame in the current file.

Three properties make it different from the AI-plugin generation of Figma assistance (Diagram, AutoFlow, Magician, which are useful in their own ways but produce outputs that read as "AI frames" instead of hand-authored ones):

- **Autolayout-aware.** The generated frames use Figma's autolayout correctly — spacing, resizing, flex direction. Resizing the frame reflows the content.
- **Variable-aware.** If your Figma library has variables set up (see [mod-107 chapter 02](../mod-107-design-system-and-tokens-at-small-team-scale/02-figma-variables-and-component-hygiene.md)), Figma Make can bind generated frames to your variables for colour, spacing, and typography.
- **Component-aware.** Figma Make can use components from your published libraries — a generated form will use your `TextField`, a generated dialog will use your `Button`, if the library is enabled on the file.

This last property is what makes Figma Make different from earlier generative-UI tools: **the output speaks your design system's dialect**, not a generic one.

### When it shines — the first thirty minutes of a new feature

The sweet spot is the moment when the question is "what could this look like" and the current answer is "I don't know yet, I need to see three directions". Four concrete usage patterns.

- **Layout exploration.** Prompt for "a dashboard header with a search bar, a notifications button, and a user menu" and get five frames back, each a different arrangement. Pick the closest one, refine from there.
- **Component variants under constraint.** Prompt for "a card component with an icon, a title, a short description, and a small action button, used for listing projects in a workspace" and get a handful of valid arrangements. Reduces the variant-matrix exploration time from hours to minutes.
- **Empty state generation.** Prompt for "the empty state for a workspace that has no projects yet" and get back the illustration-copy-CTA shape with reasonable microcopy. Empty states are famously under-designed; Figma Make raises the floor fast.
- **Repeating-item sketches.** A chat-history list with 10 message bubbles, each with different sender names and timestamps and avatars; a notifications list with 15 entries. Hand-filling these is tedious; Figma Make populates them in seconds.

### When it fails

- **Interaction depth.** Figma Make produces frames, not interactions. A clickable prototype still requires wiring hotspots by hand or moving to Figma's interactive-component feature.
- **Novel visual language.** If your product's visual language is deliberately unusual — a brutalist marketing site, an editorial-journalism layout, a custom spatial canvas — Figma Make's trained-on-the-internet aesthetic flattens it back toward generic SaaS. The tool is a strong median; it is not a strong outlier.
- **Multi-screen coherence.** Figma Make generates frames independently. Asking for "a signup, onboarding, and dashboard" in one prompt produces three plausible frames with no shared visual grammar across them. Use it for one screen or one component at a time.
- **Brand voice.** The copy Figma Make writes is adequate — "Welcome to your workspace" — and is almost never the copy you ship. Treat the generated copy as a placeholder; the content-design work is yours ([mod-111](../mod-111-marketing-site-and-content-design/)).

### Prompting Figma Make — the four-part prompt

A prompt that lands on the first try has four parts, in order.

1. **Component or screen type.** "A dashboard header", "a signup form", "a pricing table".
2. **The contents.** "with a search bar, a notifications bell, a user avatar menu, and a 'new project' button on the right".
3. **The constraints.** "using our existing tokens; dark mode; 1280px wide; the search bar is the dominant element."
4. **The audience or role.** "for an internal admin dashboard product for small SaaS teams; serious, utilitarian, dense."

Example:

> Generate a pricing page for a seed-stage AI developer tool, using our Figma library tokens for colour and type. Three tiers (Free, Pro, Team), each tier a card. The Pro card has a "Most popular" badge. Below the tier cards is a feature-comparison table with rows for the top 6 features and columns per tier, using check marks or em-dashes. Include an FAQ section with four questions below the table. Dark mode. 1440px wide, mobile layout is secondary.

The prompt is explicit about every design decision Figma Make would otherwise have to guess at. Expect a usable frame on the first try; expect the second prompt (an iteration) to produce a strictly better one.

### The anti-pattern — accepting the first output

The single biggest Figma Make failure mode is treating the first frame as the answer. The first frame is plausible, not right. The discipline:

- **Generate 3–5 variants on every meaningful prompt.** Figma Make is cheap; the twentieth seconds you spend generating variant 4 is the twentieth seconds you did not spend regretting a mediocre pick.
- **Pick the closest one and redraw it by hand.** The redraw is where the design decisions are made. Figma Make is a *first-draft generator*; the designer is still the designer.
- **If no variant is close, change the prompt, not the design.** When none of five variants are right, the prompt is wrong — too vague, missing a constraint, asking for the wrong scope. Rewrite the prompt before re-prompting.

## Vercel v0 — prompt-to-React with shadcn/Radix/Tailwind

### What it is

[Vercel v0](https://v0.dev/) <!-- needs-research: confirm current v0 URL and current product scope --> is a prompt-to-React-component tool hosted at a URL. You prompt in natural language; v0 outputs:

- **JSX** that uses [shadcn/ui](https://ui.shadcn.com/) components, [Radix Primitives](https://www.radix-ui.com/primitives), and [Tailwind CSS](https://tailwindcss.com/) utility classes. The same stack mod-107 landed on as the founding-stage default.
- **A hosted preview** that renders the component in the browser so you can click it, poke at it, and screenshot it.
- **An install command** (typically `npx shadcn@latest add <v0-share-url>`) that drops the generated code into a shadcn-configured repo.

The output is **code**, not a design artefact. That has three implications.

- The engineering team can read it. "What does this card look like?" has a JSX answer.
- It carries real accessibility floors — Radix primitives handle keyboard, ARIA, focus for free.
- It is **the right starting point for a production component** more often than Lovable's output is (see chapter 03 for the contrast).

### When it shines

- **Component-scoped surfaces.** A single Dialog, a single Form, a single Table, a single Chart wrapper, a single Marketing-page Hero. v0's sweet spot is the component boundary.
- **The mid-fi-to-hi-fi moment.** When the question has graduated from "what does this look like" to "does this interaction feel right", v0's clickable output is the right fidelity.
- **The engineering handoff accelerator.** A v0-generated component that you tune in Cursor (chapter 04) and commit to the repo is the fastest path from "design decision" to "merged PR" in 2026.

### When it fails

- **Flow-scoped prompts.** "Build me a three-step onboarding with routing, state across steps, and a final success screen" is a Lovable prompt (see chapter 03), not a v0 prompt. v0 can produce the three screens as separate components, but the state management across them will be mocked-and-ugly in a way that makes the output more work to reconcile than a from-scratch rewrite.
- **Backend-shaped prompts.** v0 does not know your API. It will happily invent an `apiClient` with a plausible-looking signature that bears no relation to your real backend; treating that code as credible is a fast way to ship bugs. The v0 output is a client-side component; the data layer is on you or on the engineer who merges it.
- **Non-shadcn stacks.** v0 produces shadcn-flavoured output. If your product uses Material UI or Chakra, you will spend most of your editing time translating; v0 is worth using anyway, but expect friction. The best fit is a product already on the shadcn/Radix/Tailwind default stack from [mod-107 chapter 05](../mod-107-design-system-and-tokens-at-small-team-scale/05-shadcn-radix-tailwind-default-stack.md).
- **Unusual visual languages.** Same caveat as Figma Make: v0's aesthetic defaults toward generic SaaS. If your brand is deliberately non-generic, plan for an editing pass that rewires colour, type, and spacing to your tokens.

### Prompting v0 — the five-part prompt

A prompt that produces mergeable-with-light-editing code has five parts.

1. **Component scope.** "A `ProjectCard` component." Not "a project listing app."
2. **Props and inputs.** "Props: `title: string`, `description: string`, `status: 'active' | 'paused' | 'archived'`, `lastActivityAt: Date`, `onOpen: () => void`."
3. **Visual direction.** "Status is a `Badge` in the top right, colour-coded (green active, grey paused, muted archived). Title is medium weight. Last activity shows as 'Active 2h ago' using relative time."
4. **Interaction.** "Hover reveals a subtle shadow and the card becomes clickable; `Enter` and `Space` trigger `onOpen`; `Tab` moves focus to the card then to the inline menu button if present."
5. **Stack and conventions.** "Use shadcn primitives. Tailwind. Export the component as default. Use `cva()` for the status variants. Accept `className` as a prop and merge it with `cn()`."

Example:

> Generate a `MessageBubble` React component for a chat-with-agent product. Props: `role: 'user' | 'assistant' | 'system'`, `content: string`, `citations?: Array<{ title: string; url: string }>`, `timestamp: Date`.
>
> The user variant is right-aligned, fills less width, in the accent colour. The assistant variant is left-aligned, wider, in the secondary surface colour, with a small `Avatar` showing the assistant's icon. The system variant is centered, italic, smaller text, in the warning colour, no avatar.
>
> If `citations` is present (assistant variant only), render them below the content as a small horizontal list of clickable chips. Each chip opens the citation URL in a new tab and has the title truncated to about 40 characters.
>
> Timestamp shows on hover of the bubble in small muted text.
>
> Use shadcn's `Avatar` and `Button variant="ghost" size="sm"` for chips. Use Tailwind with the standard shadcn colour tokens. Export as a default function component. Use `cva()` for the role variants.

The specificity is why this works. A vague prompt — "a chat bubble component" — produces a chat bubble that is not your product's chat bubble; a specific prompt produces something you can edit into shape in ten minutes.

### The pattern — generate, preview, iterate, extract

A productive v0 session looks like:

1. **Write the specific prompt** (five parts, as above).
2. **Preview the output in the hosted sandbox.** Click it, keyboard-navigate it, verify the behaviour claimed in the prompt.
3. **Iterate in-session.** v0 has a chat interface; "the user variant should be a lighter shade" and "the citations should be below-right instead of below" are refinement prompts that work well.
4. **Extract the code.** Once the component is close, either use `npx shadcn@latest add <share-url>` to drop it into the repo, or copy the JSX and paste it into a new file in Cursor.
5. **Edit against real tokens.** v0's output will reference shadcn's default colour variables (`bg-primary`, `text-primary-foreground`). If you've aliased those to your real tokens (see [mod-107 exercise 05](../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-05-shadcn-radix-tailwind-stack-adoption-and-exceptions.md)), the component works unchanged. If not, replace the class names with your tokens' Tailwind theme entries.

The whole loop for a non-trivial component is 30–60 minutes. For a trivial one it is under 10.

## The Figma-Make-then-v0 workflow

A common combined pattern:

1. **Figma Make — layout exploration (15 min).** Generate 3–5 variants of the screen or component. Pick the one closest to right. Refine in Figma by hand.
2. **Hand the Figma file to v0 as context.** v0 supports image uploads; paste the screenshot and a prompt that says "re-render this layout as a React component with the following constraints: ...".
3. **v0 — code generation (15 min).** The output is JSX that respects the Figma layout decision.
4. **Cursor or code editor — token alignment and real-data wiring (30–60 min).** Replace shadcn's default tokens with yours; wire the component to real data instead of the mocked-up data v0 inlined.

The specific win of the combined workflow: **the design decisions are made in Figma** (visually, by the designer) and the code decisions are made in v0 (by the model, with a specific-enough prompt). Each tool does what it is best at; neither one is asked to be a generalist.

### The failure mode

The workflow breaks when the Figma frame is under-specified. v0 is good at rendering a layout to JSX; it is bad at inventing one. If the Figma Make output is ambiguous — vague alignment, no clear hierarchy, inconsistent spacing — v0 does not improve it; it hardens the ambiguity into code.

The fix: do the Figma Make → hand-drawn redraw loop first. Hand v0 a frame that is unambiguous. Then the code output is clean.

## The anti-patterns — common failure modes for both tools

### Prompting as vibes

A one-line prompt — "a dashboard" — produces whatever the model's mean idea of a dashboard is. Specific prompts produce specific outputs. The habit worth building: **assume every un-specified decision will be made for you by the model, and that the model will pick something plausible but not what you want.** Spell out the thing you care about.

### Plausible-but-wrong — the biggest trap

AI prototyping tools are very good at producing output that *looks* like it is correct and is in fact wrong. Common examples:

- **Figma Make** generates a form with the password field *before* the email field. Looks plausible; wrong order for every production signup form.
- **v0** generates a date picker that uses `new Date()` as the default value and does not handle timezones. Looks plausible; the component silently breaks for users on the wrong side of the dateline.
- **Both tools** generate microcopy that is legible but off-voice — "Welcome back!" where your product's voice is understated, "Submit" where your product's voice is "Save".

The discipline: **audit the output against a checklist**, not against a vibe. [Chapter 07](07-ai-prototype-quality-audit-and-role-drift.md) gives the full audit rubric; a lite version for daily use:

- Does the form field order match the product's convention?
- Are the keyboard interactions correct (`Tab`, `Enter`, `Escape`)?
- Are the error states real (what happens on a bad email, a 500, a rate-limit)?
- Is the microcopy in your voice?
- Does the colour match your tokens, not shadcn / Figma defaults?
- Does the component render correctly at narrow viewport widths?

Five minutes per prototype saves five hours of production rework.

### The "AI did it" acceptance bar

When a founder or an engineer pushes back on an AI-generated artefact, the wrong response is "the AI generated it". **Every prototype the designer ships is the designer's prototype.** Owning the artefact — "I shipped a bad empty state and I own it; let me fix it" — is the stance that separates designers who use AI tools from designers who are replaced by them.

[Chapter 07](07-ai-prototype-quality-audit-and-role-drift.md) returns to this with Mollick's co-intelligence framing. The short version: the AI is a collaborator in the prototype; you are the one accountable for the ship.

## What NOT to carry at this chapter's altitude

- **Lovable, Framer AI, Artifacts workflows** — chapter 03.
- **Cursor and the design-engineer boundary** — chapter 04.
- **Dev Mode, spec docs, acceptance review** — chapter 05.
- **Plugins, Figma widgets, Vercel AI SDK UI reference** — chapter 06.
- **Mollick co-intelligence, full prototype-quality audit, role drift** — chapter 07.

## Summary

- **Figma Make** generates Figma frames with autolayout and variable awareness — the right tool for the first thirty minutes of a new feature, when the question is "what could this look like". Use it as a first-draft generator; always redraw the chosen variant by hand.
- **Vercel v0** generates shadcn/Radix/Tailwind JSX in a hosted sandbox — the right tool for a component-scoped surface where the next step is production code. Specific five-part prompts produce mergeable output in 30–60 minutes.
- **The combined workflow** — explore in Figma Make, choose and redraw, render to code in v0, align to tokens in Cursor — pairs each tool to what it is best at.
- **Prompt specifically.** Every un-specified decision becomes the model's decision. Spell out what you care about.
- **Audit against a checklist, not a vibe.** AI output is good at looking plausible and being wrong; the checklist catches the gap. The full audit rubric lands in chapter 07.
- **Own the artefact.** The AI generated it; the designer ships it; the designer is accountable.

Chapter 03 picks up the other three tools in the portfolio — **Lovable, Framer AI, and Anthropic Artifacts** — and how they handle the two cases Figma Make and v0 cannot: whole-flow prototypes and whole-site publishes.
