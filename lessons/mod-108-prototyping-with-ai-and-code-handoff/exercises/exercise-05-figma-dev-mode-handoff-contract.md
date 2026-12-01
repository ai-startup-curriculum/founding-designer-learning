# exercise-05: Figma Dev Mode Handoff Contract

**Estimated effort:** 2 hours

## Objective

Produce **one complete handoff package** for a component engineering is going to implement — Dev Mode frame prepared, spec doc written, acceptance checklist drafted, 'done-done' definition agreed — following the contract from chapter 05. The exercise is the muscle-building for every task where engineering is shipping the code and you are specifying it.

The exercise is scoped to a *single component* so the loop fits in two hours. The same pattern scales to features and flows with more effort.

## Prerequisites

- Read [chapter 05 — The Handoff Contract](../05-handoff-contract-dev-mode-and-done-done.md).
- Your Figma file from [mod-107 exercise 02](../../mod-107-design-system-and-tokens-at-small-team-scale/exercises/exercise-02-figma-variables-and-component-set-hygiene.md), with variables bound and primitives available.
- A product repo with [Figma Code Connect](https://www.figma.com/developers/code-connect) <!-- needs-research: confirm current Figma Code Connect docs URL --> wired up (optional but strongly recommended; name the status in the reflection).
- An engineer on your team who will actually implement the component (so the handoff is real, not hypothetical).

## Problem statement

The founder asked for a `ConversationHistory` panel in the sidebar — a list of recent agent-chat sessions, newest first, with search, selection, and a "new conversation" CTA. The scope is three days of engineering work. You are not shipping the code; you are specifying it. The handoff decides whether the component arrives in product in week one or week three.

(Substitute any component from your product that is at the scale of "roughly three days of engineering work" and that you are currently handing off or about to hand off. The scenario above is a concrete placeholder.)

## Requirements

### Part 1 — the Figma Dev Mode preparation (~30 min)

In Figma:

- **Draw every state.** Default (populated with real-looking data), empty, loading, error, search-active-with-results, search-active-no-results. Six states minimum.
- **Bind every value to a token.** Click each element; verify the Fill, Text, and Stroke values are variables, not raw hex. If any is a raw value, fix it. The chapter-05 Discipline 1 is non-negotiable.
- **Customise the Dev Mode code preview.** If you have [Figma Code Connect](https://www.figma.com/developers/code-connect) <!-- needs-research: confirm Figma Code Connect URL --> wired, verify the generated code snippet for each primitive matches your real shadcn JSX (`<Button variant="default">New conversation</Button>`, not a generic CSS declaration). If you don't have Code Connect wired, at least verify Dev Mode shows the component with its named variants and token values.
- **Mark the frame as "Ready for dev"** (or tag with `[READY]`). Add a cover-note at the top of the frame: product context, states covered, link to the spec doc, engineering ticket.
- **Capture the Dev Mode URL.** This is the URL you'll link from the ticket — opens in Dev Mode directly.

### Part 2 — the spec doc (~45 min)

Write the spec doc in `docs/specs/conversation-history.md` (or wherever your specs live), using the template from chapter 05. Sections:

- **Header.** Owner (design), owner (engineering), Figma frame link, ticket, milestone, status.
- **What this is.** One paragraph.
- **States.** Every state drawn in part 1, named and described. For states with content, name the source of truth for the content (an API endpoint, a hard-coded list, a user setting).
- **Content.** Every piece of microcopy, in your product's voice. Headlines, empty-state descriptions, CTA labels, error messages, button tooltips.
- **Interaction.** Keyboard shortcuts, hover behaviour, click behaviour, drag behaviour (if any), focus movement.
- **Accessibility.** Specific semantic requirements — this is a `nav` landmark, items are a `listbox` or an ordered list, headings use the right level, the search input has an associated label, keyboard traps are avoided.
- **Instrumentation.** The events to fire (`conversation_opened`, `conversation_history_searched`, `conversation_history_new_clicked`), with their payloads.
- **Acceptance checklist.** A list of `[ ]` items the engineer ticks at the end of implementation.
- **Non-goals.** What this spec does *not* cover. "The `Conversation` detail view is spec PROJ-125." "Multi-select for bulk actions is out of scope for v0.1."

Target: one to two pages. If it's more, the scope is too big; split into two specs.

### Part 3 — the 'done-done' definition for this component (~15 min)

Edit `DESIGN_SYSTEM.md` (or `CONTRIBUTING.md`) to include the ten-item 'done-done' checklist from chapter 05, if it does not already exist. Confirm every item applies to this handoff. If one doesn't (e.g., the component has no instrumentation), note it explicitly in the spec rather than silently dropping it from the checklist.

### Part 4 — the pre-handoff review (~15 min)

Walk through the Figma frame and the spec doc with the engineer who will implement, before implementation starts. Ten-to-fifteen minutes. Walk them through:

- The frame in Dev Mode.
- The spec doc, section by section.
- The checklist.
- Any decisions that are ambiguous or expensive.

Capture the engineer's questions. For each question:

- If it is a spec bug (the spec is unclear or wrong), fix the spec in-session.
- If it is a legitimate implementation decision (e.g., "should we render this with virtualisation or just with pagination at 50?"), delegate to the engineer but note the decision in the spec after they decide.
- If it is a design question that was elided, answer it now.

The pre-handoff review takes 15 minutes and typically saves hours of post-merge rework. Skipping it is the single most common handoff mistake.

### Part 5 — the handoff reflection (~15 min)

After implementation starts (not for the exercise completion, but before your next spec), write a short reflection in `docs/notes/handoff-log.md`:

- **What the engineer asked about during implementation.** Specifically, things not in the spec that they had to ask you for. Those are the gaps in the spec template; update the template.
- **What drifted from the spec.** Any decisions the engineer made that diverged from the spec, and why. The divergences are either "the spec was wrong, update the spec" or "the spec was right, revise the implementation", but they are never "hope nobody notices".
- **The elapsed-time check.** Spec time vs implementation time. Spec time should be 10–20% of implementation time. If it's less, the spec is thin; if it's more, the spec is too long.
- **The 'done-done' delta.** Which items on the checklist took longer than expected to tick? Are there items worth adding to the checklist for next time?

The reflection goes in a running log. Over a quarter, the log is the record that refines the handoff template.

## Starter guidance

- **The spec doc is for the engineer, not for you.** Write in sentences, with examples. Resist the urge to use designer-shorthand ("8pt grid, elevation 2, radius md") that the engineer will have to translate. The tokens are named; use their names.
- **The pre-handoff review is the cheapest insurance in the handoff loop.** 15 minutes beats a week of rework. Do it every time.
- **Resist adding sections to the spec template.** If the template grows past the structure in chapter 05, it will stop being written. Add a section only if you've seen the same gap three times across specs.
- **Keep the frame in Figma, keep the words in the spec.** The spec doc with embedded screenshots is a smell — the Figma frame is the source of truth for visuals. The spec should link the frame, not duplicate it.
- **Bind every token in Figma before the pre-handoff review.** The one time you skip this is the one time the engineer renders `#F8FAFC` and the token shifts under them a week later.
- **Non-goals are a load-bearing section.** The thing you don't spell out as out-of-scope is the thing the engineer will decide for you. Writing the non-goals saves the "wait, I thought we were doing X" conversation.
- **Instrumentation gets forgotten.** If you don't name the events in the spec, they won't be in the shipped component, and you'll discover the gap at the first PM data review. Name them.

## Acceptance criteria

The deliverable is complete when:

- A Figma frame exists with six or more states drawn, every value bound to a token, Dev Mode code preview showing real shadcn snippets (or an explicit note on the Code Connect status).
- A spec doc exists in the repo (`docs/specs/<component>.md`), matching the template from chapter 05, with all sections filled.
- Microcopy for every state is written in your product's voice (not "Error occurred. Please try again").
- Accessibility requirements are named at the semantic level (landmark, role, heading level, keyboard semantics).
- Instrumentation events are named with payloads.
- A 'done-done' definition exists in `DESIGN_SYSTEM.md` and applies cleanly to this component.
- A pre-handoff review has happened with the real implementing engineer; their questions have been captured and resolved.
- A handoff reflection section is started in `docs/notes/handoff-log.md` (will be completed after implementation).

## Stretch goals

- **Wire Figma Code Connect fully** for the primitives your spec uses — `Button`, `Input`, `Dialog`, `Card`, etc. Each one takes 10–20 minutes. The Dev Mode preview now shows real shadcn JSX for every primitive in every spec you ship, forever.
- **Record a 2-minute Loom** walking the spec. Some engineers prefer a video walkthrough to a written spec. Both are cheap; offering both is a small cost for meaningful clarity improvement.
- **Write a spec for the *next* component in advance.** The second spec usually reveals rough edges in the first: sections that should be reusable, questions that should always be asked. After the second spec, your template is better.
- **Run the acceptance review** on a previously-shipped component. Walk the running component against its spec; identify three gaps between what shipped and what was specified. The gaps are the cost of a weak handoff; the fix-list is the next sprint's polish backlog.
- **Add an AI-UX section to the spec template** — for components that have streaming, tool-call, refusal, or confidence surfaces. The AI-UX concerns from [mod-104](../../mod-104-ai-specific-ux-patterns/) and [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/) land as explicit sub-sections rather than scattered across the spec.
- **Adopt a structured issue template** in your repo's issue tracker that prompts for the spec sections. New spec-shaped issues inherit the structure; the engineer never opens a blank spec.
