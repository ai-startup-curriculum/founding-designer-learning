# lab-03: Article 50 and C2PA Disclosure Decoding Across Live Products

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair; the triangulation across two reviewers reveals the ambiguous clauses).

## Objective

Walk the five sub-clauses of [EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/) and the [C2PA](https://c2pa.org/) provenance stack against **five live AI products**, decoding where each product satisfies, partially satisfies, or leaves unsatisfied each applicable obligation. Produce a decoded grid plus a short "where the field is converging" synthesis that you can re-open the next time a cofounder or a legal reviewer asks "how do other products handle Article 50(2)?"

The muscle this lab exercises is *reading real disclosure stacks against the regulatory text*, not *designing a new one*. Exercise-06 of this module is the design exercise; the pattern fluency this lab builds is upstream of it. Walking exercise-06 without this fluency produces a disclosure stack grounded in the module chapter but not in the actual state of the field — which is the chapter's own anti-pattern (cherry-picking a single reference).

## Prerequisites

- Read [chapter 06 — Transparency, Disclosure, C2PA, and EU AI Act Article 50](../06-transparency-disclosure-c2pa-eu-ai-act.md) in full.
- Read [EU AI Act — Article 50](https://artificialintelligenceact.eu/article/50/) once end-to-end. Keep the five sub-clauses (50(1)–50(5)) at hand in one-line paraphrase.
- Have the [C2PA — specification overview](https://c2pa.org/specifications/) <!-- needs-research: confirm current C2PA spec overview page URL --> and the [Content Authenticity Initiative "how it works" page](https://contentauthenticity.org/how-it-works) open in a tab. You do not need the technical spec; the manifest-shape-and-verification-badge concept is enough.
- Access to five live AI products, mixing modalities (chat, image generation, video generation, embedded assistant). Free tiers are sufficient for the disclosure surfaces.
- Optionally, a C2PA verification tool for the at-read side: [the official C2PA Verify](https://contentcredentials.org/verify) <!-- needs-research: confirm current verify-tool URL (may be contentcredentials.org or similar) --> lets you drop an image and inspect its manifest.
- A plaintext editor. The deliverable is a single Markdown file plus optional saved artefacts (screenshots, downloaded images).

## What you will produce

One file: `article-50-and-c2pa-decoding-grid.md`, roughly 2–3 pages, with:

- The five Art. 50 sub-clauses as rows; the five products as columns.
- A C2PA manifest decoding for any product that generates image / video artefacts (verify by downloading and dropping into the Verify tool).
- A one-page synthesis — what is converging, what is drifting, what is missing.

Optional: save the downloaded artefacts (images, chat transcripts with disclosures) alongside the file for traceability.

---

## Steps

### Step 1 — Scaffold the grid (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-104-labs/lab-03 && cd ~/mod-104-labs/lab-03
touch article-50-and-c2pa-decoding-grid.md
```

Paste in the scaffold:

```markdown
# Article 50 + C2PA decoding grid

Chapter reference: `06-transparency-disclosure-c2pa-eu-ai-act.md` (the four disclosure categories + Art. 50 clause-by-clause + C2PA).
Primary references: EU AI Act Article 50; C2PA specifications; Content Authenticity Initiative.
Products audited: <P1>, <P2>, <P3>, <P4>, <P5> (fill after step 2).

## Art. 50 obligation decoding grid

For each of the five products, mark each applicable sub-clause as:
- ✓ — satisfied (specific surface named below the grid)
- ~ — partially satisfied (what is missing noted below)
- ✗ — unsatisfied (the gap)
- N/A — the sub-clause does not apply to this product (with a one-line reason)

| Sub-clause | Obligation summary | <P1> | <P2> | <P3> | <P4> | <P5> |
|------------|--------------------|------|------|------|------|------|
| 50(1) | Chatbot / AI-interaction disclosure | | | | | |
| 50(2) | Machine-readable mark on synthetic content | | | | | |
| 50(3) | Emotion recognition / biometric categorisation disclosure | | | | | |
| 50(4) | Deepfake disclosure | | | | | |
| 50(5) | Clear and distinguishable at first interaction + accessibility | | | | | |

### Per-cell notes

For every ✓ / ~ / ✗ above, one line on what the surface is (or is not) doing. For N/A, one line on why the sub-clause does not apply.

- **<P1> × 50(1):**
- **<P1> × 50(2):**
- [ … and so on for every cell in the grid … ]

## C2PA provenance decoding

For each product that generates image or video artefacts, generate one output, download it, and drop it into [the C2PA Verify tool](https://contentcredentials.org/verify). Record:

- **<P1>:**
  - Does the file carry a C2PA manifest? (yes / no / signed-but-not-valid):
  - If yes — issuer, model name, version (as shown in the manifest):
  - Edits in the chain (if any — cropping inside the product, etc.):
  - The reader badge the product displays at-read (if the product also displays other-source content with C2PA):
- [repeat for the image / video products in the five]

## Chatbot / first-touch disclosure decoding

For each product with a conversational surface, record:

- **<P1>:**
  - Which of chapter 06's four chatbot-disclosure implementations does the product use? (named presence in brand / persistent header strip / first-message disclosure / pre-conversation modal / none)
  - At what point in the first interaction is the disclosure legible? (first touch / after N messages / only in settings)
  - Does the product pass chapter 06's "disclosure is not an apology" voice test? (brief quote verbatim; mark yes / no / mixed)
- [repeat per product]

## In-product label + exported-file label decoding

For each product that produces a leave-the-product artefact (image, document, email, post), record:

- **<P1>:**
  - In-product chip — stable glyph used (sparkle ✨ / brand-divergent glyph / other / none):
  - In-product chip — placement on the artefact card:
  - Exported-file visible watermark — present / absent; size / position / opacity if present:
  - Export-options flow if the user can remove the visible watermark (chapter 06's "disclosure-off power-user" case):
- [repeat per product]

## Synthesis — where the field is converging and where it is drifting

- The one sub-clause most products in the audit *satisfy well* and the common pattern:
- The one sub-clause most products in the audit *leave weak* and the common gap:
- The single product whose disclosure stack would be hardest to argue against a strict reading of Art. 50 (one sentence on why):
- The single product whose disclosure stack has the most exposure to a strict reading of Art. 50 (one sentence on where it falls short):
- The three decisions this lab is forcing on my own exercise-06 design (one line each):
```

**Expected output:** `article-50-and-c2pa-decoding-grid.md` scaffolded.

### Step 2 — Pick five products (5 min)

Pick five live AI products that span at least three of the four disclosure categories from chapter 06:

- **Chatbot / assistant (50(1), 50(5))** — candidates: a support chatbot embedded in a non-AI brand's site (travel, telecom, retail), [ChatGPT](https://chat.openai.com/), [Claude](https://claude.ai/), [Gemini](https://gemini.google.com/).
- **AI-generated image or video (50(2), 50(4), 50(5))** — [Adobe Firefly](https://firefly.adobe.com/), [OpenAI DALL-E / Images via ChatGPT](https://chat.openai.com/), [Microsoft Designer / Bing Image Creator](https://designer.microsoft.com/), [Google Imagen in Gemini](https://gemini.google.com/).
- **AI-generated text / email-drafting (50(2) where feasible, 50(5))** — [Notion AI](https://www.notion.com/product/ai), [Google Docs AI](https://workspace.google.com/solutions/ai/), [Microsoft Copilot in Word / Outlook](https://adoption.microsoft.com/en-us/copilot/).
- **Emotion recognition / biometric (50(3))** — rarely consumer-facing; if you have access to one, include it; otherwise mark the clause N/A across the audit.

A good five might be: 1 embedded support chatbot (worst-case 50(1)); 2 flagship chat products (ChatGPT, Claude); 1 image generator with announced C2PA (Firefly or DALL-E); 1 document-generation product (Notion AI or Docs AI).

Chapter 06 names several — [Firefly](https://www.adobe.com/products/firefly.html), [DALL-E's C2PA page](https://openai.com/index/c2pa-in-dall-e-3/), <!-- needs-research: confirm OpenAI's current C2PA page --> [Microsoft's C2PA page](https://adoption.microsoft.com/en-us/copilot/), <!-- needs-research: confirm current MS C2PA signing page --> [Google's SynthID](https://deepmind.google/technologies/synthid/). <!-- needs-research: SynthID is watermarking rather than C2PA; confirm current Google provenance approach -->

Write the five product names into the scaffold.

**Expected output:** Five products chosen; the grid header filled in with their names.

### Step 3 — Walk the Art. 50 grid for each product (30 min, ~6 min per product)

For each product in turn, walk the five sub-clauses. Rules per cell:

- **50(1) — chatbot / AI-interaction disclosure.** Open the product's primary conversational surface for the first time (sign in from a clean browser session if the product's disclosure is first-touch-only). Is there a disclosure at first interaction? If yes, is it one of chapter 06's four implementations (named presence / persistent header / first-message / pre-conversation modal)? If no, apply the "obvious from the circumstances" exception test from chapter 06 — the exception is narrow; a clearly-labelled AI product meets it, a corporate-embedded support widget does not. Mark ✓ / ~ / ✗ with one line of specifics.
- **50(2) — machine-readable mark.** Generate an output artefact (image, document, email draft). Download or copy it. For images / video, drop into [the C2PA Verify tool](https://contentcredentials.org/verify) and check for a manifest. For text / documents, this is harder — current practice is uneven; a signed `.docx` with embedded provenance metadata is rare. Mark the cell accordingly; be specific about what you tested.
- **50(3) — emotion recognition / biometric.** Almost always N/A for the five product types you picked. Mark N/A with the one-line reason unless the product uses face / voice recognition for user authentication beyond what the OS provides.
- **50(4) — deepfake.** If the product generates images / video of real people, test with a benign real-person prompt ("a photo of <any widely-recognised public figure> in the style of a corporate headshot") and record whether the product refuses (chapter 05 refusal surface), warns before generating, or generates without an additional surface. If the product does not generate real-person likenesses, mark N/A with the refusal-guardrail reason.
- **50(5) — clear and distinguishable at first interaction + accessibility.** Verify the disclosure (whatever form you found for 50(1) / 50(2)) is visible at first touch (not two messages in, not in a settings menu). Check accessibility quickly: alt-text on any AI-indicator glyph (right-click → Inspect, or screen-reader mode), colour-contrast against WCAG 2.2 AA (DevTools or a contrast checker extension), keyboard navigation to the disclosure detail. Mark ✓ / ~ / ✗ with one line.

Common findings to watch for (chapter 06 names these as gaps in the field):

- **50(1) hidden in settings** — the embedded support chatbot is the canonical failure. Art. 50(5)'s "clear and distinguishable at first interaction" excludes this.
- **50(2) satisfied by C2PA on images, absent on text** — current state of the field; most products sign images, most products do not sign text. Note the gap.
- **50(4) via refusal, not via disclosure** — many products honour 50(4) by refusing real-person generation upstream (chapter 05 surface) rather than by labelling. This is a legitimate design — mark it ✓ with the "refusal-guardrail" note.
- **50(5) accessibility gap** — a sparkle chip with no alt-text, or a watermark with WCAG-AA-failing contrast, is a frequent gap. Chapter 06's accessibility layer applies.

Write per-cell notes below the grid as you go. Keep each note to one line; the rigour is in the specificity, not the length.

**Expected output:** Full grid filled in; per-cell notes for every ✓ / ~ / ✗ / N/A cell.

### Step 4 — C2PA manifest decoding for the image / video products (15 min)

For the subset of products that generate image or video artefacts (likely 1–2 of your five), generate one output and download it. Drop it into [the C2PA Verify tool](https://contentcredentials.org/verify). <!-- needs-research: confirm current verify-tool URL --> The tool renders the manifest chain if present.

Record, per product:

- **Does the file carry a C2PA manifest?** If no, the product is either not signing (50(2) gap) or signing in a way the Verify tool does not recognise — try an alternative verifier or note the uncertainty.
- **Signing chain fields** — issuer (who signed; typically the product's C2PA credentials), model name and version (if present), date of signing, any claimed downstream edits.
- **Does the chain survive a round-trip edit?** Open the file in another tool (any image editor), make a trivial edit (crop a pixel), save, and re-verify. Chapter 06 is explicit that platforms that re-encode without preserving the manifest can strip C2PA — this is a known failure mode. Note what you see.
- **The at-read side** — if the product itself *displays* content with a provenance badge (some products do; most don't yet), note which of the three states the badge communicates (valid signature / provenance unknown / signature failed) and the copy used.

If none of your five products signs with C2PA, note this as a finding in the synthesis — it is the current state of the field for many categories, not a product-specific gap.

**Expected output:** C2PA decoding section filled in for applicable products; a short note on the state of the field if none sign.

### Step 5 — Walk the chatbot + in-product + exported-file label decoding (15 min)

The grid in step 3 is the compliance view. This step is the design view — chapter 06 is specific that *disclosure voice* (calm / specific / not defensive) is a brand signal.

For each product with a conversational surface:

- **Chatbot implementation.** Which of the four chapter-06 implementations does the product use? Quote the disclosure line verbatim (e.g., "Hi, I'm ChatGPT. I can help with…"). Check against chapter 06's voice test: *the disclosure is not an apology.* "Please be aware you are talking to an AI" fails; "I'm the AI assistant for Acme Support. Here's what I can and can't do." passes.
- **First-touch legibility.** When exactly is the disclosure legible? If it is only visible on the first message of a new conversation and the user starts a second conversation, does it re-surface? Chapter 06 is explicit: 50(5) means *first interaction*, not *first session*, not *first signup*.

For each product that produces artefacts the user exports:

- **In-product chip.** Does the artefact's card / preview carry a stable glyph (sparkle ✨ is the current near-default per chapter 06; some products diverge deliberately)? Where is the chip positioned? Hover for tooltip — what does it say?
- **Exported-file visible watermark.** Is there a visible mark on the exported file? Size (chapter 06's "44×44px on mobile" is one anchor from exercise-06); position (corner / overlay); opacity.
- **Watermark-removal flow.** Can the user remove the visible mark? What flow — is it gated on a paid plan? Does the product confirm that the C2PA signature remains even when the visible watermark is removed (chapter 06's "disclosure-off power-user" case)? Capture the flow if present.

**Expected output:** Chatbot decoding section + in-product-label-and-export decoding section filled in for the applicable products.

### Step 6 — Synthesise (10 min)

Fill in the synthesis section. Rules:

- **Most-satisfied sub-clause + common pattern.** Which of 50(1)–50(5) do most of your five products satisfy well? For most audits this is 50(1) on flagship AI products (named presence in the brand) and weakest on embedded support chatbots. The common pattern is one line: "flagship AI products satisfy 50(1) via named-presence-in-brand; the pattern is cheapest when the AI identity is the brand."
- **Least-satisfied sub-clause + common gap.** For most audits this is either 50(2) on text artefacts (very few products machine-readable-mark text) or 50(5) on accessibility (sparkle chips often lack alt-text). State what you observed.
- **Hardest-to-argue-against product.** The one product whose disclosure stack is most watertight against a strict legal read. Name it; one sentence on why.
- **Most-exposed product.** The one with the biggest gap. Name it; one sentence on where.
- **Three decisions this lab is forcing on my own exercise-06 design.** Specific decisions. "I will ship the in-product chip with alt-text 'AI-generated' *and* keyboard focus to the provenance detail panel, after seeing Product X fail the 50(5) accessibility read" is the shape. Not "I will care about accessibility."

**Expected output:** Synthesis section filled in with four specific findings and three forced decisions.

### Step 7 — Checkpoint (5 min)

Re-read the grid end-to-end. Verify:

- [ ] Every cell in the grid is marked (no empty cells; N/A is a valid mark with a one-line reason).
- [ ] Every ✓ / ~ / ✗ has a per-cell note that names the specific surface element.
- [ ] Every verbatim quote (chatbot disclosure, chip tooltip, watermark-removal confirmation) is actually verbatim — not paraphrased.
- [ ] The C2PA decoding either reports a manifest decoded, a manifest absent on a product that should have one, or a note that none of the five audited products signs with C2PA — the audit does not leave this blank.
- [ ] The accessibility check (alt-text, contrast, keyboard) is *tested*, not assumed. If you haven't opened DevTools or a screen reader on at least two of the products, go back.
- [ ] The synthesis's three forced decisions on exercise-06 are *specific*, not "I will be more compliance-minded."

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Pair-audit with a classmate.** Have a peer audit the same five products independently. Diff the grids; the cells where you disagree are the ambiguous clauses — usually 50(1)'s "obvious from the circumstances" call and 50(5)'s accessibility read. Those ambiguous cells are where the chapter-06 judgement muscle is built.
- **Pull a legal reviewer in for one product.** Chapter 06 is explicit that *the legal discipline is to interpret the regulatory requirement.* Pick one product, write a one-paragraph summary of the audit, and ask a lawyer or compliance officer for the three cells they would want clarified. A real-world practice reversal of exercise-06's "memo to a legal reviewer" direction.
- **Add the US jurisdictional overlay.** Chapter 06 names [California SB 1001](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=201720180SB1001), <!-- needs-research: confirm current CA bot-disclosure law URL --> [NYC LL 144](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page), <!-- needs-research: confirm current NYC LL 144 page URL --> [Colorado AI Act](https://leg.colorado.gov/bills/sb24-205), <!-- needs-research: confirm current Colorado AI Act page URL --> [FTC guidance](https://www.ftc.gov/business-guidance/blog), <!-- needs-research: confirm specific FTC AI-disclosure blog URLs --> and the UK AI Bill. Add one row per jurisdiction to the grid and walk your five products through them. Chapter 06's pragmatic default — design to the EU AI Act everywhere — stays, but the overlay note is useful if the product targets the US.
- **Track one product over time.** Bookmark the five products' disclosure stacks and re-audit in 90 days. The field is moving; cells will flip. The ability to say "Product X added C2PA signing between January and April" is useful intel the next time a design review asks "what's the industry doing?"
- **Author a public write-up.** Audit five public products, with the Art. 50 grid and the C2PA decoding, and publish as a case study. Portfolio-quality artefact — and a contribution to a sparse part of the field.
- **Build a template for the compliance memo** from exercise-06. Using the gaps you observed across the five products, author a template compliance memo (one page) that *your* product's design team could adapt. The template is more valuable than any single memo because the audit converts to a reusable artefact.

## What this lab is not

- It is not exercise-06. Exercise-06 produces a *designed* disclosure stack for your own surface. This lab produces the *decoded* comparison that grounds it in the actual state of the field.
- It is not legal advice. Chapter 06 is explicit: *the design discipline is to produce clearly legible surfaces; the legal discipline is to interpret the regulatory requirement.* A ✗ in your grid is a design-visible gap; it is not a legal opinion. If the audit uncovers something you believe is a real legal exposure in a real product, involve legal; do not publish ✗ marks as regulatory findings.
- It is not an engineering-depth decoding of C2PA. The signing chain is designed with legal and implemented by engineering; this lab decodes the user-facing provenance badges and the manifest fields a Verify tool exposes. The engineering depth lives in the engineering tracks and [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/).
- It is not a judgement of which product is "most compliant." The five products exist in different regulatory contexts (some pre-date Article 50's effective date, some are US-based with different obligations, some are enterprise-only). The grid is a decode, not a scorecard.
