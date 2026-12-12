# lab-01: APG Pattern Decode — Dialog, Menu, Tabs Crib Sheet

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (strong in a pair where one learner reads the APG page aloud and the other maintains the decoded crib sheet). No codebase, no installs, no paid accounts — the whole lab is docs-reading and markdown writing.

## Objective

Read three canonical WAI-ARIA Authoring Practices Guide (APG) patterns — **Dialog**, **Menu Button**, and **Tabs** — and decode each into the **five-point extraction matrix** chapter 02 names: **ARIA roles, ARIA states and properties, keyboard interaction, focus management, example implementation**. Produce one `apg-crib-sheet.md` with the three patterns decoded in the same shape, each annotated with the matching Radix primitive, the common DIY failure mode a prototype tool is likely to emit, and the one-sentence spec line you would paste into a mod-108 handoff spec to reference the pattern with the right precision.

This lab is the **APG-reading muscle** for [chapter 02](../02-aria-authoring-practices-and-radix.md). Where [exercise 02](../exercises/exercise-02-wai-aria-and-radix-component-conversion.md) runs a **full real-repo conversion** of one DIY component against one APG pattern, this lab runs **three paper-only decodes** of the three most-touched patterns in a founding-stage AI product, producing a reusable reference the designer consults on every future handoff. The exercise is the one-component conversion; the lab is the three-pattern crib sheet that makes every subsequent conversion faster.

Doing this lab before exercise 02 means the exercise's APG-reading step (Part 1) takes minutes instead of 30; doing it after reinforces the pattern-reading habit so the next DIY-prototype-arrives-in-the-repo moment is a 10-minute conversion, not a 2-hour one.

## Prerequisites

- Read [chapter 02 — WAI-ARIA Authoring Practices and Radix UI](../02-aria-authoring-practices-and-radix.md) in full.
- A web browser.
- A plaintext editor.
- The [WAI-ARIA APG patterns index](https://www.w3.org/WAI/ARIA/apg/patterns/) <!-- needs-research: confirm current WAI-ARIA APG patterns index URL --> open in one tab.
- The [Radix Primitives catalog](https://www.radix-ui.com/primitives) <!-- needs-research: confirm current Radix primitives URL --> open in a second tab.
- About 60 KB of disk for the deliverable. No `node_modules`.

## What you will produce

One file: `apg-crib-sheet.md`, roughly 2–3 pages, with:

- **Pattern 1 — Dialog (modal)** decoded into the five-point matrix, with a matching-Radix line, a DIY-failure-mode line, and a one-sentence spec reference.
- **Pattern 2 — Menu Button (dropdown)** decoded the same way.
- **Pattern 3 — Tabs (manual-activation)** decoded the same way.
- A **synthesis** section naming the two things every pattern has in common and the two things the three patterns disagree on.
- A **spec-reference snippet library** — three verbatim-paste-able sentences you can drop into any future mod-108 handoff spec to reference each pattern.

Optional: a fourth pattern (Combobox or Disclosure / Collapsible) decoded as stretch.

---

## Steps

### Step 1 — Scaffold the file (5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-109-labs/lab-01 && cd ~/mod-109-labs/lab-01
touch apg-crib-sheet.md
```

Paste the scaffold:

```markdown
# APG Crib Sheet — Dialog, Menu Button, Tabs

Chapter references: `02-aria-authoring-practices-and-radix.md`.
Primary source: WAI-ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/
Radix catalog: https://www.radix-ui.com/primitives
Decoded on: <YYYY-MM-DD>.

## Pattern 1 — Dialog (modal)

### Source
- APG page:
- Radix primitive:
- shadcn/ui wrapper, if any:

### Roles
- Container:
- Trigger (outside container):
- Title:
- Description:
- Close affordance:

### States and properties
- Open vs closed is represented by:
- Programmatic association between container and title:
- Programmatic association between container and description:
- `aria-modal` setting:

### Keyboard interaction
- Open:
- Close:
- Move focus into dialog on open:
- Move focus out of dialog on close:
- Tab / Shift+Tab within the dialog:

### Focus management
- On open, focus lands on:
- Focus trap:
- On close, focus returns to:
- Escape-to-close behaviour:
- Click-outside behaviour:

### Example implementation
- APG example URL:
- Radix composition sketch (pseudocode):

### Matching Radix line (one sentence)
- 

### Common DIY failure mode (one sentence)
- 

### Spec-reference sentence (one sentence, paste-able)
- 

---

## Pattern 2 — Menu Button (dropdown)

### Source
- APG page:
- Radix primitive:
- shadcn/ui wrapper, if any:

### Roles
- Trigger:
- Container:
- Item:
- Separator (if any):

### States and properties
- Open vs closed is represented by:
- Each item's selected state (if a toggle menu):
- Disabled-item representation:

### Keyboard interaction
- Open (from trigger):
- Move between items:
- Jump to first / last item:
- Activate current item:
- Close:
- Type-ahead (optional):

### Focus management
- On open, focus lands on:
- Focus leaves the trigger:
- On close, focus returns to:

### Example implementation
- APG example URL:
- Radix composition sketch (pseudocode):

### Matching Radix line (one sentence)
- 

### Common DIY failure mode (one sentence)
- 

### Spec-reference sentence (one sentence, paste-able)
- 

---

## Pattern 3 — Tabs (manual-activation)

### Source
- APG page:
- Radix primitive:
- shadcn/ui wrapper, if any:

### Roles
- Tablist:
- Each tab:
- Each tabpanel:

### States and properties
- Which tab is selected is represented by:
- Link from tab to its panel:
- Which tab is active-descendant (if applicable):

### Keyboard interaction
- Move between tabs:
- Jump to first / last tab:
- Activate the focused tab (manual activation):
- Move Tab-focus out of the tablist into the panel:

### Focus management
- Initial focusable tab:
- Roving tabindex behaviour:
- After activation, focus is on:

### Example implementation
- APG example URL:
- Radix composition sketch (pseudocode):

### Matching Radix line (one sentence)
- 

### Common DIY failure mode (one sentence)
- 

### Spec-reference sentence (one sentence, paste-able)
- 

---

## Synthesis

- What all three patterns have in common:
- Where the three patterns disagree:

## Spec-reference snippet library

1. Dialog:
2. Menu Button:
3. Tabs:
```

**Expected output:** `apg-crib-sheet.md` scaffolded with three empty decoded patterns and the synthesis / snippet sections.

### Step 2 — Decode Pattern 1: Dialog (modal) (~15 min)

Open the [APG Dialog pattern page](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) <!-- needs-research: confirm current APG Dialog modal URL --> and the [Radix Dialog primitive page](https://www.radix-ui.com/primitives/docs/components/dialog) <!-- needs-research: confirm current Radix Dialog URL --> side-by-side.

Read the APG page end-to-end once before writing. Then fill in each field in the scaffold against both sources.

Reference anchors from [chapter 02](../02-aria-authoring-practices-and-radix.md) — conversion 1 (DIY dialog to Radix Dialog) shows the shape you are decoding into a reusable reference. The chapter names the specific failures the DIY shape has (no focus trap, no return-focus on close, no Escape to close, no `role="dialog"` or `aria-modal="true"`, no programmatic association between the dialog and its title / description) — those become your "common DIY failure mode" line.

A strong shape for the Dialog decoded section (yours will differ in phrasing):

```markdown
## Pattern 1 — Dialog (modal)

### Source
- APG page: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- Radix primitive: @radix-ui/react-dialog
- shadcn/ui wrapper: components/ui/dialog.tsx (if present in your repo stack)

### Roles
- Container: role="dialog"
- Trigger (outside container): usually <button>; no special role
- Title: element associated via aria-labelledby on the container
- Description: element associated via aria-describedby on the container
- Close affordance: <button> inside the dialog

### States and properties
- Open vs closed is represented by: mounted/unmounted (Radix) or hidden attribute
- Programmatic association between container and title: aria-labelledby="<title-id>"
- Programmatic association between container and description: aria-describedby="<desc-id>"
- `aria-modal` setting: aria-modal="true" on the container

### Keyboard interaction
- Open: Enter or Space on the trigger
- Close: Escape; click on the close button; click outside the container
- Move focus into dialog on open: automatic (first focusable element or the dialog container)
- Move focus out of dialog on close: back to the trigger
- Tab / Shift+Tab within the dialog: cycles among focusable elements inside the dialog only (focus trap)

### Focus management
- On open, focus lands on: the first focusable descendant (or the dialog container if none)
- Focus trap: Tab and Shift+Tab are confined to the dialog's focusable elements
- On close, focus returns to: the element that opened the dialog
- Escape-to-close behaviour: closes the dialog and returns focus
- Click-outside behaviour: closes the dialog (configurable in Radix)

### Example implementation
- APG example URL: linked from the APG page's "Examples" section
- Radix composition sketch (pseudocode):
  Dialog.Root
    Dialog.Trigger
    Dialog.Portal
      Dialog.Overlay
      Dialog.Content
        Dialog.Title
        Dialog.Description
        Dialog.Close

### Matching Radix line (one sentence)
- @radix-ui/react-dialog implements this pattern with Dialog.Root / Trigger /
  Portal / Overlay / Content / Title / Description / Close sub-components;
  shadcn/ui wraps it in `components/ui/dialog.tsx`.

### Common DIY failure mode (one sentence)
- A `<div>`-based modal with manual open-state, no focus trap, no Escape handler,
  no return-focus-on-close, and no aria-labelledby / aria-describedby wiring —
  the shape an AI prototype tool emits by default.

### Spec-reference sentence (one sentence, paste-able)
- The dialog MUST follow the APG Dialog (Modal) pattern: `role="dialog"` with
  `aria-modal="true"`, `aria-labelledby` wired to the title and `aria-describedby`
  wired to the description, focus trapped within the dialog on open, focus
  returned to the trigger on close, Escape and overlay-click dismissal both
  active — implemented by composing Radix Dialog primitives.
```

Write the Dialog section in the shape above, using the APG page and the Radix page as sources. Keep each cell under two lines.

**Expected output:** Pattern 1 section fully filled in, with the APG URL, the Radix primitive, every one of the five extraction points populated, and the three one-sentence trailing lines (matching Radix, DIY failure, spec reference).

### Step 3 — Decode Pattern 2: Menu Button (dropdown) (~15 min)

Open the [APG Menu Button pattern page](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) <!-- needs-research: confirm current APG Menu Button URL --> and the [Radix Dropdown Menu primitive page](https://www.radix-ui.com/primitives/docs/components/dropdown-menu) <!-- needs-research: confirm current Radix Dropdown Menu URL -->.

Reference anchor from [chapter 02](../02-aria-authoring-practices-and-radix.md) — conversion 2 (DIY menu to Radix Dropdown Menu) names the DIY failures: `<li onClick>` is not keyboard-operable, no arrow-key navigation between items, no Escape to close, no `aria-haspopup` or `aria-expanded` on the trigger.

Fill in the Pattern 2 section against both sources. Emphases to pay attention to that Dialog does not have:

- **Arrow-key navigation between items**, plus Home / End to jump to the first and last item, plus the type-ahead behaviour.
- **`aria-haspopup` and `aria-expanded` on the trigger**, not the container — this is a Menu-Button-specific annotation that Dialog does not use.
- **Roving tabindex vs active-descendant** — note which model APG specifies for Menu Button and which Radix implements.
- **Icon-only trigger labelling** — the trigger is often an avatar or icon, so the `aria-label` on the trigger is load-bearing (unlike Dialog where a text trigger is normal).

**Expected output:** Pattern 2 section fully filled in with every field populated, the three trailing one-sentence lines written, and the arrow-key + type-ahead keyboard specifics explicit.

### Step 4 — Decode Pattern 3: Tabs (manual-activation) (~15 min)

Open the [APG Tabs pattern page](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) <!-- needs-research: confirm current APG Tabs URL --> and the [Radix Tabs primitive page](https://www.radix-ui.com/primitives/docs/components/tabs) <!-- needs-research: confirm current Radix Tabs URL -->.

Reference anchor from [chapter 02](../02-aria-authoring-practices-and-radix.md) — conversion 3 (DIY tabs to Radix Tabs) names the DIY failures: tabs built from `<div>`, no arrow-key navigation, no `role="tablist"` / `role="tab"` / `role="tabpanel"`, no `aria-selected`, no linkage between tab and panel.

Note the two activation modes APG names: **automatic** (focus a tab, its panel appears immediately) and **manual** (focus a tab, press Enter/Space to activate). For this lab, decode the **manual-activation** variant — it is the more conservative default and the one Radix defaults to.

Emphases to pay attention to that Dialog and Menu Button do not have:

- **`aria-selected` on the active tab** — not `aria-current`, not `data-state="active"`, specifically `aria-selected="true"`.
- **`aria-controls` linking each tab to its tabpanel** — one of the few places `aria-controls` is load-bearing in APG.
- **Roving tabindex on the tablist**, so Tab from outside lands on the selected tab, not on every tab in sequence.
- **Tab moves focus from the tablist into the panel**, not to the next tab — this is the roving-tabindex behaviour.

**Expected output:** Pattern 3 section fully filled in; the manual-activation keyboard interaction is explicit (arrow keys move, Enter/Space activates); the `aria-selected` + `aria-controls` wiring is named; the roving-tabindex behaviour is explained in one sentence.

### Step 5 — Synthesis (~10 min)

Fill in the **Synthesis** section at the bottom of the file.

**What all three patterns have in common.** Expect to name:

- All three require an **accessible name** on the triggering/container element (rule 5 of ARIA).
- All three handle **focus management explicitly** on open/close/activate (focus does not just "go where the DOM says"; it is choreographed).
- All three are **composed of multiple roles** that must programmatically relate (Dialog ↔ Title / Description; Menu Button ↔ Menu ↔ Item; Tablist ↔ Tab ↔ Tabpanel).
- All three have a **Radix primitive that resolves all five extraction points for free**.

**Where the three patterns disagree.** Expect to name:

- **Focus trap vs. roving tabindex vs. focus-follows-selection.** Dialog traps focus; Menu Button and Tabs use roving tabindex, with Tabs moving focus into the panel on Tab (not to the next tab) and Menu moving between items with arrows.
- **Which attribute marks "the active one".** Dialog uses open/closed state on the container; Menu doesn't have "the active item" except transiently (keyboard-focused via `aria-activedescendant` or roving tabindex); Tabs uses `aria-selected="true"`.
- **How the trigger is annotated.** Dialog trigger is typically a plain `<button>` with no special ARIA; Menu Button trigger carries `aria-haspopup` and `aria-expanded`; Tab itself is the trigger (there is no separate trigger element).
- **Close/dismissal semantics.** Dialog closes via Escape, overlay click, or an explicit Close button; Menu closes via Escape, Tab out, or clicking outside; Tabs are never "closed" — they are switched between.

Two to four bullets each is enough. The synthesis is where the three patterns' decoded cells teach you the shape of APG patterns in general — which is the point.

**Expected output:** Synthesis section filled in with 2–4 bullets per side.

### Step 6 — Spec-reference snippet library (~10 min)

Fill in the **Spec-reference snippet library** at the bottom. Three verbatim-paste-able sentences — one per pattern — you can drop into any future mod-108 handoff spec to reference the pattern with the right precision.

Each sentence should be a **pastable spec line**, not a summary. The reader of the spec (the implementing engineer) should get, in one sentence, what pattern applies, which Radix primitive implements it, and the minimum APG compliance bar.

A strong shape (yours will differ):

```markdown
## Spec-reference snippet library

1. **Dialog.** This component MUST implement the APG Dialog (Modal) pattern
   (https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) via @radix-ui/react-dialog
   composed as Root / Trigger / Portal / Overlay / Content / Title / Description / Close —
   with focus trap, return-focus-on-close to the trigger, Escape and overlay-click dismissal,
   and aria-labelledby / aria-describedby wired to Title and Description respectively.

2. **Menu Button.** This dropdown MUST implement the APG Menu Button pattern
   (https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) via @radix-ui/react-dropdown-menu
   composed as Root / Trigger / Portal / Content / Item — with aria-haspopup and
   aria-expanded on the trigger, arrow-key navigation between items, Home/End to jump,
   type-ahead to select, Escape to close, Tab closes and moves focus out, and an
   accessible name on an icon-only trigger via aria-label.

3. **Tabs (manual activation).** This tabs widget MUST implement the APG Tabs pattern
   (https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) with manual activation via
   @radix-ui/react-tabs composed as Root / List / Trigger / Content — with
   role="tablist" / role="tab" / role="tabpanel", aria-selected on the active tab,
   aria-controls linking each tab to its panel, arrow keys to move between tabs,
   Enter / Space to activate the focused tab, Home / End to jump to first / last,
   and roving tabindex so Tab moves focus from the tablist into the active panel.
```

Rules for writing yours:

- **Each snippet is one sentence (or one logical sentence with semicolons / em-dashes) and names: the APG pattern URL, the Radix primitive, the composition, the behaviour bar.**
- **Each snippet is paste-able verbatim into the Accessibility section of a mod-108 handoff spec.** No references to "the designer", "the engineer", or "we" — just the component requirement.
- **Each snippet is a MUST, not a SHOULD.** The APG pattern bar is the minimum, not an aspiration.

**Expected output:** Three spec-reference sentences, each pastable, each naming the four required elements (pattern URL, primitive, composition, behaviour).

### Step 7 — Checkpoint (5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three pattern sections have every field in the five-point extraction matrix populated. No blank cells.
- [ ] Every pattern names the APG URL, the Radix primitive, and the shadcn/ui wrapper (or notes `N/A` if none).
- [ ] Every pattern has the three trailing one-sentence lines: matching Radix, common DIY failure mode, spec-reference sentence.
- [ ] The synthesis has 2–4 bullets per side (common and disagreement).
- [ ] The spec-reference snippet library has three sentences, each paste-able as-is into a mod-108 spec.
- [ ] The whole file is under 3 pages of Markdown and reads in ~5 minutes.
- [ ] Every chapter-02-named DIY failure mode is reflected in at least one pattern's "common DIY failure mode" line (Dialog: no focus trap / no return focus / no `aria-labelledby`; Menu: `<li onClick>` / no arrow keys / no `aria-haspopup`; Tabs: `<div>`-based / no `aria-selected` / no `aria-controls`).

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Decode a fourth pattern.** Pick [Combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) <!-- needs-research: confirm current APG Combobox URL --> or [Disclosure (collapsible)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) <!-- needs-research: confirm current APG Disclosure URL -->. Combobox is the APG pattern chapter 02 flags as one of the most complex — the one where the recommendation is **do not re-implement it; use cmdk or the equivalent**. Decoding it reinforces why: the five extraction points are longer, the keyboard spec is denser, and the focus model (`aria-activedescendant` vs roving tabindex) is a design decision in itself. Note explicitly which cmdk / shadcn Command behaviours match APG Combobox and where they deviate.
- **Decode an AI-specific component.** Streaming message bubble, tool-call card, or citation surface — none of which is an APG pattern. For each, write the "**defensible deviation**" paragraph chapter 02 names: which APG pattern it is closest to (Feed? Alert? Disclosure? Dialog?), what the deviation is, and why the deviation is defensible. Link to the [mod-104](../../mod-104-ai-specific-ux-patterns/) and [mod-105](../../mod-105-agent-interaction-and-tool-calling-ux/) chapters that cover the pattern language.
- **Pair-cross-check.** If you can pair with a learner, each of you decodes the three patterns independently and then compares. Where you disagree on the keyboard spec or the focus model is the lesson — one of you likely read the spec more carefully, or one of you read a Radix-specific nuance and generalised it incorrectly to APG. The APG is the authoritative source; Radix is a specific implementation.
- **Add the crib sheet to your design-system docs.** Commit `apg-crib-sheet.md` to `docs/design-system/` in your repo. Link it from `DESIGN_SYSTEM.md`'s "accessibility" section. Reference the three spec-reference sentences from the next mod-108 handoff spec that touches a Dialog, Menu, or Tabs component.
- **Produce a jest-axe snippet per pattern.** For each of the three decoded Radix compositions, write a minimal jest-axe test (component imports Radix primitives, renders into jsdom, runs axe, expects zero violations). This is the regression guard chapter 03 names, in miniature, specific to these three primitives.

## What this lab is not

- **It is not [exercise 02](../exercises/exercise-02-wai-aria-and-radix-component-conversion.md).** Exercise 02 converts **one real DIY component in the repo** to Radix, with pre- and post-audit, visual-parity preservation, PR and acceptance review. This lab decodes **three APG patterns on paper** and produces a reusable crib sheet — no repo, no conversion, no PR. Doing both produces the crib sheet (this lab) and one converted component (the exercise) that reinforce each other.
- **It is not a Radix tutorial.** The lab does not teach how to install Radix, what the `asChild` prop does, or how to style a Radix primitive with Tailwind. Those are the chapter 02 depth treatments and Radix's own docs. The lab trains the one habit *upstream* of using Radix — reading the APG pattern the Radix primitive implements, so the handoff spec references it precisely.
- **It is not a complete APG survey.** Dialog, Menu Button, and Tabs are the three most-touched patterns in a founding-stage AI product per chapter 02; the APG has ~25 patterns. The crib sheet covers the 80% that show up weekly; the other 20% are decoded on demand using the same shape.
- **It is not the handoff spec.** The lab produces three paste-able snippets that go **into** the Accessibility section of a mod-108 handoff spec. The handoff spec itself is the [mod-108 chapter 05](../../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md) structure, extended by [chapter 07](../07-accessibility-in-the-handoff.md).
- **It is not legal.** The APG is a W3C-published pattern reference, not a spec; conformance to the APG is not required by WCAG. The legal baseline is in [chapter 05](../05-ada-and-eaa-legal-baseline.md).
