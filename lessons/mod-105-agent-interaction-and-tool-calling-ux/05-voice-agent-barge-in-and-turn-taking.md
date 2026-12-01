# Voice-Agent UX — Barge-In, Turn-Taking, Latency, and Visual Companions

## Why this chapter

A voice agent is not a text agent with speech bolted on. The modality is different: the user has no scrollback, no visual affordances, no persistent artefact. They cannot proof-read before sending; they interrupt by talking over; they tolerate silence worse than they tolerate noise. The design discipline is older than modern LLMs — Cathy Pearl's [*Designing Voice User Interfaces*](https://www.oreilly.com/library/view/designing-voice-user/9781491955406/) and the IVR literature pre-date it by decades — and it has been *re-opened* by the arrival of low-latency speech-to-speech models. [OpenAI's Advanced Voice Mode](https://openai.com/index/chatgpt-can-now-see-hear-and-speak/) <!-- needs-research: confirm current Advanced Voice Mode URL --> , [Gemini Live](https://blog.google/products/gemini/gemini-live-ai-voice-chat/) <!-- needs-research: confirm current Gemini Live URL --> , and the [OpenAI Realtime API](https://openai.com/index/introducing-the-realtime-api/) have reset the baseline for what a voice interaction can feel like, and the design surface has followed.

This chapter covers:

- **Turn-taking** — who speaks when, how the agent knows the user is done, how the user knows the agent is done.
- **Barge-in** — letting the user interrupt the agent mid-utterance, and why this is the single most-requested voice UX feature.
- **Latency tolerance** — the time budgets for voice are tighter than for text, and the places latency is survivable are specific.
- **Visual-when-headless companions** — the small-screen / glance surface that supports a voice session without competing with it.
- **Error states** — speech-recognition failures, misheard commands, ambient-noise degradation, and the recovery patterns that keep the conversation going.

This chapter coordinates with `voice-agent-engineer-learning` (peer, level 25) on the voice stack — [Deepgram](https://deepgram.com/), [ElevenLabs](https://elevenlabs.io/), [OpenAI Realtime](https://platform.openai.com/docs/guides/realtime), [Cartesia](https://cartesia.ai/) <!-- needs-research: confirm Cartesia current product URL --> , [LiveKit Agents](https://docs.livekit.io/agents/), WebRTC — and defers model-side policy depth to `ai-risk-engineer-learning` and (for frontier safety) `agentic-safety-engineer`.

## Turn-taking — the core voice problem

A voice conversation has no "Send" button. The agent has to know when the user has stopped speaking and the user has to know when the agent has stopped. Classic IVR systems solved this crudely (press-to-talk, fixed wait after silence). Modern voice agents have a richer set of signals and a richer set of failure modes.

The design surface:

- **End-of-user-turn detection.** The agent decides the user is done either by: silence timeout (most common, 300–800 ms of silence depending on context), prosody (falling intonation, completed sentence), or an explicit handover cue ("over to you"). Silence-only detection is fragile — it cuts off thoughtful speakers and confuses non-native speakers.
- **Grace period for continuation.** After the agent believes the user is done, a brief grace period (another 200–400 ms) lets the user add "oh, and…" before the agent starts responding. The grace period is what distinguishes a conversational system from a transcription interface.
- **End-of-agent-turn signalling.** The user needs to know when the agent is done speaking. This is usually implicit (the audio ends) but can benefit from an explicit cue — a soft tone, a visual "listening" indicator (see visual companions below), a prosodic cadence that falls on completion.
- **Overlap management.** When both speak at once, one must yield. Convention: the user wins unless the agent is in the middle of a protected state (reading back a confirmation, walking through a safety warning). See barge-in below.

### The latency-of-turn-taking trade

Turn-taking latency is a visible product characteristic. A 1500 ms gap between the user finishing and the agent starting feels sluggish. A 200 ms gap feels like the agent was waiting to interrupt. The commonly-cited sweet spot — borrowed from [the conversation-analysis literature](https://doi.org/10.1037/h0084103) <!-- needs-research: confirm original Sacks, Schegloff, Jefferson 1974 conversation-analysis paper and current-era reviews on turn-taking gaps --> on human conversation — is 200–500 ms for a responsive feel, with some prosodic sensitivity so the agent does not cut off a trailing thought.

The engineering counterpart is how aggressively the voice stack commits to its end-of-turn detection and streams a response. Overlap with `voice-agent-engineer-learning` on tuning this; the design side's job is to *name the target* and to *catch the failures that leak through* (cut-off completions, over-eager agent responses, the long sluggish pauses).

## Barge-in — letting the user interrupt

**Barge-in** is the ability for the user to speak while the agent is talking and have the agent (a) stop talking and (b) listen. It is the single most-impactful voice UX feature. Without it, every agent utterance is a cliff: you have to wait for it to finish or the whole model has to reset. With it, the conversation feels like a conversation.

Design rules:

- **Barge-in is on by default.** Agents that do not accept interruption feel like IVRs, and the comparison is not flattering.
- **Barge-in is nearly instant.** When the user starts speaking, the agent's audio stops within ~200 ms. Longer delays feel like the agent is ignoring the interruption.
- **Barge-in commits to listening.** Once the agent stops, it is listening and starts transcribing. The user does not need to say the first syllable twice because the agent took half a second to switch modes.
- **Barge-in has an exception for safety-critical utterances.** Legal disclaimers, dangerous-action confirmations, "the surgery will begin in 10 seconds" messages — these should not be bargeable. The design decision here is domain-specific; defer to the safety-engineering peers on which utterances cannot be interrupted, and make the non-barge-in state visibly distinct ("The agent is reading a required disclosure — please wait").
- **Avoid false barge-in.** Background noise, a cough, a laugh should not trigger barge-in. The voice stack has to filter these; the design should surface a "did I hear you?" recovery when a filter error cuts off the agent inappropriately.

The failure modes of barge-in:

- **Non-barge-able products feel broken.** If barge-in is off, every utterance is trapped behind a wait.
- **Over-eager barge-in cuts off meaningful speech.** A user who made a non-verbal "mm" of acknowledgement does not want the agent to stop and ask what they said.
- **Barge-in without a listening commit** — the agent stops, then re-starts a moment later, drowning out the user who has already begun to speak. This is worse than no barge-in.

## Latency tolerance — tighter than text

Voice is unforgiving on latency. The budgets are tighter than the text budgets from [mod-104 chapter 04](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md):

- **Time to first audio (TTFA): 400–800 ms.** The gap between the user finishing and the first phoneme of the agent's reply. Above 1 s feels slow; above 2 s feels broken.
- **Streaming audio: continuous.** Unlike text where a pause is readable, a pause in mid-utterance is distressing. If the model stalls, the TTS has to fill with a verbal placeholder ("let me think about that…") or the pause has to be clearly a *grammatical* pause, not a system stall.
- **Tool-call latency during voice: a UX event.** A tool call that takes 10 seconds mid-voice-conversation needs an explicit acoustic cue — "give me a moment, I'm checking that" — and probably a visual one if there's a companion surface. Silence is not tolerable.

The practical design implication: voice agents under the hood often use *two* models — a fast low-latency model for conversational responses and a slower, more capable model for anything that requires reasoning or tool use. The surface has to hide the handoff. A noticeable "the agent got smarter for one sentence then went back to being fast" is itself a UX failure.

## Visual-when-headless companions

Many voice agents have a companion visual surface — the phone or watch screen during a voice session, the smart-speaker display, the headphone's in-ear tone system, or the overlay in a desktop voice mode. The companion is *supporting*, not primary. Design rules:

- **The companion must never require reading to continue the conversation.** A user driving, cooking, walking with a cane should not have to look. Every affordance the companion offers must have a voice-only path.
- **The companion surfaces state, not content.** Who is listening (user / agent), current activity (listening / thinking / speaking / tool-calling), level of latency ("might be slow — looking up weather"). A waveform and a status label is often enough.
- **The companion surfaces things voice cannot.** A map, an image, a code snippet, an approval affordance for a high-impact action. These cannot be delivered by voice alone, and the companion is where they land.
- **The companion handles consent and approval gates.** A high-impact action ("send $200 to Alice") deserves a visual confirmation when a screen is available — spoken-only confirmation of large transactions is a known weak point. Iterate the [preview-and-approve pattern](02-tool-call-ui-and-authorisation.md) into the voice context: voice announces, screen confirms.
- **The companion should share session state across devices.** The same conversation visible on the phone and continued on the desktop. This is the long-tail promise of multi-device voice agents and is a non-trivial design surface (see Apple's HIG and Google's [Nest / Assistant handoff](https://developers.google.com/assistant) <!-- needs-research: confirm current Google Assistant / Nest handoff documentation URL --> patterns).

### Headless-only voice

Some voice contexts have no screen at all — car integrations, audio-only earbuds, headless speakers. Here the companion is a voice-only one, and the design surface is sound:

- **Earcons and tones.** Short, distinctive sounds for "listening", "thinking", "error". The user learns them within a few sessions.
- **Voice confirmations.** For high-impact actions, the agent reads back the full action before executing. "I'm about to send $200 to Alice. Say 'confirm' to proceed, or 'cancel'." Not "proceed?" — the full action.
- **Repeat and clarify affordances.** "Say that again", "I didn't catch that", "what were my options?" — all have to be voice commands the agent reliably recognises.

## Error states — misheard, failed, degraded

Voice is error-prone at every layer. Design for the failures:

- **Misheard transcription.** The user said "send to Alice", the agent heard "send to Alex". The agent has to read back the critical fields in the confirmation ("sending to A-L-E-X at…") and give the user a clear correct path ("say 'correct — Alice, not Alex' to fix").
- **No transcription at all.** The user spoke but nothing came through — microphone off, permissions denied, network issue. The agent needs to detect the asymmetry ("I didn't hear anything for a while — are you still there?") without being annoying.
- **Low-confidence transcription.** The voice stack returns text but flags uncertainty. The agent should repeat back or ask to clarify, not proceed on a shaky parse. A "I think I heard X, is that right?" is the right micro-pattern.
- **Ambient-noise degradation.** The user is in a noisy environment and transcription quality drops. The agent should detect the drop (via confidence signals) and offer to pause, switch to text, or wait.
- **Model refusal / safety output in voice.** Refusals are harder to deliver well in voice — there is no screen to show a routing affordance. The refusal has to be spoken with the four moves (acknowledge, reason, alternative, dismissal) from [mod-104 chapter 05](../mod-104-ai-specific-ux-patterns/05-refusal-and-safe-completion.md), concisely. "I can't help with that specific request. If you're looking for X, I could do that instead."
- **Mode mismatch.** The user is talking to a voice agent but their intent was a text-level request ("draft an email"). The voice-only transcription may not produce a good email. The surface has to offer a modality handoff — "that's probably better as text; want me to start a text session?"

### "Say it again" as a first-class affordance

Any voice surface where the agent is giving information the user may need to catch — an address, a phone number, a confirmation detail — has to support "repeat". The design rules:

- **Explicit "say it again" command, reliably recognised.** Not reserved for debugging; a primary user action.
- **Repeat should be slower and more enunciated on the second pass.** Not just the same audio stream; actually clearer.
- **For numeric or high-precision content, consider character-by-character readback.** "That's A as in Alpha, L as in Lima, E as in Echo, X as in X-ray" for phonetic disambiguation. Appropriate for confirmation of IDs, amounts, addresses.

## Consent and privacy in voice

Voice has a distinct consent layer because the microphone is both input and ambient. Design rules:

- **Always-on listening must be visibly indicated.** A persistent light (smart speakers), a status bar icon (phones), or a chime when listening begins/ends. [Apple's microphone / camera indicators](https://support.apple.com/en-us/104966) <!-- needs-research: confirm current Apple microphone-indicator support URL --> are the baseline.
- **Wake word vs. explicit activation.** A wake-word product (always listening for a trigger) has to be transparent about what is kept from the pre-trigger buffer. The user has to be able to inspect and delete this.
- **Recordings and transcripts in the memory surface.** If voice interactions produce transcripts stored as memory, they appear in the same memory surface as chapter 04 covers — with the same edit / delete / export controls.
- **Bystander consent.** Voice agents in shared spaces (meetings, homes, cars) may capture others who did not consent. The surface should remind the primary user of this ("Others in the room are also being heard — remind them before starting?"), and in some jurisdictions explicit consent is legally required.
- **EU AI Act Article 50 applies to voice chatbots.** The user must be informed they are interacting with an AI unless it is obvious. This is often satisfied by an opening cue ("Hi, I'm Claude — an AI assistant") but must survive user-facing redesigns.

Coordinate with `ai-privacy-engineer-learning` on the engineering of the consent surface.

## The voice-text interoperation surface

Few voice-agent products are voice-only. Most offer a modality switch — voice to text, text to voice, or a mixed session. The design rules:

- **Session continuity across modality switch.** The user says half a question by voice, types the rest; the agent treats it as one turn. This requires the voice session's state to be represented in the text UI (and vice versa).
- **Transcript of the voice session.** After a voice session, the user often wants a text record — for audit, for sharing, for "what did the agent tell me again?" The transcript is a first-class artefact and goes in the trace surface ([chapter 03](03-run-trace-replay-and-interrupt.md)).
- **Modality hint from the request.** A request that is naturally text ("write me a 500-word essay") is a signal to offer handoff. A request that is naturally voice ("set a timer for 20 minutes") is a signal to stay in voice.

## Accessibility implications

- **Voice agents are a primary access modality for some users and an inaccessible modality for others.** Design cannot assume voice is strictly additive.
- **Users with speech disabilities or accents under-represented in training data.** The transcription accuracy falls; the error-recovery and "switch to text" paths are load-bearing accessibility affordances.
- **Deaf and hard-of-hearing users** cannot use voice output. The companion visual surface, closed-caption-style streaming text, and a text-only mode are required to make a voice-agent product accessible. The [WCAG 2.2](https://www.w3.org/TR/WCAG22/) <!-- needs-research: confirm which WCAG 2.2 success criteria apply most directly to voice-agent UX --> success criteria on alternative modalities apply.
- **Barge-in requires microphone permissions**; users who have declined mic access need a non-voice interrupt path (a visible "stop" button on the companion).
- **Latency thresholds affect cognitive accessibility.** A user with cognitive-processing differences may need a slower cadence, longer pauses, and a repeat-everything affordance. These should be user-settable preferences.

Deeper accessibility treatment is in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

## Model safety in voice — a specific class of concern

Voice is easier to prompt-inject (a nearby TV, a phone call, an ad) and harder to log in a reviewable way. The design should acknowledge:

- **Audio provenance.** A tool-call triggered by something the agent "heard" from an untrusted source (background audio, a transcribed podcast) should be surfaced the same way read-content triggers are surfaced in [chapter 02](02-tool-call-ui-and-authorisation.md).
- **High-impact actions over voice.** The default should be *higher* friction than text, not lower — the user cannot visually verify. Expect a confirmation step with a screen (where one is available) or a repeated spoken confirmation.
- **Cross-track coordination.** The voice-stack peer (`voice-agent-engineer-learning`), the guardrail-backend peer (`ai-risk-engineer-learning`), and (for frontier-scale agents) `agentic-safety-engineer` all own pieces of this. The design surface stays shallow but knows where the escalation paths are.

## What NOT to carry at this chapter's altitude

- **Deep speech-recognition / TTS engineering.** `voice-agent-engineer-learning`.
- **Model refusal detail.** `mod-104 chapter 05`.
- **Agent memory specifics (already covered — this chapter only touches voice-specific extensions).** Chapter 04.
- **Enterprise / frontier safety-UX depth.** `agentic-safety-engineer`.
- **Consumer / prosumer / developer altitude boundaries.** Chapter 06.

## Summary

- **Voice is not text with audio.** Turn-taking, barge-in, latency tolerance, headless constraints, and modality errors are a distinct discipline.
- **Turn-taking** needs end-of-user-turn detection, a grace period, end-of-agent-turn signalling, and overlap management. Target gap 200–500 ms.
- **Barge-in is on by default**, nearly instant, commits to listening, with narrow exceptions for safety-critical utterances; design for the false-barge failure mode.
- **Latency tolerance is tighter** — TTFA 400–800 ms, continuous streaming, verbal placeholders during stalls, tool-call acoustic cues.
- **Visual companions** support rather than replace voice — surface state, deliver visual-only content, handle approval gates, share session state across devices.
- **Error states** — misheard, no transcription, low-confidence, ambient noise, refusals, mode mismatch — need designed recovery, especially readback-and-correct.
- **Consent** — always-on indication, wake-word transparency, voice transcripts in the memory surface, bystander awareness, EU AI Act Article 50.
- **Voice-text interoperation** — session continuity, transcript artefact, modality-hint handoff.
- **Accessibility:** voice is primary for some, inaccessible for others; companion captions, text-only mode, keyboard-usable stop, user-settable cadence.
- **Model safety** — audio provenance for read-triggered calls, higher-friction high-impact gates over voice, cross-track coordination with voice-engineering, guardrail, and safety peers.

[Chapter 06](06-consumer-prosumer-devtool-depth-cap.md) closes the module with the altitude line: how these surfaces differ across consumer, prosumer, and developer-tool agents, and where the Founding Designer stops and the frontier-safety and infrastructure-engineering peers take over.
