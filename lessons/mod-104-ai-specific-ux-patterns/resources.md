# Resources — mod-104: AI-Specific UX Patterns

Curated reading, tooling, and specifications for the six chapters of this module. Each reference is either a primary / authoritative source or vendor / specification documentation for a tool, standard, or framework the chapter names. Groupings match the chapter order. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — The Four Industry References

The four core AI-UX references the module triangulates against:

- [Google People + AI Guidebook (PAIR)](https://pair.withgoogle.com/guidebook) — long-form reference organised in chapters (User Needs; Data Collection; Mental Models; Explainability + Trust; Feedback + Control; Errors + Graceful Failure). The [Patterns library](https://pair.withgoogle.com/guidebook/patterns) is the companion pattern reference.
- [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) — toolkit around the 18 Guidelines, the Design Library, the Playbook, and the Workbook.
- [Amershi et al. — Guidelines for Human-AI Interaction (CHI 2019)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/). The source paper for the 18 Guidelines HAX is built on.
- [Apple Human Interface Guidelines — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) and the related [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) <!-- needs-research: confirm Apple HIG section titles current at authoring time --> section. Apple-platform AI-UX baseline.
- [IBM Design for AI](https://www.ibm.com/design/ai/) — framework around accountability, value alignment, explainability, fairness, and user data rights. The [Everyday Ethics for AI](https://www.ibm.com/design/ai/ethics/everyday-ethics/) <!-- needs-research: confirm current IBM Design for AI section --> field guide.

Supplementary — model-provider policies and NN/g applied research:

- [Anthropic's Responsible Scaling Policy](https://www.anthropic.com/news/anthropic-responsible-scaling-policy) <!-- needs-research: confirm current Anthropic RSP URL -->.
- [Claude's Constitution / Constitutional AI](https://www.anthropic.com/news/claudes-constitution) <!-- needs-research: confirm current Anthropic constitutional-AI page URL -->.
- [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/) — published document of intended model behaviour.
- [Nielsen Norman Group — AI & Machine Learning topic](https://www.nngroup.com/topic/ai-machine-learning/) — running catalogue of applied NN/g AI-UX research.
- Prior-module anchor: [mod-103 — Zero-to-One Product Design](../mod-103-zero-to-one-product-design/).

## Chapter 02 — Confidence Display UX

Confidence and calibration grounding:

- [Microsoft HAX — Guideline 2 ("Make clear how well the system can do what it can do")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) — the single most-cited guideline for confidence display.
- [Microsoft HAX — Guideline 11 ("Make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [Google PAIR — Explainability + Trust chapter](https://pair.withgoogle.com/guidebook) and the [Attribution pattern](https://pair.withgoogle.com/guidebook/patterns).
- [IBM Design for AI — Explainability principle](https://www.ibm.com/design/ai/).

Calibration — the technical grounding for the "measure before you display" discipline:

- Chuan Guo et al. — [On Calibration of Modern Neural Networks (ICML 2017)](https://arxiv.org/abs/1706.04599). The paper that introduced the Expected Calibration Error (ECE) metric referenced in the chapter.
- [scikit-learn — Probability calibration](https://scikit-learn.org/stable/modules/calibration.html). Practical introduction to calibration curves and reliability diagrams.

Component / pattern references:

- [Material Design 3 — Interaction states](https://m3.material.io/foundations/interaction/states/overview). The state-layer vocabulary the visual-hedging patterns use.
- [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/). The destructive-action pattern the chapter extends to epistemic trust.
- Prior-module anchor: [mod-103 chapter 03 — Affordances, Signifiers, and Modern SaaS Patterns](../mod-103-zero-to-one-product-design/03-affordances-signifiers-and-modern-saas-patterns.md).

## Chapter 03 — Hallucination, Citation, and Model-Error UX

The HAX guidelines most relevant to hallucination + correction UX:

- [HAX G9 ("Support efficient correction")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G10 ("Scope services when in doubt")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G11 ("Make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G13 ("Learn from user behavior")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G14 ("Update and adapt cautiously")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G15 ("Encourage granular feedback")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G18 ("Notify users about changes")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

Google PAIR chapters most relevant:

- [PAIR — Explainability + Trust](https://pair.withgoogle.com/guidebook).
- [PAIR — Errors + Graceful Failure](https://pair.withgoogle.com/guidebook).
- [PAIR patterns — Attribution, Partial Explanation, Thoughtful Defaults, Graceful Failure](https://pair.withgoogle.com/guidebook/patterns).

Reference citation UX in the wild:

- [Perplexity AI](https://www.perplexity.ai/) — the canonical inline-footnote citation pattern.
- [Bing Copilot (Microsoft)](https://www.bing.com/chat) — enterprise-adjacent citation surface.
- [ChatGPT Search](https://openai.com/index/introducing-chatgpt-search/) — ChatGPT's citation implementation for search-backed answers.
- [Claude Projects](https://www.anthropic.com/news/projects) <!-- needs-research: confirm current product-page URL and citation feature description for Claude --> — citation feature inside Claude's Projects.
- [Glean](https://www.glean.com/) — enterprise-search citation UX.
- [NotebookLM](https://notebooklm.google/) — grounded document-summarisation surface with citations.

Retrieval-augmented-generation (RAG) background — adjacent for designers working with the engineering counterpart:

- Patrick Lewis et al. — [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (NeurIPS 2020)](https://arxiv.org/abs/2005.11401). The source paper for RAG.
- [LangChain — RAG documentation](https://python.langchain.com/docs/tutorials/rag/). <!-- needs-research: confirm current LangChain RAG tutorial URL --> Engineering-side reference the design works against.

Prior-module anchor: [mod-103 chapter 05 — Information Architecture, Flow Diagrams, and Full State Coverage](../mod-103-zero-to-one-product-design/05-information-architecture-flow-and-state-coverage.md) (for the state-coverage discipline the exercise applies).

## Chapter 04 — Streaming, Cancel, and Motion Signature

Latency and response-time grounding:

- [Jakob Nielsen — Response Times: The 3 Important Limits (NN/g)](https://www.nngroup.com/articles/response-times-3-important-limits/). The 100 ms / 1 s / 10 s thresholds the chapter extends.
- [NN/g — Reading Online: Smartphone Content](https://www.nngroup.com/articles/reading-online-smartphone-content/). The reading-rate baseline for the sync-to-reading throttling rule.
- [HAX G3 ("Time services based on context")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [PAIR — Feedback + Control chapter](https://pair.withgoogle.com/guidebook).

Skeleton / shimmer / placeholder references:

- [Material Design 3 — Loading indicators](https://m3.material.io/components/loading-indicators/overview) <!-- needs-research: confirm current M3 skeleton / placeholder page -->.
- [Apple HIG — Loading](https://developer.apple.com/design/human-interface-guidelines/loading).
- [Apple HIG — Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators).

Streaming-UI implementation references:

- [Vercel AI SDK — UI patterns](https://sdk.vercel.ai/docs/ai-sdk-ui/overview). The current web-side convergence on chat / streaming UI.
- [react-markdown](https://github.com/remarkjs/react-markdown) <!-- needs-research: confirm current repo URL --> — the common Markdown renderer for streamed output.
- [MDN — Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events). The transport most web streams use.

Motion-signature libraries:

- [Lottie (Airbnb)](https://airbnb.design/lottie/) and [LottieFiles](https://lottiefiles.com/). Mature; After Effects → JSON workflow.
- [Rive](https://rive.app/). Interactive state-machine motion; designer-authored tool.
- [Motion One (formerly Motion for web)](https://motion.dev/). Code-first web animation library.

Motion grounding:

- [Material Design 3 — Motion](https://m3.material.io/styles/motion/overview).
- [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion).
- [Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) for the Apple Intelligence motion signature.

Accessibility obligations on motion:

- [WCAG 2.2 — Success Criterion 2.2.2 Pause, Stop, Hide](https://www.w3.org/TR/WCAG22/#pause-stop-hide).
- [MDN — prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion). The media query the reduced-motion variant routes through.
- Deeper: [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

## Chapter 05 — Refusal, Safe Completion, and Safety Surfaces

Grounding references:

- [HAX G1 ("Make clear what the system can do")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G7 ("Support efficient dismissal")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G11 ("Make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [PAIR — Errors + Graceful Failure chapter](https://pair.withgoogle.com/guidebook).
- [IBM Design for AI — accountability and user data rights](https://www.ibm.com/design/ai/).

Model-provider policy references:

- [Anthropic Usage Policies](https://www.anthropic.com/legal/aup) <!-- needs-research: confirm current Anthropic AUP URL -->.
- [Claude's Constitution / Constitutional AI](https://www.anthropic.com/news/claudes-constitution) <!-- needs-research: confirm current Anthropic constitutional-AI page URL -->.
- [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/). The published document of intended model behaviour for OpenAI models.
- [OpenAI Usage Policies](https://openai.com/policies/usage-policies/) <!-- needs-research: confirm current OpenAI usage policies URL -->.

Confirmation-dialog reference:

- [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/).

Jailbreak / prompt-injection background (engineering-side):

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) <!-- needs-research: confirm current OWASP LLM Top 10 URL -->. Industry-consensus threat list that includes prompt injection.
- Simon Willison — [Prompt injection essays archive](https://simonwillison.net/tags/prompt-injection/). The most-cited public explainer series on prompt injection.

Consent-gate platform references:

- [Apple App Tracking Transparency — HIG privacy](https://developer.apple.com/design/human-interface-guidelines/privacy). Apple's permission-prompt pattern.
- [Google OAuth consent screen policy](https://support.google.com/cloud/answer/13463073) <!-- needs-research: confirm current Google OAuth consent-screen policy page -->.

Peer-track coordination: [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) owns the guardrail backend; the shared taxonomy and appeal paths described in chapter 05 are the co-owned artefacts.

## Chapter 06 — Transparency, Disclosure, C2PA, and EU AI Act Article 50

Primary regulatory anchor:

- [EU AI Act — Article 50 (Transparency obligations)](https://artificialintelligenceact.eu/article/50/). The clause-by-clause reference the chapter uses.
- [EU AI Act — implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/) <!-- needs-research: confirm current implementation-timeline page URL and phase dates -->. Phase dates for provider / deployer obligations.
- [EU AI Act — full Act text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689). The legally-authoritative text.

Content provenance standards:

- [C2PA (Coalition for Content Provenance and Authenticity)](https://c2pa.org/). Standards-body home.
- [C2PA technical specification](https://c2pa.org/specifications/) <!-- needs-research: confirm current spec version URL -->.
- [Content Authenticity Initiative](https://contentauthenticity.org/) — Adobe-led consortium around C2PA adoption. [How it works](https://contentauthenticity.org/how-it-works) for the badge pattern.
- [SynthID (Google DeepMind)](https://deepmind.google/technologies/synthid/) — steganographic watermarking adjacent to C2PA.

Platform disclosure policies:

- [Meta — Labeling AI-Generated Images (Feb 2024)](https://about.fb.com/news/2024/02/labeling-ai-generated-images-on-facebook-instagram-and-threads/) <!-- needs-research: confirm current Meta AI-labelling page -->.
- [LinkedIn Content Credentials](https://www.linkedin.com/help/linkedin/answer/a6258539) <!-- needs-research: confirm current LinkedIn Content Credentials docs -->.
- [YouTube — Disclosing use of altered or synthetic content](https://support.google.com/youtube/answer/14328491) <!-- needs-research: confirm current YouTube synthetic-content disclosure help page -->.
- [TikTok — AI-generated content disclosure](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content) <!-- needs-research: confirm current TikTok AI-content disclosure page -->.

US-side disclosure policy references:

- [FTC — Business guidance blog](https://www.ftc.gov/business-guidance/blog) <!-- needs-research: confirm specific FTC AI-disclosure / endorsement blog post URLs -->. The FTC's running guidance on AI-generated endorsements and chatbot disclosure.
- [California SB 1001 (bot disclosure)](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=201720180SB1001) <!-- needs-research: confirm current CA bot-disclosure law URL -->.
- [New York City Local Law 144 — Automated Employment Decision Tools](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) <!-- needs-research: confirm current NYC LL 144 page URL -->.
- [Colorado AI Act (SB24-205)](https://leg.colorado.gov/bills/sb24-205) <!-- needs-research: confirm current Colorado AI Act bill page -->.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) <!-- needs-research: confirm current NIST AI RMF page URL -->.

Example product provenance implementations:

- [Adobe Firefly](https://www.adobe.com/products/firefly.html). One of the first commercial products to sign all outputs with C2PA.
- [OpenAI — C2PA in DALL-E](https://openai.com/index/c2pa-in-dall-e-3/) <!-- needs-research: confirm OpenAI's current C2PA page and whether DALL-E / Images API are covered -->.
- [Microsoft Copilot / Designer](https://adoption.microsoft.com/en-us/copilot/) <!-- needs-research: confirm current MS C2PA signing page --> — provenance integration.

In-product AI-label conventions:

- [Notion AI](https://www.notion.com/product/ai) — early sparkle ✨ convention.
- [Google Workspace AI badges](https://workspaceupdates.googleblog.com/) <!-- needs-research: confirm current Workspace AI-labelling blog post -->.
- [Microsoft Copilot indicators](https://adoption.microsoft.com/en-us/copilot/) <!-- needs-research: confirm current Copilot design-system page -->.

Deeper legal / accessibility treatment: [`mod-109`](../mod-109-accessibility-and-inclusive-design/) for the accessibility layer obligations, and legal counsel for the clause-level interpretation.

## Supplementary — background reading beyond this module

Not required for chapters 01–06 but the natural next reads:

- [Google PAIR research publications](https://pair.withgoogle.com/research/). The research arm's publication list; dig for topic-specific papers.
- [Microsoft Research — Guidelines for Human-AI Interaction video](https://www.microsoft.com/en-us/research/video/guidelines-for-human-ai-interaction/) <!-- needs-research: confirm current MSR HAX video URL -->. Short talk summarising the Amershi et al. paper.
- Yoav Shoham, Kevin Leyton-Brown — [Multiagent Systems](http://www.masfoundations.org/). Technical background for agent-UX work; feeds into [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).
- Ethan Mollick — [*Co-Intelligence*](https://www.hachettebookgroup.com/titles/ethan-mollick/co-intelligence/9780316580052/) and [One Useful Thing](https://www.oneusefulthing.org/). Framing on human + AI co-work; informative for the mental-model and correction-loop chapters.
- Shalaleh Rismani et al. — [From Plane Crashes to Algorithmic Harm (CHI 2023)](https://dl.acm.org/doi/10.1145/3544548.3581407) <!-- needs-research: confirm paper title and DOI; this is an active literature -->. Safety-UX framing drawn from the aviation safety analogy; useful for refusal / dangerous-action design.
- [HAI Stanford AI Index](https://aiindex.stanford.edu/). Annual report on AI capability, use, and policy; worth skimming for the context behind the regulatory layer in chapter 06.
- [Partnership on AI — Synthetic Media Framework](https://partnershiponai.org/workstream/ai-and-media-integrity/) <!-- needs-research: confirm current PAI synthetic-media framework URL -->. Cross-industry consensus on AI-generated media disclosure.

See the track-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) <!-- needs-research: confirm JOB_REQUIREMENTS.md exists and lists the authoritative references this curriculum is grounded in --> for the authoritative-references catalog this curriculum is grounded in.
