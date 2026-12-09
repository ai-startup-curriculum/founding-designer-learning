# lab-01: Airbnb / Stripe / Linear Compare-Point Decode

**Estimated duration:** 90–120 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Reverse-engineer the **three public identities chapter 01 names as compare-points for a founding-stage designer** — [Airbnb](https://design.studio/work/airbnb) (full brand engagement), [Stripe](https://stripe.com/) (restrained institutional), and [Linear](https://linear.app/method) — across the four craft decisions chapters 02–05 cover (mark scope, typographic voice, colour and contrast, motion signature). Produce a comparative matrix plus a one-page synthesis of what each identity does deliberately, where they disagree, and three specific decisions the decode is forcing on your own exercise-01–05 design.

This lab is the *decode* companion to [exercise-01](../exercises/exercise-01-positioning-to-identity-translation-drill.md) and the downstream exercises. The muscle it exercises is reading three live, public identities carefully enough that your own translation drill and craft decisions have **reference points to argue with**, not just a chapter summary.

## Prerequisites

- Read [chapter 01 — Positioning to Visual Identity](../01-positioning-to-visual-identity.md) in full.
- Skim [chapter 02](../02-logo-wordmark-symbol-scope.md), [chapter 03](../03-typographic-voice.md), [chapter 04](../04-colour-and-contrast.md), and [chapter 05](../05-motion-signature.md) — you will decode each identity along those four dimensions.
- A web browser with DevTools (Chrome, Firefox, or Safari). You will inspect `font-family` declarations, CSS custom properties, and `prefers-color-scheme` behaviour on live sites.
- A plaintext editor. The deliverable is a single Markdown file plus optional screenshots.
- Access to [WebAIM Contrast Checker](https://webaim.com/resources/contrastchecker/) and (optional) [Stark](https://www.getstark.co/) <!-- needs-research: confirm current Stark URL --> or [Leonardo](https://leonardocolor.io/) for colour decoding.
- Access to a Figma file or equivalent so you can grab wordmark spacing / case / weight for note-taking.

## What you will produce

One file: `compare-point-decode-matrix.md`, roughly 2–3 pages, with:

- A four-dimension decode (mark scope, typography, colour and contrast, motion) for **Airbnb**, **Stripe**, and **Linear**.
- A one-page synthesis — where the three converge, where they drift, and three forced decisions for your own [exercise-01](../exercises/exercise-01-positioning-to-identity-translation-drill.md)–[exercise-05](../exercises/exercise-05-motion-signature-primitive-set.md) design, each citing which compare-point moved the decision.
- An axis-placement call: given the product you are designing for in the exercise series (or a hypothetical you pick), where on the Airbnb ↔ Stripe ↔ Linear axis does your product sit, and what is the "nearest-plus-one-move" shape?

Optional: screenshots of each identity's wordmark + favicon + hero + a "model is thinking" / loading state. Not required for the baseline deliverable but strongly recommended so the matrix doubles as a reference artefact you can re-open months later.

---

## Steps

### Step 1 — Scaffold the matrix (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-106-labs/lab-01 && cd ~/mod-106-labs/lab-01
touch compare-point-decode-matrix.md
```

Paste in the scaffold:

```markdown
# Airbnb / Stripe / Linear compare-point decode matrix

Chapter references: `01-positioning-to-visual-identity.md`, `02-logo-wordmark-symbol-scope.md`, `03-typographic-voice.md`, `04-colour-and-contrast.md`, `05-motion-signature.md`.
Decoded surfaces: <airbnb.com / Airbnb app>, <stripe.com / Stripe Dashboard>, <linear.app / Linear app>.

## Per-identity decode

For each compare-point, decode along four dimensions — mark scope, typography, colour and contrast, motion — and the chapter-01 "axis position" (full engagement / restrained institutional / opinionated minimalist).

### Compare-point 1 — Airbnb (full brand engagement)

- **Mark scope (chapter 02):**
  - Wordmark treatment (typeface, case, tracking — verbatim where you can tell):
  - Lettermark / favicon / app icon (what asset renders at 16 px, 40 px, 60 px):
  - Pictorial symbol (does one exist — e.g., the Bélo — and where does it appear, standalone vs. lockup):
  - Secondary marks / lockups (vertical, tagline, product-family):
  - Chapter-02 bucket this identity sits in (invest-now / defer-to-Series-A / overshoots-founding-stage):
- **Typography (chapter 03):**
  - Display family (name and licence guess — commercial, OFL, in-house):
  - Body family (name and licence guess):
  - Single-family or two-family pair (chapter-03 decision frame):
  - Scale spread you can observe (approx. hero px → body px → caption px):
  - Hierarchy pattern (how size + weight + colour differentiate headings from body — one line):
  - Voice-and-tone read (one-sentence read of the voice principle):
- **Colour and contrast (chapter 04):**
  - Brand hue (named colour or hex approximation):
  - Secondary / accent hues (how many, and what role each plays):
  - Neutral palette (warm / cool grey, roughly how many stops you can see):
  - Dark mode presence (yes / no / partial — what surfaces have it):
  - WCAG 2.2 AA spot-check — pick one body-text / background pair and one link / background pair, run through the WebAIM Contrast Checker, record the ratio and pass/fail:
  - Any obvious violations (body links at brand-500 on white failing 4.5:1, pure-black backgrounds, colour-only state):
- **Motion (chapter 05):**
  - Primitive set observable (fade, slide, scale, expand, reorder, pulse, feedback — which show up):
  - Duration feel (micro / short / standard / emphasised bands — eyeball across a hero animation, a modal open, a hover state):
  - Signature animation (any specific loading / hero / "thinking" animation that reads as brand-forward):
  - `prefers-reduced-motion` honoured? (toggle in DevTools or your OS and recheck):
- **Axis position (chapter 01):**
  - Where does this identity sit (Airbnb-end / Stripe-end / Linear-end / between)?
  - What is the one move that most distinguishes this identity from the other two?

### Compare-point 2 — Stripe (restrained institutional)

[repeat the Compare-point 1 block for Stripe]

### Compare-point 3 — Linear (opinionated minimalist)

[repeat the Compare-point 1 block for Linear]

## Synthesis — one-page decision log

- **Where the three converge** (two or three decisions ~all three make the same way — e.g., wordmark + lettermark as the baseline mark system; variable sans as the default body face; dark-mode support present in product surfaces):
- **Where the three drift** (two or three decisions where they disagree in meaningful ways — e.g., illustration presence, symbol weight, density of the UI, warmth of the type pairing):
- **Where the three are silent** (one or two chapter prescriptions none of them honours visibly at public surfaces — e.g., explicit role-token layer, documented `prefers-reduced-motion` behaviour, APCA reporting):
- **My product's axis position** (name the product from your exercise series or a hypothetical, place it on the axis, and name the "nearest-plus-one-move" shape):
- **Three forced decisions on my own exercise-01–05 design** (one line each, specific — "I will set the body face at 16 px / 1.6 line-height after watching Stripe land on roughly 1.55 at 16 px and finding Linear's 15 px / 1.45 harder to read for me"):
```

**Expected output:** `compare-point-decode-matrix.md` scaffolded; every section has empty prompts.

### Step 2 — Decode Airbnb (20–25 min)

Open [airbnb.com](https://www.airbnb.com/) in your browser, with DevTools in a second pane. Also look at a search-results page and a listing-detail page so you cover marketing and product. Tip: the mobile app is a parallel surface worth a 2-minute cross-check if you have it installed.

**Mark scope.** Zoom to the top-left of the page. The Bélo + wordmark lockup is the primary mark; note typeface treatment, tracking, and the Bélo position. In the browser tab, inspect the favicon — is it the full Bélo, a simplified lettermark, or a single-glyph compression? Open an Airbnb email if you have one in your inbox and check the email-signature treatment. Record your findings against the matrix's five mark-scope lines. Against the chapter-02 three-bucket model (invest-now / defer-to-Series-A / kill): where does Airbnb sit? (Hint: they are **not** at founding stage; this is *past* the "defer-to-Series-A" bucket.)

**Typography.** In DevTools, inspect any body paragraph. The `font-family` declaration will name the live type stack (typically Airbnb's custom [Cereal](https://airbnb.design/cereal/) <!-- needs-research: confirm Airbnb Cereal current URL and whether it is still the public-use name --> with system fallbacks). Note the primary family. Inspect a hero heading next — same family or different? Record whether Airbnb uses a single-family variable approach, a two-family pair, or a display-plus-body split. Sample three or four body paragraphs and three or four headings to get a feel for the scale (~body 15–16 px, hero probably 48–72 px). The voice-and-tone read — go to Airbnb's about or "Help" pages and skim three sentences; write a one-line voice read ("warm, consumer-coded, approachable"? "editorial-institutional"? decide).

**Colour and contrast.** In DevTools, inspect the primary call-to-action button (the "Search" button or any brand-coloured interactive) and record the background colour and text colour. Grab a body paragraph's colour and background colour. Run both pairs through [WebAIM's Contrast Checker](https://webaim.com/resources/contrastchecker/) and record the ratio and WCAG 2.2 AA pass/fail. Note the brand hue (Airbnb's "Rausch" red). Look for dark-mode support — toggle `prefers-color-scheme: dark` in DevTools (Rendering tab → "Emulate CSS media feature prefers-color-scheme") and see if the site responds. Check if any obvious violations show up (body link at too-light a brand stop, colour-only state).

**Motion.** Scroll the hero; hover primary buttons; open a search drawer / modal. Count the primitive types you observe (fade, slide, scale, expand). Watch for a signature animation (there usually is one on a listings card hover or a search-field focus). In DevTools → Rendering → "Emulate CSS media feature prefers-reduced-motion" set to `reduce`, scroll and interact again — does motion collapse to instant, or does it continue?

**Axis position.** Airbnb is chapter 01's "full brand engagement" anchor — tens of millions of users, five+ years of operational maturity, in-house or agency-led brand practice. The decode is useful not as a template but as the far end of the ambition spectrum.

**Expected output:** Airbnb row of the matrix filled in across the five sub-sections; approx. 300–400 words.

### Step 3 — Decode Stripe (20–25 min)

Open [stripe.com](https://stripe.com/) and, if you have a developer account, the [Stripe Dashboard](https://dashboard.stripe.com/) <!-- needs-research: confirm current Stripe Dashboard URL -->. Run the same four-dimension decode.

**Mark scope.** Top-left again. Stripe's wordmark is a clean sans with a subtle custom letterform treatment; note the typeface feel, case (title-case), and tracking. Favicon — does Stripe render a wordmark compression, a lettermark "S", or a symbol? Check the mobile-site rendering (DevTools device emulation) — the hero wordmark at mobile size tells you the smallest-render case. The chapter-02 question: is Stripe's mark closer to the "wordmark-plus-lettermark, defer the symbol" default, or further along? (It is close to the default — the restraint is deliberate; Stripe has had the budget for a symbol for years and has chosen not to invest heavily in one.)

**Typography.** Inspect body and heading. Stripe uses a custom type system (historically [Sohne-adjacent](https://klim.co.nz/retail-fonts/soehne/) <!-- needs-research: confirm Stripe's current public type family in 2026 --> — check what DevTools reports). Note whether the stack is single-family-variable or a two-family pair. The voice-and-tone read on the marketing surface is a specific anchor — skim one paragraph on the product pages and write a one-line voice read ("warm, plainspoken, confident, institutional"? decide).

**Colour and contrast.** Stripe's identity is anchored on a single brand hue (the Stripe purple / blurple). Capture it. Note the semantic colours used across the dashboard (success green, warning amber, error red). Check for dark mode — Stripe's marketing site is largely light; the Dashboard has had dark-mode support at various points. Run two contrast pairs (body text + link / background) through WebAIM. Note any violations.

**Motion.** Hover the primary CTA; open any accordion or tab in the Docs section; scroll the hero. Count primitives; eyeball durations. Stripe's motion is typically restrained — a strong Stripe-identity test: how many distinct animations do you see on the home-page hero in a 10-second scroll? Record the number. Check `prefers-reduced-motion`.

**Axis position.** Stripe is chapter 01's "restrained institutional" anchor — the identity reads as technical, confident, serious **without** a logo-as-metaphor move. Note the specific craft moves that produce the restraint: careful typography, near-monochrome layout, single brand hue, high-contrast illustration (where present). "Restraint does the work of signalling seriousness" is the chapter's exact phrasing — observe where this shows up.

**Expected output:** Stripe row of the matrix filled in; approx. 300–400 words.

### Step 4 — Decode Linear (20–25 min)

Open [linear.app](https://linear.app/). If you have a Linear workspace, log in and inspect the product UI; if not, the marketing site and the [Linear Method](https://linear.app/method) pages are enough. Run the same four-dimension decode.

**Mark scope.** Linear's wordmark + disc-symbol lockup is the canonical treatment. Inspect the wordmark's typeface, case (all-lowercase), weight, and tracking. The disc symbol is on the border between a lettermark and a pictorial symbol — chapter 02 argues that the narrow case for an early symbol is a distribution-constraint response; Linear's disc sits here but has been invested in enough to read as a brand mark. Record the favicon treatment, the app-icon treatment (if you have Linear installed), and the in-product nav lockup.

**Typography.** Linear's type system is tightly tuned. Inspect a body paragraph and a heading in the marketing surface. Note the primary family (Linear has historically used [Inter](https://rsms.me/inter/) <!-- needs-research: confirm Linear's current primary type family in 2026; they have shipped custom-type variants --> or a custom variant). Check the scale — the Linear marketing hero is specific; capture the approximate size and line-height. Linear's tone is a chapter-03 example — "terse, operator-focused, confident" — read three sentences on the marketing site and verify.

**Colour and contrast.** Linear's identity is dark-mode-first; the marketing site is dark by default with a light-mode toggle. Capture the primary background colour (near-black but not `#000000` — check in DevTools), the primary text colour (near-white but not `#FFFFFF`), and the brand hue(s) (Linear uses a specific purple-blue gradient in brand surfaces). Run WCAG on the primary body-text / background pair. Note the surface-elevation convention — do elevated surfaces lighten in the dark-mode (chapter 04's rule)? Note the specific "no pure black" discipline.

**Motion.** Linear's motion signature is a defining brand surface — the "orbit" / gradient-sweep animations on the marketing hero and the loading states in-product. Count the primitive set; eyeball the durations. Chapter 05 argues that a product-specific motion signature is cheaper than a product-specific symbol and carries more brand weight — Linear is the best proof of this in the three compare-points. Record what the motion signature *is* on Linear (shape, duration band, curve feel). Check `prefers-reduced-motion`.

**Axis position.** Linear is chapter 01's "opinionated minimalist" anchor — more opinionated than Stripe, far more restrained than Airbnb. Record the specific moves that produce the opinion: dark-mode first, strong motion signature, terse voice, no illustration or photography. "Over-invest in a few surfaces, keep the rest small" is the chapter phrasing — write down which surfaces Linear over-invests in and which it leaves out entirely.

**Expected output:** Linear row of the matrix filled in; approx. 300–400 words.

### Step 5 — Synthesise convergence, drift, and silence (15–20 min)

Fill in the synthesis section at the bottom of the matrix. Rules:

- **Where the three converge.** Two or three decisions all three make the same way. Likely candidates: wordmark as the primary mark asset (not a pictorial symbol at founding-stage-equivalent moments); variable sans or near-sans as the default body face; dark-mode support present in product surfaces (even if weaker on marketing); role-based rather than value-based colour on inspection.
- **Where the three drift.** Two or three decisions where they disagree meaningfully. Likely candidates: illustration presence (Airbnb heavy, Stripe medium, Linear none), symbol weight (Airbnb pictorial, Stripe wordmark-dominant, Linear disc-adjacent), body-text warmth (Airbnb warm, Stripe neutral-institutional, Linear terse-operator-coded), motion signature strength (Airbnb cinematic, Stripe restrained, Linear signature-forward).
- **Where the three are silent.** One or two chapter prescriptions none of them publicly surfaces visibly — e.g., an in-product role-token layer that is browser-inspectable, a documented `prefers-reduced-motion` pattern, an explicit APCA score on the public site. Writing these down tells you where your own identity can be *more disciplined* than the compare-points without taking on more scope.

Then: **place your own product on the axis**. If you have run exercise-01, use the product from there. If not, pick a hypothetical AI product from one of three positionings: a consumer AI (Airbnb-end), a developer-tool AI (Stripe-end), a prosumer operator-coded AI (Linear-end). Chapter 01's rule is **place on the axis, then do nearest-plus-one-move**. Write the "nearest-plus-one-move" shape for your product in one sentence ("Stripe, but warmer type pairing and a signature thinking animation"; "Linear, but softer corner radius and a two-family pair"; "Airbnb, but without photography").

**Expected output:** Synthesis section filled in with convergence / drift / silence findings and three forced decisions on your own exercise-01–05 design, each citing which compare-point moved the decision.

### Step 6 — Checkpoint (5 min)

Re-read the whole matrix end-to-end. Verify:

- [ ] All three compare-points have all four decode dimensions filled in (mark / type / colour / motion).
- [ ] At least one WCAG 2.2 AA spot-check contrast ratio is recorded per compare-point, with pass/fail against the 4.5:1 body / 3:1 large / 3:1 non-text thresholds from chapter 04.
- [ ] Each compare-point has a one-line **voice-and-tone read** (not a "feels good" vibe — a specific one-sentence principle, chapter 03's shape).
- [ ] Each compare-point has a one-line **motion signature observation** — specifically whether there is a signature animation and what it looks like (chapter 05's "model is thinking" / signature move).
- [ ] The `prefers-reduced-motion` behaviour was tested on at least two of the three (toggle in DevTools's Rendering tab or OS Accessibility setting).
- [ ] The synthesis's three forced decisions are **specific**, not "I will design better". Each cites which compare-point moved the decision and why.
- [ ] Your own product's axis position is named and the "nearest-plus-one-move" sentence is written.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Add a fourth compare-point in a different altitude.** Pick one AI-native identity the chapters do not deeply decode (candidates: [OpenAI](https://openai.com/), [Anthropic](https://www.anthropic.com/), [Perplexity](https://www.perplexity.ai/), [Vercel](https://vercel.com/), [Cursor](https://www.cursor.com/), [Replit](https://replit.com/)) and run the four-dimension decode on it. Note what it adds to the axis — most AI-native identities sit between Stripe and Linear with specific motion-signature investments.
- **Capture the "model is thinking" signature on an AI product.** Chapter 05 argues this is the AI-specific brand-forward motion decision. Pick an AI-native product (Claude, ChatGPT, Perplexity, Gemini), screen-record the thinking / streaming state for 5–10 seconds, and write a one-paragraph decode of the primitive, duration, curve, and brand-identity claim. This feeds directly into [exercise-05](../exercises/exercise-05-motion-signature-primitive-set.md).
- **Audit each compare-point's licensing posture where observable.** Chapter 03's licensing audit applies to published type decisions. Can you identify (from DevTools `font-family` declarations and foundry pages) whether each compare-point uses OFL / Apache / commercial-web / in-house custom typefaces? This is a weak-signal audit (the live `font-family` does not disclose licence tier) but a useful exercise in reading identity-licence posture publicly.
- **Pair with a learner to cross-check voice-and-tone reads.** Voice reads are subjective; a pair comparison where you independently write a one-sentence voice principle for each compare-point and then compare is a cheap way to surface read-drift. If your Linear read is "terse operator-coded" and your partner's is "warm maker-coded", one of you has been reading a different surface.
- **Write a one-page memo to a founder** naming the specific compare-point your decode places the product closest to, the single "nearest-plus-one-move" differentiator, and the three invested / deferred / killed decisions that follow. This is the chapter-01 translation drill's output shape, hardened by having decoded the compare-points first.

## What this lab is not

- It is not [exercise-01](../exercises/exercise-01-positioning-to-identity-translation-drill.md). Exercise-01 runs the translation drill end-to-end against a founder's positioning sentence — produces direction boards, chosen direction, rejection notes. This lab decodes the three compare-points that feed into the translation; the two complement each other.
- It is not [exercise-02](../exercises/exercise-02-logo-wordmark-symbol-scope-decision.md) through [exercise-05](../exercises/exercise-05-motion-signature-primitive-set.md). Those design *your own* mark, type, colour, and motion for the product from exercise-01. This lab decodes the *existing* compare-point identities as inputs to those design decisions.
- It is not a judgement of which compare-point is "best". The chapter-01 framing is explicit: these are **reference points you argue with**, not templates to copy. The lab's output is three forced decisions on your own design, each citing a specific compare-point move — not a ranking.
- It is not a brand-strategy audit. The deep positioning / brand-architecture / naming work is deferred to a later role per [chapter 06](../06-founding-stage-scope-and-defence.md); this lab stays at the founding-stage craft-decision altitude.
- It is not accessibility-complete. Chapter 04 names WCAG 2.2 AA contrast as the minimum floor; chapter 05 names `prefers-reduced-motion` as the day-one obligation. The full accessibility decode lives in [`mod-109`](../../mod-109-accessibility-and-inclusive-design/). Two spot-check ratios per compare-point and one reduced-motion toggle are the floor for this lab.
