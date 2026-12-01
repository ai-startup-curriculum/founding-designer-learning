# Transparency, Disclosure, C2PA, and EU AI Act Article 50

## Why this chapter

The surfaces so far in this module are inside the product — what the model says, how it says it, what it refuses, how it recovers. This chapter is about the *outward-facing* surfaces: the labels, disclosures, and provenance markers that tell a user — or a third party downstream of the user — *this content came from or was shaped by an AI.*

Three forces drive these surfaces:

- **User trust.** A user who discovers mid-conversation that they have been chatting with a bot has had their trust broken; a user who was told at first contact is not surprised.
- **Public safety.** Deepfake content, synthetic media attributed to real people, and AI-generated content masquerading as human-written are real harms. Labels and provenance are two of the few meaningful mitigations.
- **Regulation.** The EU AI Act (effective in phases from 2024–2027) mandates specific disclosure for AI systems; the US has state-level laws (California, Texas, Colorado) with varying scopes; model-provider policies (Anthropic, OpenAI) and standards bodies (C2PA, W3C) have conventions that layer on top.

This chapter grounds the design decisions in [the EU AI Act — Article 50 (transparency obligations)](https://artificialintelligenceact.eu/article/50/), the [C2PA technical specification](https://c2pa.org/specifications/specifications/2.1/index.html), <!-- needs-research: confirm current C2PA spec version URL --> the [Content Authenticity Initiative](https://contentauthenticity.org/), [FTC guidance on AI endorsements and chatbot disclosure](https://www.ftc.gov/business-guidance/blog), <!-- needs-research: confirm specific FTC guidance page on chatbot / AI disclosure --> [HAX G1 ("make clear what the system can do")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), and [IBM Design for AI — accountability](https://www.ibm.com/design/ai/).

## The four disclosure categories

The outward-facing disclosures a design team may need to ship fall into four categories, each with its own trigger, surface, and timing:

1. **Chatbot / AI-assistant disclosure.** *This conversational interlocutor is an AI.* Triggered any time the user could reasonably believe they are talking to a human.
2. **AI-generated-content label.** *This piece of content was generated or substantially modified by AI.* Triggered on artefacts that leave the product (emails, documents, images, posts).
3. **Deepfake / synthetic-media disclosure.** *This content realistically depicts a real person doing something they did not do.* Triggered on image, audio, and video generation of real people.
4. **Automated-decision disclosure.** *This decision was made or substantially influenced by an AI system.* Triggered on consequential decisions — hiring screens, credit decisions, content moderation.

Each category has a separate regulatory footprint and a separate design pattern.

## EU AI Act Article 50 — the specific obligations

The [EU AI Act, Article 50](https://artificialintelligenceact.eu/article/50/) sets transparency obligations for providers and deployers of specific AI systems. The clauses a Founding Designer should know verbatim (paraphrased; read the article for the exact legal text):

- **Art. 50(1)** — Providers of AI systems that interact with natural persons must design them so the person is *informed that they are interacting with an AI system, unless this is obvious from the circumstances and context.*
- **Art. 50(2)** — Providers of systems generating synthetic audio, image, video, or text content must ensure the outputs are *marked in a machine-readable format and detectable as artificially generated or manipulated.*
- **Art. 50(3)** — Deployers of emotion-recognition or biometric-categorisation systems must inform the natural persons exposed to them.
- **Art. 50(4)** — Deployers of deepfakes (image, audio, or video content that realistically resembles existing persons, places, events) must disclose that the content has been artificially generated or manipulated; a text exception applies to clearly artistic / satirical / fictional work with proportionate transparency.
- **Art. 50(5)** — The information must be *clear and distinguishable at the latest at the time of the first interaction or exposure*, in an accessible manner, and must comply with accessibility requirements.

For a Founding Designer, the operational implications:

- **"Obvious from the circumstances" is narrow.** A chatbot inside a clearly-labelled AI product (Claude, ChatGPT) meets the exception; a chatbot embedded in a support widget on a corporate site does not. When in doubt, disclose.
- **"Machine-readable mark" (Art. 50(2))** is the provision that drives C2PA and other provenance signatures — see the next section. The *human-readable* label is a separate decision.
- **"First interaction"** means not two messages in, not after signup, not on a hover tooltip. The disclosure is on first touch.
- **Accessibility obligation** — the disclosure cannot be in a 10-pixel grey footer. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) applies.
- **Deployer obligations are separate from provider obligations.** A Founding Designer at a model-provider startup has provider obligations; at a product startup using someone else's model, mostly deployer obligations. The distinction matters for scope.

Enforcement timelines: most of Article 50 applies from **2026-08-02** (24 months after the Act's entry into force). Depending on when you are reading this, the practical deadline may already have passed. The [EU AI Act implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/) <!-- needs-research: confirm current implementation-timeline page URL and phase dates --> is the running reference.

## Chatbot disclosure — the design surface

The design decision for chatbot / AI-assistant disclosure is *first-touch legibility.* Four implementations, in increasing cost to the surface:

- **Named AI presence in the brand.** "Chat with Claude," "Ask Perplexity," "Meet Clara (AI)." The product name itself discloses. Lowest-cost; works when the AI identity is the brand.
- **Persistent header strip.** A visible "AI assistant" strip above the conversation; stays visible as the user scrolls. Good for products where the AI identity is not the brand (an AI support chat embedded in a travel site) but transparency is still obligatory.
- **First-message disclosure.** The AI's first message in a conversation opens with a disclosure. "Hi, I'm an AI assistant for Acme Support. I can help with order status, returns, and account questions. For other topics I'll route you to a person." Works well when the disclosure is paired with capability-setting (HAX G1).
- **Pre-conversation modal.** An interstitial before the chat opens that discloses and asks for acknowledgement. The highest friction; usually unnecessary; defensible only for regulated contexts (medical, legal, financial advice).

The anti-pattern is burying the disclosure in a settings menu or privacy policy. Art. 50(5)'s "clear and distinguishable" phrase excludes this reading.

The design detail that matters: *the disclosure is not an apology.* "Please be aware you are talking to an AI" reads as defensive. "I'm Acme's AI support assistant. Here's what I can and can't do." reads as competent. Phrasing is a trust move.

## AI-generated-content label — artefact-level disclosure

When the AI produces an artefact that leaves the product — a document the user downloads and shares, an image they post to social media, an email they send — the artefact itself may need to carry a label.

The design surface splits into two:

- **In-product label.** While the artefact is inside the product, a visible chip / badge ("AI-generated," "AI-assisted") on the artefact's card. Transparent to the user who created it; informative to a collaborator who opens it.
- **Exported / published label.** When the artefact leaves the product, two sub-questions. (a) Does the exported file carry a visible watermark or caption? (b) Does the exported file carry machine-readable provenance (C2PA)? Most platforms now expect both.

The in-product label follows the signifier discipline from [mod-103 chapter 03](../mod-103-zero-to-one-product-design/03-affordances-signifiers-and-modern-saas-patterns.md): the chip is quiet but unmistakable, uses a stable glyph, uses a stable colour, and does not visually compete with the artefact itself. A heavy-handed label hurts adoption; an invisible one fails transparency. The "sparkle" (✨) convention has become near-standard across products ([Notion AI](https://www.notion.com/product/ai), [Google Docs AI-generated badges](https://workspaceupdates.googleblog.com/), <!-- needs-research: confirm current Google Workspace AI-labelling blog post --> [Microsoft Copilot indicators](https://adoption.microsoft.com/en-us/copilot/)) <!-- needs-research: confirm current Copilot design-system or branding-guideline page -->; the brand decision is whether to adopt the convention or deliberately diverge.

## C2PA — machine-readable provenance

The [C2PA (Coalition for Content Provenance and Authenticity)](https://c2pa.org/) technical specification defines a cryptographically-signed provenance manifest that can be embedded in media files. A C2PA-signed image carries a signed chain of actions — *created with model X on date Y, modified in tool Z, exported from product Q* — that a reader can verify.

For a Founding Designer, the relevant surfaces:

- **The at-capture signing.** When the product generates an image or a video, it signs the output with its C2PA credentials. This is an engineering job; the design surface is the "signed by [product]" chip that appears on the exported file.
- **The at-read verifying.** When the product *displays* content from elsewhere, it verifies the C2PA signature (if present) and renders a provenance badge. The reader clicks the badge and sees the chain. The [Content Authenticity Initiative badge pattern](https://contentauthenticity.org/how-it-works) is the current reference.
- **The uncertain / missing state.** If a file has no C2PA data, the surface should not pretend; it should show *provenance unknown.* If the file has C2PA data that fails verification, the surface should show *signature failed* with an explanation.

The current list of model providers and products that sign with C2PA includes [Adobe Firefly](https://www.adobe.com/products/firefly.html), [OpenAI's DALL-E images](https://openai.com/index/c2pa-in-dall-e-3/), <!-- needs-research: confirm OpenAI's current C2PA page and whether DALL-E / Images API are covered --> [Microsoft's Designer and Bing Image Creator](https://adoption.microsoft.com/en-us/copilot/), <!-- needs-research: confirm current MS C2PA signing page --> [Google's SynthID-integrated image outputs](https://deepmind.google/technologies/synthid/), <!-- needs-research: SynthID is watermarking rather than C2PA; confirm current Google provenance approach and whether it coexists with C2PA --> and — on the social-platform side — [LinkedIn](https://www.linkedin.com/help/linkedin/answer/a6258539) <!-- needs-research: confirm current LinkedIn Content Credentials docs --> and [Meta's platforms](https://about.fb.com/news/2024/02/labeling-ai-generated-images-on-facebook-instagram-and-threads/). <!-- needs-research: confirm current Meta AI-labelling page --> The ecosystem is converging but incomplete; design decisions have to account for the uncertain-state and missing-state cases.

## Deepfake disclosure — the hardest surface

Deepfake disclosure (Art. 50(4)) is the hardest of the four categories because it has to be:

- **Unmistakable** — the viewer has to see the disclosure in the moment they see the content, not after.
- **Robust against cropping / re-encoding** — the disclosure cannot be a 2% corner watermark that the first social-media reposter strips.
- **Not easily defeatable** — a label the user can toggle off defeats the purpose. The watermark and the C2PA signature both have to be engineered to resist tampering.

The current design patterns, with caveats:

- **Visible on-content watermark.** A translucent "AI" mark across the frame. Can be reasonably crop-resistant if sized right; can be stripped by motivated adversaries.
- **Caption-level label on the platform.** Instagram, Facebook, LinkedIn, X all now attach an "AI-generated" or "Made with AI" label to media they detect or that the uploader declares. Platform-level, not file-level.
- **C2PA signature** — machine-readable, verifiable, survives re-encoding if the platform respects the manifest, but is not visible to the casual viewer and can be stripped if the platform re-encodes without preserving the manifest.
- **Steganographic watermark (e.g., [SynthID](https://deepmind.google/technologies/synthid/))** — an invisible-to-the-eye watermark embedded in the image's pixel values; survives some manipulation but not all. Complements but does not replace visible labels.

For a Founding Designer whose product generates images or video, the design decision is *which combination* of these to ship. The current near-default is C2PA + visible watermark + platform-detection cooperation; the exact mix is engineering-adjacent and needs legal input.

## Automated-decision disclosure — scope note

For products that make or substantially influence consequential decisions (hiring, credit, moderation), Art. 22 of the GDPR and various state laws (New York City Local Law 144 on automated employment decision tools; California's AB 331; Colorado's AI Act) require specific disclosures. These are high-stakes, regulator-adjacent surfaces where design decisions should be reviewed with legal.

For most AI-startup Founding Designers the first product is not a consequential-decision product; the main thing to know is *when you move into that territory, this is a separate design surface to design.* [NIST's AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) <!-- needs-research: confirm current NIST AI RMF page URL --> is the US-side policy reference. Defer deeper detail to the regulated-industries track or to legal counsel.

## US and other-jurisdiction overlay

The EU AI Act is the most comprehensive framework, but the US has its own layer:

- **FTC guidance** — [the FTC has issued guidance](https://www.ftc.gov/business-guidance/blog) <!-- needs-research: confirm specific FTC AI-disclosure / endorsement blog post URLs --> that AI-generated endorsements, fake reviews, and undisclosed chatbots are deceptive practices.
- **California** — [SB 1001 (bot disclosure)](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=201720180SB1001) <!-- needs-research: confirm current CA bot-disclosure law URL --> requires disclosure of chatbots on commercial / electoral speech. AB 2273 and other bills extend to automated decisions.
- **Texas, Colorado, Illinois** have varying AI-use disclosures, biometric consent laws (Illinois BIPA), and emerging regulations.
- **UK AI Bill** (as of writing) is less prescriptive than the EU AI Act but trending similar.

The design implication is that an international consumer product must comply with the strictest applicable regime for each user — in practice, usually the EU AI Act. Jurisdiction-aware disclosure is complex; the pragmatic default for a founding-stage product is to design to the EU AI Act everywhere and avoid the per-region fragmentation.

## A worked disclosure stack — end-to-end

Imagine a founding-stage product that generates marketing images and short videos for small-business customers. The disclosure surfaces it needs:

1. **Chatbot disclosure** — not applicable; this is a generation surface, not a conversational one.
2. **In-product AI-generated chip** — on every generated image in the gallery; stable glyph (✨), tooltip ("Generated by [Product] Vision Model v2.3 on 2026-01-15").
3. **Export watermark** — a configurable visible watermark on downloaded images; default-on; can be removed on paid plans but a confirmation flow explains the Art. 50 obligations and the C2PA signature that remains.
4. **C2PA signing** — every exported image signed with the product's C2PA credentials; manifest includes model name, version, date, and any downstream edits the user made inside the product.
5. **Deepfake additional surface** — if the user's prompt resembles a real person, the generation is either refused (per [chapter 05](05-refusal-and-safe-completion.md)) or forced through an additional consent step that explains the Art. 50(4) deepfake disclosure obligation and attaches a more prominent visible watermark.
6. **Platform cooperation** — the product publishes a detection API so Meta / LinkedIn / X can identify its outputs; documentation page for integrators.

Every surface is grounded in a specific Art. 50 clause or standards-body reference. The disclosure stack is designed once; copying it onto the next product is a template exercise, not a redesign.

## The copy — voice of disclosure

The language of a good disclosure is calm, specific, and not defensive. A few patterns to adopt and to avoid:

- **Adopt:** "This image was generated by [Product]'s AI on [date]. Model: v2.3. Downstream edits: cropped, colour-adjusted."
- **Adopt:** "You're chatting with Acme's AI assistant. I can help with order status and returns. For other topics I'll route you to a person."
- **Avoid:** "Please note: the following content may contain AI-generated material." Hedging.
- **Avoid:** "Attention: AI is in use." Alarm.
- **Avoid:** "By continuing you accept that AI may…". The consent-as-threat pattern.

The disclosure surface is one of the places where founding-stage design can meaningfully differentiate: a calm, informed disclosure voice is itself a brand signal — the product treats the user as capable of handling the information. This is the IBM accountability principle given a voice.

## What NOT to carry at this chapter's altitude

- **Model-specific refusal surfaces that happen inside a conversation** — chapter 05.
- **Per-claim citation UX inside long-form output** — chapter 03. Citations are at *claim* altitude; disclosure is at *artefact* altitude.
- **The engineering of C2PA signing and watermarking** — the engineering tracks and [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/) cover implementation. Design works at the manifest-visibility and signed-badge surface.
- **Deep regulatory counsel.** Where a decision has legal consequences, bring legal into the review. The design discipline is to *produce clearly legible surfaces*; the legal discipline is to *interpret the regulatory requirement*. These are separate.

## Summary

- **Four disclosure categories:** chatbot disclosure, AI-generated-content label, deepfake disclosure, automated-decision disclosure. Each has its own trigger, surface, and timing.
- **EU AI Act Article 50** is the specific regulatory anchor. Key clauses: Art. 50(1) chatbot disclosure, 50(2) machine-readable mark on synthetic content, 50(4) deepfake disclosure, 50(5) first-interaction legibility and accessibility.
- **Chatbot disclosure** lives in named presence, persistent header, first-message, or pre-conversation modal — pick by context. "First interaction" means first touch, not later.
- **Content labelling** is a two-level job: in-product chip for collaboration, exported-file visible label + machine-readable provenance for downstream.
- **C2PA** is the machine-readable provenance standard — sign at creation, verify at display, honestly show *unknown* / *failed* states.
- **Deepfake disclosure** is the hardest surface; current best practice is C2PA + visible watermark + platform cooperation.
- **Automated-decision disclosure** is a separate surface governed by GDPR Art. 22 and state-level laws; design with legal when in scope.
- **US overlay** (FTC guidance, California SB 1001, etc.) adds to the EU floor; the pragmatic default is design to the EU AI Act everywhere.
- **Voice of disclosure** is calm and specific, not hedging or alarming. The disclosure surface is a brand signal.
- **Grounded in EU AI Act Article 50, C2PA specifications, Content Authenticity Initiative, FTC guidance, HAX G1, IBM accountability.**

This is the last chapter of the module. The exercises apply chapters 01–06 to specific surfaces; the [resources.md](resources.md) aggregates the primary references for all six chapters. The next module, [`mod-105-agent-interaction-and-tool-calling-ux`](../mod-105-agent-interaction-and-tool-calling-ux/), extends the AI-UX pattern language into the agent / tool-calling surfaces where the model *acts* rather than *responds* — the next frontier of the surfaces this module introduced.
