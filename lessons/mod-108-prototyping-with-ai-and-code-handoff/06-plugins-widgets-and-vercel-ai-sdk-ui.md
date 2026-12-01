# Plugins, Widgets, and the Vercel AI SDK UI Reference

## Why this chapter

Chapters 02–05 covered the big tools and the handoff contract. This chapter picks up two smaller leverage points that, together, raise the floor on what a one-person design team can ship.

- **Figma plugins and widgets that automate AI-generated-asset handoff** — the small utilities that turn "the designer generated something in a prototype tool, the engineer re-creates it from scratch" into "the designer generates something, it exports as a usable asset, the engineer imports it in two minutes."
- **The Vercel AI SDK UI reference** — the authoritative open-source library of AI-aware UI patterns (streaming, tool calls, chat, generative UI) that the Founding Designer studies as the engineer-audience-facing analogue to [mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/).

Both topics share a theme: **the tooling around the prototype matters almost as much as the prototype itself**. A great prototype that cannot flow cleanly into engineering is a great prototype wasted; a thoughtful handoff pipeline turns the same prototype into a shipped feature in half the time.

This chapter covers:

- **The plugin and widget landscape.** What exists, what is worth installing at founding stage, what to leave alone.
- **AI-generated-asset handoff.** Icons, illustrations, token sync, spec export, screenshot-to-component — the specific utilities that pay for themselves in a quarter.
- **Vercel AI SDK UI.** What it is, which patterns to borrow, how to use its examples as a visual-spec reference.
- **Keeping the toolchain small.** The founding-stage discipline against plugin bloat.

## The Figma plugin and widget landscape

Figma's plugin ecosystem is very large; most plugins are not worth the install time. A focused Founding Designer toolkit is seven to ten plugins, chosen deliberately.

### The three plugin categories worth knowing

- **Primitives and primitives-plus** — plugins that add something the designer uses weekly (icon libraries, content fillers, colour-palette analysers).
- **AI-generation plugins** — the AI-inside-Figma generation tools that pre-date and complement Figma Make.
- **Token and handoff plugins** — the utilities that bridge Figma to the token pipeline and the engineering repo.

The categories the Founding Designer should **not** spend time on at founding stage: project management, screenshot tools, extensive animation plugins (Figma's built-ins plus Rive handle 95% of motion needs), and "AI design assistant" plugins that duplicate functionality of Figma Make or Artifacts.

### The specific plugins and widgets

Each of these is a real plugin at time of writing; the specific list will shift as the ecosystem evolves.

- **[Iconify (Figma plugin)](https://www.figma.com/community/plugin/735098390272716381/iconify)** <!-- needs-research: confirm current Iconify Figma plugin URL --> — insert icons from every major open-source icon library (Lucide, Phosphor, Heroicons, Carbon, Material Symbols, etc.) directly into Figma. Replaces the "copy an SVG from a URL, paste it" dance.
- **[Tokens Studio for Figma](https://tokens.studio/)** <!-- needs-research: confirm current Tokens Studio URL --> — the plugin covered in depth in [mod-107 chapter 04](../mod-107-design-system-and-tokens-at-small-team-scale/04-tokens-studio-and-style-dictionary-pipeline.md). The bridge from Figma variables to a token file in the repo.
- **[Figma to Code (builder.io)](https://www.figma.com/community/plugin/747985167520967365/figma-to-code)** <!-- needs-research: confirm current Figma to Code / Builder.io URL --> — generate React / Vue / HTML + Tailwind from a Figma frame. Overlaps with Figma Make's code-export and with v0's Figma-import; useful when you want the code export without the regeneration step.
- **[Unsplash](https://www.figma.com/community/plugin/738454987945972471/unsplash)** <!-- needs-research: confirm current Unsplash Figma plugin URL --> or **[Pexels](https://www.figma.com/community/plugin/829802086526281657/pexels)** <!-- needs-research: confirm current Pexels Figma plugin URL --> — real stock imagery for layouts that need real-looking content.
- **[Content Reel (Microsoft)](https://www.figma.com/community/plugin/731627216655469013/content-reel)** <!-- needs-research: confirm current Content Reel URL --> — plausible names, avatars, text content for populating lists and cards. Beats the Lorem-ipsum-aesthetic.
- **[Able (accessibility)](https://www.figma.com/community/plugin/734693888346260052/able-friction-free-accessibility)** <!-- needs-research: confirm current Able Figma plugin URL --> — in-Figma contrast ratio and simulation checks. One of the few plugins that pays for itself every week.
- **[Stark](https://www.getstark.co/)** <!-- needs-research: confirm current Stark URL --> — a broader accessibility toolkit (contrast, vision-deficiency simulation, focus-order annotation, landmarks). Overlaps with Able; pick one.
- **[Figma Dev Mode MCP server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Dev-Mode-MCP-server)** <!-- needs-research: confirm current Figma Dev Mode MCP server URL and that it is the correct Help Center article --> — expose a Figma file's components and variables to an AI IDE (Cursor, Claude Code) as an MCP server so the AI can read the source of truth when generating code. Non-trivial to set up; worth it once the token/component system is stable.

Plus the AI-generation plugins mentioned briefly in chapter 01 — Diagram, Magician, AutoFlow — which are mostly superseded by Figma Make but still occasionally useful for specific tasks (AutoFlow for wiring hotspot connections, specifically).

### The widget category — in-file workflow

Figma widgets are a less-used extension pattern — small interactive tiles that live *inside* the Figma file rather than popping up as a plugin modal. Three widgets are worth knowing:

- **[FigJam-style voting / decision widgets](https://www.figma.com/widget-docs/)** <!-- needs-research: confirm current Figma widget docs URL --> — for design-critique sessions.
- **[Component inventory widgets](https://www.figma.com/community/widgets)** <!-- needs-research: confirm current Figma widgets community URL --> — tiles that show the component library's status on the cover page of the file.
- **[Comment-and-decision log widgets](https://www.figma.com/community/widgets)** — tiles for pinning design decisions next to the frames they affect.

Widgets are less essential than plugins for most teams. Install only if a specific use case warrants it; otherwise skip.

### The install audit — 10 plugins, once a quarter

A Founding Designer's Figma plugin list grows unless actively pruned. Every quarter:

- **Scan the installed list.** Any plugin not used in 90 days is a candidate for removal.
- **Check for duplicates.** Two plugins that do similar things (Able + Stark, two icon plugins) usually means one is dominant; uninstall the other.
- **Review the one new plugin.** A single new plugin can be worth an afternoon of evaluation; more than one per quarter is bloat.

Target: 7–10 installed plugins, every one with a defensible weekly use case.

## AI-generated-asset handoff — the specific utilities

Several concrete asset-handoff patterns are worth building habits around.

### Icons — from any library into Figma into code

An icon used in the product is really three artefacts:

- **The visual asset in the Figma file** (a frame, an `<Icon>` component, a published library icon).
- **The SVG file on the engineering side** (usually imported from a Lucide / Phosphor package).
- **The reference in the code** (`<ProjectIcon />` or `<Icon name="project" />`).

The Founding Designer's job is making sure the three agree. The tooling:

- **In Figma**, use [Iconify](https://iconify.design/) <!-- needs-research: confirm current Iconify URL --> plus the Iconify Figma plugin — insert icons from the same library engineering uses. If the product uses [Lucide](https://lucide.dev/) <!-- needs-research: confirm current Lucide URL --> (common with shadcn stacks), insert Lucide icons from Iconify in Figma and reference `<FolderPlus />` from `lucide-react` in code. The icons agree because they are the same SVG at the source.
- **Document the icon library choice once** in `DESIGN_SYSTEM.md`: "We use Lucide icons via `lucide-react`. In Figma, insert via the Iconify plugin, Lucide set."
- **Avoid custom icons at founding stage** unless the brand requires them. Each custom icon is a maintenance item — it has to be commissioned, redrawn when the style changes, re-exported when a new weight is needed. A Series A design-ops hire can own the custom icon library; a Founding Designer should mostly use Lucide.

### Illustrations — AI-generated and token-aware

Empty states, 404 pages, onboarding steps, and marketing surfaces often want a small illustration. The 2026 options:

- **AI image generators ([Midjourney](https://www.midjourney.com/), [Ideogram](https://ideogram.ai/), [Flux](https://blackforestlabs.ai/))** <!-- needs-research: confirm current Midjourney / Ideogram / Flux URLs --> for raster illustration — cheaper and faster than commissioning, usable as placeholder or shipped art depending on the brand.
- **[Figma Make](https://help.figma.com/hc/en-us/articles/23955406528279-Guide-to-Figma-Make)** <!-- needs-research: confirm current Figma Make URL --> for simple SVG illustrations — generate directly into Figma, edit paths and colours by hand.
- **[Blush](https://blush.design/)** <!-- needs-research: confirm current Blush URL -->, **[Open Doodles](https://www.opendoodles.com/)** <!-- needs-research: confirm current Open Doodles URL -->, or **[Humaaans](https://www.humaaans.com/)** <!-- needs-research: confirm current Humaaans URL --> — composable illustration libraries (people, scenes) with character customisation.

Two disciplines:

- **Bind the illustration colours to tokens.** An illustration that uses your `--color-accent` and `--color-bg-secondary` palette flips correctly with dark mode. An illustration imported as a flat PNG is dead weight — fine for a quick sketch; wrong for anything that will ship.
- **Keep the illustration format consistent.** Three different illustration styles across the product feels unserious. Pick one — either AI-generated, library-composed, or hand-drawn — and stick.

The founding-stage default: **don't commission custom illustrations**. Pick a composable library and stay there; redraw later if the brand demands it.

### Token sync — from Figma to repo in one flow

[mod-107 chapter 04](../mod-107-design-system-and-tokens-at-small-team-scale/04-tokens-studio-and-style-dictionary-pipeline.md) covers the full Tokens Studio → Style Dictionary pipeline. At chapter-06 altitude, the handoff-specific point is: **the designer should be able to change a token and see it in the product within an hour, without pinging engineering**.

The flow that enables that:

1. Designer edits variable in Tokens Studio in Figma.
2. Tokens Studio commits to a branch on GitHub.
3. CI builds Style Dictionary output.
4. Designer or engineer merges the PR.
5. Vercel (or similar) deploys the preview URL.
6. Within an hour, the token change is visible.

A plugin / pipeline chain that short-circuits this flow is one of the highest-leverage installs at founding stage. If the flow takes a day round-trip, token changes stop happening and the design drifts.

### Spec export — one-click handoff

A nice-to-have utility is the "export this frame as a spec" flow: given a Figma frame with bound tokens, export a Markdown file to the repo with the structure of the spec doc from [chapter 05](05-handoff-contract-dev-mode-and-done-done.md). Not every team builds this, but for a Founding Designer with a growing library of specs, a 30-line Figma plugin script that exports the frame's components, variants, and tokens to a spec template saves 10–15 minutes per spec. [Figma's plugin API](https://www.figma.com/plugin-docs/) <!-- needs-research: confirm current Figma plugin docs URL --> makes this cheap to prototype; keep it internal and iterate.

### Screenshot-to-component — v0 as handoff tool

A pattern worth having in the muscle memory: when engineering asks "what did you mean here?" on a random pixel-level detail that isn't in the spec, open [v0](https://v0.dev/), paste the screenshot, and regenerate the component. The output is a JSX block the engineer can copy. Not a replacement for a proper spec, but a 60-second answer to an "I'm stuck" question. See [chapter 02](02-figma-make-and-vercel-v0.md) for the full v0 workflow.

## Vercel AI SDK UI — the authoritative AI-UX code reference

### What it is

The [Vercel AI SDK](https://ai-sdk.dev/) <!-- needs-research: confirm current Vercel AI SDK URL --> is a TypeScript toolkit for building AI-powered applications — model-agnostic streaming, tool calls, generative UI, chat state management, and so on. Within the SDK, **[AI SDK UI](https://ai-sdk.dev/docs/ai-sdk-ui/overview)** <!-- needs-research: confirm current AI SDK UI docs URL --> is the React-specific layer: hooks, components, and example patterns for the surfaces the Founding Designer is designing.

For a designer, Vercel AI SDK UI is **not** a library you install (engineering does that). It is a **visual and interaction reference library**. The example gallery — [`useChat`](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot) <!-- needs-research: confirm current useChat docs URL -->, [`useCompletion`](https://ai-sdk.dev/docs/ai-sdk-ui/completion) <!-- needs-research: confirm current useCompletion docs URL -->, generative UI with tool calls, streaming with cancel semantics, assistant messages with citations — is the most comprehensive working-code set of AI-UX patterns in 2026. [mod-104](../mod-104-ai-specific-ux-patterns/) covers the design side of these patterns; AI SDK UI shows what engineers are already shipping against.

### Patterns worth studying

Open the AI SDK UI examples and study the following:

- **Streaming message rendering.** How the SDK streams tokens into a message bubble — the DOM-update shape, the autoscroll handling, the cancel button, the "regenerate" affordance.
- **Tool-call lifecycle.** A tool call begins as a "the model wants to call this tool" state, moves through "awaiting user approval" (if gated), then "executing", then "complete" with a result rendered as a sub-component. The SDK has examples of each phase.
- **Generative UI.** The pattern where an assistant's response is not just text but a rendered React component (a chart, a form, a card). The SDK's "generative UI" examples are the richest open-source reference for this.
- **Multi-modal input.** Pasting an image into a chat; attaching a PDF; recording voice.
- **Persistence and resume.** How to serialise a conversation and resume it; how to reload history on page refresh without breaking streaming.
- **Error states.** What the message-bubble looks like when the model refuses, when the API returns an error, when the user's input is blocked by a safety layer.

### How to use it in handoff

The usage pattern is: when designing an AI-aware component, check whether AI SDK UI has a matching example; if it does, **study its interaction shape and reference it in your spec**. "The streaming behaviour should match AI SDK UI's `useChat` example, including cancel and regenerate affordances" is a concrete, engineer-legible spec line.

The second usage: when designing a surface the SDK does not have an example for, the SDK's hook shape is often a good constraint. "The onToolCallApproved callback here maps to the SDK's tool-call approval pattern, approximately" tells the engineer where in the SDK's mental model your component lives.

The third usage: when the engineer pushes back on a design — "we can't stream and show citations at the same time" — a working SDK example that does precisely that is the strongest counter-argument.

### What AI SDK UI does *not* provide

- **Visual design.** The SDK's examples are stylistically neutral; they do not tell you what the chat bubble should look like in your brand.
- **Content design.** The SDK streams tokens; it does not write the microcopy. The "Model is thinking…" placeholder, the error messages, the refusal copy — all are design decisions, see [mod-104](../mod-104-ai-specific-ux-patterns/).
- **Product-specific tool-call cards.** The SDK gives you the lifecycle; the shape of the `BookMeetingToolCard` is yours to design ([mod-105](../mod-105-agent-interaction-and-tool-calling-ux/)).

The SDK is a **vocabulary and a pattern library**, not a design system. Treat it that way.

### Related references worth knowing

- **[CopilotKit](https://www.copilotkit.ai/)** <!-- needs-research: confirm current CopilotKit URL --> — React SDK for in-app AI copilots; its reference components are a good source of alternative-pattern examples (especially for agent-in-context surfaces).
- **[LangChain's agent-UX reference patterns](https://langchain.com/)** <!-- needs-research: confirm LangChain URL and specifically that they publish agent-UX reference pattern code --> — more agent-shaped than chat-shaped; useful for the [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/) kind of surfaces.
- **[Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)** <!-- needs-research: confirm current Anthropic Cookbook URL --> — more code-oriented than UI-oriented, but the notebooks contain many small-scale UX ideas worth lifting.

## The founding-stage discipline — keep the toolchain small

The anti-pattern of this chapter is *tool-sprawl*. Every utility, every plugin, every library added to the Founding Designer's workflow is a thing to maintain, update, and (eventually) remove.

Three rules:

- **A new tool earns a slot only if it replaces an existing manual step.** "This plugin lets me do X faster" where X is a thing the designer does weekly — install. "This plugin lets me do Y better" where Y is a thing the designer does quarterly — probably skip.
- **Every tool has a replacement cost at the Series-A design hire.** The second designer has to learn every plugin, every widget, every custom script. A 15-tool toolchain is a week of onboarding; a 7-tool toolchain is an afternoon.
- **Prefer in-platform features over plugins when the gap is narrow.** Figma's built-in autolayout, variables, components, and Dev Mode cover 90% of the work. A plugin that marginally improves on a built-in is often more friction than the built-in's rough edges.

The founding-stage toolchain is a product of the discipline to add slowly and prune aggressively.

## What NOT to carry at this chapter's altitude

- **Mollick co-intelligence, prototype-quality audit, role drift** — chapter 07.
- **Full AI-UX pattern language** — [mod-104](../mod-104-ai-specific-ux-patterns/).
- **Agent and tool-calling UX** — [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/).
- **Accessibility treatment beyond the floor** — [mod-109](../mod-109-accessibility-and-inclusive-design/).
- **Marketing-site patterns and content** — [mod-111](../mod-111-marketing-site-and-content-design/).

## Summary

- **The Figma plugin toolkit is 7–10 plugins, chosen deliberately.** Iconify, Tokens Studio, an accessibility checker (Able or Stark), a content filler (Content Reel), and a stock image source (Unsplash or Pexels) are the usual core. Audit quarterly; prune aggressively.
- **AI-generated-asset handoff** is the chain that lets a design decision flow through to the product in hours, not days. Icons via Iconify + Lucide, illustrations from a composable library, tokens via Tokens Studio → Style Dictionary, specs from a short template, screenshot-to-component via v0 for edge cases.
- **Vercel AI SDK UI** is the authoritative open-source reference for AI-aware UI patterns. Not a library you install; a pattern library to study and reference in specs. Study streaming, tool-call lifecycle, generative UI, and error states; reference them explicitly when designing AI surfaces.
- **The SDK is vocabulary, not design.** Visual design, content design, and product-specific tool-call cards are still yours.
- **Keep the toolchain small.** Each tool is a replacement cost at Series A. Add slowly; prune aggressively; prefer built-ins over plugins when the gap is narrow.

Chapter 07 picks up the last and arguably most important discipline of the module — **the quality audit and the role-drift signal** — Ethan Mollick's co-intelligence framing applied to design work, the audit rubric for "credible prototype vs demo hallucinating as a prototype", and the design-engineer-hybrid role-drift pattern a Founding Designer in 2026 has to actively defend against.
