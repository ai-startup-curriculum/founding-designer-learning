# lab-03: Signification-Contract Catalogue for SaaS Pattern Families

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Produce a reusable **signification-contract catalogue** for the seven SaaS pattern families chapter 03 names — buttons, inputs, selections, destructive actions, drag targets, keyboard shortcuts and command palettes, chat composers — plus two AI-era pattern shapes that the chapter points at but does not fully catalogue. Each entry in the catalogue is a four-row contract: affordance / signifier convention / breaks-when / HIG-or-primary-source citation. The output is the reference you reach for when a specific component on a specific surface needs to be evaluated in real time.

The muscle this lab exercises is *not* heuristic evaluation on a live product (exercise-02 does that). It is the *earlier* step: building the pattern-family fluency that makes the heuristic evaluation fast and defensible in the first place.

## Prerequisites

- Read [chapter 03 — Affordances, Signifiers, and Modern SaaS Patterns](../03-affordances-signifiers-and-modern-saas-patterns.md) in full.
- Skim [chapter 02](../02-nielsen-heuristics-regrounded-on-ai-saas.md) (for Nielsen heuristics 4, 5, 6, 7 — the heuristics this lab cross-cites), [chapter 05](../05-information-architecture-flow-and-state-coverage.md) (for the empty-state and loading-state treatments the chat composer relies on), and [`resources.md`](../resources.md) chapter 03 section (for the primary-source links).
- Web access to the [Material Design 3 components index](https://m3.material.io/components) and [Apple HIG components index](https://developer.apple.com/design/human-interface-guidelines/components). These are the HIG citations the catalogue references.
- A plaintext editor. The deliverable is a single Markdown file.

## What you will produce

One file: `signification-contract-catalogue.md`, roughly 2–3 pages. Structured as nine entries (seven pattern families from chapter 03 plus two AI-era shapes), each with a consistent four-row contract. Suitable to keep open as a reference tab during a heuristic evaluation (exercise-02), during a state-coverage board build (exercise-04), or during a self-review signification audit (chapter 06, check 3).

---

## Steps

### Step 1 — Scaffold the catalogue (10 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-103-labs/lab-03 && cd ~/mod-103-labs/lab-03
touch signification-contract-catalogue.md
```

Paste in the scaffold. Each entry has the same four-row shape, with one additional self-audit row at the end:

```markdown
# Signification-contract catalogue

A reference for the seven SaaS pattern families from chapter 03 plus two AI-era shapes.
Each entry is a four-row contract: affordance / signifier convention / breaks-when / HIG-or-primary-source citation,
with a self-audit row naming the last time I shipped a surface that failed the contract.

## 1 — Buttons (primary, secondary, tertiary)
- Affordance:
- Signifier conventions (primary / secondary / tertiary — one line each):
  - Primary:
  - Secondary:
  - Tertiary:
- Breaks when:
- HIG / primary-source citation (Material 3, Apple HIG, NN/g — URL):
- Self-audit — last time I shipped a surface that failed this contract:

## 2 — Inputs (text, number, date, select)
- Affordance:
- Signifier set (border + label + focus — one line each):
- Breaks when:
- HIG / primary-source citation:
- Self-audit:

## 3 — Selection (radio, checkbox, toggle)
- Affordance:
- Signifier conventions (which control when):
  - Radio:
  - Checkbox:
  - Toggle:
- Breaks when:
- HIG / primary-source citation:
- Self-audit:

## 4 — Destructive actions (delete, archive, revoke, uninstall)
- Affordance:
- Signifier convention (colour + specific-verb label + confirmation / undo pattern):
- Breaks when:
- HIG / primary-source citation:
- Self-audit:

## 5 — Drag targets and drop zones
- Affordance:
- Signifier convention (drag-handle grip-dots, dashed-border drop zone, hover-state highlight):
- Breaks when:
- HIG / primary-source citation (including the WCAG non-drag-alternative requirement):
- Self-audit:

## 6 — Keyboard shortcuts and command palettes
- Affordance:
- Signifier convention (visible hints next to menu items, universal `⌘K` for palette, `?` overlay for shortcuts):
- Breaks when:
- HIG / primary-source citation:
- Self-audit:

## 7 — Chat composer and example prompts
- Affordance:
- Signifier convention (persistent bottom-of-viewport input + send + model indicator + attachment + example prompts):
- Breaks when:
- HIG / primary-source citation:
- Self-audit:

## 8 — AI-era shape: Confidence / citation cues on an AI output
- Affordance (what the user can do with the cue — click to source, hover to expand, etc.):
- Signifier convention (how the confidence / citation is surfaced — colour, glyph, footnote, inline link, side pane):
- Breaks when:
- HIG / primary-source citation (deeper treatment deferred to `mod-104`):
- Self-audit:

## 9 — AI-era shape: Cancel / stop-generation affordance
- Affordance (what the user can do — stop in-progress generation, abort tool call, revoke agentic action):
- Signifier convention (visible stop button in-composer during stream, Esc / Cmd+. keyboard shortcut, pre-action authorisation for agentic actions):
- Breaks when:
- HIG / primary-source citation (deeper treatment deferred to `mod-104` / `mod-105`):
- Self-audit:

## Cross-cutting principles (chapter 03's three deeper signification principles)
- Hover is desktop-only — one sentence restating the principle in my own words + one entry from the catalogue above that depends on it most:
- Keyboard focus is essential — one sentence + one entry that most commonly fails this principle:
- Progressive disclosure for expert affordances — one sentence + one entry that lives entirely behind progressive disclosure:

## Catalogue audit
- Which entry is hardest to defend without re-opening the chapter:
- Which two entries, in my experience, most commonly get confused with each other on real surfaces:
- Which AI-era shape (8 or 9) is most load-bearing on my current surface and why:
- The single contract line I most frequently violate in my own work, honestly named:
```

**Expected output:** `signification-contract-catalogue.md` scaffolded; every entry has empty prompts.

### Step 2 — Fill entries 1–4 (20 min)

Work through entries 1 (buttons), 2 (inputs), 3 (selection), 4 (destructive actions). For each entry, fill all five rows.

Rules for the catalogue:

- **Affordance** is one sentence. Not a list, not a paragraph. The chapter's "executes an action, idempotent unless specifically marked destructive" line for buttons is the right length.
- **Signifier convention** is specific — the exact visual language that tells a first-time user the affordance exists. "Filled background, high-contrast, verb-form label, visible focus state" is specific; "looks like a button" is not.
- **Breaks when** names the real failure mode. The chapter gives one or two per family; name at least one and add a second from your own experience if you can. Example for buttons: "multiple primary buttons appear on one screen with no clear hierarchy — the user sees two equally-weighted 'do the thing' cues and has to make a judgement the surface should have made for them."
- **HIG / primary-source citation** is a URL. Not a book title, not an author name — a URL you can click to in a review. The chapter's primary citations for each family are already listed; carry them over verbatim.
- **Self-audit** is the lab's forcing function. Name the last time *you* shipped a surface (or watched one ship) that failed this specific contract. "Shipped a signup page with two visually-identical primary CTAs because the CEO wanted both equally weighted" is a legitimate entry. "Never happened to me" is almost always wrong for all four entries; if you honestly cannot remember, substitute a specific public product where you have seen the failure.

Calibration anchors from chapter 03's "dominant modern SaaS pattern families" section — use these to check your work, but write your own entries first:

- Buttons — primary-source citations: [Material Design 3 buttons](https://m3.material.io/components/buttons/overview), [Apple HIG buttons](https://developer.apple.com/design/human-interface-guidelines/buttons). AI-specific wrinkle: the loading state after press (visibility of system status).
- Inputs — primary-source citations: [Material Design 3 text fields](https://m3.material.io/components/text-fields/overview), [Apple HIG text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields), [W3C ARIA Textbox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/textbox/). The border + label + focus triad is the chapter's load-bearing claim.
- Selection — the "toggle vs. checkbox vs. radio" decision is where this entry pays off. [NN/g — Toggle-Switch Guidelines](https://www.nngroup.com/articles/toggle-switch-guidelines/) is the specific reference the chapter cites for the decision rule.
- Destructive — the signifier convention includes the type-to-confirm pattern (Stripe, GitHub) specifically for actions that routine confirmation dialogs cannot protect. [NN/g — Confirmation Dialogs](https://www.nngroup.com/articles/confirmation-dialog/).

**Expected output:** Entries 1–4 filled in end to end; every self-audit row is specific, not a placeholder.

### Step 3 — Fill entries 5–7 (20 min)

Work through entries 5 (drag targets), 6 (keyboard shortcuts / command palette), 7 (chat composer).

Rules are the same. Three specific things to attend to on these three entries:

- **Drag targets have an accessibility ceiling.** WCAG 2.2 requires a non-drag alternative for every drag affordance (see the [WAI-ARIA Drag and Drop pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dragdrop/)). Record this in the "HIG / primary-source citation" row explicitly — a drag-only affordance fails a legal / enterprise-buyer requirement, not just a usability one.
- **Keyboard shortcuts break specifically when they collide with OS or browser shortcuts.** The chapter notes `Cmd + W` as the disaster case; name one more collision from your own experience in the "breaks when" row if you can.
- **Chat composer is the AI-era pattern.** The example-prompt affordance *is* the real onboarding surface for most AI products — chapter 05 names this directly in the empty-state treatment. Cite both chapter 03 (the composer-as-pattern) and chapter 05 (the empty-state teaching surface) in the HIG / citation row.

Calibration anchors from chapter 03 — use after you have filled your own entries:

- Drag — primary citation: [WAI-ARIA Drag and Drop](https://www.w3.org/WAI/ARIA/apg/patterns/dragdrop/) + WCAG 2.2 non-drag alternative; signifier is the grip-dots icon as de facto convention.
- Keyboard shortcuts — primary citation: [Linear's command-palette shape](https://linear.app/method), [GitHub's shortcut overlay docs](https://docs.github.com/en/get-started/accessibility/keyboard-shortcuts). The palette *is* the strongest signifier because it surfaces every keyboard-reachable action at once.
- Chat composer — primary reference: [Vercel AI SDK UI patterns](https://sdk.vercel.ai/docs/ai-sdk-ui/overview), [Google PAIR patterns](https://pair.withgoogle.com/guidebook/patterns). The 2023–2025 convergence (ChatGPT / Claude.ai / Perplexity / Cursor / Linear) is the de facto convention.

**Expected output:** Entries 5–7 filled in; drag-target entry includes the WCAG non-drag-alternative requirement, chat-composer entry includes the example-prompt affordance.

### Step 4 — Fill entries 8–9 (AI-era shapes) (15 min)

Entries 8 (confidence / citation) and 9 (cancel / stop-generation) are the AI-era shapes chapter 03 points at but does not fully catalogue — the deeper treatment is in [`mod-104`](../../mod-104-ai-specific-ux-patterns/) and [`mod-105`](../../mod-105-agent-interaction-and-tool-calling-ux/). The lab asks you to draft the entry at the chapter-03 altitude — affordance / signifier contract — without pretending to the full detail that lives in the later modules.

Rules:

- The **affordance** is what the user can do with the cue or the control. Confidence / citation affordances are usually "click to jump to source", "hover for details", or "expand for provenance." Cancel affordances are "stop in-progress generation", "abort tool call", or "revoke an agentic action that has side effects in the world."
- The **signifier convention** is the visual language. Confidence is often a colour tag, a percentage glyph, an inline footnote, or a trailing citation chip. Cancel is often a visible stop button that replaces the send button during the stream, Esc / Cmd+. keyboard shortcut, or (for agentic actions) a pre-action authorisation dialog.
- The **breaks-when** line is where the chapter-02 AI-era deltas land. Confidence breaks when the surface shows uncertain-looking cues without grounding; cancel breaks when an in-progress generation cannot be stopped or when an agentic action has no pre-action authorisation.
- The **HIG / primary-source citation** points to [Google PAIR patterns](https://pair.withgoogle.com/guidebook/patterns), [Microsoft HAX guidelines](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/), and [Apple Machine Intelligence HIG](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), with an explicit note that deeper treatment lives in [`mod-104`](../../mod-104-ai-specific-ux-patterns/) / [`mod-105`](../../mod-105-agent-interaction-and-tool-calling-ux/).

The self-audit row is harder for AI-era shapes because the field has not fully converged. If you cannot name a specific instance from your own work, name one from a live AI product you use regularly (ChatGPT, Claude.ai, Perplexity, Cursor, Linear's AI features).

**Expected output:** Entries 8–9 filled in at chapter-03 altitude; both citations explicitly note the later-module deferral.

### Step 5 — Fill the cross-cutting principles (10 min)

Chapter 03 names three deeper principles that apply across pattern families: hover is desktop-only, keyboard focus is essential, progressive disclosure for expert affordances.

Fill the cross-cutting principles section. The forcing function here is linking each principle back to a specific catalogue entry:

- **Hover is desktop-only** — one sentence in your own words, then name the catalogue entry that depends on hover most heavily and the concrete failure mode. Most common target: entry 1 (buttons) — hover-change is the primary interactive signifier on desktop, and the entry must carry resting-state signification on touch.
- **Keyboard focus is essential** — one sentence, then name the entry that most commonly fails this principle. Most common target: entry 1 again (`outline: none` without a replacement focus ring is the modern equivalent of hiding the door handle) or entry 7 (chat composer — the send button and the attachment affordance both need focus states that chat-centric designs sometimes drop). The cross-reference to WCAG 2.2 SC 2.4.11 belongs here.
- **Progressive disclosure for expert affordances** — one sentence, then name the entry that lives entirely behind progressive disclosure. The only candidate in the catalogue is entry 6 (keyboard shortcuts / command palette) — the palette is invisible until the user shows intent.

**Expected output:** Cross-cutting principles section filled in; each principle has a specific catalogue entry it links to with a one-line failure mode or dependency.

### Step 6 — Fill the catalogue audit (10 min)

The audit section is the self-reflection move. Four prompts:

- **Which entry is hardest to defend without re-opening the chapter.** Honest answer. The one you are least fluent on is the one most likely to fail you in a live design critique.
- **Which two entries most commonly get confused with each other on real surfaces.** The chapter flags toggle-vs-checkbox-vs-radio directly; drag-vs-click is another common confusion; destructive-vs-non-destructive button colouring is a third. Pick the pair that bites hardest in your experience.
- **Which AI-era shape is most load-bearing on your current surface.** If your surface is a chat / Q&A product, entry 9 (cancel) is usually load-bearing; if your surface is a knowledge / RAG / summary product, entry 8 (confidence / citation) is usually load-bearing. Name the one and why.
- **The single contract line I most frequently violate in my own work.** The exercise-02 heuristic evaluation is the empirical version of this question; this lab asks for the honest a-priori answer before you run the evaluation. The most common honest answers at founding stage: the primary-button hierarchy on home pages, the focus ring on the primary CTA, the toggle-vs-radio choice on settings.

**Expected output:** Audit section filled in with four specific answers, none of which are placeholders.

### Step 7 — Checkpoint (5 min)

Re-read the whole catalogue end-to-end. Verify:

- [ ] All nine entries have all five rows (affordance / signifier / breaks-when / citation / self-audit).
- [ ] Every citation is a URL you can click, not a book title.
- [ ] Every "breaks when" row names a real failure mode, not a generic "when done wrong."
- [ ] The two AI-era entries (8 and 9) are explicitly marked as chapter-03-altitude with deeper treatment deferred to [`mod-104`](../../mod-104-ai-specific-ux-patterns/) / [`mod-105`](../../mod-105-agent-interaction-and-tool-calling-ux/).
- [ ] The cross-cutting principles section links each of the three principles to a specific catalogue entry.
- [ ] The self-audit rows are specific, not "never happened to me" — at founding stage, every designer has shipped one of these at some point.
- [ ] The whole catalogue fits in roughly 2–3 pages. If it is longer, the entries are over-explained; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Add a tenth entry from your own work.** The nine entries above are drawn from chapter 03's canonical list; your current product almost certainly has a pattern that does not fit cleanly — an agent-trace panel, a thread-of-threads sidebar, a model-switcher component, a tool-call authorisation drawer. Draft the four-row contract for it. The catalogue grows with your practice.
- **Pair cross-check.** Swap catalogues with a peer Founding Designer. The interesting finding is usually where you both wrote different "breaks when" rows for the same pattern family — that is where your pattern-family fluency diverges. Discuss until you have a merged entry you both agree with.
- **Score a live product against the catalogue.** Pick one AI product you use regularly and walk its primary surface against each of the nine entries. Where does it pass each contract? Where does it fail? This is the five-minute version of the exercise-02 heuristic evaluation, scoped to signification specifically.
- **Add a "light-mode / dark-mode delta" row to every entry.** Signification often fails at the theme boundary — a focus ring that is visible in light mode is invisible in dark mode, a disabled button that reads flat in light mode reads enabled in dark mode. Prep for the [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/) design-token work.
- **Cross-reference the catalogue to Nielsen's ten heuristics.** For each entry, note which of Nielsen's heuristics is most directly tested by the pattern (buttons → heuristic 4 consistency + 1 visibility of status; inputs → heuristic 5 error prevention + 6 recognition; destructive → heuristic 3 user control + 5 error prevention). The cross-reference is a bridge to exercise-02.

## What this lab is not

- It is not exercise-02 (heuristic evaluation on a live product). Exercise-02 walks a specific surface against Nielsen's ten heuristics; this lab builds the pattern-family fluency *underneath* that heuristic walk. The catalogue is the reference the heuristic evaluation reaches for.
- It is not a design-system specification. The design-system token-level treatment of these patterns belongs to [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/). This catalogue is one level higher — the *contract* the design system must satisfy, not the token names that satisfy it.
- It is not a one-time deliverable. The catalogue is designed to grow — add a tenth / eleventh entry as novel patterns show up on your surface, and re-audit the earlier ones quarterly as the field conventions shift (particularly for the AI-era shapes in entries 8 and 9, which are still consolidating in 2025–2026).
