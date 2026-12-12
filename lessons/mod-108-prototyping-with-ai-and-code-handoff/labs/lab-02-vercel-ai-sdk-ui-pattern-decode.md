# lab-02: Vercel AI SDK UI Pattern Decode — Streaming, Tool-Call Lifecycle, Generative UI

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual (strong in a pair where one learner reads the SDK docs and the other maintains the spec-fragment file). No paid tool accounts required; the Vercel AI SDK UI docs are public.

## Objective

Decode **three canonical AI-aware UI patterns** from the Vercel AI SDK UI example gallery — **streaming message rendering**, **tool-call lifecycle**, and **generative UI** — into **spec-doc-ready fragments** you could paste verbatim into a chapter-05 handoff spec. The lab produces one `ai-sdk-ui-patterns-decoded.md` file with three decoded patterns, each in the exact shape of chapter 05's "states → content → interaction → accessibility → instrumentation → acceptance" spec sections, plus a short synthesis on which gaps the SDK leaves to design and how to reference the SDK inline in your own specs.

This lab is the **pattern-reading muscle** for chapter 06's claim that **Vercel AI SDK UI is a vocabulary and a pattern library, not a design system**. Chapter 06 argues the Founding Designer should study the SDK's working examples and *reference them in handoff specs* — "the streaming behaviour should match AI SDK UI's `useChat` example, including cancel and regenerate affordances" is a concrete, engineer-legible spec line. This lab trains that reading-and-referencing habit in isolation, without an actual product component in the way.

Doing this lab produces a reusable artefact — the three decoded patterns — that feeds directly into every AI-aware handoff spec you write for the next quarter. It is the sort of leverage a founding-stage designer earns once and reuses weekly.

## Prerequisites

- Read [chapter 05 — The Handoff Contract](../05-handoff-contract-dev-mode-and-done-done.md) and [chapter 06 — Plugins, Widgets, and the Vercel AI SDK UI Reference](../06-plugins-widgets-and-vercel-ai-sdk-ui.md) in full. Skim [chapter 07 — AI Prototype Quality Audit and Role-Drift Signal](../07-ai-prototype-quality-audit-and-role-drift.md) sections on **failure mode 6 — mishandled trust surfaces** and **state coverage**.
- A web browser.
- A plaintext editor. The deliverable is a single Markdown file.
- No account on Vercel, no `@ai-sdk` install, no running Node — the whole lab is docs-reading and spec-fragment writing.
- Optional: handy references to [mod-104](../../mod-104-ai-specific-ux-patterns/) (AI-UX pattern language) and [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/) (agent and tool-calling UX) for the content-side gaps the SDK leaves to design.

## What you will produce

One file: `ai-sdk-ui-patterns-decoded.md`, roughly 3–4 pages, with:

- **Pattern 1 — Streaming message rendering** decoded as a reusable spec fragment (states, content, interaction, accessibility, instrumentation, acceptance).
- **Pattern 2 — Tool-call lifecycle** decoded the same way.
- **Pattern 3 — Generative UI** decoded the same way.
- A **synthesis** section naming the three gaps the SDK explicitly leaves to design (visual design, content design, product-specific tool-call cards — chapter 06) and how each gap manifests in your product.
- A **spec-reference snippet library** — three verbatim-paste-able sentences you can drop into any future AI-aware spec doc to reference each of the three patterns with the right precision.

Optional: a fourth and fifth pattern (multi-modal input, persistence and resume, or error states) decoded in the same shape, as stretch.

---

## Steps

### Step 1 — Scaffold the file and open the SDK docs (10 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-108-labs/lab-02 && cd ~/mod-108-labs/lab-02
touch ai-sdk-ui-patterns-decoded.md
```

Paste in the scaffold:

```markdown
# AI SDK UI Patterns Decoded — Streaming, Tool-Call Lifecycle, Generative UI

Chapter references: `05-handoff-contract-dev-mode-and-done-done.md`,
`06-plugins-widgets-and-vercel-ai-sdk-ui.md`,
`07-ai-prototype-quality-audit-and-role-drift.md`.

Primary source: Vercel AI SDK UI docs (https://ai-sdk.dev/docs/ai-sdk-ui/overview).

Decode date: <YYYY-MM-DD>.

## Pattern 1 — Streaming message rendering

### Source
- SDK docs section:
- Hook / component named:
- The one sentence I would paste into a spec that references this pattern:

### States
- <streaming-active>:
- <streaming-cancelled>:
- <streaming-complete>:
- <streaming-errored>:
- <idle-waiting-for-user-input>:

### Content
- Pre-streaming placeholder (e.g., "Model is thinking…"):
- Mid-streaming content shape:
- Post-streaming "regenerate" / "copy" affordances:
- Cancelled-partial-message presentation:

### Interaction
- Autoscroll behaviour:
- Cancel affordance (keyboard + mouse):
- Regenerate affordance:
- Scroll-away-from-bottom behaviour:

### Accessibility
- Live-region announcement for streamed tokens:
- Focus management on cancel / regenerate:
- Keyboard reachability of all affordances:
- Reduced-motion treatment of streaming animation:

### Instrumentation
- Events the SDK emits (or expects you to emit):
- Payload shape:

### Acceptance
- One-sentence "this is done-done" criterion:

## Pattern 2 — Tool-call lifecycle

### Source
- SDK docs section:
- Hook / component named:
- The one sentence I would paste into a spec that references this pattern:

### States
- <proposed>:
- <awaiting-approval>:
- <executing>:
- <complete>:
- <failed>:

### Content
- The tool-call summary shown in each state:
- Approve / reject affordance copy:
- Error message shape on failed:

### Interaction
- Approve / reject keyboard behaviour:
- Result-expand-on-complete behaviour:
- Retry-on-failed behaviour (if any):

### Accessibility
- Lifecycle state announced via live region:
- Approve / reject buttons as real <button>:
- Focus order through the card:

### Instrumentation
- tool_call_proposed:
- tool_call_approved / tool_call_rejected:
- tool_call_completed / tool_call_failed:

### Acceptance
- One-sentence "this is done-done" criterion:

## Pattern 3 — Generative UI

### Source
- SDK docs section:
- Hook / component named:
- The one sentence I would paste into a spec that references this pattern:

### States
- <generating>:
- <rendered>:
- <interactive>:
- <errored>:

### Content
- Pre-generation placeholder:
- Rendered component's accessibility shape (is the generated chart / card / form still keyboard-accessible?):

### Interaction
- Whether generated components are interactive (e.g., form submit) or display-only:
- Chat-reply-vs-component-action disambiguation:

### Accessibility
- Generated component's semantic shape:
- Live-region announcement that a component (not just text) was rendered:

### Instrumentation
- generative_ui_component_rendered:
- Payload shape:

### Acceptance
- One-sentence "this is done-done" criterion:

## Synthesis — gaps the SDK leaves to design

- **Visual design gap:**
- **Content design gap:**
- **Product-specific tool-call cards gap:**

## Spec-reference snippet library

Three paste-able sentences for future specs.

1. Streaming:
2. Tool-call lifecycle:
3. Generative UI:
```

Then open the Vercel AI SDK UI docs in your browser at `https://ai-sdk.dev/docs/ai-sdk-ui/overview` <!-- needs-research: confirm current AI SDK UI docs root URL -->. From the overview, locate the sub-pages for the three hooks / patterns: `useChat` (streaming), tool calls, and generative UI. The chapter-06 section *"Patterns worth studying"* names the six patterns worth studying — streaming message rendering, tool-call lifecycle, generative UI, multi-modal input, persistence and resume, error states. Pattern 4 / 5 / 6 are stretch material in this lab.

**Expected output:** The scaffold file is created and the SDK docs are open in a browser tab. You have located the three sub-pages (or confirmed, from the overview, which hooks implement each of the three patterns).

### Step 2 — Decode Pattern 1: Streaming message rendering (20 min)

Open the `useChat` (or equivalent streaming-chat) example in the SDK docs. The chapter-06 streaming behaviour of interest is specifically:

> How the SDK streams tokens into a message bubble — the DOM-update shape, the autoscroll handling, the cancel button, the "regenerate" affordance.

Walk the example source, the docs around it, and any linked example app. For each sub-section of the pattern-1 scaffold, write what the SDK shows — in **design-spec language**, not SDK API language. The reader of your spec is an engineer who may or may not already know the SDK; the fragment should be legible either way.

**States** — five states to pin down:

- `streaming-active` — tokens actively arriving; the bubble grows per-token; a cancel affordance is live.
- `streaming-cancelled` — the user hit cancel; what remains? The partial message stays rendered (chapter-07 failure-mode-5 would catch this if it disappeared without acknowledgement); the regenerate affordance replaces the cancel affordance.
- `streaming-complete` — tokens stopped; regenerate (and copy, if present) affordances appear; the live-region announces completion.
- `streaming-errored` — a mid-stream error (rate limit, upstream API failure). What does the bubble look like? The SDK pattern typically shows the error inline with a retry CTA.
- `idle-waiting-for-user-input` — baseline composer state; relevant because the streaming lifecycle is bookended by it.

**Content** — note the SDK's placeholder copy where present (common defaults are "Thinking…" or similar) and flag it for the chapter-06-named gap: *the SDK does not write the microcopy, that is a design decision per [mod-104](../../mod-104-ai-specific-ux-patterns/)*. Do not borrow the SDK's placeholder as your product's voice; borrow the *slot* (there is a pre-streaming slot) but write the copy yourself.

**Interaction** — four interactions to pin down. The chapter-07 failure-mode-2 question — "have I walked every interactive element with keyboard, with incorrect input, and with the largest realistic data size?" — is the audit question; the fragment should answer it before the audit runs.

- Autoscroll — the SDK pattern autoscrolls while the user is at the bottom and stops autoscrolling if the user has scrolled up (so they are not yanked back down).
- Cancel — a keyboard-reachable `<button>`; often `Escape` is bound as a shortcut (verify from the example).
- Regenerate — appears post-streaming or post-cancel; the SDK pattern often places it inline below the message or in a hover affordance.
- Scroll-away-from-bottom — the "jump to latest" affordance that appears when the user has scrolled up and new tokens are streaming below the fold.

**Accessibility** — four accessibility concerns. The chapter-07 failure-mode-4 (accessibility) and chapter-05 WCAG 2.2 AA floor both apply here.

- Live region — streamed tokens into an `aria-live` region so screen-reader users hear the response (typically `aria-live="polite"`, not `assertive`).
- Focus management — on cancel, focus moves to regenerate (not lost); on regenerate, focus moves to the new message's region header.
- Keyboard reachability — every affordance reachable by `Tab`; focus-visible ring in both themes.
- Reduced motion — any streaming cursor / caret animation respects `prefers-reduced-motion: reduce`.

**Instrumentation** — note which events the SDK emits for you (completion of streaming, stop reason, token count) and which it expects the application to emit. Payload shape — the chapter-05 example used `{ surface: 'projects', variant: 'default' }`; the streaming equivalent is roughly `{ surface, model, stopReason, tokensIn, tokensOut, latencyMs, cancelled: boolean }`.

**Acceptance** — one sentence:

> "The streaming message bubble supports progressive token rendering, bottom-sticky autoscroll with a jump-to-latest fallback, a keyboard-reachable cancel and regenerate affordance, accessible live-region announcements, and `prefers-reduced-motion` respect — matching the AI SDK UI `useChat` reference example."

**The one-sentence spec-reference sentence** — the paste-able fragment:

> "Streaming behaviour matches AI SDK UI's `useChat` example, including bottom-sticky autoscroll, the cancel / regenerate affordances, and the live-region announcement; see [ai-sdk.dev/docs/ai-sdk-ui/chatbot](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot) <!-- needs-research: confirm current useChat / chatbot docs URL -->."

**Expected output:** Pattern 1's full scaffold section filled in. Total ~300–400 words. Every sub-section is answered in design-spec language; the SDK API names (`useChat`, `onFinish`, etc.) appear only in the *Source* line and the *Spec-reference sentence*, not as the content of the states / interaction / accessibility cells.

### Step 3 — Decode Pattern 2: Tool-call lifecycle (20 min)

Open the SDK's tool-call example. The chapter-06 pattern of interest is:

> A tool call begins as a "the model wants to call this tool" state, moves through "awaiting user approval" (if gated), then "executing", then "complete" with a result rendered as a sub-component.

The five lifecycle states — **proposed → awaiting-approval → executing → complete → failed** — are explicitly listed in chapter 05's AI-aware component spec section. Decode what the SDK shows for each.

**States** — the five above. For each, note what the SDK shows in its example card: a model icon and the proposed tool name on `proposed`; an inline approve/reject surface on `awaiting-approval`; a spinner and the tool name on `executing`; a collapsible result component on `complete`; an inline error with retry (if present) on `failed`. Chapter-07 failure-mode-6 (mishandled trust surfaces) flags "a tool-call card that shows an executing state and a complete state but no failed state" — walk the SDK example and confirm all five exist in the pattern (if any is absent, flag it as a gap your spec must fill explicitly).

**Content** — the SDK's example uses engineer-leaning copy ("Call `getWeather`"). The chapter-06 gap applies: *the product-specific tool-call card is yours to design per [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/)*. Your spec must author the user-facing copy ("The model wants to search your inbox"), the approve / reject button labels in the product's voice, and the error message shape.

**Interaction** — three pins.

- Approve / reject — real `<button>` elements, keyboard-reachable, `Enter` and `Space` activate.
- Result-expand-on-complete — the complete-state card expands the result inline; the chapter-05 AI-spec note about tool-call cards having "multiple states and the spec must enumerate them all" is the engineer-facing summary.
- Retry-on-failed — if the SDK example shows a retry, capture its behaviour; if not, mark it as a gap for your product's spec to decide.

**Accessibility** — lifecycle announcements via live region (as each state transitions, the live region announces "Tool call executing" / "Tool call complete" / "Tool call failed"); focus order through the card (icon → title → approve → reject → result-expander); real `<button>` semantics on the approve/reject affordances (not `<div onClick>`); role attributes on the result-rendered sub-component matching whatever the result actually is (a table, a chart, a card).

**Instrumentation** — the chapter-05 example instrumentation for the EmptyState is a two-event shape (`empty_state_shown`, `empty_state_cta_clicked`). The tool-call equivalent is a five-event shape — one per lifecycle transition — typically:

- `tool_call_proposed` — payload `{ toolName, args, conversationId }`.
- `tool_call_approved` or `tool_call_rejected` — payload includes the above plus `latencyMsToDecision`.
- `tool_call_started` — payload includes tool name and arguments actually sent to the backend.
- `tool_call_completed` or `tool_call_failed` — payload includes result shape (or error code), `latencyMsToComplete`.

Capture which of these the SDK emits for you (via hook callbacks like `onToolCall`) and which your application is expected to emit.

**Acceptance** — one sentence:

> "The tool-call card supports all five lifecycle states (proposed, awaiting-approval, executing, complete, failed), with keyboard-reachable approve / reject, a live-region announcement per transition, a real-`<button>` semantic on all affordances, and a five-event instrumentation shape matching the chapter-05 AI-aware spec addition."

**The one-sentence spec-reference sentence:**

> "Tool-call lifecycle matches AI SDK UI's tool-call example — all five states (proposed, awaiting-approval, executing, complete, failed) are rendered; the product-specific card copy and visual design are defined in this spec per [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/)."

**Expected output:** Pattern 2's full scaffold section filled in. Total ~300–400 words. The spec-reference sentence is specifically shaped to tell the engineer "the lifecycle is standard; the content and design are our product's" — which is the chapter-06 framing of the SDK's role.

### Step 4 — Decode Pattern 3: Generative UI (15 min)

Open the SDK's generative-UI example. The chapter-06 pattern of interest is:

> The pattern where an assistant's response is not just text but a rendered React component (a chart, a form, a card). The SDK's "generative UI" examples are the richest open-source reference for this.

This pattern is thinner than the first two; keep the decode shorter.

**States** — four states.

- `generating` — a placeholder renders while the model decides which component (and which props) to produce.
- `rendered` — the component is on-screen but not yet interacted with.
- `interactive` — the user has clicked / filled / submitted the component (if it is interactive, e.g., a form).
- `errored` — the component failed to render (bad props, upstream error).

**Content** — the pre-generation placeholder is a slot — the SDK does not write the copy. Flag the chapter-06 content-design gap here specifically; the microcopy ("Preparing a chart for you…") is yours per [mod-104](../../mod-104-ai-specific-ux-patterns/).

**Interaction** — the key disambiguation chapter-07 flags for this pattern: **is a user action on the generated component a chat-reply (sent to the model) or a local action (handled client-side)?** The SDK example will show one or the other; capture which. Your spec must be explicit: a form submit on a generated form, for example, should either produce a new model turn or produce a local effect — but not both silently.

**Accessibility** — the generated component must carry its own accessibility shape (a generated form has labels, a generated chart has an accessible table alternative, etc.). The chapter-07 failure-mode-4 (accessibility) check applies in full; the live-region announcement should note that a *component* was rendered, not just text, so screen-reader users know the chat turn included a rich surface.

**Instrumentation** — `generative_ui_component_rendered` with payload `{ componentType, props-summary, conversationId }`; separately, interactions on the generated component instrument according to the component's type (form submits emit a form-submit event; chart hovers do not necessarily instrument; the spec should name which).

**Acceptance** — one sentence:

> "The generative-UI surface renders a non-text component in the assistant's response with its own accessible shape, a pre-generation placeholder, explicit chat-reply-vs-local-action disambiguation on user interaction, and `generative_ui_component_rendered` instrumentation — matching the AI SDK UI generative-UI reference example."

**The one-sentence spec-reference sentence:**

> "Generative UI follows AI SDK UI's generative-UI example; the product-specific component shapes (`WeatherCard`, `BookingForm`, etc.) are defined individually in their own specs per [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/)."

**Expected output:** Pattern 3's full scaffold section filled in. ~200–300 words; thinner than patterns 1 and 2 because the SDK's generative-UI surface is itself a thinner reference pattern.

### Step 5 — Synthesis: the three gaps the SDK leaves to design (10 min)

Fill in the synthesis section. Chapter 06 names three explicit gaps:

**Visual design gap.** The SDK's examples are stylistically neutral — grey message bubbles, generic placeholder copy, a demo-shaped tool-call card. They do not tell you what the chat bubble should look like in your brand. For *your* product:

- What is the `MessageBubble`'s shape in your brand's visual language? (Serif / sans; corner radius; contrast against surface.) — reference [mod-106](../../mod-106-founding-stage-brand-identity/) and your tokens.
- What is the tool-call card's visual identity? (A compact chip? A two-row expandable card? A sidebar-pinned surface?) — the chapter-07 failure-mode-1 (generic layout) is exactly what you are defending against here.

**Content design gap.** The SDK streams tokens; it does not write the microcopy. For *your* product:

- Pre-streaming placeholder — "Model is thinking…" is the default; what is your product's voice? "One moment." / "Reading your document…" / nothing at all? Reference [mod-104](../../mod-104-ai-specific-ux-patterns/) and your voice doc.
- Refusal and safe-completion messages — the SDK pattern has a slot; you write the copy.
- Error states — when the model refuses, when the API returns an error, when the user's input is blocked by a safety layer — three distinct messages, three distinct voices.

**Product-specific tool-call cards gap.** The SDK gives you the lifecycle; the shape of the `BookMeetingToolCard` / `SearchInboxToolCard` / `SendEmailToolCard` is yours to design per [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/). Each one gets its own spec doc (chapter 05) with its own states, content, interaction, accessibility, instrumentation, acceptance. The SDK's lifecycle is the parent shape; each card is a child.

Write one short paragraph for each gap, in your product's terms.

**Expected output:** Three synthesis paragraphs. Each one answers "where does the SDK stop and where does the design start for *my* product?" in a way that is actionable by the end of the week.

### Step 6 — The spec-reference snippet library (5 min)

Fill in the three paste-able sentences. These are the compressed artefact — the whole point of the lab is that any future AI-aware spec you write can borrow one or more of these verbatim, saving fifteen minutes per spec and improving the engineer's legibility of the reference.

Shape:

```markdown
## Spec-reference snippet library

1. **Streaming.** "Streaming behaviour matches AI SDK UI's `useChat`
   example, including bottom-sticky autoscroll, the cancel / regenerate
   affordances, and the live-region announcement; see
   ai-sdk.dev/docs/ai-sdk-ui/chatbot. Product-specific copy, visual shape,
   and model-specific instrumentation are specified above."

2. **Tool-call lifecycle.** "Tool-call lifecycle matches AI SDK UI's
   tool-call example — all five states (proposed, awaiting-approval,
   executing, complete, failed) are rendered with a keyboard-reachable
   approve / reject and a live-region announcement per transition; the
   product-specific card content, approve / reject copy, and error
   message shape are specified above per mod-105."

3. **Generative UI.** "Generative UI follows AI SDK UI's generative-UI
   example; this spec defines the specific component shape rendered
   inline in the assistant's response (<name>), its interaction mode
   (chat-reply vs. local-action), and its own accessibility and
   instrumentation shape."
```

These three sentences — tightened to your own voice — are the output of the whole lab. Pin them in your design-ops doc; paste them into any AI-aware spec from here on.

**Expected output:** Three paste-able sentences in the file. Each one is **under 50 words** and legible to an engineer who may not yet know the SDK.

### Step 7 — Checkpoint (5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three patterns have every sub-section filled in (states, content, interaction, accessibility, instrumentation, acceptance, source, spec-reference sentence).
- [ ] The *states* list for each pattern names at least four states; pattern 2 (tool-call lifecycle) names all five (proposed, awaiting-approval, executing, complete, failed) — chapter-05 explicitly requires all five.
- [ ] The *content* sub-section for each pattern **flags the content-design gap** rather than borrowing the SDK's default placeholder as your product's voice. Chapter-06 and chapter-07 failure-mode-3 both insist on this.
- [ ] The *accessibility* sub-section for each pattern names a live-region treatment and respects the chapter-05 WCAG 2.2 AA floor (focus-visible, keyboard, labels, reduced motion).
- [ ] The *acceptance* sub-section for each pattern is one sentence and would survive paste into a chapter-05 spec doc's acceptance section as-is.
- [ ] The synthesis section names all three chapter-06 gaps (visual design, content design, product-specific tool-call cards) and writes one paragraph per gap in your product's terms.
- [ ] The spec-reference snippet library has three paste-able sentences, each under 50 words.
- [ ] The whole deliverable fits in 3–4 pages of Markdown and reads in ten minutes.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Decode three more patterns.** Chapter 06 names six patterns worth studying — the three above plus **multi-modal input** (pasting an image into chat; attaching a PDF; recording voice), **persistence and resume** (serialising a conversation and resuming it; reloading history on page refresh without breaking streaming), and **error states** (model refused, API error, safety-block). Each additional decode is 15–20 minutes and roughly doubles the lab's reusable output. The error-states decode is particularly valuable because chapter-07 failure-mode-6 (mishandled trust surfaces) overlaps heavily with it.
- **Audit one of your own existing specs against the decoded patterns.** Pick a `MessageBubble` or `ToolCallCard` spec from your `docs/specs/` folder — or the one you wrote in [exercise-05](../exercises/exercise-05-figma-dev-mode-handoff-contract.md) — and walk it against the three decoded fragments. How many states does it name? Does it reference the SDK explicitly? Would an engineer reading it know which slots are standardised and which are yours? Capture the specific gaps as a one-page spec-review note.
- **Decode the related references.** Chapter 06 names three further reference libraries worth knowing — [CopilotKit](https://www.copilotkit.ai/) <!-- needs-research: confirm current CopilotKit URL -->, [LangChain agent-UX patterns](https://langchain.com/) <!-- needs-research: confirm LangChain agent-UX pattern URL -->, and the [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) <!-- needs-research: confirm current Anthropic Cookbook URL -->. Do a lite 15-minute decode of one of them in the same shape (states → content → interaction → accessibility → instrumentation → acceptance) and note where it diverges from Vercel AI SDK UI. Often the gap is a non-chat shape (agent-in-context surface, tool-use notebook) that the chat-shaped SDK does not cover.
- **Pair the decode with a Vercel-stacked engineer** on your team. Walk them through your three decoded fragments and ask: "If you were implementing a `MessageBubble` from this fragment, what is missing or wrong?" Capture the feedback; it is a real signal about the handoff value of the fragment. Chapter 06 argues this kind of engineer-legibility check is the *point* of the SDK-referencing discipline.
- **Compress the three spec-reference sentences further.** Each is under 50 words; can each be under 25? The founding-stage spec doc is 1–2 pages; a sentence that pulls its weight in the spec needs to be *short*. Rewrite each sentence to half its length without losing the engineer-legible reference, and note which one resists compression (usually the tool-call lifecycle sentence, because the five states are irreducibly plural).
- **Update the design-engineer-hybrid contract** in `DESIGN_SYSTEM.md` (per chapter 04) with a one-line reference to this decode: "When shipping an AI-aware component via Cursor, the design decision refers to the decoded fragments in `docs/notes/ai-sdk-ui-patterns-decoded.md`; if the spec refers to an SDK pattern not yet decoded, decode it first." That sentence closes the loop between chapter-04's designer-ships lane and chapter-06's SDK-referencing discipline.

## What this lab is not

- **It is not [exercise-05](../exercises/exercise-05-figma-dev-mode-handoff-contract.md).** Exercise-05 prepares **one complete handoff package** for a real component — Dev Mode frame with every state and every token bound, spec doc with all sections, done-done checklist, pre-handoff review with the implementing engineer. This lab decodes **three canonical AI-aware patterns from the SDK** into reusable spec fragments that any future handoff package references. Doing both produces a real handoff (exercise-05) and a reusable SDK-reference library (this lab) that accelerates every subsequent handoff.
- **It is not [exercise-06](../exercises/exercise-06-ai-prototype-quality-audit-rubric.md).** Exercise-06 tunes the eight-point rubric to your product and runs it against three real prototypes. This lab reads the SDK docs and decodes patterns into fragments. The two complement each other — the audit rubric *catches* the chapter-07 failure modes; the decoded fragments *prevent* them by specifying the right behaviour upfront.
- **It is not an SDK tutorial.** The lab does not teach you how to install `@ai-sdk/react`, how to call `useChat`, or how to configure a streaming endpoint. Those are engineering tasks; the engineer who merges your spec does them. The lab trains the design-side reading muscle — *what the SDK pattern shows*, in design-spec language.
- **It is not a design-system handoff for the SDK.** The SDK does not have a design system; it has a stylistically-neutral reference. You are not decoding colour tokens or type scales; you are decoding state surfaces, interaction behaviours, accessibility treatments, and instrumentation shapes.
- **It is not [mod-104](../../mod-104-ai-specific-ux-patterns/) or [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/).** Those modules teach the AI-UX pattern language from the design side (what should the surfaces *be*). This lab teaches the SDK-referencing discipline from the handoff side (how do you write a spec that lands cleanly with an engineer who already knows the SDK). Both are needed; one is not a replacement for the other.
- **It is not research.** Three decoded patterns from one SDK is a local reference artefact, not a published comparison of AI-UX reference libraries.
