# The Handoff Contract — Dev Mode, Spec, Acceptance, and Done-Done

## Why this chapter

Chapter 04 was about the lane where the designer ships the code directly. This chapter is the other lane: **everywhere engineering is shipping the code and the designer is specifying it**. Which, on a well-run founding team, is still the majority of the work.

The specific question this chapter answers: **what does a founding-stage handoff from design to engineering look like, such that the component engineering ships is the component the designer designed, with no second-guessing, no silent drift, and no post-merge rework?**

The pre-2020 version of this question had a mature answer: a Figma file plus a Zeplin / InVision spec plus a lot of Slack. The 2026 version is different because [Figma Dev Mode](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) <!-- needs-research: confirm current Figma Dev Mode guide URL --> absorbed Zeplin, because tokens flow from Figma to the repo through the pipeline from [mod-107 chapter 04](../mod-107-design-system-and-tokens-at-small-team-scale/04-tokens-studio-and-style-dictionary-pipeline.md), and because the design-engineer-hybrid overlap from chapter 04 means parts of the spec are now authored in code.

The handoff contract this chapter describes has four pieces.

- **The Dev Mode handoff.** Figma Dev Mode as the primary spec surface for visual and interaction decisions.
- **The spec document.** A short written companion that holds the things Dev Mode cannot — states, edge cases, content, instrumentation, acceptance criteria.
- **The acceptance review.** The ritual at the end of implementation where the designer confirms the shipped component matches the spec.
- **The 'done-done' definition.** Written down, agreed with engineering: when is a component actually finished?

The chapter closes with the **accessibility floor** that lives inside the contract — the minimum WCAG 2.2 AA bar every handoff enforces (full treatment in [mod-109](../mod-109-accessibility-and-inclusive-design/)).

## Why the handoff still matters in the AI-tool era

Two counter-arguments the Founding Designer will hear:

- **"Figma Dev Mode is the handoff; we don't need a spec doc."** Partly true. Dev Mode has absorbed much of the visual-spec work — spacing, colour tokens, type tokens, component variants, CSS code preview. But Dev Mode does not know about states (empty, loading, error, degraded), content requirements (what copy goes where), accessibility expectations (focus order, ARIA roles), or instrumentation (what to track). Those live in the spec doc.
- **"The designer just ships the code now, so handoff is dead."** Chapter 04 handled this. Designer-ships is a scoped lane; most components still ship through engineering. The handoff is not dead; it is the dominant workflow.

The handoff is the shape through which **design decisions become durable products**. A thin, disciplined handoff saves a week of post-merge rework per quarter. A sloppy handoff produces a product that drifts from the design file daily and a design file that drifts from the product monthly.

## The Dev Mode handoff — Figma as spec surface

### What Dev Mode is

[Figma Dev Mode](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) <!-- needs-research: confirm current Figma Dev Mode guide URL --> is a view mode inside Figma — toggle from the toolbar, or open a file in Dev Mode by default. Properties:

- **Inspect any element** — see its dimensions, spacing (as autolayout values), colour (as a token if one is bound), typography (as a type-style token), shadow, radius.
- **Code preview.** Dev Mode generates a code snippet in your language of choice. Out of the box this is a generic CSS or React snippet; **this is one of the two settings worth customising** (see below).
- **Section-based inspection.** You can mark a section of the file as "Ready for dev" or hand off a specific frame. Engineers get a persistent link they can return to.
- **Component linking.** A Figma component can be linked to a source-code location (a GitHub URL, a Storybook URL, a docs URL). Click the component in Dev Mode, land in the repo.
- **Variables inspection.** A frame using your tokens via variables shows the token name, not the raw hex value. `--color-bg-primary`, not `#F8FAFC`.

Dev Mode is the first surface of the handoff. The designer prepares the file; the engineer opens Dev Mode and reads. Three preparation disciplines on the designer's side:

### Discipline 1 — bind tokens, never raw values

Every colour, type size, spacing value, and radius in a hand-off-ready Figma frame should be a **bound variable**, not a raw value. Dev Mode shows bound variables by name (`color-bg-primary`); it shows raw values as hex (`#F8FAFC`). An engineer reading `color-bg-primary` writes `className="bg-bg-primary"`; an engineer reading `#F8FAFC` writes `className="bg-[#F8FAFC]"` (which is an arbitrary-value class and bypasses the token system — see [mod-107 chapter 05](../mod-107-design-system-and-tokens-at-small-team-scale/05-shadcn-radix-tailwind-default-stack.md)).

Audit the frame before marking it ready: click each element, verify the colour, type, spacing are bound to variables. [mod-107 chapter 02](../mod-107-design-system-and-tokens-at-small-team-scale/02-figma-variables-and-component-hygiene.md) has the full variable hygiene story.

### Discipline 2 — customise the code preview

Dev Mode's default code preview is generic. Its most useful feature for a founding team on shadcn/Radix/Tailwind is the **code connect** (or equivalent) feature: map a Figma component to a real code snippet in your repo, and Dev Mode shows that snippet instead of generic CSS.

So when the engineer inspects the `Button` component in Figma, Dev Mode shows:

```tsx
<Button variant="destructive" size="sm">Delete</Button>
```

instead of a wall of CSS declarations the engineer has to translate.

Setting this up takes 10–20 minutes per primitive the first time ([Figma Code Connect documentation](https://www.figma.com/developers/code-connect) <!-- needs-research: confirm current Figma Code Connect docs URL -->); after that every handoff of a Figma frame built from those components shows the correct code at inspect time.

### Discipline 3 — mark the ready section, link the ticket

A frame in progress is not ready for engineering. A frame with every element bound, every state drawn, and every interaction annotated is ready. The convention:

- **In the file name or on the cover page, tag the frame as `[READY]`** (or use Figma's native "Ready for dev" marker).
- **Add a one-paragraph note at the top of the frame**: "This frame implements the EmptyState for `/projects`. States drawn: default, error. See spec at `docs/specs/empty-state-projects.md`. Engineering ticket: #PROJ-123."
- **Link the frame URL in the ticket**, not the Figma URL (which may open in Edit mode). Dev Mode's share URL opens the frame directly in Dev Mode.

A handed-off frame should be unambiguous. The engineer should know: "this is the frame to build", "these states are covered", "any question goes to the spec doc or the designer".

## The spec document — what Dev Mode cannot carry

Dev Mode shows **what the visible thing looks like in its drawn states**. The spec doc holds everything else.

### Shape of the spec doc

Keep each spec doc to 1–2 pages. More than that signals the scope is too large; split the spec into two.

A good structure:

```markdown
# Spec: EmptyState for /projects (v0.1)

**Owner (design):** Jane · **Owner (engineering):** Rafa
**Figma frame:** [link, opens Dev Mode]
**Ticket:** PROJ-123
**Target milestone:** v0.4.0
**Status:** ready for dev

## What this is

The empty-state surface shown when the user has no projects.

## States

- **Default**: no projects exist yet. Shows icon, headline, description, primary CTA ("Create project").
- **Error (recoverable)**: the fetch to list projects failed with a 5xx.
  Shows warning icon, "Something went wrong" headline, retry CTA.
- **Error (unrecoverable)**: the fetch failed with a 403 or 404.
  Shows the error message from the API in the description and a
  secondary "Go home" CTA; no retry.
- **Offline**: navigator is offline. Shows "You're offline" and a
  description telling the user their projects will load when
  back online.

## Content

- Default headline: "No projects yet"
- Default description: "Create your first project to start working with
  [product name]. Projects hold your documents, settings, and team."
- Default CTA label: "Create project"
- Error headlines and descriptions: see Figma frame.

## Interaction

- CTA is a `Button` with `variant="default"` in the default state,
  `variant="destructive"` is not used here (this is not a destructive
  surface).
- Keyboard: Tab enters focus on the CTA; Enter or Space activates it.
- CTA onClick: opens the `CreateProjectDialog` from `components/app/`.

## Accessibility

- Headline is `<h2>` (there is already an `<h1>` on the page).
- Description is `<p>`, not a heading.
- CTA has an accessible label equal to the visible label.
- Keyboard-focus ring must be visible in both light and dark mode.

## Instrumentation

- Fire `empty_state_shown` when the component mounts.
  Payload: `{ surface: 'projects', variant: 'default' | 'error_recoverable' | ... }`
- Fire `empty_state_cta_clicked` when the CTA is clicked.
  Payload: `{ surface: 'projects', variant }`

## Acceptance

- [ ] All four states render matching the Figma frame in both themes.
- [ ] Keyboard + screen-reader tested; focus-ring visible, headline
      announced correctly.
- [ ] Instrumentation events fire on mount and on CTA click.
- [ ] Component is added to `DESIGN_SYSTEM.md` inventory.
- [ ] A new Storybook / catalog entry exists showing all four states.

## Non-goals

- This spec does not define the `CreateProjectDialog`; that is spec
  PROJ-119.
- This spec does not cover the empty-state on the mobile responsive
  breakpoint; see spec PROJ-131 for mobile.
```

Six sections, each with a clear job. Everything Dev Mode cannot carry lives here.

### What goes in the spec, what stays in Figma

A useful rule of thumb:

- **Figma** holds pixels, tokens, variants, and layout — anything visible in the frame.
- **The spec doc** holds **invisible or multi-state information** — content copy, state transitions, interaction-level behaviour, instrumentation, acceptance criteria, scope boundaries.

The two artefacts complement each other. The engineer uses Figma for visual decisions and the spec for everything else. A spec doc with embedded screenshots is wrong (the Figma frame is the source of truth for visuals); a Figma frame with a wall of annotation text is wrong (that belongs in the spec).

### Keep specs versioned and short

- **Version the spec.** `v0.1`, `v0.2`. Each version is a point in time; changes after the engineer starts should be a new version with a note on what changed.
- **Keep each spec to one feature.** A spec titled "Projects redesign" that covers the empty state, the list, the detail view, and the create flow is four specs trying to be one; split them.
- **Co-locate the spec with the code**, if the team is comfortable with it. `docs/specs/<feature>.md` in the product repo is often the right place; the spec lives next to the code it describes.

## The acceptance review — the ritual at the end

The acceptance review is a short session (usually 15–30 minutes) at the end of implementation where the designer and the engineer sit together — in person or on a call — and walk the shipped component through every state and every interaction listed in the spec. The engineer demonstrates; the designer checks.

### The purpose

- **Catch drift** — the engineer may have made a hundred small decisions in the course of implementation, most of which do not matter and one or two of which do. The acceptance review is where those are surfaced.
- **Confirm the acceptance checklist** — every `[ ]` in the spec doc is walked and ticked.
- **Agree on anything deferred** — if a state is not quite right but close enough, decide in-session whether to fix now or file a follow-up ticket. Writing it down beats remembering it.

### The anti-pattern — reviewing by looking at the PR

The acceptance review is **not** reading the PR diff. Reading the PR diff is code review; it's necessary and separate. The acceptance review is **looking at the running product** — click through the states, keyboard-navigate, screen-reader-test, open in dark mode, narrow the viewport. The question is "does it do what the spec said it does", not "is the code well-written".

A good acceptance review spends 80% of its time in the browser and 20% at a whiteboard or terminal. A bad one is a diff-reading exercise with the designer nodding.

### What happens when the component fails acceptance

Rarely, the component does not match the spec and the fix is more than 15 minutes of polish. Two decisions:

- **Block the merge, fix now.** Right for anything that is a correctness bug or a visible drift.
- **Ship with a follow-up ticket.** Right for polish items — "the focus ring could be slightly more prominent", "the description could use one more rem of bottom margin". Write the ticket in-session and schedule it into the next sprint.

The designer's job is to make the "block or ship" call consistently. Engineers remember who blocks on polish and who ships on correctness, and calibrate their first attempts accordingly. A designer who always blocks is read as impossible to work with; a designer who always ships is read as having no bar. Find the middle.

## The 'done-done' definition — written down, agreed

Engineering and design need a shared definition of when a component is finished. "Done" is treacherous — "done except for the empty state" and "done except for the error state" and "done except for dark mode" all mean "not done, but I have moved on". The 'done-done' definition names every state that must be covered, every test that must pass, and every artefact that must exist before the component is checked in.

### A founding-stage 'done-done' checklist

```markdown
A component is 'done-done' when:

- [ ] All states listed in the spec render correctly in both light
      and dark mode.
- [ ] The component is keyboard-navigable; focus ring is visible.
- [ ] Screen-reader walked once; headings, labels, and interactions
      announce correctly.
- [ ] `jsx-a11y` lint passes; `axe-core` run against the component's
      catalog page shows no errors.
- [ ] The acceptance review has happened and every spec checklist
      item is ticked.
- [ ] The component is added to the inventory in `DESIGN_SYSTEM.md`.
- [ ] If this is a new primitive, it has a catalog entry showing all
      variants and states.
- [ ] Instrumentation events fire as specified; verified in dev console
      or analytics debug mode.
- [ ] No TODO comments left in the component unless the spec names
      them as deferred.
- [ ] The PR has light and dark mode screenshots in the description.
```

Ten items. The list lives in `DESIGN_SYSTEM.md` or `CONTRIBUTING.md`; every PR template includes a reference to it.

The point of the 'done-done' checklist is that it's **the same every time**. Engineers and the designer both know the bar. No component ships with the empty state missing; no component ships without keyboard tests; no component ships without the inventory update. The checklist is the mechanism by which the design-system coherence survives velocity.

### What's NOT on the 'done-done' checklist at founding stage

Items a Series B team would include and a founding-stage team deliberately defers:

- **Unit tests for every component.** Primitives are usually simple enough that tests add more maintenance than they save. Test the complex compositions.
- **Visual-regression snapshots.** Nice to have; a Series-A cost. Defer until there are enough components to make the cost worth it ([mod-107 chapter 07](../mod-107-design-system-and-tokens-at-small-team-scale/07-depth-cap-and-series-a-handoff.md)).
- **Full WCAG 2.2 AAA conformance.** AA is the floor ([mod-109](../mod-109-accessibility-and-inclusive-design/)); AAA is deferred to the maturation phase.
- **Localisation and RTL.** Unless the product is multi-locale from launch, defer.
- **Analytics dashboards.** Instrument the events; actually building the dashboards is a separate workstream.

The deferrals are not laziness; they are **scope discipline**. The 'done-done' list is the shortest checklist that is still rigorous. Adding items without removing items eventually makes the checklist decorative.

## The accessibility floor — inside the handoff

Every handoff carries an implicit accessibility floor. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) <!-- needs-research: confirm current WCAG 2.2 URL --> Level AA is the operating standard ([mod-109](../mod-109-accessibility-and-inclusive-design/) covers this in full); a handful of items the designer verifies at acceptance:

- **Colour contrast** — text against background ≥ 4.5:1 (normal) or 3:1 (large text, bold), tested with the real tokens in both themes.
- **Keyboard** — every interactive element reachable by Tab, operable by Enter / Space; focus never gets trapped.
- **Focus-visible** — every interactive element has a visible focus ring in both themes.
- **Form labels** — every input has an associated label (`<Label htmlFor>` or `aria-labelledby`); errors are announced, not just coloured red.
- **Image alt text** — real alt text for meaningful images; `alt=""` for decorative.
- **Reduced motion** — animations respect `prefers-reduced-motion: reduce`.

Treat these as **non-negotiable at acceptance review**. A component that fails any of them is not 'done-done' at founding stage, full stop. The reason: these are the cheap items to fix in the moment and expensive to fix a quarter later; deferring produces a product with a dozen accessibility regressions the Series A hire has to retrofit. [mod-109](../mod-109-accessibility-and-inclusive-design/) picks up the full accessibility programme.

## Documentation decay — the once-a-month discipline

A handoff artefact that is current is useful; one that is stale is worse than useless, because engineers will act on it. Two decay patterns to watch:

- **Specs that don't match the code.** The product shipped a different button variant than the spec called for because the spec was written three weeks ago and the design has moved on. **Fix:** at acceptance, update the spec to match what shipped, or mark the spec as "superseded by vN+1". Never leave specs that disagree with production in the repo.
- **Figma files that don't match the code.** The product's Button has an extra `loading` variant that nobody put in Figma. **Fix:** once a month, walk the top 10 components and reconcile. Takes an hour; prevents a Series A hire from having to do a week of archaeology.

[mod-107 chapter 07](../mod-107-design-system-and-tokens-at-small-team-scale/07-depth-cap-and-series-a-handoff.md) treats this as part of the Series A handoff work. At module-108 altitude: the handoff contract is only as good as the discipline to keep its artefacts fresh.

## The AI-aware component spec — a specific addition

AI products have a few handoff-specific concerns that generic components do not:

- **Streaming states.** A `MessageBubble` with streaming content has a different behaviour than one with static content — progressive rendering, autoscroll (or not), the moment the tokens stop. The spec must cover the streaming state separately.
- **Confidence surfaces.** A citation card or a confidence indicator is a trust surface; the spec must cover the "what if the model's confidence is low" and "what if there are no citations" cases ([mod-104](../mod-104-ai-specific-ux-patterns/)).
- **Refusal and safe-completion.** A chat composer has to spec the "the model refused to answer" surface alongside the happy path ([mod-104](../mod-104-ai-specific-ux-patterns/)).
- **Tool-call cards and approval gates.** An agent surface with a tool call has multiple states (proposed, awaiting approval, executing, complete, failed) and the spec must enumerate them all ([mod-105](../mod-105-agent-interaction-and-tool-calling-ux/)).
- **Instrumentation that matters for model work.** Beyond standard click events, AI products often need token-count instrumentation, inference-latency instrumentation, and user-feedback (thumbs-up/down) instrumentation. The spec names which events matter for which decisions.

A spec doc for an AI-aware component is often 20–30% longer than the equivalent non-AI component. That delta is the content-design-for-AI work, and it is the part of the handoff where the Founding Designer at an AI startup earns the keep.

## What NOT to carry at this chapter's altitude

- **Plugins, Figma widgets, Vercel AI SDK UI reference** — chapter 06.
- **Prototype-quality audit, Mollick framing, role drift** — chapter 07.
- **Full WCAG 2.2 AA treatment** — [mod-109](../mod-109-accessibility-and-inclusive-design/).
- **AI-specific component UX in depth** — [mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/).
- **Design-system governance and release discipline** — [mod-107 chapter 07](../mod-107-design-system-and-tokens-at-small-team-scale/07-depth-cap-and-series-a-handoff.md).

## Summary

- **Figma Dev Mode is the primary visual-spec surface.** Prepare the file: bind tokens, customise the code preview to show your real shadcn snippets, mark the frame as ready, link the ticket.
- **The spec doc holds everything Dev Mode cannot** — states, content, interactions, accessibility expectations, instrumentation, acceptance criteria, non-goals. Keep specs short (1–2 pages), versioned, and co-located with the code.
- **The acceptance review is a running-product session**, not a PR diff read. Walk every spec item in the browser; tick the checklist; call block-or-ship on misses.
- **The 'done-done' definition is a ten-item checklist** written into `DESIGN_SYSTEM.md`. Every component meets the same bar; the checklist is the mechanism by which the system's coherence survives velocity.
- **The accessibility floor is non-negotiable** — contrast, keyboard, focus-visible, labels, alt, reduced motion. A component that fails any is not done.
- **AI-aware specs are 20–30% longer** — streaming states, confidence surfaces, refusal, tool-call lifecycle, model-specific instrumentation — because the AI-UX patterns from mod-104 and mod-105 are real work in the handoff.
- **Keep the artefacts fresh.** Specs that drift from code are worse than no specs; Figma that drifts from production is a Series A tax.

Chapter 06 picks up the tooling that automates parts of this contract — **Figma plugins, widgets for AI-generated-asset handoff, and the Vercel AI SDK UI reference** as the authoritative pattern library for AI-aware component code.
