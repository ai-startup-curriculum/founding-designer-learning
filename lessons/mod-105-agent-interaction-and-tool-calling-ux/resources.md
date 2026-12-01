# Resources — mod-105: Agent Interaction and Tool-Calling UX

Curated reading, tooling, and specifications for the six chapters of this module. Each reference is either a primary / authoritative source or vendor / specification documentation for a tool or pattern the chapter names. Groupings match the chapter order. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — The Chat-Plus-Canvas Surface

Primary product references for the two-pane canvas pattern:

- [Anthropic Artifacts](https://www.anthropic.com/news/artifacts) — the originating consumer-AI artifact surface.
- [OpenAI Canvas](https://openai.com/index/introducing-canvas/) — ChatGPT's two-pane variant for documents and code.
- [Cursor](https://www.cursor.com/) — canvas-primary developer-tool surface where the code *is* the artifact.
- [Replit Agent](https://replit.com/) <!-- needs-research: confirm current Replit Agent product URL and surface description --> — full-IDE-as-canvas with an agent sidebar.
- [Google NotebookLM](https://notebooklm.google/) — artefact-primary research surface with the chat as a query affordance.
- [Zed AI](https://zed.dev/) <!-- needs-research: confirm current Zed AI URL and feature set --> — IDE-integrated canvas agent.

AI-UX grounding the chapter inherits from mod-104:

- [Google PAIR Guidebook](https://pair.withgoogle.com/guidebook) and [Patterns](https://pair.withgoogle.com/guidebook/patterns).
- [Microsoft HAX 18 Guidelines (Amershi et al., CHI 2019)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence).

Streaming / partial-output references (reinforced in the canvas co-stream rule):

- [Vercel AI SDK UI](https://sdk.vercel.ai/docs/ai-sdk-ui/overview) — current web convergence on chat / streaming / artifact UI.
- [react-markdown](https://github.com/remarkjs/react-markdown) <!-- needs-research: confirm current repo URL --> — Markdown rendering during streams.
- [mod-104 chapter 04 — Streaming, Cancel, and Motion Signature](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md).

Accessibility:

- [MDN — ARIA Live Regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions).
- [WAI-ARIA Authoring Practices — Landmark Regions](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/).
- [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

## Chapter 02 — Tool-Call UI, Previews, and Authorisation Gates

Tool-call UI references in the wild:

- [Claude tool use overview (Anthropic docs)](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview).
- [ChatGPT Search](https://openai.com/index/introducing-chatgpt-search/) — Search/Visited/Analysed chips.
- [Perplexity AI](https://www.perplexity.ai/) — source cards.
- [Cursor](https://www.cursor.com/) — file-edit diff cards and terminal-command cards with approve / reject.
- [Zapier Agents / Zapier Central](https://zapier.com/) <!-- needs-research: confirm current Zapier agent product name (Central / Agents) and URL -->.

The agent-protocol baseline:

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — tool / resource / prompt protocol metadata the UI renders.
- [Anthropic MCP introduction](https://www.anthropic.com/news/model-context-protocol).
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling) — the general function-calling baseline.

Approval / confirmation patterns:

- [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/).
- [WAI-ARIA alertdialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/).

HAX grounding most relevant:

- [HAX G2 ("make clear how well the system can do what it can do")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G7 ("support efficient dismissal")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G11 ("make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G16 ("convey the consequences of user actions")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G17 ("provide global controls")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

OAuth-style consent:

- [Google OAuth consent screen policy](https://support.google.com/cloud/answer/13463073) <!-- needs-research: confirm current Google OAuth consent-screen policy page URL -->.
- [Apple App Privacy / permission prompts — HIG Privacy](https://developer.apple.com/design/human-interface-guidelines/privacy).

Prompt injection — the attack surface approval gates defend:

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) <!-- needs-research: confirm current OWASP LLM Top 10 URL and section titles -->. LLM01 (prompt injection), LLM07 (insecure plugin design), LLM08 (excessive agency) are the most-relevant entries.
- [Simon Willison — prompt injection archive](https://simonwillison.net/tags/prompt-injection/). Most-cited public explainer series.

Peer-track coordination: [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) owns the guardrail-backend side of the per-tier policy.

## Chapter 03 — Run, Trace, Replay, and the Interrupt Loop

Run-surface references:

- [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/) — the sources-accumulating-as-the-run-proceeds reference.
- [Cursor agent mode](https://www.cursor.com/) — step list with per-step status and apply-to-working-tree.
- [Linear agents](https://linear.app/) <!-- needs-research: confirm current Linear agent product URL and feature set -->.
- [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace) <!-- needs-research: confirm current Copilot Workspace URL and status -->.
- [Devin (Cognition)](https://www.cognition.ai/) <!-- needs-research: confirm Devin product URL / Cognition homepage current form --> — agent run timeline reference.
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/) — developer-tool agent run logs.

Agent observability platforms (trace-surface implementation references):

- [LangSmith (LangChain)](https://docs.smith.langchain.com/) <!-- needs-research: confirm current LangSmith URL -->.
- [Langfuse](https://langfuse.com/).
- [Helicone](https://www.helicone.ai/).
- [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) <!-- needs-research: confirm current Datadog LLM Observability URL -->.
- [Arize Phoenix](https://docs.arize.com/phoenix) <!-- needs-research: confirm current Phoenix docs URL -->.

HAX grounding most relevant:

- [HAX G3 ("time services based on context")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G7 ("support efficient dismissal")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G9 ("support efficient correction")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G11 ("make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

Sharing / permissioning:

- Prior-module anchor: [mod-104 chapter 06 — Transparency, Disclosure, C2PA, and EU AI Act Article 50](../mod-104-ai-specific-ux-patterns/06-transparency-disclosure-c2pa-eu-ai-act.md) — attribution of shared agent outputs.

Peer-track coordination: [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) on the guardrail-backend interrupt semantics; [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) (level 40) for frontier-scale run safety.

## Chapter 04 — Agent Memory, Consent, and the Context Boundary

Primary product references:

- [ChatGPT Memory and new controls](https://openai.com/index/memory-and-new-controls-for-chatgpt/) — current consumer memory reference.
- [Claude Projects](https://www.anthropic.com/news/projects) <!-- needs-research: confirm current Claude Projects / memory feature URL and status -->.
- [Gemini personalisation / memory](https://gemini.google.com/) <!-- needs-research: confirm Gemini's current personalisation / memory controls URL -->.
- [Replika](https://replika.com/) and [Character.AI](https://character.ai/) — companion-app memory as the product.

Regulatory anchors:

- [GDPR Art. 9 — Special categories of personal data](https://gdpr-info.eu/art-9-gdpr/).
- [GDPR Art. 13 — Information at collection (data obtained from the data subject)](https://gdpr-info.eu/art-13-gdpr/).
- [GDPR Art. 14 — Information where data is not obtained from the data subject](https://gdpr-info.eu/art-14-gdpr/).
- [GDPR Art. 15 — Right of access by the data subject](https://gdpr-info.eu/art-15-gdpr/).
- [GDPR Art. 16 — Right to rectification](https://gdpr-info.eu/art-16-gdpr/).
- [GDPR Art. 17 — Right to erasure ("right to be forgotten")](https://gdpr-info.eu/art-17-gdpr/).
- [GDPR Art. 18 — Right to restriction of processing](https://gdpr-info.eu/art-18-gdpr/).
- [EU AI Act — Article 50 (Transparency obligations)](https://artificialintelligenceact.eu/article/50/).
- [California CCPA](https://oag.ca.gov/privacy/ccpa) <!-- needs-research: confirm current CA AG CCPA URL --> and [CPRA](https://cppa.ca.gov/) <!-- needs-research: confirm current CA Privacy Protection Agency URL -->.
- [US COPPA (Children's Online Privacy Protection Rule)](https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa).

HAX grounding most relevant (G12–G18 — the over-time cluster):

- [HAX G12 ("remember recent interactions")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G13 ("learn from user behavior")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G14 ("update and adapt cautiously")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G16 ("convey the consequences of user actions")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G17 ("provide global controls")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G18 ("notify users about changes")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

PAIR chapters most relevant:

- [PAIR — Mental Models chapter](https://pair.withgoogle.com/guidebook).
- [PAIR — Feedback + Control chapter](https://pair.withgoogle.com/guidebook).

Peer-track coordination: [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) owns the consent-flow engineering and the data-handling / retention backend. Legal counsel is not optional for the clause-level wording of deletion flows.

## Chapter 05 — Voice-Agent UX — Barge-In, Turn-Taking, Latency

Voice-agent product references:

- [ChatGPT Advanced Voice Mode](https://openai.com/index/chatgpt-can-now-see-hear-and-speak/) <!-- needs-research: confirm current Advanced Voice Mode URL -->.
- [Gemini Live](https://blog.google/products/gemini/gemini-live-ai-voice-chat/) <!-- needs-research: confirm current Gemini Live URL -->.
- [OpenAI Realtime API](https://openai.com/index/introducing-the-realtime-api/) and [Realtime API docs](https://platform.openai.com/docs/guides/realtime).

Voice stack:

- [LiveKit Agents](https://docs.livekit.io/agents/) — WebRTC-based agent framework.
- [Deepgram — speech-to-text](https://developers.deepgram.com/docs).
- [ElevenLabs — text-to-speech](https://elevenlabs.io/docs).
- [Cartesia](https://cartesia.ai/) <!-- needs-research: confirm Cartesia current product URL -->.
- [Vapi](https://vapi.ai/) <!-- needs-research: confirm current Vapi product URL and status -->.
- [Retell AI](https://www.retellai.com/) <!-- needs-research: confirm current Retell AI product URL -->.

Classical voice-UX reference:

- Cathy Pearl — [*Designing Voice User Interfaces* (O'Reilly)](https://www.oreilly.com/library/view/designing-voice-user/9781491955406/). The pre-LLM voice-UX foundation.
- Sacks, Schegloff, Jefferson — [A Simplest Systematics for the Organization of Turn-Taking for Conversation (Language, 1974)](https://doi.org/10.1037/h0084103) <!-- needs-research: confirm original Sacks / Schegloff / Jefferson 1974 citation and DOI -->. The conversation-analysis source for turn-taking gaps.

Microphone-indicator / listening-indicator references:

- [Apple — microphone and camera indicators](https://support.apple.com/en-us/104966) <!-- needs-research: confirm current Apple microphone-indicator support URL -->.
- [Google Nest — indicator LEDs](https://support.google.com/googlenest/) <!-- needs-research: confirm current Google Nest indicator-LED support URL -->.

Accessibility obligations on voice:

- [WCAG 2.2 — alternative modalities success criteria](https://www.w3.org/TR/WCAG22/) <!-- needs-research: confirm which WCAG 2.2 success criteria apply most directly to voice-agent UX -->.
- [Google Assistant handoff / multi-device](https://developers.google.com/assistant) <!-- needs-research: confirm current Google Assistant developer docs for handoff -->.
- Deeper accessibility treatment in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

HAX grounding most relevant:

- [HAX G3 ("time services based on context")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).
- [HAX G4 ("show contextually relevant information")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

Peer-track coordination: [`voice-agent-engineer-learning`](../../../voice-agent-engineer-learning/) (level 25) on the voice stack — speech-to-text models, VAD tuning, TTS voice training, WebRTC transport, realtime API integration.

## Chapter 06 — Depth Cap — Consumer, Prosumer, Developer-Tool

Altitude-specific product references:

- **Consumer:** [ChatGPT](https://chatgpt.com/), [Claude](https://claude.ai/), [Gemini](https://gemini.google.com/), [Perplexity consumer tier](https://www.perplexity.ai/).
- **Prosumer:** [Perplexity Pro](https://www.perplexity.ai/), [ChatGPT Team / Pro](https://openai.com/chatgpt/pricing/) <!-- needs-research: confirm current ChatGPT pricing / tier URL -->, [Claude for Work](https://www.anthropic.com/claude-for-work) <!-- needs-research: confirm Anthropic for Work current URL -->.
- **Developer-tool:** [Cursor](https://www.cursor.com/), [Claude Code](https://docs.anthropic.com/en/docs/claude-code/), [Replit Agent](https://replit.com/), [GitHub Copilot Workspace](https://githubnext.com/projects/copilot-workspace), [Devin](https://www.cognition.ai/).

Peer-track escalation targets (where the Founding Designer defers):

- [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) (level 40) — frontier-agent safety UX, deceptive-alignment detection, human-oversight scaling, interpretability-informed trust signals.
- [`voice-agent-engineer-learning`](../../../voice-agent-engineer-learning/) (level 25) — voice stack engineering.
- [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) — guardrail-backend policy, refusal engine, prompt-injection defence.
- [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) — consent flows, data handling, retention, offboarding.

AI-lab safety publications (worth tracking but out-of-scope for the Founding Designer's primary craft):

- [Anthropic Research](https://www.anthropic.com/research).
- [OpenAI Research](https://openai.com/research).
- [Google DeepMind Research](https://deepmind.google/discover/blog/) <!-- needs-research: confirm current DeepMind research hub URL -->.
- [UK AI Security Institute (AISI)](https://www.aisi.gov.uk/) <!-- needs-research: confirm current AISI URL -->.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) <!-- needs-research: confirm current NIST AI RMF page URL -->.
- [Partnership on AI](https://partnershiponai.org/) <!-- needs-research: confirm current Partnership on AI URL -->.

## Supplementary — background reading beyond this module

Not required for chapters 01–06 but the natural next reads:

- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) <!-- needs-research: confirm current Anthropic "Building effective agents" post URL --> — practitioner-oriented framing on agent architectures the design surfaces here render.
- [Anthropic — The architect's vision for Claude](https://www.anthropic.com/) <!-- needs-research: confirm this is a real published post from Anthropic; do not cite without verifying -->.
- Yoav Shoham & Kevin Leyton-Brown — [Multiagent Systems](http://www.masfoundations.org/). Technical background for multi-agent extensions.
- Ethan Mollick — [Co-Intelligence](https://www.hachettebookgroup.com/titles/ethan-mollick/co-intelligence/9780316580052/) and [One Useful Thing](https://www.oneusefulthing.org/). Framing on human + AI co-work.
- [HAI Stanford AI Index](https://aiindex.stanford.edu/). Annual report on AI capability, use, and policy.

See the track-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) <!-- needs-research: confirm JOB_REQUIREMENTS.md exists and lists the authoritative references this curriculum is grounded in --> for the authoritative-references catalog this curriculum is grounded in.
