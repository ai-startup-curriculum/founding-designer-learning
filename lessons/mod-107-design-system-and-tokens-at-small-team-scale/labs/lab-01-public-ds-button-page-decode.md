# lab-01: Button Page Decode Across Three Public Design Systems

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Decode the **Button component page across three of chapter 06's seven public design systems** — pick three from [Shopify Polaris](https://polaris.shopify.com/), [GitLab Pajamas](https://design.gitlab.com/), [Salesforce Lightning Design System](https://www.lightningdesignsystem.com/), [GOV.UK Design System](https://design-system.service.gov.uk/), [Material Design 3](https://m3.material.io/), [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), or [Atlassian Design System](https://atlassian.design/). Produce a side-by-side matrix along the **six cross-cutting patterns** chapter 06 names (anatomy diagram, variants / variant naming, when-to-use / when-not-to-use pair, per-component accessibility notes, content guidelines / in-component copy, tokens shown with light/dark pairings). Then produce the **founding-stage one-sentence version** of each pattern — the artefact you would paste into the Figma component description (chapter 02) and the `DESIGN_SYSTEM.md` inventory row (chapter 01).

This lab is the *decode* companion to [exercise-06](../exercises/exercise-06-public-ds-compare-point-notes.md). Where exercise-06 writes a shallow compare-point note across all seven references, this lab goes deep on **one component** across **three references** so the reader has a concrete reference-point for "what does good component documentation look like when there is a small team's worth of effort behind it?" Button is chosen because every one of the seven systems documents it heavily, so the matrix fills in cleanly.

## Prerequisites

- Read [chapter 01 — The Lightweight Design System](../01-lightweight-design-system-one-person-can-own.md) and [chapter 06 — Public Design-System Compare-Points](../06-public-design-systems-compare-points.md) in full. Skim [chapter 02 — Figma Components and Variables](../02-figma-variables-and-component-hygiene.md) for the component-description discipline.
- A web browser. No DevTools required for this lab; the decode is at the documentation layer.
- A plaintext editor. The deliverable is a single Markdown file.
- Optional: the exercise-01 inventory for your own product, so the "forced decisions" at the end have a real target to attach to.

## What you will produce

One file: `button-page-decode-matrix.md`, roughly 2–3 pages, with:

- A **six-dimension matrix** decoding the Button page across three chosen compare-points.
- A **founding-stage one-sentence version** of each of the six dimensions — the one line that would go into a Figma component description or a `DESIGN_SYSTEM.md` inventory row.
- A **convergence / drift / silence** synthesis: where the three agree, where they disagree meaningfully, and which chapter-06 cross-cutting patterns none of the three publishes visibly.
- A **three-decision forced list**: three specific changes to your own Button (or your target product's Button) that the decode produced, each citing the compare-point that moved the decision.

Optional: screenshots of each system's Button page preview tile and anatomy diagram, pasted inline. Not required for the baseline deliverable; useful as a reference artefact months later.

---

## Steps

### Step 1 — Pick three references and scaffold the file (10 min)

Pick **three** compare-points. Rules of thumb:

- **Always include a SaaS / product-maker system** — Polaris or Pajamas is a good pick. These are closest to the founding-stage shape, and their Button pages read as "one person could have written this."
- **Always include a platform / foundation system** — Material 3 or Apple HIG. These separate interaction from visual style and sit closer to "what a Button *is*" than "how our Button looks."
- **Always include one explicitly accessibility-forward or enterprise system** — GOV.UK or SLDS. GOV.UK is the quality bar for accessibility and plain-language documentation; SLDS is the inventory-shape stress test.

Picking Polaris + Material 3 + GOV.UK is a strong default. Picking Pajamas + Apple HIG + SLDS is a strong variant. Avoid picking three SaaS systems (you miss the interaction-correctness decode) or three foundation systems (you miss the "docs a one-person team could write" shape). **The cross-section is what makes the lab useful.**

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-107-labs/lab-01 && cd ~/mod-107-labs/lab-01
touch button-page-decode-matrix.md
```

Paste in the scaffold (replacing `<ref-1>` / `<ref-2>` / `<ref-3>` with your three picks):

```markdown
# Button page decode — <ref-1> / <ref-2> / <ref-3>

Chapter references: `01-lightweight-design-system-one-person-can-own.md`,
`02-figma-variables-and-component-hygiene.md`,
`06-public-design-systems-compare-points.md`.

Decode date: <YYYY-MM-DD>.

## Decode matrix — Button component

For each compare-point, decode along six dimensions. Keep each cell to
one or two sentences; verbatim fragments in quotes where useful.

| Dimension | <ref-1> | <ref-2> | <ref-3> |
|-----------|---------|---------|---------|
| 1. Anatomy diagram (parts named — e.g., Container / Label / Leading icon / Trailing icon) | | | |
| 2. Variants (set, naming convention — lowercase roles? PascalCase? verbose names like Material's `FilledTonalButton`?) | | | |
| 3. When-to-use / when-not-to-use pair (explicit negative examples named?) | | | |
| 4. Accessibility notes (keyboard, focus, ARIA, contrast — documented per-component or deferred to a separate page?) | | | |
| 5. Content guidelines (what copy goes *inside* the button — verb vs. noun, sentence case vs. title case, length limit?) | | | |
| 6. Tokens shown with light/dark pairings (is the component's colour wired to role tokens? are both themes visible side-by-side?) | | | |

## Founding-stage one-sentence version per dimension

After the matrix, produce the **one-sentence founding-stage version** of each
dimension — what you would paste into a Figma component description
(chapter 02) or the `DESIGN_SYSTEM.md` inventory row (chapter 01). The point
is to compress a pageful of mature-system documentation into the sentence a
one-person team can actually author and maintain.

- 1. Anatomy — one-sentence version:
- 2. Variants — one-sentence version:
- 3. When-to-use / when-not-to-use — one-sentence version:
- 4. Accessibility — one-sentence version:
- 5. Content — one-sentence version:
- 6. Tokens + themes — one-sentence version:

## Synthesis

- **Where the three converge** (two or three patterns ~all three publish the same way):
- **Where the three drift** (two or three patterns where they disagree meaningfully — e.g., Material's verbose variant names vs. Pajamas's lowercase single words; Polaris's heavy content guidance vs. HIG's minimal content guidance):
- **Where the three are silent** (one or two of the six cross-cutting patterns none of the three publishes visibly on the Button page):

## Three forced decisions on my own Button

Three specific changes to my own system's Button (or my target product's
Button) that this decode produced. Each cites which compare-point moved
the decision.

1.
2.
3.
```

**Expected output:** `button-page-decode-matrix.md` scaffolded with your three picks named at the top.

### Step 2 — Decode reference 1 (20 min)

Open the chosen reference's Button page in your browser. Candidate URLs:

- Polaris: [polaris.shopify.com/components/actions/button](https://polaris.shopify.com/components/actions/button) <!-- needs-research: confirm current Polaris Button page URL -->
- Pajamas: [design.gitlab.com/components/button](https://design.gitlab.com/components/button) <!-- needs-research: confirm current Pajamas Button page URL -->
- SLDS: [lightningdesignsystem.com/components/buttons](https://www.lightningdesignsystem.com/components/buttons/) <!-- needs-research: confirm current SLDS Buttons page URL -->
- GOV.UK: [design-system.service.gov.uk/components/button](https://design-system.service.gov.uk/components/button/) <!-- needs-research: confirm current GOV.UK Button page URL -->
- Material 3: [m3.material.io/components/buttons](https://m3.material.io/components/buttons/overview) <!-- needs-research: confirm current Material 3 Buttons page URL -->
- Apple HIG: [developer.apple.com/design/human-interface-guidelines/buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) <!-- needs-research: confirm current HIG Buttons page URL -->
- Atlassian: [atlassian.design/components/button](https://atlassian.design/components/button) <!-- needs-research: confirm current Atlassian Button page URL -->

Walk the page and fill in column 1 of the matrix.

**Dimension 1 — Anatomy diagram.** Scroll to the "anatomy" or "parts" section (every mature system has one; most label the parts on a diagram). Record the part names verbatim. Material 3 calls them `Container`, `Label`, `Leading icon`, `Trailing icon`; Polaris names them `Container`, `Content`, `Icon`; Pajamas may list fewer; SLDS lists more. If the page has **no** anatomy diagram, write "absent — recoverable from the variant visuals" and note that absence against chapter 06's cross-cutting "every component has an anatomy diagram" claim.

**Dimension 2 — Variants.** Record the variants shipped by the system (copy the names verbatim) and the naming convention. Material 3 ships `Elevated`, `Filled`, `Filled tonal`, `Outlined`, `Text` (verbose, aesthetic-anchored). Polaris ships `Primary`, `Secondary`, `Plain`, `Destructive`. Pajamas ships lowercase single words aligned with role (`default`, `confirm`, `danger`, `reset`). SLDS ships many (`Base`, `Neutral`, `Brand`, `Outline Brand`, `Destructive`, `Success`, `Inverse`, `Icon`...). GOV.UK ships `Default`, `Start`, `Secondary`, `Warning` (verb-ish names tied to the UK government user journey). HIG ships platform-coded variants (`Prominent`, `Bordered`, `Borderless`). Note the naming shape against chapter 01's "role-driven, not appearance-driven" rule.

**Dimension 3 — When-to-use / when-not-to-use pair.** Scroll to the "best practices" or "when to use" section. Record whether the page has an explicit negative-examples list ("Do not use for navigation; use a Link instead" — Polaris does this explicitly). GOV.UK's Button page is particularly disciplined: "Use the Start button for the start of a service..." / "Do not use buttons to navigate to other pages — use links." Record whether the negative examples name *specific alternative components* or just say "don't do this."

**Dimension 4 — Accessibility notes.** Record how accessibility is documented per-component versus pushed to a separate accessibility chapter. GOV.UK is the quality bar — keyboard, screen-reader behaviour, focus-visible treatment, and contrast are all documented inline on the Button page. Material 3 documents accessibility but lightly; Pajamas is lightweight. Note the depth and the specific SCs cited (if any).

**Dimension 5 — Content guidelines.** Record the content guidance — verb vs. noun button labels, sentence case vs. title case, length limit, use of "the" / "a" etc. Polaris is the gold standard ("Use strong verbs that encourage action..."). HIG is lighter. GOV.UK is strong on plain-language ("Keep button text short and clear..."). Record what the page specifically names.

**Dimension 6 — Tokens shown with light/dark pairings.** Scroll to any "design tokens", "tokens", or "colours" section. Record whether the component's colour is expressed as a token reference (Atlassian explicitly shows `color.background.accent.*`; Material 3 shows `md.sys.color.primary`) and whether both themes are shown side-by-side (Material 3 and Atlassian do; Polaris historically has not). Note whether the token names are **role-based** per chapter 03's prescription.

**Expected output:** Column 1 of the matrix is fully filled in. Each cell is one or two sentences; direct quotes in quotes. Total: 300–400 words.

### Step 3 — Decode reference 2 (20 min)

Repeat Step 2 for the second reference. Fill column 2.

Watch for **specific contrasts** against reference 1 as you go — if Polaris names variants in Title Case and Material 3 names them in a longer descriptive form, that is the "drift" axis you will synthesise at the end. If both have an anatomy diagram but one names parts differently, record both vocabularies.

If the reference's Button page has a section that reference 1 did **not** have, add it to the matrix as a short free-text note in the cell (e.g., Material 3's **"motion specs"** per-component — duration + easing for the ripple — is distinctive and worth flagging).

**Expected output:** Column 2 filled; approx. 300–400 words.

### Step 4 — Decode reference 3 (20 min)

Repeat for the third reference. Fill column 3.

By this point the matrix should show clear convergence and drift patterns; take a two-minute pause and jot the first convergence / drift observations in the synthesis section before you forget them — you will refine them in Step 5.

**Expected output:** Column 3 filled; approx. 300–400 words.

### Step 5 — Compress to the founding-stage one-sentence version (10 min)

For each of the six dimensions, write the **founding-stage one-sentence version** — the single line that would survive a paste into a Figma component description (chapter 02) or the `DESIGN_SYSTEM.md` inventory row (chapter 01). Each sentence should:

- Compress the best of what the three references publish, not just copy one of them.
- Be surface-neutral (does not bake in "this is used on the dashboard hero") per chapter 01's naming rules.
- Be writable in 10 seconds by the next Founding Designer, not require a pageful of spec.

Example shape per dimension:

```
1. Anatomy — one-sentence version:
"Button = Container + Label (+ optional Leading icon, Trailing icon).
Instance-swap for the icon slots per chapter 02."

2. Variants — one-sentence version:
"variant ∈ {default, destructive, outline, ghost, link}; size ∈ {sm, default,
lg, icon}; booleans for leadingIcon / trailingIcon / loading / disabled;
interaction states live in code (chapter 02)."

3. When-to-use / when-not-to-use — one-sentence version:
"Use for actions that change application state; do not use for navigation
(use a Link) or for dismissing a surface without a state change."

4. Accessibility — one-sentence version:
"Renders as <button>, focus-visible ring at focus-ring token, disabled via
aria-disabled + opacity 50%, destructive variant announces 'destructive
action' via aria-label when the visual alone is not enough."

5. Content — one-sentence version:
"Short action verb (Save, Delete, Create project) in sentence case; no
trailing punctuation; under 24 characters."

6. Tokens + themes — one-sentence version:
"Fill = color/accent/default; label = color/fg/on-accent; focus ring =
color/focus-ring/default; destructive fill = color/danger/default; both
light and dark modes come from the role-token layer per chapter 04."
```

The point of this step is to prove the Polaris / Material 3 / GOV.UK documentation is **compressible to one line per dimension** — the founding-stage artefact is not shorter *because the Founding Designer skipped the thinking*, it is shorter *because the thinking has been done and compressed*.

**Expected output:** Six one-sentence versions filled in. Each is a sentence you could paste into a Figma component description today.

### Step 6 — Synthesis: convergence, drift, silence (10 min)

Fill in the synthesis section.

**Where the three converge.** Two or three patterns ~all three publish the same way. Likely candidates: an anatomy diagram exists; variant names are role-ish (but naming conventions differ); accessibility is at least partially documented per-component; both themes are shown somewhere (even if not side-by-side on every page).

**Where the three drift.** Two or three patterns where they disagree meaningfully. Likely candidates: variant naming (Material's verbose descriptive names vs. Polaris's title-case roles vs. Pajamas's lowercase single words); content guidelines (Polaris / GOV.UK heavy, HIG minimal, Material medium); negative-example discipline (Polaris / GOV.UK explicit, others sometimes implicit); token-themes side-by-side (Material / Atlassian strong, Polaris weak).

**Where the three are silent.** One or two of chapter 06's cross-cutting patterns none of the three publishes visibly. Common candidates: **a decisions log explaining why the Button is this shape** (Pajamas has public MRs that document this but it is not linked from the Button page itself); **explicit role-token mapping in the component docs** (Polaris historically weak); **a `prefers-reduced-motion` behaviour note** (most Button pages are silent on this); **a documented contrast audit score** (even GOV.UK does not publish a per-component contrast number inline).

Writing these down tells you where your own component documentation can be *more disciplined* than the compare-points without taking on more scope.

**Expected output:** Three synthesis paragraphs (or three bullet lists) filled in.

### Step 7 — Three forced decisions on your own Button (10 min)

Write **three specific decisions** on your own system's Button (or your target product's Button if you don't yet have one). Each decision cites which compare-point moved it. Format:

```
1. "I will rename our `primary` variant to `default` after seeing Pajamas's
   lowercase-single-word convention land cleanly across every variant row
   and avoiding the 'primary vs. hero vs. accent' ambiguity Polaris's
   Title Case names allow."

2. "I will add an explicit 'Do not use for navigation; use a Link' line to
   the Button's Figma component description after reading GOV.UK's version
   of the same sentence and realising our product has a Button that does
   navigate in one place, incorrectly."

3. "I will wire the Button's fill to `color.accent.default` and the label
   to `color.fg.on-accent` explicitly (with both light and dark values
   visible in the Figma Inspect panel per chapter 02) after seeing Material
   3's explicit token mapping and realising our current Button has
   `brand-600` inlined in the variant, which breaks the dark-mode layer."
```

Rules:

- Each decision is **specific** — a named rename, a named sentence to add, a named token to wire — not "I will improve documentation."
- Each cites **one** compare-point that moved it. "All three" is a cop-out; pick the one that most forced the move.
- Each is **actionable this week**, not "at Series A."

**Expected output:** Three decisions filled in at the bottom of the file.

### Step 8 — Checkpoint (5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] Three compare-points are chosen from chapter 06's seven, with at least one SaaS system, one foundation system, and one accessibility-forward or enterprise system.
- [ ] All three columns of the matrix are filled across all six dimensions. No empty cells (use "absent" where the reference doesn't publish the pattern).
- [ ] Each of the six one-sentence founding-stage versions is one sentence (not three), surface-neutral, and paste-able into a Figma component description today.
- [ ] The synthesis names at least two convergences, two drifts, and one silence, each cited to specific compare-point behaviour.
- [ ] Three forced decisions on your own Button are written; each is specific, cites one compare-point, and is actionable this week.
- [ ] The whole deliverable fits in 2–3 pages of Markdown and reads in five minutes.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Repeat for a second component.** Pick `Alert`, `Input`, or `Dialog` and run the same six-dimension decode on the same three references (or a different three). The second component is faster — the matrix shape is now rehearsed — and comparing Button to Alert within the same system often reveals that documentation style is not actually consistent inside the source.
- **Add a fourth reference in the gap.** If you picked Polaris + Material 3 + GOV.UK, add Pajamas (SaaS, smaller team) to see how the one-person-ish shape reads next to the hundred-person-team shapes. If you picked foundation systems, add Polaris. The fourth column often moves the synthesis significantly.
- **Audit the "convergence" claim against a seventh system.** The chapter-06 cross-cutting claim is that all seven publish anatomy diagrams, when-to-use pairs, per-component accessibility, role-based tokens with themes, and docs-next-to-code. Pick a system you did not decode and spot-check one or two of these. Record the exceptions — the chapter's claim is a tendency, not a universal.
- **Compress each one-sentence version to under 15 words.** The founding-stage artefact is pasted into Figma's component description, which has a soft length limit before it stops being scannable. Each one-sentence version should survive at under 15 words. Rewrite any that exceed and note which dimensions resist compression (usually tokens + themes, because the dimension is irreducibly plural).
- **Pair with a learner.** Each of you decodes the same three references independently and then compares. Where you disagree on what Polaris says about variants, or how deeply GOV.UK documents accessibility inline, is useful signal on reading-drift.
- **Hand the decode and the forced decisions to an engineer** and ask them to implement any decision that is compile-checkable (a variant rename, a token wiring, a Figma component-description paste). Chapter 02 argues Dev Mode is the Figma-to-engineering contract; this is the contract in action.

## What this lab is not

- **It is not [exercise-06](../exercises/exercise-06-public-ds-compare-point-notes.md).** Exercise-06 writes a shallow compare-point note across all seven references with "what we borrowed / what we left alone / revisit trigger" per reference. This lab goes deep on **one component across three references** — a complement, not a replacement. Running both produces a scope-defence note (exercise-06) and a component-documentation reference (this lab) that reinforce each other.
- **It is not [exercise-01](../exercises/exercise-01-component-inventory-and-naming.md) or [exercise-02](../exercises/exercise-02-figma-variables-and-component-set-hygiene.md).** Those *author* the inventory and the Figma library for your own product. This lab *reads* three public component pages and compresses their patterns into the founding-stage one-sentence version. The output feeds back into your own Figma component descriptions (exercise 02) and `DESIGN_SYSTEM.md` inventory (exercise 01), but it is not those exercises.
- **It is not a judgement of which system is "best".** Chapter 06 is explicit: these are **reference shapes to argue with, not templates to copy**. Material 3 is the most comprehensive and is the wrong default for a founding-stage system; Polaris is the gold documentation standard and requires a team to maintain; Pajamas is closest to the founding-stage shape and does fewer things than Material does. The decode's output is three forced decisions on your own Button, not a ranking.
- **It is not a full component audit.** The six dimensions are the chapter-06 cross-cutting patterns; they cover documentation style, not implementation correctness (focus management, keyboard interaction, screen-reader narration). The implementation side is [`mod-109`](../../mod-109-accessibility-and-inclusive-design/) and (for the stack specifically) chapter 05 of this module.
- **It is not research.** A single lab is not sufficient to draw general claims about which design-system shape is correct at founding stage. The output is a local reference artefact, not a published comparison.
