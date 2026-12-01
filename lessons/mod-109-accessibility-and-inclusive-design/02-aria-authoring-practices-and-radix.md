# WAI-ARIA Authoring Practices and Radix UI — the Accessible Component Foundation

## Why this chapter

Chapter 01 covered the WCAG 2.2 AA floor at the **page level** — contrast, focus, headings, media. This chapter is the floor at the **component level**: the specific roles, states, and keyboard interactions custom widgets must implement to behave the way screen readers and keyboard users expect.

The core observation is unforgiving: **every custom component built from `<div>` is an accessibility liability by default**. A dialog, a dropdown, a tabs panel, a combobox, a slider — each has a decades-old interaction contract that assistive technologies rely on, and getting any one of them wrong (focus escapes the modal, Enter doesn't activate the menu item, arrow keys don't move through the tabs) breaks the component for keyboard and screen-reader users in a way they cannot route around.

The founding-stage answer is not to rebuild that contract per component. It is to compose two sources of truth:

- **[WAI-ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/)** <!-- needs-research: confirm current WAI-ARIA APG URL --> — the W3C-maintained reference describing the role, state, keyboard, and focus behaviour each widget is expected to implement. Not a specification; a pattern library.
- **[Radix UI primitives](https://www.radix-ui.com/primitives)** <!-- needs-research: confirm current Radix Primitives URL --> — a headless component library that implements the APG patterns correctly, exposes them as unstyled React primitives, and is the accessibility foundation under [shadcn/ui](https://ui.shadcn.com/) — the default component system in [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) and [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/).

This chapter covers five sections.

- **What ARIA is, and what it is not.** The five laws, with the first rule framing everything.
- **Walking the APG.** How to read a pattern and extract the five things a designer needs to specify.
- **Radix as the accessible foundation.** Why headless primitives are the right abstraction at founding stage.
- **Four worked conversions.** Dialog, Menu, Tabs, Combobox — generic div-and-prop → Radix.
- **When Radix is not enough.** The gaps and the path to custom-but-conformant.

Chapter 03 is the automated-audit pass; chapter 07 ties ARIA + Radix into the handoff checklist.

## What ARIA is, and what it is not

### The five rules of ARIA

The APG is built on five rules of ARIA use, published by the W3C:

1. **If you can use a native HTML element or attribute with the semantics and behavior you require already built in, do so.** The first rule is the most important and the most ignored: `<button>` beats `<div role="button">` every time.
2. **Do not change native semantics, unless you really have to.** Do not put `role="button"` on a `<h1>` because you want it clickable; wrap it in a `<button>` or add a `<button>` inside.
3. **All interactive ARIA controls must be usable with the keyboard.** `role="button"` on a `<div>` without `tabIndex={0}` and `onKeyDown` handlers for Enter / Space is broken.
4. **Do not use `role="presentation"` or `aria-hidden="true"` on a focusable element.** Hiding from AT an element the user can keyboard-tab to produces a focus the AT cannot describe.
5. **All interactive elements must have an accessible name.** `aria-label`, `aria-labelledby`, or visible text content.

Rules 1 and 5 catch most daily errors. Rule 1 in particular is the first thing to check when inheriting unfamiliar code: the authors most likely to need this chapter are also the ones who wrote `<div role="button">` throughout.

### ARIA does not do anything on its own

Adding `aria-expanded="true"` to a `<div>` does not make the `<div>` expand. ARIA is **a layer of annotations that assistive technology reads**; the actual behaviour (opening, focus movement, keyboard handling) must be implemented in code. A `<div aria-expanded="true">` with no code to handle Space or Enter is announced to a screen-reader user as "expanded, Space to collapse" and then does nothing when Space is pressed. The screen-reader user hears a lie.

This is the single most common ARIA mistake: **annotations without behaviour**. The fix is not more ARIA; the fix is either to use a primitive that implements both (Radix) or to implement the behaviour alongside the annotations.

### ARIA is not for everything

The common misuse is to reach for ARIA when the fix is HTML.

- **"Add `role="button"`"** when the element could just be `<button>`.
- **"Add `aria-label`"** when the element has visible text already (Radix exposes a hidden-label slot where this is actually needed, like an X close icon).
- **"Add `aria-live`"** on a region that doesn't change (ARIA live regions are for content that updates after initial render; a static region should not have one).

The first rule applies: HTML first, ARIA second.

## Walking the APG

The APG organises content around **design patterns** — Alert, Accordion, Breadcrumb, Button, Carousel, Combobox, Dialog, Disclosure, Feed, Grid, Link, Listbox, Menu, Menubar, Meter, Radio, Slider, Spinbutton, Switch, Tabs, Toolbar, Tooltip, Treeview — each with an authoritative page.

A designer reading an APG pattern extracts five things:

1. **The ARIA roles the pattern uses** — e.g., a Tabs widget uses `role="tablist"` on the container, `role="tab"` on each tab, `role="tabpanel"` on each panel.
2. **The ARIA states and properties** — `aria-selected`, `aria-controls`, `aria-labelledby`, `aria-disabled`.
3. **The keyboard interaction** — e.g., for Tabs: Arrow keys move between tabs, Enter / Space activates (if manual activation), Home / End move to the first / last tab, Tab moves out to the tabpanel.
4. **The focus management** — where focus goes on open, on close, on activation, on escape.
5. **The example implementations** — the APG includes working reference implementations. Not a substitute for a library like Radix, but useful for understanding the intent.

The APG is not a checklist to apply mechanically; it is a reference to consult when you are specifying or implementing a widget that has an entry. When your component matches a pattern name (Dialog, Menu, Tabs), **start from the APG page, not from a blank component**.

### The four widgets you will touch most

In a founding-stage AI product the APG patterns that come up most often:

- **Dialog** — modal confirms, prompts, create-new flows. Focus trap, escape to close, return-focus on close.
- **Menu / Menubar** — command palette menus, dropdown menus on avatar buttons, context menus in a canvas.
- **Combobox** — the "@-mention" input in a chat composer, model-picker dropdowns, searchable selects.
- **Tabs** — the panelised view in a settings page or a mode switcher in an inspector.

A fifth, specific to AI products:

- **Feed** — the chat-message history as an `aria-live` region, with each message announced as it streams in. Covered in [chapter 04](04-manual-screen-reader-test.md) around screen-reader behaviour and in [mod-104](../mod-104-ai-specific-ux-patterns/) in general.

## Radix as the accessible foundation

### What Radix is

Radix UI publishes a set of **headless, unstyled, accessible React primitives**. "Headless" means the library provides the behaviour (focus management, keyboard handling, ARIA attributes) but not the visuals — you bring your own styles.

Primitives in the Radix catalog include **Accordion, Alert Dialog, Avatar, Checkbox, Collapsible, Context Menu, Dialog, Dropdown Menu, Form, Hover Card, Label, Menubar, Navigation Menu, Popover, Progress, Radio Group, Scroll Area, Select, Separator, Slider, Switch, Tabs, Toast, Toggle, Toggle Group, Toolbar, Tooltip** <!-- needs-research: confirm current Radix primitive catalog is complete -->.

Each primitive:

- **Implements the matching APG pattern.** Radix Dialog implements the Dialog APG pattern; Radix Tabs implements the Tabs APG pattern; and so on.
- **Handles keyboard interaction.** Arrow keys in Menu, Home / End in Tabs, Escape to close in Dialog, Enter / Space to activate — all built in.
- **Manages focus.** Focus trap in Dialog, return-focus on close, roving-tabindex in Toolbar.
- **Emits the correct ARIA attributes.** `aria-expanded`, `aria-selected`, `aria-controls`, `aria-labelledby` — all wired up by the primitive.
- **Exposes composable sub-components.** `Dialog.Root`, `Dialog.Trigger`, `Dialog.Content`, `Dialog.Title`, `Dialog.Description` — you compose a component out of them, and the accessibility wiring between them is done.

### Why Radix is the right abstraction at founding stage

The founding team has two realistic choices for component accessibility.

- **Build primitives from scratch to APG spec.** Costs weeks per primitive. Each primitive needs test coverage across screen readers and keyboard; misses are hard to spot until a user reports them.
- **Compose Radix primitives into a styled design system.** Costs hours to adopt. Accessibility is inherited; design-system energy goes into visual and interaction decisions rather than keyboard-handler edge cases.

Choice two is the founding-stage default. [shadcn/ui](https://ui.shadcn.com/) takes this one step further: it ships copy-pasteable styled wrappers over Radix primitives, so you get Radix's accessibility and your own styles with no accessibility homework.

The exceptions — components Radix does not cover — go to a third path, covered in the last section below.

### How Radix maps to the five APG extraction points

For each APG pattern Radix covers, the five extraction points are already resolved:

| APG extraction point | Radix behaviour |
|---|---|
| ARIA roles | Correct roles on each sub-component |
| ARIA states & properties | `aria-expanded`, `aria-selected`, etc. kept in sync with internal state |
| Keyboard interaction | Full keyboard support out of the box |
| Focus management | Focus trap, return focus, roving tabindex — all handled |
| Example implementation | The library itself |

What you are responsible for in a Radix-based component:

- **The visible content.** Text, icons, layout.
- **The composition.** Which sub-components you use and how they nest.
- **The accessible name.** Radix requires you to provide a title (`Dialog.Title`) and optional description (`Dialog.Description`); it does not invent the text.
- **Styles.** Radix is headless.

## Four worked conversions

Each of the below starts with a generic React component the AI prototype tools (v0, Lovable, Figma Make) sometimes generate, and ends with the Radix equivalent. The pattern repeats across the Radix catalog: **take the DIY structure, replace the ARIA-missing bits with primitive sub-components, keep the visible markup**.

### Conversion 1 — a DIY dialog to Radix Dialog

**Before (DIY, broken):**

```tsx
function DeleteDialog({ open, onClose, onConfirm }) {
  if (!open) return null;
  return (
    <div className="fixed inset-0 bg-black/50">
      <div className="bg-white p-6 rounded-md mx-auto mt-32 max-w-md">
        <h2>Delete this project?</h2>
        <p>This action cannot be undone.</p>
        <button onClick={onClose}>Cancel</button>
        <button onClick={onConfirm}>Delete</button>
      </div>
    </div>
  );
}
```

Problems: no focus trap, no return-focus on close, no Escape to close, no `role="dialog"` or `aria-modal="true"`, no programmatic association between the dialog and its title / description.

**After (Radix Dialog, accessible):**

```tsx
import * as Dialog from "@radix-ui/react-dialog";

function DeleteDialog({ open, onOpenChange, onConfirm }) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        <Dialog.Content className="fixed left-1/2 top-32 -translate-x-1/2 bg-white p-6 rounded-md max-w-md">
          <Dialog.Title>Delete this project?</Dialog.Title>
          <Dialog.Description>This action cannot be undone.</Dialog.Description>
          <Dialog.Close asChild>
            <button>Cancel</button>
          </Dialog.Close>
          <button onClick={onConfirm}>Delete</button>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

Radix now provides: focus trap, return focus to the trigger on close, Escape to close, click-outside to close, correct roles, `aria-labelledby` wiring the Title to the Content, `aria-describedby` wiring the Description.

### Conversion 2 — a DIY menu to Radix Dropdown Menu

**Before (DIY, broken):**

```tsx
function AvatarMenu({ onProfile, onSignOut }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>
        <img src="/avatar.png" alt="Avatar" />
      </button>
      {open && (
        <ul className="absolute bg-white border rounded">
          <li onClick={onProfile}>Profile</li>
          <li onClick={onSignOut}>Sign out</li>
        </ul>
      )}
    </div>
  );
}
```

Problems: `<li onClick>` is not keyboard-operable, no arrow-key navigation between items, no Escape to close, no `aria-haspopup` or `aria-expanded` on the trigger.

**After (Radix Dropdown Menu, accessible):**

```tsx
import * as DropdownMenu from "@radix-ui/react-dropdown-menu";

function AvatarMenu({ onProfile, onSignOut }) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button aria-label="Open account menu">
          <img src="/avatar.png" alt="" />
        </button>
      </DropdownMenu.Trigger>
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Item onSelect={onProfile}>Profile</DropdownMenu.Item>
          <DropdownMenu.Item onSelect={onSignOut}>Sign out</DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

Radix now provides: arrow-key navigation, Home / End to jump, Escape to close, Tab closes the menu and moves on, type-ahead to select items, and correct ARIA on trigger and items.

Note the `<img src alt="">` on the avatar: the button is now labelled by `aria-label="Open account menu"`, so the img is decorative inside that label.

### Conversion 3 — DIY tabs to Radix Tabs

**Before (DIY, broken):**

```tsx
function SettingsTabs() {
  const [active, setActive] = useState("general");
  return (
    <div>
      <div>
        <div onClick={() => setActive("general")}>General</div>
        <div onClick={() => setActive("api")}>API Keys</div>
        <div onClick={() => setActive("billing")}>Billing</div>
      </div>
      {active === "general" && <GeneralPanel />}
      {active === "api" && <ApiPanel />}
      {active === "billing" && <BillingPanel />}
    </div>
  );
}
```

Problems: tabs are `<div>`, no arrow-key navigation, no `role="tablist"` / `role="tab"` / `role="tabpanel"`, no `aria-selected`, no linkage between tab and panel.

**After (Radix Tabs, accessible):**

```tsx
import * as Tabs from "@radix-ui/react-tabs";

function SettingsTabs() {
  return (
    <Tabs.Root defaultValue="general">
      <Tabs.List aria-label="Settings sections">
        <Tabs.Trigger value="general">General</Tabs.Trigger>
        <Tabs.Trigger value="api">API Keys</Tabs.Trigger>
        <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
      </Tabs.List>
      <Tabs.Content value="general"><GeneralPanel /></Tabs.Content>
      <Tabs.Content value="api"><ApiPanel /></Tabs.Content>
      <Tabs.Content value="billing"><BillingPanel /></Tabs.Content>
    </Tabs.Root>
  );
}
```

Radix now provides: arrow-key navigation along the tablist, Home / End jumps to first / last, correct `role="tablist"` / `tab` / `tabpanel`, `aria-selected` on active tab, `aria-controls` linking each tab to its panel, roving tabindex so Tab moves to the panel contents (not the next tab).

### Conversion 4 — a DIY searchable select to Radix Combobox (community) or Select

Radix core ships [Select](https://www.radix-ui.com/primitives/docs/components/select) <!-- needs-research: confirm current Radix Select URL -->, which is a non-searchable select. A searchable Combobox is often satisfied by [cmdk](https://cmdk.paco.me/) <!-- needs-research: confirm current cmdk URL --> (built by the same community, used widely in shadcn/ui's Command component) or by a composed Popover + input + list pattern that explicitly implements the Combobox APG pattern.

The point of the fourth conversion is less about the specific primitive and more about the discipline: **a DIY searchable dropdown is a Combobox**, and the Combobox APG pattern is one of the most complex in the APG. Do not re-implement it; use cmdk or the equivalent.

## When Radix is not enough

Radix covers a strong majority of the component surface. Where it does not — custom AI-specific UI, canvas-like editors, data-table virtualisation, novel interactions — the path is:

1. **Check if cmdk, React Aria Components, or Headless UI covers it.** [React Aria Components](https://react-spectrum.adobe.com/react-aria/) <!-- needs-research: confirm current React Aria URL --> from Adobe is the closest alternative with broader widget coverage (Table, TreeGrid, Virtualizer). [Headless UI](https://headlessui.com/) <!-- needs-research: confirm current Headless UI URL --> from Tailwind Labs covers a smaller surface. Either is a credible foundation.
2. **If still not covered, build from the APG spec directly.** Open the APG page for the matching pattern, implement roles / states / keyboard / focus in the order listed, and link the APG URL in the component's source as a reference.
3. **Document the component's AT behaviour in the spec doc.** The [mod-108 chapter 05](../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md) spec template includes an accessibility section; this is where the custom widget's roles, keyboard shortcuts, and focus behaviour are written out.
4. **Test it with the audit flow from chapter 03 and the manual screen-reader walkthrough from chapter 04.** Automated audit alone will not catch custom-widget behaviour bugs.

### AI-specific components that need custom treatment

- **Streaming message bubble.** The APG does not have a "streaming content" pattern. The common solution is an `aria-live="polite"` region with the full message text updated as it streams in, which will announce chunks but may interrupt itself. Testing with NVDA and VoiceOver on a real message tells you whether the implementation is readable ([chapter 04](04-manual-screen-reader-test.md)).
- **Tool-call card.** Multiple state transitions (proposed / approved / executing / complete / failed) that must be announced. Treat as a disclosure (collapsible) pattern with `aria-live` on the state label; the proposal gate should be a dialog or a disclosure the user can act on with keyboard ([mod-105](../mod-105-agent-interaction-and-tool-calling-ux/)).
- **Confidence surface / citation card.** Usually a Tooltip or Popover (Radix has both); the citation list is a Collapsible or a Dialog depending on length.
- **Transcription display.** An `aria-live="polite"` region for the ongoing transcription text.

The rule: **every AI-specific component needs a named APG pattern (or a defensible deviation from one) and a matching screen-reader test**. Chapters 04 and 07 pick this back up.

## What NOT to carry at this chapter's altitude

- **Automated audit mechanics** — chapter 03.
- **Manual screen-reader walkthrough procedure** — chapter 04.
- **Legal baseline (ADA, EAA)** — chapter 05.
- **Cognitive / inclusive beyond compliance** — chapter 06.
- **The handoff-integration checklist** — chapter 07.

## Summary

- **The first rule of ARIA is: use HTML.** `<button>` beats `<div role="button">` every time. ARIA is annotations on top of behaviour, not a replacement for it.
- **The APG is the pattern reference.** For every named widget (Dialog, Menu, Tabs, Combobox, Dialog, Slider, Toolbar) there is an APG page listing the roles, states, keyboard behaviour, and focus management the widget is expected to implement.
- **Radix UI primitives implement the APG patterns correctly.** Headless, unstyled, composable; the accessibility foundation under shadcn/ui.
- **Composing Radix is the founding-stage default.** The alternative — DIY primitives to APG spec — costs weeks per widget and ships with gaps. Compose first, customise visuals only.
- **The four most-touched patterns** at founding stage are Dialog, Menu, Tabs, Combobox; each converts from a DIY shape to a Radix shape in a few lines, with the accessibility wiring free.
- **Radix is not everything.** For custom AI-specific components (streaming bubble, tool-call card, citation surface) the path is: check React Aria / Headless UI first, build from APG spec where novel, document in the spec, verify with automated audit and manual screen-reader walkthrough.
- **ARIA without behaviour is a lie.** `aria-expanded="true"` on a `<div>` with no handler is announced to the screen-reader user as if it works when it doesn't; use a primitive that keeps the annotation and the behaviour in sync.

Chapter 03 picks up the **automated audit flow** — the WebAIM WAVE + Deque axe DevTools pass that catches 30–50% of accessibility issues mechanically and feeds the triage list the manual walkthrough in chapter 04 sharpens.
