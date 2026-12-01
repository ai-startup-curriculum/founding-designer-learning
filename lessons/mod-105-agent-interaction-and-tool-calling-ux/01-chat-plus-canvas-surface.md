# The Chat-Plus-Canvas Surface — Side-by-Side, Inline, or Forked

## Why this chapter

An agent surface is rarely *just* a chat transcript. Once the model can draft a document, edit code, build a spreadsheet, or walk a multi-step plan, the single-column chat becomes a bad container: the artefact is longer than any one message, the user wants to edit it in place, and the back-and-forth of the conversation competes with the artefact for screen space. The industry's convergent answer — pioneered by [Anthropic's Artifacts](https://www.anthropic.com/news/artifacts), picked up by [OpenAI's Canvas](https://openai.com/index/introducing-canvas/), and now a standard shape for LLM products with substantive outputs — is a two-pane layout: chat on one side, canvas (the artefact) on the other.

This chapter is the design treatment of that surface. It covers three decisions:

- **When to inline-render vs. open a canvas** — not every output deserves its own pane, and a canvas that opens for a two-line snippet is worse than no canvas at all.
- **When to fork vs. edit-in-place** — the model is about to change the artefact; does it overwrite, version, or branch?
- **When the canvas is the surface** and the chat is an accessory (coding agents, deep research agents, long-form document agents) rather than the reverse.

The chapter assumes the AI-UX grounding of [mod-104](../mod-104-ai-specific-ux-patterns/) — streaming, confidence, hallucination, refusal — and applies it to the surface where the model *acts on an artefact* rather than *returns a message*.

## The two-pane layout — what the industry converged on

The modern shape is a split surface, almost always:

- **Left pane: the conversation.** Messages, tool calls, confirmations, references to artefacts. Scrollable; the artefact pointers inside (an artefact chip, a "View in canvas" button) are the handoff into the right pane.
- **Right pane: the active artefact.** One document, one code file, one spreadsheet, one running plan. Full-height, with its own scroll, its own toolbar (copy, download, version history, close), and its own focus state.

Representative implementations as of this writing:

- [Anthropic Artifacts](https://www.anthropic.com/news/artifacts) — artefact types for documents, code, SVG / React components, Mermaid diagrams. Appears as a right-side pane inside the chat; closable; preserved on the conversation.
- [OpenAI Canvas](https://openai.com/index/introducing-canvas/) — ChatGPT's two-pane variant for documents and code; introduced edit-in-place controls (length, reading level, targeted edits) that collapse into a floating toolbar.
- [Cursor](https://www.cursor.com/) — code is always "the canvas"; the chat is a side panel next to the editor. The inverse of the consumer shape.
- [Replit Agent](https://replit.com/) <!-- needs-research: confirm current Replit Agent product URL and surface description --> — the full IDE is the artefact, and the agent appears as a chat / plan pane alongside.
- [Google NotebookLM](https://notebooklm.google/) — the artefact pane is the generated notebook / audio; the chat is the query surface.

The implementations differ on which pane is primary and on how the two panes relate during streaming, but all treat the artefact as a first-class object with its own container, not as an oversized chat message.

## When to inline-render — the three-line rule

Most model outputs should stay in the chat. The decision to open a canvas is a cost: it pulls the user's attention away from the conversation, it takes real estate, and once opened it has to be maintained (closed, resumed, versioned) like any other object. A useful working rule is **render inline unless the output meets at least two of the following**:

- **Length.** The output is longer than a chat-sized message — roughly 15+ lines, or a document / code file that would push earlier messages off-screen.
- **Edit intent.** The user is likely to want to modify the output in place (rename, re-section, refactor) rather than treat it as a one-shot response.
- **Reference persistence.** The output is something the user will return to across turns — a running plan, a doc under revision, a piece of code being iterated.
- **Export intent.** The output is destined for somewhere outside the chat (download, copy to a file, publish) and needs a stable identity.
- **Interactivity.** The output is live or interactive — a rendered component, a running chart, a sheet with formulas — and chat Markdown would flatten it.

A two-line SQL snippet does not need a canvas. A 300-line SQL migration script, that the user will edit and re-run, does. The trap is opening a canvas because the output *could* be edited rather than because the user *will* edit it; the right default on an uncertain call is inline with an "Open in canvas" affordance the user can promote on demand.

A second trap is the opposite: inline-rendering a long output that users treat as a document. If the chat transcript grows unreadable because one response was a 500-line artefact, the surface has failed. Monitor message length and either auto-promote to canvas above a threshold or offer a prominent "Open as document" affordance when the model's own confidence-in-shape says this is document-shaped.

## When to fork vs. edit-in-place

Once the artefact exists, the model will want to change it. The design surface is how those changes land:

- **Edit-in-place (destructive).** The model overwrites the artefact. The old version is preserved in a version history but the surface shows only the latest. This is the right default when the user is iterating toward a single final output — a draft under revision, a code file being refined. Anthropic Artifacts and OpenAI Canvas both default to this.
- **Fork (branch).** The model produces a new artefact alongside the existing one; both are retained as distinct objects in the conversation. This is right when the user is comparing options ("show me a more formal version", "give me a second design") or exploring alternatives.
- **Version (snapshot).** The model edits in place but a version-history surface (sidebar, toolbar menu) lets the user compare, roll back, or branch retroactively. This is the pragmatic middle; it is what both Artifacts and Canvas have converged toward.

The design question on each model turn that touches the artefact is therefore: *overwrite, or branch?* The model usually cannot decide this unaided — the user's phrasing is the signal:

- **"Change / fix / tighten / shorten / rewrite"** → edit-in-place with a new version.
- **"Also try / another version / what about / alternative / compare"** → fork.
- **"Start over / replace / blank slate"** → destructive edit-in-place (with the prior version retrievable from history).

A concrete surface pattern: show the user the detected intent before the edit happens. A pre-edit chip — "Editing in place (v3)" or "Creating a second version to compare" — lets the user correct the branch decision before the stream starts. HAX G11 ("make clear why the system did what it did") applies at this altitude: the fork vs. edit decision is itself a model decision that the user may want to override.

## When the canvas is primary — the inverse surface

In consumer chat (ChatGPT, Claude, Gemini), the chat is primary and the canvas is a side-pane that opens when an artefact is produced. In developer tools and some professional surfaces, the relationship flips:

- **Coding agents (Cursor, Zed AI, GitHub Copilot Workspace, Replit Agent).** The code is the artefact *and* the surface. The chat / agent panel is a sidebar; closing it reveals a working editor. The design implication: the chat panel has to be a tool for operating on the code, not a container the code lives inside. Diff previews, "Apply" buttons, and file-tree affordances are first-class.
- **Document agents (Notion AI, Google Docs AI, Grammarly's prose rewrites).** The document is the surface. The AI appears as inline suggestions, side-panel comments, or a floating input, not as a chat window the document is embedded in.
- **Deep-research agents ([OpenAI Deep Research](https://openai.com/index/introducing-deep-research/), [Anthropic's "Research"](https://www.anthropic.com/news/research) <!-- needs-research: confirm Anthropic Research product name and current URL; feature set changes --> ).** The report is the artefact; the agent's run-log is a progress pane during generation and a trace / replay surface after (see [chapter 03](03-run-trace-replay-and-interrupt.md)). The chat is a thin "ask again, refine, follow up" affordance.

The practical implication for a Founding Designer: *decide which pane is primary before you design either.* A chat-primary surface where the canvas pops open when needed has a different information architecture than a canvas-primary surface where the chat is a tool. Confusing the two produces a surface that is cramped in both modes and clear in neither.

## Streaming into the canvas — co-rendering the two panes

The streaming-UX rules from [mod-104 chapter 04](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md) all apply inside the canvas, with two agent-specific extensions:

- **The chat and the canvas stream independently but visibly.** The model's "I am drafting the methodology section now…" line in chat and the methodology section appearing in the canvas should be synchronised enough that the user believes one is narrating the other. Diverging timelines (the chat message says one thing is happening, the canvas shows something else) read as broken.
- **Partial-canvas states need the valid-intermediate rule, harder.** A half-written Markdown document is one problem; a half-written React component that crashes the preview is a worse one. Buffer to the next structurally valid boundary (closing tag, closing brace, completed section) before showing the preview, and fall back to a "source view" during the stream for live-rendered artefacts.
- **Cancel semantics are on the canvas.** Stopping mid-edit has to answer *what is kept in the artefact?* The convention in Artifacts and Canvas is to keep the partial edit as a new version so it can be inspected and rolled back; discarding on cancel is usually wrong because the user spent attention watching it.
- **Focus follows intent.** When the model starts editing the canvas, the canvas should take focus (highlight, auto-scroll to the edit site) — but only until the stream ends, at which point focus returns to the chat input. Leaving focus in the canvas after the edit completes forces the user to click twice to continue the conversation.

## The references-across-panes problem

In a two-pane surface, the model will refer across panes: "I've updated the intro — see the canvas" or, in the other direction, "Based on the report (open), expand the methodology section". The design has to make the reference a *click*, not a visual hunt:

- **From chat into canvas.** Artefact chips inline in the chat ("📄 Project proposal — v3") that focus / open the canvas when clicked. Scroll the canvas to the relevant section if the message is about a section.
- **From canvas into chat.** "Explain this edit" / "Revert" / "Ask about this" affordances on diffs or blocks that pre-fill a chat input with a reference to the block the user interacted on. Cursor's "Add to chat" on a code selection is the canonical shape.
- **Shared selection state.** If the user highlights text in the canvas, the chat input should pick up a reference chip (or an inline quote) so a follow-up question is unambiguous — "Why is this section longer than the others?" is unparseable without the "this".

The anti-pattern is a model that talks about the artefact without surfacing the reference interactively. "See line 42" is not a design; a chip that scrolls to line 42 is.

## Mobile and narrow viewports — collapsing the two-pane

The two-pane layout breaks under 600 px wide. The common responses:

- **Tabs.** The chat and the canvas each become a tab; the user swipes or taps between them. Simple, but hides the co-streaming narrative.
- **Stacked / dismissible canvas.** The canvas opens as a modal / sheet over the chat; dismissed to return. Native-app convention; works well on mobile.
- **Primary-only.** On narrow viewports, make the primary surface (chat or canvas, per the "which pane is primary" decision above) the only view; relegate the other to a drawer / icon that expands on demand.

Choose based on which pane the user will be reading-from more often on the device. On mobile, chat-primary is almost always right for consumer surfaces; canvas-primary works for document or code tools where the document *is* the product.

## Accessibility implications

The two-pane layout is a landmark decision — screen readers need to know the surface has two regions, that focus moved between them, and that streaming content is updating in one of them. A concrete checklist:

- **Landmarks.** Each pane has an ARIA landmark (`role="main"` or an `aside`) and an accessible name ("Conversation", "Artefact: Project proposal").
- **Focus management.** When the canvas opens, focus does *not* automatically jump to it (that breaks keyboard flow). A programmatic focus move is only acceptable when the user explicitly opened it.
- **Live regions for streaming output.** The streaming region (chat or canvas, whichever is being written to) is an [ARIA live region](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions), typically `aria-live="polite"`. Streaming tokens can overwhelm screen readers if set to `assertive`.
- **Keyboard parity.** Every action available in one pane (artefact edit, reference click, cancel) must be reachable from the keyboard. Modality-gated inputs (text selection in the canvas producing a chip in the chat) need a keyboard analogue.

Deeper accessibility treatment is in [`mod-109`](../mod-109-accessibility-and-inclusive-design/); the two-pane pattern is one of its load-bearing cases.

## What NOT to carry at this chapter's altitude

- **Tool-call UI (cards, parameters, approvals).** Chapter 02.
- **Run / trace / replay / interrupt surfaces.** Chapter 03.
- **Agent memory UX.** Chapter 04.
- **Voice-agent UX.** Chapter 05.
- **Depth-cap and escalation to adjacent tracks.** Chapter 06.

## Summary

- The modern agent surface is **two-pane** — conversation and artefact — with one pane primary and the other secondary.
- **Inline by default, canvas on promotion.** Use a multi-signal rule (length, edit intent, reference persistence, export, interactivity) rather than a single threshold.
- **Edit-in-place is the default; fork for alternatives; version-history is the pragmatic middle.** Show the detected intent before the edit so the user can correct it.
- **The canvas-primary inverse** (coding agents, document agents, research agents) is a different information architecture — decide which pane is primary before you design either.
- **Co-stream the panes visibly.** Chat narration and canvas edits have to feel like one event, not two.
- **References across panes are clicks, not prose.** Artefact chips in chat and "Add to chat" affordances in canvas are the connective tissue.
- **Mobile collapses the two-pane** to tabs, sheet, or primary-only — decide on device-level reading behaviour, not just screen size.
- **Accessibility:** landmarks, careful focus management, polite live regions, keyboard parity across both panes.

[Chapter 02](02-tool-call-ui-and-authorisation.md) picks up the tool-calling layer — the UI for *what the agent is about to do* — which is the next-most-visible agent-specific surface after the canvas itself.
