# exercise-01: Figma Make and v0 Side-by-Side Prototype

**Estimated effort:** 2 hours

## Objective

Produce the **same component** two ways — once via Figma Make (as a Figma frame) and once via Vercel v0 (as React JSX). Compare the two outputs against each other and against your tokens, then write a short internal note on which tool is better for *this* kind of component in *your* repo. The exercise is the muscle-building for chapter 02: prompt specifically, generate variants, pick on judgement, audit against the rubric, and *know your tools well enough to pick the right one next time.*

## Prerequisites

- Read [chapter 01 — The AI-Prototype Portfolio](../01-the-ai-prototype-portfolio.md) and [chapter 02 — Figma Make and Vercel v0](../02-figma-make-and-vercel-v0.md).
- Access to [Figma](https://www.figma.com/) with [Figma Make](https://help.figma.com/hc/en-us/articles/23955406528279-Guide-to-Figma-Make) <!-- needs-research: confirm current Figma Make guide URL --> available in your plan.
- A [v0.dev](https://v0.dev/) account.
- Your product's Figma library with variables and components, and your shadcn-stacked repo with tokens (completed [mod-107 exercises 01–05](../../mod-107-design-system-and-tokens-at-small-team-scale/exercises/)).

## Problem statement

Pick **one component** from your exercise-01-mod-107 inventory that does not yet exist in your design system but should. Good candidates: `EmptyState`, `AgentToolCard`, `CitationChip`, `PricingTierCard`, `ConversationListItem`, `NotificationBell`, `UsageQuotaBar`. The component should be:

- **Visual and interactive**, not just a container — it has layout, state, and at least one interactive element.
- **Specific to your product** — not a generic Button or Dialog that shadcn already provides.
- **Small enough** to ship as a single file — one `.tsx` on the code side, one Figma component on the design side.

You will produce it twice, then compare.

## Requirements

### Part 1 — the written prompt brief (~15 min)

Before touching either tool, write a prompt brief — the same spec you'll feed to both tools. Include:

- **Component name and role.** "An `AgentToolCard` that renders one tool call in the chat transcript."
- **Props and states.** "Props: `toolName`, `args`, `status: 'proposed' | 'approved' | 'executing' | 'complete' | 'failed'`, `result?`, `onApprove?: () => void`."
- **Visual direction.** "Compact card, `bg-bg-secondary`, 12px padding, 8px radius, tool icon on the left, name + args preview in the middle, status indicator on the right. Status indicator changes colour per state. On 'complete', the result expands below."
- **Interaction.** "Click anywhere on the card to toggle expanded; `Enter` and `Space` do the same; focus-ring visible on keyboard focus."
- **Constraints.** "Use our tokens; uses `Badge` and `Button` from `components/ui/` for status and the approve CTA."

The brief is the same written spec for both tools. Not writing it is cheating — Figma Make and v0 produce different-quality outputs from the same spec; that's the thing you're measuring.

### Part 2 — Figma Make pass (~30 min)

In Figma:

1. **Open the file with your library enabled.** Variables and components should be available.
2. **Run Figma Make** with the brief adapted for frame output: "Generate an `AgentToolCard` Figma component with the following states as variants: proposed, approved, executing, complete, failed. Use the tokens in this library. 480px wide. Dark mode." Attach any relevant screenshots of existing product surfaces for context.
3. **Generate 3–5 variants.** Figma Make is cheap; use the variant feature.
4. **Pick the closest-to-right variant and redraw it by hand.** The redraw is where the design decisions are actually made. Fix alignment, verify tokens bind correctly, check that every state exists and the state-to-state visual logic is coherent.
5. **Verify.** Toggle the mode to dark; confirm every variant flips correctly. Walk the component properties in Dev Mode; verify every colour, spacing, and type value is a named token, not a raw value.

Save the frame; capture a screenshot of each state in both themes.

### Part 3 — v0 pass (~30 min)

In v0:

1. **Paste the same brief.** Adapt for v0 output: "Generate an `AgentToolCard` React component using shadcn/ui, Radix, Tailwind. Props and states as described below. Use `cva()` for the status variant mapping. Accept `className` as a prop and merge with `cn()`. Export default."
2. **Preview in the v0 sandbox.** Click through each state (use v0's prop controls or add a scratch rendering).
3. **Iterate on specifics** using v0's chat — "the executing state should have a subtle pulse animation", "the result section should have a copy-to-clipboard button on the right".
4. **Extract the code.** Either `npx shadcn@latest add <share-url>` into your repo, or copy the JSX into `components/app/AgentToolCard.tsx`.
5. **Align to real tokens.** v0's output will reference shadcn's default colour variables. Replace them with your real token classes (or confirm your CSS aliasing from [mod-107 exercise 05](../../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-05-shadcn-radix-tailwind-stack-adoption-and-exceptions.md) handles it).
6. **Render in the design-system catalog page.** Confirm every state renders correctly in both themes.

Capture a screenshot of each state in both themes, side by side with the Figma screenshots.

### Part 4 — the comparison note (~30 min)

Write a one-page note (in `docs/notes/` or wherever your design decisions live) comparing the two outputs. Structure:

- **Side-by-side screenshots.** Each state in both tools, both themes. Eight images: 5 states × Figma Make and v0.
- **Divergences.** Where did the two tools interpret the brief differently? "Figma Make put the status indicator on the left; v0 put it on the right. Figma Make used a filled badge; v0 used an outline badge." List 5–10 concrete divergences.
- **Which one is "right"?** For each divergence, pick the one you prefer, and name why. If a divergence is a wash, say so.
- **Which tool was faster?** Elapsed time from "prompt pasted" to "shipped artefact". Expect one tool to be meaningfully faster.
- **Which tool required more cleanup?** Count the things you had to fix after generation. Figma Make: how much hand-redrawing? v0: how much token re-alignment, how much JSX editing?
- **The decision rule.** "For this kind of component in this codebase, I would reach for X first because Y." One sentence. This is the thing you're building — a muscle for "which tool, for which job, in this repo".

### Part 5 — the audit (~15 min)

Run **both** final outputs through the audit rubric from [chapter 07](../07-ai-prototype-quality-audit-and-role-drift.md):

- Distinctiveness — would a user tell this from a competitor's tool card?
- Interaction — keyboard-tested, incorrect-input-tested, large-data-tested.
- Content — microcopy is on-voice.
- Accessibility — focus-ring, ARIA, contrast.
- State coverage — all 5 states + any missing states (e.g., "refused").
- Tokens — no raw values anywhere.
- Scope — one component, one question answered.
- Ownership — "I shipped this and I can defend every decision."

Note any audit failures and how you'd fix them. If a failure is unresolved at the end of the exercise, flag it in the comparison note — the audit failure is itself a data point about the tool.

## Starter guidance

- **Write the brief first; don't prompt on vibes.** The two tools diverge enough in output that comparing them with un-specified prompts tells you nothing.
- **Generate variants in both tools.** Figma Make's variant feature and v0's iterate-in-chat workflow both reward multi-variant exploration. Don't ship the first output.
- **The redraw step in Figma Make is not optional.** The rubric item on distinctiveness is almost always lost at the "accept Figma Make's first output" step.
- **Expect v0 to need more code hygiene.** The generated JSX is usually functionally right; the naming, prop order, and class-name organisation may need a 10-minute cleanup pass before PR-worthy.
- **Keep each tool's artefact separate.** Don't try to make them agree pixel-for-pixel; the exercise is about *tool choice*, not *output alignment*.
- **If one tool produces something clearly better, that's a valid conclusion.** The point of the comparison is to learn when to reach for which, not to defend a 50/50 answer.

## Acceptance criteria

The deliverable is complete when:

- A one-page written brief exists, used verbatim for both tool prompts.
- A Figma frame shows the component in all 5 states, in both themes, with every value bound to a token.
- A `components/app/<Component>.tsx` file exists, rendering correctly on the design-system catalog page in both themes.
- Each tool was given 3+ prompt iterations before the final artefact was picked.
- A one-page comparison note documents divergences, the "which is right" judgement per divergence, elapsed time per tool, cleanup effort per tool, and a one-sentence decision rule for this kind of component in this codebase.
- The audit rubric was run against both outputs; failures are noted or fixed.
- The `components/app/<Component>.tsx` file is behind a PR with light + dark screenshots in the description; the Figma frame is linked.

## Stretch goals

- **Do the same comparison for a second component** of a different kind — one component is container-shaped (`EmptyState`, `PageHeader`), the other is agent-shaped (`AgentToolCard`, `CitationChip`). Does the right-tool-for-the-job answer change with the component kind? If yes, your decision rule gets a second line.
- **Add [Figma Code Connect](https://www.figma.com/developers/code-connect) wiring** <!-- needs-research: confirm current Figma Code Connect URL --> so the Figma component shows your shadcn JSX in Dev Mode. Now the two tools' outputs are explicitly connected — the Figma frame knows which code it maps to.
- **Share both artefacts with an engineer on your team** and ask them to implement the component from each. Which handoff was faster? Which produced code closer to your codebase's conventions? The engineer's report is a real signal about the handoff value of each tool.
- **Try the same component in Lovable** (from chapter 03) as a flow. Does the component look different when rendered inside a running three-screen flow than when rendered as a static Figma frame or an isolated v0 sandbox? If yes, flag the change — the context can reveal design decisions a static mock hides.
- **Write the mini-chapter** for your team's internal design-ops doc — "which prototyping tool, for which component kind, in our repo". Three paragraphs, pinned in the design system docs. The next designer on the team reads it and skips a week of trial-and-error.
