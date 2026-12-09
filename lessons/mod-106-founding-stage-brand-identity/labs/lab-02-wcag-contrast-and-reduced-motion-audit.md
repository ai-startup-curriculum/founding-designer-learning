# lab-02: WCAG 2.2 AA Contrast and `prefers-reduced-motion` Audit of a Shipped Surface

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Audit a **shipped, public product surface** against the two day-one accessibility obligations chapter 04 and chapter 05 name: **WCAG 2.2 AA contrast** (SC 1.4.3, 1.4.11, 1.4.1) and **`prefers-reduced-motion` respect** (SC 2.3.3, 2.2.2). Produce a specific pass / fail audit table with tool output evidence, then propose concrete remediations (token stop changes, replace-don't-disable motion patches) grounded in the chapter rules.

This lab operationalises the "ship compliant from day one" workflow chapter 04 names — Leonardo (or equivalent) → tokens in code → Stark / DevTools check → axe in CI — on a surface you did not design yourself, so the audit muscle is independent of the design muscle exercise-04 and exercise-05 train.

## Prerequisites

- Read [chapter 04 — Colour and Contrast](../04-colour-and-contrast.md) and [chapter 05 — Motion Signature](../05-motion-signature.md) in full.
- A web browser with DevTools. Chrome or Edge recommended — the Rendering panel has emulators for `prefers-reduced-motion`, `prefers-color-scheme`, and vision-deficiency simulations. Firefox's Accessibility Inspector works as a cross-check.
- [WebAIM Contrast Checker](https://webaim.com/resources/contrastchecker/) open in a tab.
- Optional but recommended: [axe DevTools browser extension](https://www.deque.com/axe/devtools/), [Stark](https://www.getstark.co/) <!-- needs-research: confirm current Stark URL -->, or [APCA (Myndex)](https://www.myndex.com/APCA/) <!-- needs-research: confirm current Myndex APCA page URL -->.
- A plaintext editor for the deliverable.

## What you will produce

One file: `contrast-and-motion-audit.md`, roughly 2 pages, with:

- A six-to-ten-row **contrast audit table** covering text / background pairs, non-text (focus rings, borders, icon-only controls), and (if dark mode is present) the same pairs in dark mode.
- A **motion-signature audit** covering the observable primitive set, whether `prefers-reduced-motion` is honoured, and whether reduced-motion is implemented as "replace, not just disable" per chapter 05.
- A **remediation list** — specific, cited-to-chapter proposals for each failure (e.g., "link colour at `#5B6FEE` on white fails AA at 4.1:1; shift to the equivalent of `brand-700` for text contexts per chapter 04's 'Contrast-failing links' anti-pattern").
- A one-paragraph **ship-gate verdict** — would you let this surface ship against the chapter's day-one obligations? What would you block on?

Optional: screenshots of the WebAIM Contrast Checker output on each audited pair, and a screen-capture of the surface with reduced-motion emulation on. Not required but useful as evidence.

---

## Steps

### Step 1 — Pick the surface and scaffold the file (10 min)

Chapter 04 is explicit that WCAG 2.2 AA is the day-one minimum, and chapter 05 is explicit that `prefers-reduced-motion` is the day-one motion obligation. Pick one shipped, public surface to audit against both. Candidates:

- Your own in-progress product, if you have one deployed — this is the highest-leverage choice.
- A deployed side-project or a portfolio site you have not audited recently.
- A public AI product you are familiar with — [Claude](https://claude.ai/), [ChatGPT](https://chatgpt.com/), [Perplexity](https://www.perplexity.ai/), [Cursor](https://www.cursor.com/), or any AI-native marketing site. (A product you do not control is still a valid audit target — the outputs are the remediation proposals you would make if you did.)
- A compare-point from [lab-01](lab-01-airbnb-stripe-linear-compare-point-decode.md) — if you already decoded Airbnb / Stripe / Linear there, audit the same surface here for a continuous view across labs.

Avoid surfaces that are deliberately accessibility-exemplary (e.g., [GOV.UK](https://www.gov.uk/), [a11yproject.com](https://www.a11yproject.com/)) — they pass by design and leave little to audit. A real, imperfect surface is the target.

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-106-labs/lab-02 && cd ~/mod-106-labs/lab-02
touch contrast-and-motion-audit.md
```

Paste in the scaffold:

```markdown
# Contrast and `prefers-reduced-motion` audit

Surface audited: <URL and short description>.
Audit date: <YYYY-MM-DD>.
Chapter references: `04-colour-and-contrast.md` (WCAG 2.2 AA — SC 1.4.3, 1.4.11, 1.4.1; dark-mode-in-parallel rules), `05-motion-signature.md` (`prefers-reduced-motion` — SC 2.3.3, 2.2.2; replace-don't-disable).

## 1. Contrast audit

### 1.1 Light mode (or the primary mode)

| # | Pair description (element → background) | Foreground value | Background value | Font size / weight | Contrast ratio (WebAIM) | SC that applies | AA pass? | Evidence (DevTools inspector / screenshot) |
|---|-----------------------------------------|------------------|------------------|--------------------|-------------------------|-----------------|----------|--------------------------------------------|
| 1 | Primary body paragraph → page bg        |                  |                  |                    |                         | 1.4.3           |          |                                            |
| 2 | Primary link in body → page bg          |                  |                  |                    |                         | 1.4.3           |          |                                            |
| 3 | Secondary / caption text → page bg      |                  |                  |                    |                         | 1.4.3           |          |                                            |
| 4 | Primary CTA button text → button bg     |                  |                  |                    |                         | 1.4.3           |          |                                            |
| 5 | Primary CTA button bg → page bg         |                  |                  | n/a (non-text)     |                         | 1.4.11          |          |                                            |
| 6 | Visible focus ring → adjacent bg        |                  |                  | n/a (non-text)     |                         | 1.4.11          |          |                                            |
| 7 | Form input border → page bg             |                  |                  | n/a (non-text)     |                         | 1.4.11          |          |                                            |
| 8 | Error / destructive state text → bg     |                  |                  |                    |                         | 1.4.3           |          |                                            |

### 1.2 Dark mode (if present)

[same table repeated — note if dark mode is absent and whether that constitutes a chapter-04 "dark mode as day one" violation]

### 1.3 Colour-only state check (SC 1.4.1)

- Error states: do they encode the error with both colour and an icon / text label? (yes / no / partial):
- Required-field markers: colour-only or paired with an asterisk / label? (colour-only / paired):
- Status chips: text + colour, or colour-only dots? (text+colour / colour-only):
- Chart or data-viz surfaces (if any): differentiated by shape / pattern as well as hue? (yes / no / n/a):

## 2. Motion signature audit

### 2.1 Observable primitive set (chapter 05)

Walk the surface interacting with buttons, menus, modals, dropdowns, hero animations. Tick each primitive you can observe.

- [ ] Fade in / out
- [ ] Slide in / out
- [ ] Scale in / out
- [ ] Expand / collapse
- [ ] Reorder / position (FLIP)
- [ ] Loading pulse / shimmer
- [ ] Feedback micro-pulse
- [ ] Streaming cursor / thinking indicator (AI products only)

Observed signature animation (if any — specific loading / hero / "thinking" animation that reads as brand-forward): <short description>.

### 2.2 Duration feel

Eyeball the timings. Chapter 05 duration bands: `micro` (80–120 ms), `short` (150–200 ms), `standard` (250–350 ms), `emphasised` (400–600 ms), `ambient` (1500+ ms loops). Chapter rule: **exits are 50–80% of entrances**; **nothing interactive over 600 ms**.

- Modal / drawer / sheet open (standard band expected): <approx. ms> — feels <fast / right / slow>.
- Modal / drawer / sheet close (should be 50–80% of open): <approx. ms> — ratio <open/close>.
- Hover micro-feedback (micro band expected): <approx. ms>.
- Any interactive transition over 600 ms observed: <yes — describe / no>.

### 2.3 `prefers-reduced-motion` behaviour

Toggle emulation on:

- **Chrome / Edge:** DevTools → `⋮` (Customize and control) → **More tools** → **Rendering** → *Emulate CSS media feature `prefers-reduced-motion`* → set to `reduce`.
- **Firefox:** `about:config` → `ui.prefersReducedMotion` → `1`. Or OS setting.
- **OS-level** (any browser inherits): macOS → System Settings → Accessibility → Display → Reduce motion. Windows → Settings → Accessibility → Visual effects → Animation effects. iOS → Settings → Accessibility → Motion → Reduce Motion.

Reload and re-interact. Record:

- Is motion disabled / reduced / unchanged under `reduce`?
- If disabled: does the surface still signal state changes (short opacity fade, instant-position shift, a decisive feedback) — chapter 05's **"replace, don't just disable"** rule — or does it feel broken / snappy with no feedback?
- Essential motion (loading indicators, streaming cursor): does amplitude reduce (per chapter 05) or is it disabled outright?
- Auto-playing animations over 5 s: present? pause control available (SC 2.2.2)?

### 2.4 Verdict against chapter 05's day-one obligation

- One-sentence verdict on `prefers-reduced-motion` honouring (yes with replace / yes with disable-only / partial / no):

## 3. Remediations

For each failure, propose a specific, cited fix. Use the chapter's named anti-patterns and prescriptions.

| # | Failure (short) | Chapter rule / anti-pattern cited | Specific proposed fix |
|---|-----------------|-----------------------------------|-----------------------|
| 1 |                 |                                   |                       |
| 2 |                 |                                   |                       |
| … |                 |                                   |                       |

## 4. Ship-gate verdict

One paragraph: given the chapter-04 "WCAG 2.2 AA from day one" baseline and the chapter-05 `prefers-reduced-motion` baseline, would you let this surface ship? Which failures would block, and which would land as follow-up tickets?
```

**Expected output:** `contrast-and-motion-audit.md` scaffolded; the surface name and audit date filled in.

### Step 2 — Collect the colour values from the live surface (15 min)

Open DevTools on the surface. For each row of the contrast table:

1. **Inspect the element** (right-click → Inspect, or `Cmd+Shift+C` to toggle the inspector).
2. **In the Computed / Styles pane**, read the `color` property for the text and the `background-color` (or the resolved value of the effective background — sometimes the background is on a parent; walk up the tree to find the actual painted colour).
3. **Record the hex / rgba / hsl value** in the table.
4. **Note the font-size and font-weight** for the text row — these decide whether SC 1.4.3's **normal-text 4.5:1** threshold or the **large-text 3:1** threshold applies (large = 18 pt / 24 px regular or 14 pt / 18.66 px bold).

Useful helper: Chrome's DevTools **Accessibility pane** (next to Styles / Computed) reports the contrast ratio directly against the detected background. Record it, but still verify in WebAIM — DevTools occasionally misdetects the painted background, especially under translucent overlays or SVG `currentColor`.

For focus rings and borders (rows 6 and 7): give the element keyboard focus by tabbing to it, then inspect. The focus style is typically in a `:focus-visible` pseudo-class — expand the Styles pane to see it.

**Expected output:** Rows 1–8 of the light-mode contrast table have `Foreground value` and `Background value` columns filled in, plus `Font size / weight` for the text rows.

### Step 3 — Run each pair through the WebAIM Contrast Checker (15 min)

Go to [WebAIM's Contrast Checker](https://webaim.com/resources/contrastchecker/). For each row:

1. Paste the foreground hex into **Foreground Color**; paste the background hex into **Background Color**.
2. Note the **Contrast Ratio** returned (e.g., `4.63:1`).
3. Look at the WCAG pass / fail column:
   - **Normal AA** passes at ≥ 4.5:1 (SC 1.4.3 normal text)
   - **Large AA** passes at ≥ 3:1 (SC 1.4.3 large text)
   - **Graphical Objects and User Interface Components (AA)** passes at ≥ 3:1 (SC 1.4.11 — for the non-text rows 5, 6, 7)
4. Fill the `Contrast ratio (WebAIM)` and `AA pass?` columns.
5. Optional: run the same pair through [APCA](https://www.myndex.com/APCA/) <!-- needs-research: confirm current Myndex APCA page URL --> for a perceptual cross-check. APCA scores are not a WCAG replacement, but they correlate better with actual readability on edge cases (very light or very saturated colours).

Chapter-04 anti-patterns to watch for as you work:

- **Body links at brand-500 on white usually fail AA.** Chapter 04's named fix: shift to brand-700 or brand-800 for text contexts.
- **Thin light-grey focus rings on near-white backgrounds.** Chapter 04's named fix: use the brand colour or a high-contrast neutral for focus; test the pair.
- **Pure black backgrounds in dark mode** (if auditing dark mode). Chapter 04's convention: `#0A0A0A` to `#111111`.
- **Hover / active state failing contrast even when resting state passes.** Record resting-state ratio, then trigger hover and re-check.

**Expected output:** Rows 1–8 complete across all columns. Flag each failure with a brief one-line note in `Evidence` ("DevTools Accessibility pane reports 4.1:1; WebAIM confirms").

### Step 4 — Dark-mode audit (if present) (10 min)

Toggle dark mode. In DevTools:

- **Emulate at the browser level** — Rendering panel → *Emulate CSS media feature `prefers-color-scheme`* → `dark`.
- **Or use the product's own toggle** if it has one (chapter 04 argues the product should respect `prefers-color-scheme` by default *and* offer an explicit toggle — note whether this product does both).

If the product responds to `prefers-color-scheme: dark`:
- Repeat steps 2 and 3 for the same eight rows in dark mode.
- **Check surface elevation.** Chapter 04's rule: in dark mode, "elevated" surfaces are typically *lighter* than the base (card above background one step toward grey). Does this product honour the convention? (If elevated surfaces are *darker* than the base in dark mode, flag it.)
- **Check pure-black usage.** If the base background is `#000000` or `#FFFFFF` on the dark text side, flag against the chapter's "pure black and pure white are usually wrong" convention.

If the product does **not** respond to `prefers-color-scheme`:
- Note it. Chapter 04 is explicit: dark mode is a day-one decision, not a Series A retrofit. The absence of dark-mode support on a product that otherwise targets an operator-coded or developer audience is a chapter-04 "ship without dark mode because 'it's not MVP'" anti-pattern. Record this in the remediation table.

**Expected output:** Section 1.2 complete (filled or marked "dark mode absent — flagged as chapter-04 anti-pattern").

### Step 5 — Colour-only state check (5 min)

Section 1.3 covers SC 1.4.1 (Use of Color). Walk the surface and find:

- **An error state** — trigger a form submission with a known-invalid input, or find an existing error state in product (e.g., failed payment, invalid email). Record whether the error is signified by both colour (red) *and* text / icon, or colour alone.
- **A required-field marker** — any form asking for user input. Record whether the marker is an asterisk / label, or a coloured dot / border alone.
- **A status chip or badge** — "Success" / "Pending" / "Error" indicators. Record whether the chip has text, or is a colour-only dot.
- **A chart or data-viz surface** (if any) — if the product renders charts, are the series differentiated by shape / pattern as well as hue? Dashed vs. solid line, circle vs. square marker, pattern fills? Colour-only series differentiation is a chapter-04 anti-pattern.

Chapter-04 context: approximately 8% of men and 0.5% of women have colour-vision deficiency; shipping colour-only state encoding is shipping a product that is unreadable to a meaningful fraction of users. Pressure-test with Chrome DevTools's Rendering → *Emulate vision deficiencies* (Protanopia / Deuteranopia / Tritanopia / Achromatopsia) if you want visual evidence for the remediation note.

**Expected output:** Section 1.3 filled in.

### Step 6 — Motion audit and reduced-motion toggle (15 min)

Section 2 covers chapter 05. Interact with the surface — hover primary buttons, open a modal / drawer, scroll the hero, trigger a loading state. Tick each observable primitive from chapter 05's seven-or-eight-primitive vocabulary in section 2.1.

**Duration feel (section 2.2).** Chapter 05's rule set:

- Micro: 80–120 ms (hover, focus transitions, feedback pulses).
- Short: 150–200 ms (tooltip / popover enter).
- Standard: 250–350 ms (modal / drawer / sheet open; expand / collapse).
- Emphasised: 400–600 ms (hero, page-level, celebratory).
- Ambient: 1500+ ms (loops).
- **Exits: 50–80% of entrances.** Modal close at 150 ms vs. open at 300 ms is correct; close at 300 ms vs. open at 300 ms is slow.
- **Nothing interactive over 600 ms.** Above that the user reads it as lag.

Eyeball the surface's modal open and close — can you tell whether the close is shorter than the open? If both feel equal, that is a chapter-05 "exits are 50–80% of entrances" failure. Record the ratio approximately.

**`prefers-reduced-motion` test (section 2.3).** Toggle emulation using the method in the scaffold. Chapter 05's **three disciplines** to verify under `reduce`:

1. **Does the product respond at all?** If the same 300 ms slide-in and 500 ms modal open play unchanged, the surface is shipping with **no `prefers-reduced-motion` handler** — chapter 05's "single most common accessibility defect in motion".
2. **Does it replace, not just disable?** Chapter 05 is explicit: *do not just disable motion — replace it*. A 300 ms slide-in should become a short opacity fade (<100 ms) at final position, so the user still sees a decisive state change. If motion is snapped to zero with no acknowledgement (elements teleport), the reduced-motion mode feels broken — that is a chapter-05 failure separate from not-handling-at-all.
3. **Essential motion still runs at reduced amplitude.** A streaming cursor or loading spinner should keep going (the user has to know work is happening) but at lower amplitude — slower blink, smaller pulse. Chapter 05 is explicit about this. Check whether the product disables the loading indicator entirely or keeps it at minimised amplitude.

**Auto-playing 5+-second animations (section 2.3).** Chapter 05 cites SC 2.2.2 (Pause, Stop, Hide): auto-playing animations over 5 seconds must be pausable. A hero-video loop on a marketing site is the usual case — look for a pause control or auto-pause on viewport-exit. Flag absence.

**Expected output:** Section 2 complete.

### Step 7 — Write the remediations and verdict (10 min)

For each failure flagged in sections 1 and 2, write one remediation row in section 3. The format is `failure → chapter rule cited → specific proposed fix`. Examples of the shape:

- Failure: Body link `#5B6FEE` on `#FFFFFF` fails SC 1.4.3 at 4.1:1.
  Rule cited: Chapter 04's **"Contrast-failing links in body text"** anti-pattern — brand-500 on white usually fails AA.
  Fix: Shift link colour to the equivalent of **brand-700 or brand-800** for text contexts; keep brand-500 for the primary CTA fill (which is paired with white text on a solid button, a different pair).

- Failure: Focus ring `#C0C7D6` on `#F6F7F8` fails SC 1.4.11 at 1.9:1.
  Rule cited: Chapter 04's **"Focus indicators at ≥ 3:1 against adjacent colour"** — a thin light-grey focus ring on a near-white background is a common accessibility defect.
  Fix: Use the **brand colour or a high-contrast neutral for focus**; a ring at `brand-600` or `neutral-900` against this background would pass at ≥ 4:1.

- Failure: Dark mode absent; `prefers-color-scheme: dark` is ignored by the product.
  Rule cited: Chapter 04's **"Shipping without dark mode because 'it's not MVP'"** anti-pattern — dark mode is a day-one decision, not a Series A retrofit.
  Fix: Author a parallel `[data-theme="dark"]` role-token block in CSS custom properties; target minimum viable coverage of `fg-primary`, `bg-primary`, `bg-secondary`, `border-primary`, `accent-primary`, `accent-hover` first.

- Failure: `prefers-reduced-motion` honored by setting all durations to 0 ms; element entrances snap with no acknowledgement.
  Rule cited: Chapter 05's **"do not just disable motion — replace it"** rule — a motion-reduced user still needs feedback that a state has changed.
  Fix: Under `prefers-reduced-motion: reduce`, replace slide / scale entrances with a short opacity fade (under 100 ms) at final position. Keep loading indicators running at reduced amplitude (slower blink / smaller pulse).

Finish with the one-paragraph **ship-gate verdict** in section 4. Chapter 04's baseline ("WCAG 2.2 AA from day one") and chapter 05's baseline (`prefers-reduced-motion` respect) are the standard. Which failures would block ship, which would land as follow-up tickets, and how far from the chapter baseline does the surface currently sit?

**Expected output:** Sections 3 and 4 complete.

### Step 8 — Checkpoint (5 min)

Re-read the audit end-to-end. Verify:

- [ ] All eight light-mode contrast rows have a WebAIM-reported ratio and an AA pass / fail verdict.
- [ ] Dark-mode section is either filled in or explicitly marked "dark mode absent — flagged as chapter-04 anti-pattern" with no empty cells.
- [ ] Colour-only state check (section 1.3) is filled in for errors, required fields, status chips, and charts (or marked "n/a" where a surface does not exist).
- [ ] At least four motion primitives from chapter 05's eight are observed (or the shortfall is explicitly noted — "product has no modal or drawer" is a valid answer).
- [ ] `prefers-reduced-motion` was actually toggled (DevTools Rendering, OS setting, or `about:config`) — not inferred from the Figma / landing-page screenshot.
- [ ] Every failure row in the audit has a corresponding remediation row with a **chapter rule cited** (not "it should be more accessible" — the citation is the discipline).
- [ ] The ship-gate verdict names at least one specific blocker and at least one follow-up-ticket failure, with the baseline cited.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Add axe DevTools as a sanity check.** Install the [axe DevTools extension](https://www.deque.com/axe/devtools/) and run a scan on the same surface. Does it flag the same contrast failures you found manually? What does it catch that you missed? What do you catch that it misses? Chapter 04 recommends axe in CI as a regression guard — this is the first feel for what that guard reports.
- **Run the vision-deficiency simulations.** Chrome DevTools → Rendering → *Emulate vision deficiencies* → Protanopia / Deuteranopia / Tritanopia / Achromatopsia. Walk the surface under each. Record which state encodings become unreadable; add those to the remediation list. Chapter 04's SC 1.4.1 ("Use of Color") is testable this way.
- **Audit a second surface in the other mode.** If your first audit was a light-mode-primary surface with no dark mode, pick a dark-mode-primary surface (Linear, a developer-tool dashboard) and run the audit again on it. Chapter 04's rules apply symmetrically; the audit shape does not change, but the specific anti-patterns (pure-black, hue-shift-not-just-lightness) are easier to catch on a dark-primary surface.
- **Author a one-page memo to the product team** naming the three most-blocking failures you found, each with its chapter citation and proposed fix. This is the handoff artefact from audit to fix; it is the shape a Founding Designer uses to route accessibility work without a formal accessibility practice in place.
- **Pair with a learner.** Each of you audits the same surface independently, then compare. Where you disagree on a pair's ratio or on whether a motion counts as "replaced" vs "disabled" is useful signal on where the chapter rules meet subjective read.
- **Build the contrast audit into CI.** If the surface is yours to control, author a quick [Pa11y](https://pa11y.org/) <!-- needs-research: confirm Pa11y current URL and status --> or axe-CI script that fails the build on new contrast failures. Chapter 04's workflow ("Leonardo → tokens → Stark / DevTools → axe in CI") lands here.

## What this lab is not

- It is not [exercise-04](../exercises/exercise-04-colour-and-contrast-with-accessibility-check.md). Exercise-04 *designs* a full brand + semantic + role-token colour system for your own product with contrast baked in. This lab *audits* an already-shipped surface someone else designed and proposes remediations.
- It is not [exercise-05](../exercises/exercise-05-motion-signature-primitive-set.md). Exercise-05 *designs* a motion-primitive set and a custom thinking animation with `prefers-reduced-motion` handled from day one. This lab *audits* motion on a shipped surface.
- It is not a full accessibility audit. WCAG 2.2 AA has more SCs than contrast; ARIA, keyboard navigation, screen-reader narration, focus-order, form labels, and heading structure are all in scope at Series A. The full accessibility decode lives in [`mod-109`](../../mod-109-accessibility-and-inclusive-design/). This lab stays on the two day-one obligations chapters 04 and 05 name.
- It is not legal advice. The [EU Accessibility Act](https://ec.europa.eu/social/main.jsp?catId=1202) <!-- needs-research: confirm current EAA reference URL --> brings WCAG 2.2 AA into enforceable scope for many products in the EU; the US Section 508 and ADA frameworks apply separately. A contrast audit is a floor, not a compliance verdict.
- It is not an APCA audit. Chapter 04 names APCA as a perceptually-tuned alternative that correlates better with actual readability but is **not yet part of the WCAG spec**. APCA is useful as a cross-check (stretch step above); it is not the audit's primary metric. WCAG 2.2 AA via WebAIM is the baseline.
