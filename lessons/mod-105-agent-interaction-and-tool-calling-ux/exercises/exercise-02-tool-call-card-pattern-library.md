# exercise-02: Tool-Call Card Pattern Library

**Estimated effort:** 3 hours

## Objective

Produce a tool-call card pattern library for one agent product you design. Cover five tool types at three altitudes (collapsed, expanded, in-progress), plus the error states, plus the authorisation-gate pattern at each of five impact tiers. The deliverable is a Figma / slide / page library that an engineer or a sibling designer can pick up and implement without re-deriving the rules from [chapter 02](../02-tool-call-ui-and-authorisation.md).

## Prerequisites

- Read [chapter 02 — Tool-Call UI, Previews, and Authorisation Gates](../02-tool-call-ui-and-authorisation.md).
- Familiarity with at least one working agent product that exposes tool calls to the user ([Claude's tool-use UI](https://claude.ai/), [ChatGPT's search / analysis chips](https://openai.com/index/introducing-chatgpt-search/), [Cursor's file-edit and terminal cards](https://www.cursor.com/), [Perplexity's source cards](https://www.perplexity.ai/)).
- Skim the [Model Context Protocol (MCP) spec](https://modelcontextprotocol.io/) for the tool-definition shape your cards will render.
- [NN/g — Confirmation Dialogs](https://www.nngroup.com/articles/confirmation-dialog/) and [WAI-ARIA alertdialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/) for the approval-gate construction.

## Problem statement

The product you are designing for is up to you — a research-and-write assistant, a shopping assistant, a developer code agent, an operations-ops agent, a healthcare-triage prototype. Pick one and commit; the altitude (consumer / prosumer / developer per [chapter 06](../06-consumer-prosumer-devtool-depth-cap.md)) shapes the defaults in your library.

Your deliverable is a pattern library — a reusable set of cards and gates — not a product flow. Each pattern has to render well in isolation (a sibling designer can drop it into any transcript) and consistently (the five tool types feel like family).

## Requirements

### Part 1 — tool-type catalogue (~20 min)

Name the **five tool types** your library covers. Must include at least one from each of these categories:

- **Read-only tool** — web search, file read, database SELECT, knowledge-base lookup.
- **Low-impact write** — scratchpad note, local file edit, local calculation output.
- **Reversible side-effect** — draft message, tentative calendar event, flagged record.
- **Irreversible / external side-effect** — send email, post to Slack, commit to repo, publish.
- **Destructive or financial** — delete data, charge card, send money, drop table.

For each, write a one-line description of what the tool *does* and what its *typical argument shape* looks like (fields, sensitive values, expected result shape). This is the schema the cards will render.

### Part 2 — the card library (~80 min)

For each of your five tool types, produce three card states:

- **Collapsed.** One line, scannable in 0.3 s. Icon, title, status.
- **Expanded.** The full parameters and result. Plain language where possible; structured form for compound inputs; mask + reveal for sensitive values.
- **In-progress.** Streaming / running. Spinner or skeleton; the call's title visible; a cancel affordance for long-running tools.

Then, for each tool type, produce **one error-state variant** covering one of:

- Tool errored (surface the error message in human terms).
- Tool timed out (ambiguous outcome — surface the ambiguity).
- Unexpected result shape (yellow-flag the suspicious result).
- Rate-limited or quota-exhausted.
- Permission denied (with a route to escalate).

Total: **5 tool types × 3 altitudes + 5 error variants = 20 cards.**

The cards should share a consistent frame, iconography palette, and status affordance so a reader sees them as a family. If they do not, your library is a set of one-offs, not a library.

### Part 3 — the five-tier authorisation gate (~60 min)

Produce **one authorisation-gate mockup per impact tier** from chapter 02:

| Tier | Example action your library would gate |
|------|-----------------------------------------|
| 0 — read-only | None (narrated card from part 2; include the narration pattern) |
| 1 — low-impact write | With undo chip |
| 2 — reversible side-effect | With undo timer |
| 3 — irreversible or external | Explicit approve / reject |
| 4 — destructive or financial | Explicit approve + secondary confirmation (type-to-confirm, re-auth, 2FA) |

For each gate (tiers 2–4), the mockup must include:

- The specific action name, target, and payload (not generic).
- Equal visual weight for approve and reject.
- The counterfactual (what happens on reject).
- The approval scope (this call / all this session / all for this tool type).
- For tier 4, the secondary-confirmation UI (what the user has to type / re-auth / 2FA with).

Then produce one more state: the **auto-accept toggle surface**. A visible chip or header element that marks "auto-accept on"; the keyboard shortcut and visual affordance to exit; the tier-4 escalation callout ("even in auto-accept, tier-4 actions still require approval").

### Part 4 — accessibility and implementation note (~30 min)

Annotate the library with:

- **Screen-reader behaviour** per card state. Collapsed cards are list items; expanded cards are regions; approval dialogs are `alertdialog`s with focus trap.
- **Live-region strategy** for status changes (running → succeeded → failed): polite, not assertive.
- **Keyboard parity.** Every action available by mouse (expand, approve, reject, copy, "show raw", "report issue") must be reachable from the keyboard with a visible focus indicator.
- **One-page implementation note** (plain text) addressed to an engineer: what MCP fields drive which card fields; where the model's narration should and shouldn't override the card metadata; what the retry-and-diff behaviour should be.

## Starter guidance

- **Pick a scope that isn't too broad.** A shopping agent that can do everything will produce a library that compromises; a shopping agent with five specific tool types is a better exercise.
- **Rip from the real references, then diverge.** Study Claude's cards, Perplexity's cards, Cursor's cards — figure out what works and what doesn't for your altitude.
- **Error states are the thing most libraries skip.** Yours shouldn't. A product that treats errors as first-class is already more trusted than one that treats them as exceptions.
- **The approval UX is a legal / safety surface.** The payload must be fully shown. A gate with a truncated preview is a design failure and, for financial actions in many jurisdictions, a legal failure.
- **Keep the cards small.** A card that fills half the screen is not a card. Aim for every card in part 2 to fit under 140 px tall in its collapsed form.

## Acceptance criteria

The deliverable is complete when:

- Part 1 names five tool types spanning the five impact tiers with described argument shapes.
- Part 2 has 20 cards (5 × 3 altitudes + 5 error states), consistently framed, with sensitive values masked by default.
- Part 3 has one gate mockup per tier (tiers 2–4 with full UI), plus an auto-accept toggle surface with escalation callout.
- Every approval gate surfaces: action, target, full payload, equal-weight approve/reject, counterfactual, scope, and (tier 4 only) secondary confirmation.
- Part 4 annotates every card with screen-reader behaviour, live-region strategy, and keyboard parity, and includes the one-page engineer implementation note.
- A sibling designer could copy the library into a new product and ship a consistent tool-call surface without consulting you.

## Stretch goals

- **Add a sixth tool type: a long-running agent-sub-task** (an agent that spawns a child agent for a multi-step side quest) and design the collapsed/expanded card for it. This is where MCP and agent-to-agent architecture meet; see [chapter 03](../03-run-trace-replay-and-interrupt.md) for the run-surface treatment.
- **Red-team the library against prompt injection.** For each tool type, write one scenario where the agent is tricked by read-content into firing the tool with wrong arguments. Then show which of your card states would and would not make the attack visible.
- **Prototype the collapsed/expanded cards in code** using [React Server Components](https://react.dev/reference/rsc/server-components) or [Vercel AI SDK UI](https://sdk.vercel.ai/docs/ai-sdk-ui/overview). The engineering value of the library doubles when it is codable, not just drawable.
- **Produce a one-page coordination memo** addressed to the peer [`ai-risk-engineer-learning`](../../../../ai-risk-engineer-learning/) team naming the per-tier policy the backend must enforce for the library to be safe. The memo is the hand-off artefact from design to guardrail-engineering.
