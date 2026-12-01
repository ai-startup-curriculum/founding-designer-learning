# Affordances, Signifiers, and Modern SaaS Patterns

## Why this chapter

Don Norman's distinction between an *affordance* and a *signifier* — introduced in [*The Design of Everyday Things*](https://www.basicbooks.com/titles/don-norman/the-design-of-everyday-things/9780465050659/) and sharpened in Norman's later [JND article on signifiers](https://jnd.org/signifiers_not_affordances/) — is one of the few pieces of design theory that survives almost unchanged in a modern SaaS context. A surface that affords an action but does not *signify* that action is a surface where the user does not know what to do, even though the action is technically possible. At founding stage, where you have at most a few seconds of a first user's attention before they decide whether to come back, misreading the affordance / signifier distinction kills activation.

This chapter restates the distinction in modern-SaaS vocabulary and then walks through the dominant SaaS pattern families — buttons, inputs, selections, destructive actions, drag targets, keyboard shortcuts, chat composers — showing how each carries a particular affordance / signifier contract. The point is not a pattern catalogue (that is what design systems — [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/) — are for). The point is to see the pattern families as *contracts of signification*, so you can tell when a surface is relying on an affordance that users will not see.

## Norman's distinction, in plain terms

- **Affordance**: a *relationship between a user and an object* that allows an action. A door's handle *affords* pulling if the user has arms, a grip, and the strength to pull. Affordance is not a property of the object alone; it is a property of the object-and-user pair.
- **Signifier**: a *perceivable cue* that tells the user the affordance exists. The handle *signifies* pulling — it is visually obvious what to do. If the handle is hidden, the door still affords pulling (the physics are unchanged) but the user cannot find the affordance, so for practical design purposes it does not exist.

Norman's own [essay on the distinction](https://jnd.org/signifiers_not_affordances/) is a short, essential read. The practical implication for software design is: every interactive element on your surface must carry a *signifier* for its affordance, and the signifier has to work for a first-time user who has none of your assumptions.

The two most common failures in modern SaaS are:

1. **Affordance without a signifier.** A clickable element that doesn't look clickable (flat text that is secretly a link, an icon with no label and no hover state, a draggable element with no drag handle). Power users eventually learn it; novices never find it; everybody loses a little speed.
2. **Signifier without a matching affordance.** An element that looks clickable but is not (a styled button that only works after a form is filled in with no explanation of what is missing, a hover tooltip that implies an action that the click doesn't perform). This is worse than the first failure because the user wastes a click and learns to distrust the surface.

A disciplined surface pairs every affordance with a matching signifier and never signifies an affordance that is not present.

## The dominant modern SaaS pattern families

Each pattern family below is described in terms of the affordance it provides, the signifier convention it has converged on, and the edge where the convention breaks. The reference points are the mature SaaS products whose conventions have become de facto standards — Stripe, Linear, Figma, Notion, Vercel — and the platform HIGs ([Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/)) which codify the broader conventions these products align with.

### Buttons — primary, secondary, tertiary

- **Affordance**: executes an action, idempotent unless specifically marked destructive.
- **Primary signifier**: filled background, high contrast against the surface, central label naming the action in verb form, keyboard reachable with visible focus state.
- **Secondary signifier**: outlined or subtly filled, lower contrast, used for alternative paths.
- **Tertiary signifier**: text-only or icon-only, used for low-weight actions that should not pull the user's eye.
- **Breaks when**: multiple primary buttons appear on one screen with no clear hierarchy — the user sees two equally-weighted "do the thing" cues and has to make a judgement the surface should have made for them.

Standards: [Material Design 3 buttons](https://m3.material.io/components/buttons/overview), [Apple HIG buttons](https://developer.apple.com/design/human-interface-guidelines/buttons). For AI products specifically, the primary action is often "generate" / "send" / "continue" — the signifier convention is the same, but the latency after press means the button needs a visible loading state (per [chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md) heuristic 1).

### Inputs — text, number, date, select

- **Affordance**: lets the user supply a specific-shaped value.
- **Signifier**: a bordered rectangle (or underlined row on Material 3), a persistent label (above or inside with floating-label behaviour), a placeholder hint, a visible focus ring, and inline validation copy. The border + label + focus combination is the signifier set — removing any one of them degrades legibility substantially.
- **Breaks when**: the "input" is a `div` styled to look like a label but which, on click, reveals a hidden input — the affordance is there but the signifier isn't (first failure). Also breaks when a text field accepts only a specific format without inline hinting, so the user types, submits, and is told the format was wrong.

Standards: [Material Design 3 text fields](https://m3.material.io/components/text-fields/overview), [Apple HIG text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields), [W3C ARIA Authoring Practices — Textbox](https://www.w3.org/WAI/ARIA/apg/patterns/textbox/).

### Selection — radio, checkbox, toggle

- **Affordance**: lets the user pick one or many from a set, or turn one setting on / off.
- **Signifier conventions**:
  - *Radio buttons* for one-of-N where N is small (2–5) and all options should be visible at once.
  - *Checkboxes* for multi-select or standalone yes/no on data that is not a system setting.
  - *Toggles* for binary system settings that apply immediately on change (settings-page style).
- **Breaks when**: toggles are used where a radio should be (because "a toggle is nicer-looking") — the user can't tell what the alternative state would be. Also breaks when checkboxes don't show their checked state clearly, or when a toggle's label doesn't name the "on" state ("Email notifications" with a toggle — is on *send* or *suppress*?).

Standards: [Material Design 3 selection controls](https://m3.material.io/components/radio-button/overview), [Apple HIG toggles](https://developer.apple.com/design/human-interface-guidelines/toggles). [NN/g — Toggle-Switch Guidelines](https://www.nngroup.com/articles/toggle-switch-guidelines/) is a useful short reference on when toggle beats checkbox.

### Destructive actions — delete, archive, revoke, uninstall

- **Affordance**: executes an irreversible or expensive-to-reverse action.
- **Signifier convention**: red or destructive-coloured button, labelled with the specific action ("Delete project" not "Delete"), confirmation dialog or type-to-confirm pattern for irreversible actions, 10-second toast-undo for actions that can be reversed in the backend.
- **Breaks when**: the destructive affordance looks like a non-destructive one (a grey "Remove" button right next to a grey "Share" button). Also breaks when confirmation dialogs are so routine that users click through them without reading — the typing-the-name-to-confirm pattern (Stripe, GitHub) is an explicit response to this.

Standards: [Material Design 3 dialogs](https://m3.material.io/components/dialogs/overview), [Apple HIG alerts](https://developer.apple.com/design/human-interface-guidelines/alerts), [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/).

### Drag targets and drop zones

- **Affordance**: lets the user move or upload content by drag-and-drop.
- **Signifier convention**: a visible drag handle on the source (grip-dots icon has become the de facto signifier) or a dashed-border drop zone with explicit instructional copy ("Drop files here or click to browse"). The hover state during drag shows a highlighted drop zone; the drop plays a brief animation.
- **Breaks when**: the drag affordance exists but the handle is absent — users don't discover it. Also breaks when drop targets accept content but provide no visual feedback during hover.

Standards: [WAI-ARIA Authoring Practices — Drag and Drop](https://www.w3.org/WAI/ARIA/apg/patterns/dragdrop/) and the accessibility caution that drag-and-drop *must* have a non-drag alternative to meet WCAG 2.2 (relevant to [`mod-109`](../mod-109-accessibility-and-inclusive-design/)).

### Keyboard shortcuts and command palettes

- **Affordance**: lets expert users execute any action without touching the mouse.
- **Signifier convention**: a visible keyboard shortcut hint next to menu items (`⌘K`, `Cmd + K`), a universally-known shortcut for the command palette (`⌘K` / `Ctrl+K`), a "? to see all shortcuts" overlay. The palette itself is the strongest signifier — once a user discovers it, they discover every keyboard-reachable action.
- **Breaks when**: shortcuts exist but have no palette or hint — only power users who read the docs find them. Also breaks when shortcuts collide with browser shortcuts or OS shortcuts (`Cmd + N` to make a new document is usually fine; `Cmd + W` to make something small is a disaster).

Standards: [Linear's command-palette shape](https://linear.app/method) is a widely-copied reference; [GitHub's shortcut overlay](https://docs.github.com/en/get-started/accessibility/keyboard-shortcuts) is a typical mature-SaaS implementation.

### Chat composer and example prompts

- **Affordance**: lets the user send an arbitrary text instruction to the model.
- **Signifier convention** (converging over 2023–2025 across ChatGPT, Claude.ai, Perplexity, Cursor, Linear): a persistent text input at the bottom of the viewport, a send button (icon + keyboard `Enter` / `Cmd+Enter`), a model indicator, an attachment affordance, and — critically — a set of example prompts above the empty composer that *teach what the model can do* by example.
- **Breaks when**: the composer sits on a blank screen with no example prompts — users don't know what to type, type something underspecified, get an unimpressive response, and leave. The example-prompt affordance *is* the real onboarding surface for most AI products; see [chapter 05's empty-state discussion](05-information-architecture-flow-and-state-coverage.md) and [`mod-104`](../mod-104-ai-specific-ux-patterns/).

## Three deeper signification principles that apply across patterns

### 1. Hover is an affordance signifier on desktop, not on mobile

A convention that reliably bites at founding stage: hover states on desktop web surfaces are a primary signifier — a link's underline on hover, a button's shift in colour, a row's highlight all tell the user "this is interactive." On touch, hover does not exist. If you only signify affordance through hover, mobile users will not find it. The standard response is to carry some of the hover-state signification into the resting state (a slightly saturated row background, a visible underline on links, a visible focus ring). [Apple HIG's touch targets guidance](https://developer.apple.com/design/human-interface-guidelines/accessibility#Interactions) and [Material Design 3 touch target guidance](https://m3.material.io/foundations/accessible-design/accessibility-basics#28032e45-c598-450c-b355-f9fe737b1cd0) both call out minimum sizes and non-hover signification.

### 2. Keyboard focus is an accessibility-essential signifier

A visible focus ring is the signifier that tells a keyboard user *where they are* on the surface. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) includes an explicit Focus Not Obscured success criterion (SC 2.4.11, Level AA) — a founding-stage startup selling to any customer with accessibility requirements (every enterprise, most governments) has to meet this. The `:focus-visible` CSS state is the standard modern implementation; `outline: none` without a replacement is the modern equivalent of "hiding the door handle."

### 3. Progressive disclosure for expert affordances

Patterns from the "flexibility and efficiency of use" heuristic in [chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md) — keyboard shortcuts, command palettes, URL state, bulk actions — are signified through *progressive disclosure*: not visible on the default surface, visible when the user shows intent (presses `?`, opens a menu, hovers a row, right-clicks). Mature-SaaS references: [Figma's right-click context menus](https://www.figma.com/best-practices/), [Linear's command palette](https://linear.app/method), [Notion's slash commands](https://www.notion.so/help/keyboard-shortcuts). The expert affordances are signified when the user looks for them and hidden otherwise.

## How to audit signification on your own surface

A quick founding-stage audit, run against a clickable Figma prototype or a staging build:

1. **The 5-second test.** Show a screenshot to someone unfamiliar with the product for 5 seconds. Hide it. Ask them: what is the primary action on this screen? If they cannot name it, the primary action is under-signified.
2. **The alt-text walk.** Describe the surface out loud, element by element, as if to someone on the phone. Where you find yourself saying "and this looks like text but it's actually a link" or "this icon is clickable — the thing with no label" — stop and add a signifier.
3. **The keyboard walk.** Tab through the surface from the top. Every interactive element should have a visible focus state. If your tab goes "button → button → nothing → button," you have a signifier gap at the nothing.
4. **The mobile walk.** Load the surface on a phone. Every interactive element that relied on hover should still be identifiable. Where it isn't, add a resting-state signifier.

Each of these takes five minutes and catches the dominant signification failures that a founding-stage team ships without noticing.

## What NOT to carry at this chapter's altitude

- *Design-system token-level styling of these patterns* — that is [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).
- *Accessibility-compliance mapping (WCAG, ARIA states)* — [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- *AI-specific component anatomy (confidence cues, source-citation, streaming tokens)* — [`mod-104`](../mod-104-ai-specific-ux-patterns/).

## Summary

- **Affordance** is the action an element supports in principle; **signifier** is the perceivable cue that tells the user the affordance exists. A surface must pair every affordance with a signifier, and never signify an affordance that is not present.
- **Modern SaaS patterns** — buttons, inputs, selections, destructive actions, drag targets, shortcuts, chat composers — each carry a signification contract that has converged over the mature-SaaS era. Knowing the contract is faster than re-deriving it per surface.
- **Three deeper principles**: hover is desktop-only, keyboard focus is essential, expert affordances live behind progressive disclosure.
- **Signification audits** at founding scale are 5-second tests, alt-text walks, keyboard walks, and mobile walks — each fast enough to run before every weekly review.

[Chapter 04](04-the-fidelity-ramp.md) moves from component-level signification to the production question: now that the heuristics and signification are legible on the compressed surface, at what fidelity do you actually draw each part of the design, and which fidelity goes into which conversation with the founding team?
