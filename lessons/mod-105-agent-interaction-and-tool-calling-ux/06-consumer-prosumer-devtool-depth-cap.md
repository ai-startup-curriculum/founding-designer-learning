# Depth Cap — Consumer, Prosumer, and Developer-Tool Agent Surfaces

## Why this chapter

The surfaces covered in chapters 01–05 — canvas, tool-call cards, run / trace / replay, memory, voice — look different at consumer scale, at prosumer scale, and at developer-tool scale. A consumer surface prioritises legibility and friction-free trust; a prosumer surface adds cost readouts and auto-accept gradients; a developer surface exposes raw traces, lets the user author tools, and treats the agent as part of a build system. The same design primitive (tool-call card, trace timeline) renders differently at each altitude, and getting the altitude wrong — a consumer surface that exposes raw JSON, a developer surface that hides what a tool call did — is the usual way the discipline fails.

This chapter does two things:

- **Names the altitude line** across the three scales — what each surface looks like at consumer, prosumer, and developer altitude, with one concrete design decision per chapter 01–05 topic.
- **Draws the escalation boundary** — where the Founding Designer's remit stops and the frontier-safety, agent-platform, and infrastructure-engineering peers take over.

Grounded in the four references from [mod-104 chapter 01](../mod-104-ai-specific-ux-patterns/01-pair-hax-apple-ibm-grounding.md) and the working references each prior chapter cited.

## The three altitudes

The useful categorisation for agent surfaces is by *who the user is*, not by *what the agent does*. A consumer agent and a developer agent can call the same tools; what differs is what the user expects to see.

- **Consumer altitude.** The end user is a non-technical member of the public. They expect the surface to just work; they do not want to see raw payloads or tool schemas; they trust defaults; they are the modal user of ChatGPT, Claude, Gemini, Perplexity consumer tiers, Replika, companion apps. Priorities: legibility, trust, safety-by-default, no technical jargon.
- **Prosumer altitude.** The user is sophisticated — a knowledge worker, a creator, a semi-technical professional. They will use power features and read cost readouts; they value control; they are willing to configure auto-accept, custom instructions, tool connections. Priorities: control-with-safety, cost transparency, workflow integration, graduated trust.
- **Developer-tool altitude.** The user is a developer building on or with the agent. They need raw traces, exact parameter schemas, error dumps, reproducibility, API access. The agent is part of their build system. Priorities: observability, reproducibility, extensibility, speed of iteration.

A well-designed agent product usually has one altitude as its primary audience and one or two secondary modes. ChatGPT's consumer surface with a developer-adjacent "API playground" is the common consumer+ shape. Cursor's developer surface with a less-technical "agent mode" chat is the common developer+ shape. A surface that tries to be all three usually fails all three.

## Altitude-by-chapter — chat-plus-canvas ([chapter 01](01-chat-plus-canvas-surface.md))

- **Consumer.** Single-column chat primary. Canvas opens for long artefacts and is dismissible. Edit-in-place default; no visible fork decision; versions behind a menu. Mobile-friendly two-pane collapse.
- **Prosumer.** Two-pane visible by default when working on an artefact; versions / forks surfaced as first-class objects. Export affordances are prominent (PDF, DOCX, code-copy). Keyboard shortcuts for pane switching.
- **Developer.** Canvas primary (the code or the notebook); chat is a sidebar; diff view is first-class; file-tree affordance; repo-aware. Branches, merge previews, and apply-to-working-tree flows are the artefact lifecycle.

The underlying pattern is the same (two-pane, artefact as object). What differs is which pane is primary and how much the artefact lifecycle is exposed.

## Altitude-by-chapter — tool-call UI ([chapter 02](02-tool-call-ui-and-authorisation.md))

- **Consumer.** Tool-call cards are compact and friendly; raw parameters hidden by default. Authorisation gates for tier-3 and tier-4 actions with plain-language statements. Auto-accept is off and hard to find; the product takes responsibility for safety-by-default.
- **Prosumer.** Tool-call cards expose parameters on expand; raw JSON available on request. Auto-accept is a visible setting with per-scope controls (read-only vs. all-write). Cost readouts per call.
- **Developer.** Tool-call cards show the full tool schema, parameters, result, and (optionally) the model's reasoning. Auto-accept is default-on in agent-development mode. Users can author tools (MCP definitions, custom function schemas) directly in the surface.

The authorisation-tier taxonomy is the same at all three; what differs is the default state and the breadth of auto-accept.

## Altitude-by-chapter — run / trace / replay ([chapter 03](03-run-trace-replay-and-interrupt.md))

- **Consumer.** Run surface is a progress strip; trace is a collapsible "Details" view with human summaries. Replay is a "Re-run from the top" button. Interrupt is a persistent Stop button. Corrections happen by sending a new message. Rewind is implicit in editing an earlier user message.
- **Prosumer.** Full run timeline visible by default; trace is downloadable and shareable; replay supports step-through. Interrupt and correction are first-class in-band controls (keyboard shortcut for stop, an "add context" affordance mid-run).
- **Developer.** Trace is the primary artefact — a structured event log, timestamped, with full tool inputs and outputs. Scrub-timeline replay. Fork-from-step to run variations. Observability-grade integrations ([LangSmith](https://docs.smith.langchain.com/) <!-- needs-research: confirm current LangSmith URL --> , [Langfuse](https://langfuse.com/), [Helicone](https://www.helicone.ai/), [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) <!-- needs-research: confirm current product URLs for Langfuse, Helicone, Datadog LLM Observability -->) are export targets.

The invariant: honesty about retries and backtracks. What differs is the resolution at which they are shown.

## Altitude-by-chapter — agent memory ([chapter 04](04-agent-memory-and-consent.md))

- **Consumer.** One memory surface — human-readable list, edit, delete, off switch, delete-all. Capture is inline-chip-confirmed. Context chips in the composer for "this session is using memory". Companion-app contexts get amplified care.
- **Prosumer.** Memory surface has topic groups, per-project scoping, bulk management, retention controls. Export is fully-structured (JSON). Project-scoped vs. personal-scoped is user-controlled.
- **Developer.** Memory is a store the user operates on programmatically — API endpoints to read / write / delete memories, structured schemas per memory type, per-tenant isolation guarantees. The surface is both the admin UI and the API console.

The invariant: everything the agent knows is user-visible and user-deletable. What differs is whether the user operates it as a UI or an API.

## Altitude-by-chapter — voice ([chapter 05](05-voice-agent-barge-in-and-turn-taking.md))

- **Consumer.** Voice agent speaks naturally, barge-in on by default, ambient visual indicator of listening state, voice transcript auto-saved. High-impact actions require a visual confirmation when a screen is available; voice-only confirmation for truly screenless (car, speaker).
- **Prosumer.** Voice is a modality switch inside a multi-modal agent; transcript is exportable; voice preferences (speed, voice identity) are settable; companion surface is richer (map, image, approval cards).
- **Developer.** Voice is an API / SDK — raw audio in, raw audio out, event hooks for turn-taking, barge-in, VAD. The surface is the [LiveKit Agents](https://docs.livekit.io/agents/), [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime), [Vapi](https://vapi.ai/) <!-- needs-research: confirm current Vapi product URL and status -->, [Retell](https://www.retellai.com/) <!-- needs-research: confirm current Retell AI product URL --> console — not an end-user chat.

The invariant: barge-in, turn-taking, latency tolerance, error recovery. What differs is whether the user is talking to the agent or wiring up a product that talks to users.

## Where the Founding Designer stops

The depth-cap is not evasion; it is a scope decision that keeps the Founding Designer competent at the breadth they are hired for. Three escalation boundaries matter:

### 1. Frontier-agent safety-UX research → `agentic-safety-engineer` (level 40)

Design decisions for agents that are *themselves high-stakes* — agents with substantial tool access, agents operating on live production systems, agents with multi-day autonomy — extend the surfaces in this module but require a deeper research layer: deceptive-alignment detection, human-oversight scaling, red-team-informed refusal design, mechanistic-interpretability-informed trust signals.

The Founding Designer owns the *baseline* surface (chapters 01–05). The frontier extensions live in the [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) track and in the published safety-UX research from [Anthropic's alignment team](https://www.anthropic.com/research), [OpenAI's safety research](https://openai.com/research), [DeepMind's safety research](https://deepmind.google/discover/blog/) <!-- needs-research: confirm current DeepMind safety research hub URL --> , and the [UK AI Security Institute (AISI)](https://www.aisi.gov.uk/) <!-- needs-research: confirm current AISI URL --> . Reading the publications is appropriate; attempting to design the frontier-safety surface alone is not.

The specific handoff: if a design decision is load-bearing on *whether a frontier-capable model can be safely deployed at scale*, it belongs to a safety-engineering counterpart, not the Founding Designer. Recognise the class of decision and route.

### 2. Voice stack engineering → `voice-agent-engineer-learning` (level 25)

Chapter 05 names the voice-UX surface. The voice *stack* — speech-to-text models, voice activity detection, TTS voice training, WebRTC transport, realtime API integration — is a separate discipline the Founding Designer collaborates with but does not own. A design decision that requires a change to VAD thresholds, latency budgets in the transport layer, or custom-voice TTS work routes to the voice-engineering peer.

### 3. Guardrail backend and privacy engineering → `ai-risk-engineer-learning` and `ai-privacy-engineer-learning`

Refusal policy, prompt-injection defence, output-filter strategy, PII-handling implementation — these are owned by `ai-risk-engineer-learning` on the guardrail side and `ai-privacy-engineer-learning` on the privacy side. The Founding Designer owns the *surface* of each (refusal UI, consent screens, memory CRUD) and a durable working relationship with the counterparts.

### 4. Agent platform engineering → the agent-infrastructure track

Tool definitions, MCP implementation, tool registry, cost metering, sandbox isolation, approval workflow state machines — these are agent-platform-engineering concerns. The surfaces in chapters 02 and 03 render *on top of* a platform; the platform itself is a separate competence.

## The "which altitude is this product" diagnostic

A short diagnostic the Founding Designer can run on the first week of a new role:

- **Who is the modal user and what is their job?** If they are a non-technical consumer, consumer altitude. If they are a knowledge worker with a budget and a workflow, prosumer. If they are a developer building a product on top, developer-tool.
- **What do they want to see when the agent is working?** If they want the result and a reassurance it is good, consumer. If they want progress and cost, prosumer. If they want every event, developer.
- **How do they react to a visible JSON blob?** If it is confusing, consumer. If it is informative, prosumer. If it is the primary content, developer.
- **How do they react to an approval gate?** If every approval reduces trust in the product, consumer-with-poorly-tuned-tiers. If approvals are expected and controllable, prosumer. If approvals are a nuisance and auto-accept is the point, developer.
- **What is the failure the product cannot have?** A consumer-grade product cannot have a hidden destructive action. A prosumer product cannot have unpredictable cost. A developer product cannot have an unreproducible trace.

The diagnostic drives surface-level decisions (defaults, density, affordance prominence) more than it drives feature-level decisions. The same tool-call card can live in all three worlds; the defaults and the expand behaviour change.

## Common cross-altitude anti-patterns

- **Consumer surface exposing developer artefacts.** A chat message that renders `{"tool_name": "search", "args": {...}}` directly is a consumer-grade failure. If raw JSON is in a user's face, the altitude line was mis-set.
- **Developer surface hiding the raw.** A developer-tool agent that only shows "I did a thing" without the parameters and result is unusable for debugging. Hiding it to feel "clean" breaks the audience.
- **Prosumer surfaces without cost readouts.** The prosumer altitude is defined partly by the user's willingness to pay — and their expectation of visibility into what they are paying for. A prosumer product that hides cost is failing its own customers.
- **Auto-accept without per-tier handling.** Flipping "auto-accept" into a mode that approves even tier-4 actions is the recurring developer-tool safety failure. The tier taxonomy from [chapter 02](02-tool-call-ui-and-authorisation.md) applies at every altitude.
- **Voice-first without a visual fallback.** Deaf and hard-of-hearing users, noisy environments, and bystander-sensitive contexts all require the companion surface to exist. A voice-only product is at best half the market.

## The small-team reality

Founding Designers at early-stage startups often do not have the luxury of designing three altitudes. The product has one audience and one surface, and the design has to serve that audience in a way that doesn't paint the team into a corner when the next audience arrives.

Practical patterns that keep options open:

- **Design the consumer surface first; let the developer surface be an API.** The consumer surface is the one most teams start with; a well-documented API lets developers build without needing a parallel UI.
- **Make the auto-accept slider exist, even if it is default-off.** Don't ship a product that hard-codes approval for every action; the prosumer tier is a toggle away.
- **Keep the trace, even if you don't show it yet.** Capturing structured traces from day one lets you turn them on later without a data migration.
- **Decide the altitude in the brief, not in the mockup.** The Founding Designer's reason for existing is to make that decision before the mockups diverge into incompatible directions.

## What NOT to carry at this chapter's altitude

- **Frontier safety-UX research methodology.** `agentic-safety-engineer` (level 40).
- **Voice stack / transport / realtime API engineering.** `voice-agent-engineer-learning`.
- **Guardrail-backend policy and prompt-injection defence engineering.** `ai-risk-engineer-learning`.
- **Privacy engineering, DPIA, GDPR / CCPA legal implementation.** `ai-privacy-engineer-learning` and qualified legal counsel.
- **Agent platform / MCP / tool-registry engineering.** The agent-infrastructure engineering track.

## Summary

- The three altitudes — **consumer, prosumer, developer-tool** — define *who the user is*, which drives surface decisions more than feature decisions.
- **Canvas, tool-call, trace, memory, voice** each render differently at each altitude: the invariant is the design primitive; the variants are defaults, density, and expand behaviour.
- **Depth cap:** frontier safety-UX to `agentic-safety-engineer`; voice stack to `voice-agent-engineer-learning`; guardrail-backend to `ai-risk-engineer-learning`; privacy engineering to `ai-privacy-engineer-learning`; platform engineering to the agent-infrastructure track.
- **Diagnostic:** who is the user, what do they want to see, how do they react to JSON, how do they react to approvals, what failure is unacceptable.
- **Anti-patterns:** JSON in consumer face, raw hidden in developer face, cost hidden in prosumer face, auto-accept bypassing tier 4, voice-only with no fallback.
- **Small-team pragmatism:** design one altitude; make the others a toggle or an API away.

This closes the module. The next module, [`mod-106`](../mod-106-founding-stage-brand-identity/), moves from agent surfaces to the brand-identity work that sits alongside them — the typography, colour, voice, and naming decisions that make a product feel like itself rather than like a generic AI chat.
