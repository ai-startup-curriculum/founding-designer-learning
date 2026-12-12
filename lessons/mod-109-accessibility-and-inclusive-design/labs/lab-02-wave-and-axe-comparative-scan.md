# lab-02: WAVE and axe DevTools Comparative Scan — Three Public Pages, Two Tools, One Cheat Sheet

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual. Requires a Chromium or Firefox browser that can install extensions. No local codebase, no repo, no CI setup — the whole lab is browser-only against public URLs.

## Objective

Install **both WebAIM WAVE** and **Deque axe DevTools** as browser extensions, run them side-by-side against **three public web pages** chosen to produce different finding profiles, and produce one `wave-vs-axe-cheat-sheet.md` that answers the question: **"on a given accessibility question, which tool do I open first, and what does the other one add?"**

The lab is the **tool-literacy warm-up** for [chapter 03](../03-automated-audit-wave-and-axe.md). Where [exercise 03](../exercises/exercise-03-wave-and-axe-scan-and-triage.md) runs both tools against the learner's **own product**, triages into tickets, and wires axe-core into CI, this lab runs the same two tools against **public pages whose findings are stable** — so the learner can learn each tool's surface (overlay annotations vs structured issue list) and build the pattern-recognition for "WAVE for orientation, axe for triage" without the pressure of filing tickets on their own repo at the same time.

Doing this lab before exercise 03 means the exercise's installation + first-scan steps take minutes instead of 20, and the triage decisions in the exercise are informed by a written cheat sheet. Doing it after the exercise reinforces the tool-reading habit so future audits are five-minute passes, not thirty-minute ones.

## Prerequisites

- Read [chapter 03 — Automated Audit: WAVE and axe DevTools](../03-automated-audit-wave-and-axe.md) in full. Skim [chapter 01 — The WCAG 2.2 AA Baseline](../01-wcag-22-aa-baseline.md) if you have not already read it — the WCAG success criteria citations the two tools emit (1.4.3, 2.4.7, 1.3.1, 4.1.2, etc.) are introduced there.
- A Chrome, Edge, or Firefox browser able to install extensions.
- A plaintext editor and ~60 minutes.
- Internet access to the public pages scanned.
- **No** account, no product repo, no Node, no CI config in this lab — it is exclusively browser extension + public pages + markdown note-taking.

## What you will produce

One file: `wave-vs-axe-cheat-sheet.md`, roughly 2–3 pages, with:

- **Three scan-result sections** — one per public page scanned — each with the raw counts from both tools and 3–5 representative findings per tool for that page.
- **A side-by-side comparison table** — one row per finding class (contrast, labels, alt text, ARIA, headings, keyboard, landmarks, etc.) showing which tool caught it, how, and with what severity / citation.
- **A "which tool first" cheat sheet** — six to ten lines, the artefact you tape above the monitor so the next scan is a sixty-second decision rather than a five-minute debate.
- **A "what neither tool caught" line** — a short note on at least one finding kind both tools missed on the pages you scanned, to reinforce that passing axe is **necessary and insufficient** per chapter 03.

Optional stretch: a fourth-page scan, a Lighthouse cross-check, or a `eslint-plugin-jsx-a11y` dry run.

---

## Steps

### Step 1 — Install both extensions (~10 min)

Install both, in whichever browser you use day-to-day.

- **WAVE browser extension** — the [WebAIM WAVE extension](https://wave.webaim.org/extension/) <!-- needs-research: confirm current WAVE extension URL --> for Chrome / Edge / Firefox. Click Add; accept the permissions.
- **axe DevTools browser extension** — the [Deque axe DevTools extension](https://www.deque.com/axe/devtools/browser-extension/) <!-- needs-research: confirm current axe DevTools extension URL --> for Chrome / Edge / Firefox. Click Add; accept the permissions.

Once installed:

- **WAVE** lives in the toolbar as an extension icon; clicking it toggles a right-side overlay plus annotations on the live page.
- **axe DevTools** lives inside the browser's DevTools panel (right-click → Inspect, then look for an "axe DevTools" tab alongside Elements / Console / Network).

Confirm both load without errors on a known-clean page — [WebAIM's own homepage](https://webaim.org/) <!-- needs-research: confirm URL --> or [The A11y Project](https://www.a11yproject.com/) <!-- needs-research: confirm URL -->. If WAVE shows **thousands** of errors on WebAIM's homepage, something is misconfigured — revisit the extension permissions.

Create the working file:

```bash
mkdir -p ~/mod-109-labs/lab-02 && cd ~/mod-109-labs/lab-02
touch wave-vs-axe-cheat-sheet.md
```

Paste the scaffold:

```markdown
# WAVE vs axe DevTools — Comparative Cheat Sheet

Chapter references: `03-automated-audit-wave-and-axe.md`, `01-wcag-22-aa-baseline.md`.
Primary sources: wave.webaim.org/extension, deque.com/axe/devtools/browser-extension
Lab date: <YYYY-MM-DD>.

## Page 1 — <known-accessible reference page>

- URL:
- Expected finding profile: low (public accessibility reference site).

### WAVE results
- Errors (red):
- Contrast Errors:
- Alerts (yellow):
- Features (green):
- Three representative findings (if any):
  1.
  2.
  3.

### axe DevTools results
- Critical:
- Serious:
- Moderate:
- Minor:
- Three representative findings (if any, with WCAG citation):
  1.
  2.
  3.

### Comparison
- Where WAVE and axe agreed:
- Where they disagreed:

---

## Page 2 — <generic SaaS or marketing page>

- URL:
- Expected finding profile: mixed.

### WAVE results
- Errors:
- Contrast Errors:
- Alerts:
- Features:
- Three representative findings:
  1.
  2.
  3.

### axe DevTools results
- Critical:
- Serious:
- Moderate:
- Minor:
- Three representative findings (with WCAG citation):
  1.
  2.
  3.

### Comparison
- Where WAVE and axe agreed:
- Where they disagreed:

---

## Page 3 — <older or pattern-heavy page>

- URL:
- Expected finding profile: higher, pattern-rich.

### WAVE results
- Errors:
- Contrast Errors:
- Alerts:
- Features:
- Three representative findings:
  1.
  2.
  3.

### axe DevTools results
- Critical:
- Serious:
- Moderate:
- Minor:
- Three representative findings (with WCAG citation):
  1.
  2.
  3.

### Comparison
- Where WAVE and axe agreed:
- Where they disagreed:

---

## Side-by-side finding-class comparison

| Finding class | WAVE caught | axe caught | On which page | Notes |
|---------------|-------------|------------|---------------|-------|
| Contrast ratio below 4.5:1 (1.4.3) | | | | |
| Non-text contrast below 3:1 (1.4.11) | | | | |
| Missing form label (1.3.1 / 3.3.2) | | | | |
| Missing or empty alt (1.1.1) | | | | |
| Empty link / button (2.4.4 / 4.1.2) | | | | |
| Skipped heading level (1.3.1) | | | | |
| Missing <main> or landmark (1.3.1 / 2.4.1) | | | | |
| Invalid ARIA attribute (4.1.2) | | | | |
| Redundant link text (2.4.4) | | | | |
| target="_blank" without warning | | | | |
| Keyboard operability (2.1.1) | | | | |

## "Which tool first" cheat sheet

(Six to ten lines, taped-above-monitor shape.)

-

## What neither tool caught

- 
```

**Expected output:** both extensions installed and working against a known-clean reference page; `wave-vs-axe-cheat-sheet.md` scaffolded with three empty scan sections, a comparison table, and the cheat-sheet and "neither caught" sections.

### Step 2 — Scan Page 1: a known-accessible reference page (~10 min)

Pick a page you expect to produce a **low** WAVE / axe profile. Good candidates:

- The homepage of [WebAIM](https://webaim.org/) <!-- needs-research: confirm URL --> — accessibility consultancy, their own site is reviewed regularly.
- The homepage of [The A11y Project](https://www.a11yproject.com/) <!-- needs-research: confirm URL --> — an accessibility-focused community site.
- The [W3C WAI home](https://www.w3.org/WAI/) <!-- needs-research: confirm current W3C WAI URL --> — the authoring body itself.
- Your own design-system catalog page or a Radix / shadcn docs page — these are usually closer to clean than a typical product surface.

Run both tools in sequence:

1. **Load the page** in a normal state.
2. **Click the WAVE extension icon.** The overlay appears on the right; red Errors, red-and-C Contrast Errors, yellow Alerts, green Features. Note the counts in each category; click any red icon on the page to see the DOM region.
3. **Open DevTools** (`Cmd+Option+I` on macOS, `F12` or `Ctrl+Shift+I` on Windows / Linux). Find the **axe DevTools** tab. Click **Scan All of My Page**. The issue list appears, grouped by severity (Critical / Serious / Moderate / Minor) with WCAG citations.
4. **Record the raw counts** in your scaffold under Page 1.
5. **Pick 3 representative findings per tool** (if findings exist). For each, note: the DOM element, the finding description, and — for axe — the WCAG success criterion.
6. **Write the "where they agreed / disagreed" paragraph.** On a clean page, both will usually agree on near-zero findings — note the one or two they disagree on if any (e.g., WAVE flags a redundant link text as an Alert, axe does not; axe flags a `color-contrast` issue WAVE's contrast check does not).

**Expected output:** Page 1 section fully filled in, with raw counts and 2–3 representative findings per tool. If the page is truly clean, both sections may read "0 Errors / 0 Critical / 0 Serious" — in which case your "representative findings" become "N/A — page is clean".

### Step 3 — Scan Page 2: a generic SaaS or marketing page (~10 min)

Pick a page you expect to produce a **mixed** profile. Good candidates:

- The marketing homepage of any well-known SaaS product you use day-to-day (your CRM, your email client, your invoicing tool). Pick one you can ethically audit without logging in.
- A general news site (The Guardian, BBC News, NPR).
- A blog post on a developer-focused publication.

Avoid: your own product (that's exercise 03); banking, healthcare, or dating sites (ethical / consent complexities); a page behind a login.

Repeat the scan sequence from Step 2. Record raw counts; capture 3 representative findings per tool; write the agreed / disagreed paragraph.

Expect: WAVE will likely show 3–15 contrast errors (SaaS marketing pages routinely have muted text that fails), a handful of alerts (redundant link text, skipped heading levels, `target="_blank"`), and 0–5 outright errors (missing form label, empty link). axe will likely show 2–8 Serious findings concentrated on `color-contrast`, `button-name` or `link-name`, and maybe `landmark-unique` if the page has two `<main>` elements.

Pay attention to the **WCAG citations axe emits**. WAVE provides category-level citations (e.g., "Contrast Error"); axe provides the specific criterion ("WCAG 2 Level AA, 1.4.3 Contrast (Minimum)"). The axe citation is what you would paste into a VPAT / ACR row ([chapter 05](../05-ada-and-eaa-legal-baseline.md)); WAVE is what gives you the visual DOM region to triage.

**Expected output:** Page 2 section fully filled in with raw counts and 3 representative findings per tool, each axe finding carrying its WCAG citation.

### Step 4 — Scan Page 3: an older or pattern-heavy page (~10 min)

Pick a page you expect to produce a **higher** profile — richer in pattern-level findings. Good candidates:

- A government services page (DMV, local council, passport renewal) — often retrofitted, often pattern-rich.
- A university site's older subsection (e.g., a department page that has not been redesigned recently).
- An e-commerce product page with a lot of chrome (product images, reviews, add-to-cart, specs tab panels, size pickers, image galleries).
- A news-site article page with heavy ad / recommendation surfaces.

Repeat the scan sequence. Record raw counts; capture 3 representative findings per tool; write the agreed / disagreed paragraph.

Expect: 15–60 findings in WAVE Alerts, 5–30 contrast errors, 1–10 errors. axe will likely surface 5–20 Serious findings with a wider distribution of WCAG criteria (contrast, labels, alt, ARIA, headings, landmarks). The density is the point — a page with pattern-rich chrome tends to produce **systemic** findings (one Button component with a contrast issue fails on every page using it), which is the shape chapter 03's **token-level fix cascades** paragraph predicts.

**Expected output:** Page 3 section fully filled in; raw counts show a higher distribution than Pages 1 and 2; representative findings include at least one systemic finding (a reusable component failing across the page).

### Step 5 — Fill in the finding-class comparison table (~10 min)

Go back through the three scan sections and fill in the **side-by-side finding-class comparison table** in the scaffold. One row per finding class; for each row, note which tool caught it, on which page(s), and any notes on how they described the same issue differently.

A strong shape:

```markdown
| Finding class | WAVE caught | axe caught | On which page | Notes |
|---------------|-------------|------------|---------------|-------|
| Contrast ratio below 4.5:1 (1.4.3) | Yes — "Contrast Errors" category, 12 instances | Yes — Serious, rule `color-contrast`, 8 instances | Page 2, Page 3 | axe de-duplicates by element; WAVE counts per-render instance so its number is higher. axe's citation (1.4.3) is paste-able into a VPAT row; WAVE's "Contrast Error" label is not. |
| Non-text contrast below 3:1 (1.4.11) | Partial — detected form-field border contrast on Page 3 | Yes — Serious, rule `color-contrast-enhanced` (sometimes) | Page 3 | WAVE's main contrast check is for text; non-text requires looking at the Alerts category. axe catches both but in separate rules. |
| Missing form label (1.3.1 / 3.3.2) | Yes — "Missing form label" Error | Yes — Serious, rule `label` | Page 2 | Both catch; WAVE's annotation on the page makes the specific field easier to see; axe's list makes it easier to count. |
| Missing or empty alt (1.1.1) | Yes — "Missing alternative text" Error | Yes — Critical, rule `image-alt` | Page 3 | Both catch. Note axe is Critical here, not Serious — missing alt on a meaningful image is a 1.1.1 Level A failure. |
| Empty link / button (2.4.4 / 4.1.2) | Yes — "Empty link" Error | Yes — Serious, rule `link-name` / `button-name` | Page 3 | Both catch; WAVE's visual overlay helps identify icon-only buttons; axe gives the citation. |
| Skipped heading level (1.3.1) | Yes — Alert, not Error | Yes — Moderate, rule `heading-order` | Page 2 | WAVE promotes this to Alert but not Error; axe Moderate. Both agree it is below the Serious bar. |
| Missing <main> or landmark (1.3.1 / 2.4.1) | Partial — "Features" when present, not always flagged if absent | Yes — Moderate, rule `landmark-one-main` | Page 3 | axe is better at catching the absence of landmarks; WAVE is better at visualising the ones that are present. |
| Invalid ARIA attribute (4.1.2) | Partial | Yes — Serious or Critical, rule `aria-valid-attr` or `aria-valid-attr-value` | Page 3 | axe is noticeably better here; WAVE's ARIA category is more descriptive than prescriptive. |
| Redundant link text (2.4.4) | Yes — Alert | No (rarely flagged) | Page 2, Page 3 | WAVE is noticeably better here — an explicit Alert class. axe considers this a content issue outside its automated rules. |
| target="_blank" without warning | Yes — Alert | No | Any | WAVE-specific Alert; axe does not flag. |
| Keyboard operability (2.1.1) | No (static analysis cannot catch) | No (static analysis cannot catch) | Any | Neither tool simulates keyboard interaction; both miss focus traps, modal release, roving-tabindex bugs. This is the chapter-04 manual-walkthrough territory. |
```

The point of the table: **WAVE and axe overlap substantially but not completely**; each tool has rules the other does not, and the WCAG-citation shape differs (WAVE labels by category, axe cites by criterion). Chapter 03's "WAVE for orientation, axe for triage" is defensible against the table.

**Expected output:** Comparison table filled in with at least the rows above, honestly noting where each tool caught / partially caught / did not catch each finding class.

### Step 6 — Write the "which tool first" cheat sheet (~10 min)

Compress what you learned into **six to ten lines** — the artefact you tape above the monitor so the next scan is a sixty-second decision rather than a five-minute debate.

A strong shape (yours will differ):

```markdown
## "Which tool first" cheat sheet

- **Question: "Where is accessibility bleeding on this page?"** → WAVE first.
  The overlay gives you the visual map; red icons on the page are faster to
  orient than a flat list.
- **Question: "What is the severity-and-citation list I can triage?"** → axe
  second. The DevTools panel with Critical / Serious / Moderate / Minor and the
  WCAG-criterion citation is the shape of a ticket backlog and a VPAT row.
- **Question: "Is contrast failing?"** → WAVE catches text-contrast most
  readably (per-pair visual); axe also catches, with the cite-able 1.4.3 /
  1.4.11 citation for the VPAT.
- **Question: "Are ARIA attributes misused?"** → axe. Its `aria-*` rules are
  more specific than WAVE's ARIA category.
- **Question: "Is the heading hierarchy right?"** → either; WAVE's Structure
  view visualises the tree, axe's `heading-order` flags skipped levels.
- **Question: "Is there a redundant-link-text or target=\"_blank\" issue?"** →
  WAVE. These are WAVE-specific Alerts.
- **Question: "What is the ship-bar status for CI?"** → axe. Set CI at zero
  Critical and zero Serious (chapter 03); Moderate / Minor are warnings.
- **Question: "Does the keyboard user actually reach this?"** → NEITHER. That
  is the chapter-04 manual-walkthrough territory.

## Default order in a 5-minute per-page scan
1. WAVE: orient. 60 seconds.
2. axe: triage. 3–4 minutes.
3. If findings touch a shared token or primitive, promote to design-system work.
```

Rules for writing yours:

- **Each bullet names the question first and the tool second.** This is how you remember which tool to open when the question arrives in your head, not the other way around.
- **At least one bullet names what neither tool catches** (keyboard operability, screen-reader-announcement quality, cognitive load, slow-network performance).
- **The default order is the chapter-03 pattern — WAVE for orientation, axe for triage** — not reversed.
- **Keep under ten lines.** Longer is a reading document, not a cheat sheet.

**Expected output:** Cheat sheet filled in with 6–10 bullets and a two-line default-order summary.

### Step 7 — Write the "what neither tool caught" line (~5 min)

In the final section, write a short paragraph or 2–3 bullets naming at least one kind of finding **neither tool caught** on the pages you scanned. Use the pages you just scanned as evidence.

Candidates to name (pick what you actually observed):

- **Modal with no return-focus on close.** If Page 2 or 3 had a modal / dialog, opening and closing it keyboard-only probably showed focus lands at document root rather than returning to the trigger — neither WAVE nor axe flagged this.
- **Keyboard trap.** A sortable list, a custom dropdown, or a media player where Tab reaches but cannot exit — neither tool simulates the Tab sequence.
- **Screen-reader-unintelligible announcement.** The `aria-label` is present (both tools pass) but reads as "button button button" or a 30-word label that is useless — this is chapter 04 territory.
- **Streaming / live-region spam.** If any page had a live notification that updated every second, neither tool notes that this will interrupt a screen-reader user mid-task.
- **Cognitive / content quality.** Reading level, jargon density, decision count — chapter 06 inclusive-design territory.

The shape to write:

```markdown
## What neither tool caught

- On Page 2 I opened the site's newsletter-signup modal; keyboard-closing it
  (Escape) dropped focus to the document root, not back to the Subscribe
  trigger. Neither WAVE nor axe flagged this — it is the chapter-04 manual-
  walkthrough territory.
- On Page 3 the main search input had both an `aria-label` and a placeholder;
  both tools pass. VoiceOver reads it as "Search, edit text, blank, Search" —
  the double announcement is annoying but not an audit failure.
- Neither tool reports on the page's reading level or decision count. The
  chapter-06 inclusive-design axes would reveal findings both tools are blind
  to by construction.
```

The point: **passing both tools is necessary and insufficient** — chapter 03's "accessible by inspection" fallacy, concrete.

**Expected output:** "What neither tool caught" section filled in with 2–4 specific observations, each tied to a page you scanned and a chapter (04 for manual screen-reader, 06 for inclusive design).

### Step 8 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] Both WAVE and axe DevTools are installed and work against public pages.
- [ ] All three pages have their scan sections filled in with raw counts, 2–3 representative findings per tool, and a short agreed / disagreed paragraph.
- [ ] axe findings carry their WCAG success-criterion citation (e.g., "1.4.3", "2.4.7", "4.1.2").
- [ ] The finding-class comparison table has at least the 11 rows named above; each row honestly notes whether each tool caught it.
- [ ] The "which tool first" cheat sheet is 6–10 bullets plus a default-order summary; each bullet names the question first and the tool second.
- [ ] The "what neither tool caught" section names at least two specific observations from the pages you scanned, each tied back to chapter 04 or chapter 06.
- [ ] The whole file is under 3 pages of Markdown and reads in ~5 minutes.
- [ ] The CI pass-bar discipline from chapter 03 (zero Critical, zero Serious) appears somewhere in the cheat sheet or the default-order summary.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Add a fourth page.** Pick a page that is likely to break both tools in an interesting way — a heavy JavaScript SPA that loads most content after the initial scan (axe sees an empty page), a page with a giant iframe (axe will not scan inside by default), or a page that uses `shadow-dom` extensively. The point is to understand the **boundary conditions** of the two tools — the places where "run WAVE + axe" is not sufficient and the manual pass from chapter 04 is required.
- **Install `eslint-plugin-jsx-a11y` locally** on a scratch React project. Lint a hand-rolled `<div onClick>` component and observe which rules fire. Chapter 03 names `eslint-plugin-jsx-a11y` as the write-time surface; this lab was browser-time. Doing both closes the write-time → CI-time → scan-time loop.
- **Add Lighthouse to the mix** on the three pages. Open DevTools → Lighthouse → run the Accessibility audit on Mobile. Lighthouse uses axe-core under the hood for the accessibility category but adds performance / SEO / best-practices signals that reinforce the [chapter 06](../06-inclusive-design-beyond-compliance.md) slow-network concerns. Note any Lighthouse finding not surfaced by WAVE or axe standalone.
- **Pair-cross-check.** If you can pair with a learner, each of you picks three pages independently and then compares. Where you picked different pages but produced the same cheat sheet, the chapter-03 patterns are generalising. Where your cheat sheets differ, the disagreement is the lesson — usually one of you picked pages that over-represent one failure class (e.g., all three heavy on ARIA, no contrast problems; or three marketing pages all with the same WAVE pattern).
- **Scan a Radix / shadcn docs page.** [radix-ui.com/primitives/docs/components/dialog](https://www.radix-ui.com/primitives/docs/components/dialog) <!-- needs-research: confirm URL --> or [ui.shadcn.com](https://ui.shadcn.com/) <!-- needs-research: confirm URL -->. Compare the findings density against Page 1's clean reference and Page 3's older / pattern-heavy page. The gap is a crude proxy for "what Radix inherits for free" and reinforces chapter 02's foundation argument.
- **Draft a one-paragraph "VPAT-row prompt" using the axe citations.** For each distinct WCAG criterion with a Serious or Critical axe finding across the three pages, draft the "Partially Supports / Does Not Support" row as if it were your own product. This is the paper warm-up for exercise 05's gap note and the first-pass VPAT work.

## What this lab is not

- **It is not [exercise 03](../exercises/exercise-03-wave-and-axe-scan-and-triage.md).** Exercise 03 scans **your own product's critical-surface matrix**, triages into tickets with owners, and wires axe-core into CI with a zero-Critical/Serious bar. This lab scans **three public pages**, produces a cheat sheet, and does not write any CI code or any tickets. Doing both produces the tool-literacy (this lab) and the production CI discipline (the exercise) that reinforce each other.
- **It is not a tool review.** The lab does not score WAVE vs axe or declare a winner; chapter 03 is explicit that **you run both**, because they overlap and disagree in useful ways. The cheat sheet is "which-first and which-adds-what", not "which is better".
- **It is not the manual screen-reader walkthrough.** That is [chapter 04](../04-manual-screen-reader-test.md) and [exercise 04](../exercises/exercise-04-manual-screen-reader-walkthrough.md). Chapter 03's "accessible by inspection" fallacy and this lab's "what neither tool caught" section both point at that work; this lab does not itself drive a screen reader.
- **It is not legal.** The VPAT / ACR discussion in [chapter 05](../05-ada-and-eaa-legal-baseline.md) is the artefact the axe citations feed into; this lab produces no artefact for counsel.
- **It is not a comprehensive audit of the public pages scanned.** Three pages scanned in an hour each is a tool-literacy exercise, not an audit; do not open issues on the sites you scanned based on this lab alone.
