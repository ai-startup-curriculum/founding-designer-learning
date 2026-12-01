# exercise-06: EU AI Act Article 50 and C2PA Disclosure

**Estimated effort:** 3 hours

## Objective

Design the full outward-facing disclosure stack — chatbot disclosure, AI-generated-content labelling, C2PA machine-readable provenance, and (if applicable) deepfake disclosure — for one AI product, mapped to the specific obligations of [EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/) and the [C2PA specification](https://c2pa.org/specifications/). Produce a one-page compliance memo that a legal reviewer can read and validate.

## Prerequisites

- Read [chapter 06 — Transparency, Disclosure, C2PA, and EU AI Act Article 50](../06-transparency-disclosure-c2pa-eu-ai-act.md).
- Read [EU AI Act — Article 50](https://artificialintelligenceact.eu/article/50/) in full; keep the five sub-clauses at hand.
- Read [the C2PA spec overview](https://c2pa.org/specifications/) <!-- needs-research: confirm current C2PA spec overview page URL --> and the [Content Authenticity Initiative "how it works" page](https://contentauthenticity.org/how-it-works).
- Skim one platform's current AI-labelling policy (e.g., [LinkedIn Content Credentials](https://www.linkedin.com/help/linkedin/answer/a6258539) <!-- needs-research: confirm current LinkedIn Content Credentials docs page --> or [Meta AI-labelling](https://about.fb.com/news/2024/02/labeling-ai-generated-images-on-facebook-instagram-and-threads/)) <!-- needs-research: confirm current Meta AI-labelling page --> for a sense of how platforms consume provenance.
- Figma or equivalent for mockups.

## Product selection

Pick one of three product types where disclosure obligations are specifically load-bearing:

1. **A customer-facing chatbot or assistant** (support, sales, booking). Primary obligation: Art. 50(1) chatbot disclosure.
2. **An AI image or short-video generator** aimed at marketers or social-media managers. Primary obligations: Art. 50(2) machine-readable mark, Art. 50(4) if real-person depictions are supported.
3. **A document-generation / email-drafting tool** that produces text artefacts the user sends externally. Primary obligation: Art. 50(2) machine-readable mark on text where feasible, plus product-level labelling.

## Problem statement

Design the disclosure stack for the chosen product. Deliverable: a mapped disclosure surface for each applicable Art. 50 clause, a C2PA / provenance design, and a one-page compliance memo.

## Requirements

### The Art. 50 obligation map

Produce a table mapping each applicable Art. 50 clause to a design surface:

| Clause | Obligation summary | Applies to this product? | Design surface | Timing | Accessibility consideration |
|--------|--------------------|--------------------------|----------------|--------|----------------------------|

Clauses to cover (as applicable):

- **50(1)** — chatbot disclosure.
- **50(2)** — machine-readable mark on synthetic audio / image / video / text.
- **50(3)** — emotion-recognition / biometric-categorisation disclosure. (Likely N/A for the three starter products; mark so and move on.)
- **50(4)** — deepfake disclosure (if real-person generation is supported).
- **50(5)** — first-interaction legibility and accessibility.

For each applicable clause, the table row has to be specific — "handled by ✨ chip on every generated image, visible 44×44px on mobile, with alt-text 'AI-generated'" is specific; "we comply" is not.

### Chatbot or first-touch disclosure design

If the product is conversational (type 1): design the chatbot disclosure using one of the four implementations from chapter 06 (named presence, persistent header, first-message, pre-conversation modal). Hi-fi mockup. One paragraph on which implementation you chose and why.

If the product is non-conversational: skip this requirement and instead design the **first-exposure disclosure** that Art. 50(5) requires — the product's landing / onboarding moment where "this is an AI product" is legibly stated.

### AI-generated-content labelling

Design the in-product label and the exported-file label:

- **In-product chip.** On the artefact card / preview. Hi-fi mockup. Stable glyph (sparkle ✨ or a deliberately divergent brand glyph). Tooltip content.
- **Exported-file label.** The visible watermark / caption on the exported file. Hi-fi mockup of the artefact with the label. Specify size, position, opacity.
- **Export options** — whether the user can remove / customise the visible label, and (if yes) what the flow looks like (likely a consent-adjacent confirmation that acknowledges the Art. 50(2) obligation the C2PA signature satisfies in parallel).

### C2PA provenance design

Design:

- **The at-capture signature.** The "signed by [Product]" chip on the exported file. Hi-fi mockup. Click-through state showing the signature chain. Fields in the manifest: model name, version, date, downstream edits inside the product.
- **The at-read verification** (if your product displays content from elsewhere). The provenance badge the viewer sees. Hi-fi mockup of three states: *valid signature*, *provenance unknown* (no C2PA data on the file), *signature failed* (tampered or invalid).
- **The uncertain-state copy.** The exact wording for "provenance unknown" and "signature failed." Not alarmist; informative.

### Deepfake disclosure (if applicable)

If the product generates realistic images of real people (type 2 may; types 1 and 3 likely not): design the additional surface that Art. 50(4) requires.

- **The detection trigger.** How the product knows the prompt is a real-person generation request. One paragraph.
- **The pre-generation consent step.** Hi-fi mockup. Explicit disclosure of what will be generated and what label will be applied.
- **The enhanced visible watermark.** Hi-fi mockup. More prominent than the standard AI-generated label (sized / positioned / contrasted to resist cropping).
- **The copy.** Word-for-word. Calm, specific, non-alarmist.

If the product does not generate real-person content: write a one-paragraph scope note explaining why Art. 50(4) does not apply, and name the guardrail that *keeps* it inapplicable (coordinated with the exercise-05 refusal surface — real-person generation is refused upstream).

### Accessibility layer

Add an accessibility sub-spec to the design:

- **Alt-text** for every chip / badge / watermark.
- **Keyboard navigation** to the provenance detail from the chip.
- **Reduced-motion** fallback if any disclosure uses motion (e.g., a spinner on signature-verification).
- **Colour-contrast** — the chip and watermark pass [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/).
- **Screen-reader voice** — what the chip announces. "AI-generated image" not "sparkle icon."

### The one-page compliance memo

Package the disclosure stack into a one-page memo addressed to a hypothetical legal reviewer at the company. The memo:

- Lists each Art. 50 clause that applies and how the product satisfies it, referencing the mocks.
- Names the C2PA / provenance implementation in a sentence or two.
- Names known gaps (if any) and the design-or-engineering ask to close each.
- Can be read in under 5 minutes.

## Starter guidance

- **Design for the EU AI Act everywhere.** The chapter's note: the pragmatic default for a founding-stage product is to design to the EU AI Act globally rather than per-region. The exercise follows the same rule.
- **Keep the voice calm.** "This image was generated by Acme on 2026-01-15." is calmer than "⚠ AI-GENERATED CONTENT." The disclosure is a brand signal; competent voice reads better than alarmed voice.
- **The chip and the C2PA signature are two different disclosures,** aimed at two different readers (the human who sees the image; the machine that verifies the manifest). Design both; do not conflate.
- **Think about the downstream reader.** The user who posts your AI image to LinkedIn is not the reader of your disclosure; LinkedIn and LinkedIn's audience are. Your design has to carry the information across the handoff.
- **If deepfake is in scope, be honest about the limits.** C2PA can be stripped; visible watermarks can be cropped. The best current practice is *layered* disclosure; do not over-claim.
- **Involve a reader outside design.** A legal reviewer or compliance officer will catch ambiguities a design-only review will not. A paired review is the stretch goal below.

## Acceptance criteria

The deliverable is complete when:

- The Art. 50 obligation map has every applicable clause with specific surface, timing, and accessibility notes.
- The chatbot-disclosure or first-touch-disclosure is designed with hi-fi mockups and a rationale paragraph.
- The in-product chip and exported-file label are specified with size, position, tooltip / alt-text content.
- The C2PA signing and verification designs cover three states (valid, unknown, failed), with copy that is informative and non-alarmist.
- Deepfake disclosure is designed (if in-scope) or scoped out with a paragraph referencing the refusal surface from exercise-05.
- The accessibility sub-spec covers alt-text, keyboard, reduced-motion, contrast, and screen-reader voice.
- The one-page compliance memo can be read in under 5 minutes and names every applicable clause with a specific design element.
- Every surface references the Art. 50 sub-clause it satisfies, and the C2PA / platform disclosures the Content Authenticity Initiative references.

## Stretch goals

- **Review with a legal counterpart.** Send the compliance memo to a lawyer or compliance officer (if available) and ask for the three things they would want clarified. Revise the memo.
- **Compare with an actual product's disclosure stack.** Pick a product that has shipped C2PA (Firefly, Bing Image Creator, DALL-E) and reverse-engineer their disclosure. Produce a side-by-side with your design.
- **Design the exported-file preview flow.** Before the user downloads, show them the file with all its disclosures (visible watermark, C2PA chip). The preview is a real UX surface many products skip.
- **Write the C2PA manifest spec** for engineering — the exact fields the product will write at signature time. The design is downstream of the manifest; producing both makes the hand-off clean.
- **Produce a jurisdictional-overlay note.** Where the EU AI Act leaves a gap that US state law (California SB 1001, New York City LL 144, Colorado AI Act) fills, name the gap and the additional surface. One page.
- **Design for the "disclosure-off" power-user case.** A paid plan that removes the visible watermark but keeps the C2PA signature. What does the surface say when that mode is enabled? How do you reach it from settings?
