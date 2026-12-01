# Agent Memory — "What the Agent Knows About You", Consent, and Deletion

## Why this chapter

An agent that remembers is more useful than an agent that doesn't. It can pick up where the previous conversation left off, respect the user's stated preferences, and avoid asking the same clarifying questions on every turn. It is also, immediately and non-negotiably, a surface that holds personal information — stated preferences, inferred traits, project context, sometimes sensitive facts the user did not realise they were giving up. The design question is how to make the memory *useful* without it becoming *creepy*, *opaque*, or *non-compliant*.

This chapter is the design treatment of agent memory:

- **The memory surface** — "what the agent knows about you", legible on its own screen.
- **The capture surface** — how new memories are written, with the user's awareness and consent.
- **The deletion and editing affordances** — the right to redact, correct, forget.
- **The context-window boundary** — making visible what the agent is using *right now* vs. what is in long-term memory vs. what has been forgotten.
- **Regulatory and ethical obligations** — [GDPR right to erasure](https://gdpr-info.eu/art-17-gdpr/), [EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/), US-side privacy laws, and the explainability norms from the four references in [mod-104 chapter 01](../mod-104-ai-specific-ux-patterns/01-pair-hax-apple-ibm-grounding.md).

Grounded in [HAX G12 ("remember recent interactions")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G13 ("learn from user behavior")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G14 ("update and adapt cautiously")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G16 ("convey the consequences of user actions")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G17 ("provide global controls")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [HAX G18 ("notify users about changes")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [PAIR's Feedback + Control chapter](https://pair.withgoogle.com/guidebook), and the working references of [ChatGPT Memory](https://openai.com/index/memory-and-new-controls-for-chatgpt/), [Claude's memory and Projects](https://www.anthropic.com/news/projects) <!-- needs-research: confirm Claude's current memory feature status and documentation URL; feature set changes --> , [Gemini personal context](https://gemini.google.com/) <!-- needs-research: confirm Gemini's current personalisation / memory controls URL --> , and [Replika](https://replika.com/) and companion-style apps where memory is the product.

This chapter coordinates with `ai-privacy-engineer-learning` on the engineering half of consent flows and data handling; the design surface is co-owned with that track.

## The three kinds of agent memory

Not all "memory" is the same. The design starts with naming three distinct surfaces, each with different user expectations and different regulatory weight:

- **Session context (the context window).** Everything the model has in its working context for the current turn — the recent messages, the current artefact, any tool results it has read. Visible on the current screen; forgotten (by default) when the session ends.
- **Short-term project memory.** Scoped-to-a-project / scoped-to-a-space memory: facts the agent has stored about a particular project, document, codebase, or conversation. Accessible when the user is in that project; not pulled into unrelated conversations. Anthropic's Projects memory and Claude's project knowledge are references.
- **Long-term personal memory.** Facts the agent has stored about the *user* — preferences, biographical details, stated goals — that apply across sessions and across projects. The most sensitive class and the one with the heaviest regulatory and trust weight.

The three live on different timescales, have different retention needs, and demand different surfaces. Collapsing them into one "memory" affordance is the recurring product-UX failure in this space — the user loses track of where a fact lives, and the agent loses track of what it is allowed to pull.

## The memory surface — "what the agent knows about you"

Every agent product that has long-term memory has converged on, or needs to converge on, a **memory surface**: a single screen where the user can see, in plain language, every fact the agent is storing about them. [ChatGPT's "Manage memories"](https://openai.com/index/memory-and-new-controls-for-chatgpt/) is the current consumer reference; the design has since been imitated widely.

The required shape:

- **A list of facts, each as a human-readable sentence.** Not a JSON blob, not a model-internal embedding. "You live in Toronto." "You are a founding designer at a Series-A startup." "You prefer the Oxford comma."
- **Each fact has provenance.** When was it captured, from which conversation, and (where possible) from which message. The user has to be able to trace a fact to its origin to decide if it is correct.
- **Each fact has an edit and a delete control.** One click to remove; one click to open an edit dialog. The surface is a CRUD surface, not a read-only view.
- **A clear "turn memory off" global.** Memory is a feature that the user has to be able to opt out of entirely, in one place, without digging. [HAX G17 ("provide global controls")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) directly applies.
- **A clear "delete all" affordance.** Separate from "turn memory off" (which stops new capture); this one clears the existing memory. Usually requires a secondary confirmation because it is destructive.
- **An export affordance.** The user has a right to their data; a memory export (JSON or CSV) is the direct implementation of [GDPR Article 15 right of access](https://gdpr-info.eu/art-15-gdpr/).

The anti-pattern is a memory surface that shows only *some* of the memory — an "important facts" summary that elides the full list. Users notice the discrepancy ("the agent referred to something that isn't in my memory list") and lose trust; regulators treat the elided data as undisclosed.

### How many facts is too many?

A memory surface with 500 facts becomes unusable. The product has to decide a cap, typical shapes:

- **Hard cap with eviction.** The system stores at most N facts; new facts evict the oldest or lowest-utility. The user can see the cap ("45 / 100 memories") and the eviction policy.
- **Hierarchical memory.** Short-list of "core" facts the agent uses often, plus an archive of older, less-used memories. Visually separate on the surface.
- **Topic-grouped memory.** Facts grouped by topic (work, preferences, biography, projects). Scales better than a flat list.

The cap is also a safety feature: it forces the agent to be selective, which in turn forces capture to be more deliberate.

## The capture surface — writing to memory with consent

Memory is written in two ways:

- **Explicit user command.** "Remember that I prefer the Oxford comma." The user said it; the agent captures it; the loop is short.
- **Agent-initiated inference.** The agent notices a pattern or a stated fact and decides to store it unprompted. "The user mentioned they are based in Toronto; I'll remember that."

The two are different trust events. Explicit captures are low-risk — the user's active intent. Inferential captures are higher-risk — the agent has decided *on your behalf* what is worth remembering, and getting it wrong (storing a joke as fact, storing a stated preference the user retracts two messages later, storing a sensitive detail the user wouldn't have agreed to save) is a surface failure.

The design patterns, in order of user-friendliness:

- **Inline confirmation chip.** Immediately after the agent captures a new memory, a small "Memory saved: 'You prefer Oxford commas'" chip appears in-chat with a dismiss / undo control. The user sees the capture happen and can veto. ChatGPT's "Memory updated" pattern is this shape.
- **Batched review.** The agent captures a few memories during a session and, at the end of the session or at a lull, surfaces them as a batch for the user to approve. More friction; appropriate for sensitive categories.
- **Pre-capture ask.** For sensitive categories (health, legal, financial, identity), the agent asks before storing. "Do you want me to remember this for future conversations?" Highest-friction; use sparingly.

Rules:

- **Every inferential capture is visible in-session.** No silent writes. Even a chip-in-the-corner is better than invisible capture.
- **Never capture something the user explicitly said is temporary.** "For this one task, pretend I'm a beginner" is not a memory. The agent has to recognise the context clause and *not* commit it.
- **Never capture sensitive categories by inference.** Health, political views, sexual orientation, religion, legal status — these are special categories under [GDPR Article 9](https://gdpr-info.eu/art-9-gdpr/) and should never be stored from inference alone. Explicit opt-in only.
- **Capture is a model decision; the surface has to make it correctable.** An agent that stored the wrong thing and cannot be corrected quickly will accumulate errors until the user mistrusts the whole system.

## Deletion and editing — the right to redact

The delete affordance is the single most important part of the memory surface. The design requirements, grounded in GDPR Articles 16 and 17:

- **Delete has to be as prominent as save.** If "save" is a one-click chip, "delete" is a one-click button. Buried deletion is dark pattern.
- **Delete has to be fast.** The deletion has to be reflected immediately in the UI (the fact disappears from the list) and committed to backend within reasonable time ([GDPR allows up to 30 days](https://gdpr-info.eu/art-12-gdpr/) <!-- needs-research: confirm GDPR Article 12 response-time clause for erasure requests --> for the response, but user expectation is immediate).
- **Delete has to be honest about reversibility.** If deletion is immediate and irreversible, say so. If it goes through a soft-delete queue for N days before hard delete, say that — and show the queue.
- **Edit is distinct from delete.** The user wants to correct a stored fact ("I moved to Berlin, not Toronto"), not just erase it. Edit is the lighter-weight operation; it should be the default for "this is wrong".
- **"Delete this and don't re-remember it" needs an affordance.** If the user deletes "you prefer Oxford commas" and the next sentence the agent writes to memory is "you prefer Oxford commas" again (because the pattern re-emerges), the deletion has failed. A "delete and suppress" flag is the right pattern for recurring inferences the user does not want captured.
- **Bulk delete / "forget this project" / "forget this conversation" scopes.** Not just one-memory-at-a-time; the user has to be able to delete a whole scope — a project, a topic, a date range.

### The right-to-erasure UI

For GDPR / CCPA-covered users (effectively, any consumer AI product shipping in Europe or California), the right-to-erasure surface deserves explicit design:

- **A "delete all my data" button, findable in under a minute.** Not buried in a nested settings page.
- **A clear scope statement.** What gets deleted — just memories? chat history? the account itself? The user has to know.
- **A confirmation step with a honest statement of consequence.** "This will remove all stored memories, chat history, and your account. Shared conversations will become anonymous. This cannot be undone."
- **A confirmation of completion.** A success message and, ideally, an email confirmation. Silent deletion is less-trusted than noisy deletion.
- **Retention window honesty.** Many AI products retain data in logs for a period after user deletion for abuse investigation or legal compliance. If so, say so explicitly ("Deleted data is retained in abuse-detection logs for 30 days before full erasure"). Burying this reads as evasion.

Coordinate with `ai-privacy-engineer-learning` for the engineering implementation and the legal-counsel-reviewed wording; this is one of the surfaces where legal review is not optional.

## Making the context boundary visible

An agent that remembers has three memory tiers (session, project, long-term), and on any given turn it will pull from some combination. From the user's perspective, the hardest thing to understand is *which memory is being used right now*.

Design patterns:

- **Context chips in the composer.** Before the user sends a message, show the active memory / project context as removable chips above the input. "Project: Q4 planning", "Memory: 12 facts about you", "Attached file: report.pdf". The user can click to see what's in each, and remove any for this turn.
- **"Used memory" annotations in replies.** When the agent referenced a specific memory ("I remember you prefer Oxford commas, so…"), that reference is a clickable chip to the memory surface. The user can see *which* memory was used and (if wrong) correct it inline.
- **"Memory off" banners.** When the user has turned memory off, a persistent banner marks that this session is not using memory and nothing from it will be stored. Removes ambiguity about whether memory is active.
- **"Temporary chat" or "ephemeral" mode.** A one-click mode where the session is explicitly not committed to memory and not retained after close. Chat's "Temporary chat" and Claude's analogous modes are references. The surface has to make the mode visually distinct (colour, iconography) so the user cannot forget they are in it.

### The context-window boundary

The context window — the finite span the model can hold in-session — is not the same as memory, and the surface should not lie about it. When a session grows long enough to exceed the context window, earlier messages drop out, and the agent may or may not have committed them to memory. Design has to be honest about this:

- **Surface the boundary.** In a long chat, mark where the agent started losing earlier context. A "the agent no longer has earlier messages in context; stored key facts in memory" line, not silent elision.
- **Offer a summarise-and-persist.** Before context is truncated, offer the user a "summarise and store" action so load-bearing context is retained.
- **Do not pretend the agent remembers something it just inferred.** If the agent says "as I recall from our earlier chat…" but is actually reconstructing from memory facts, the surface should mark the reconstruction. Fabricated recall is a trust-breaking failure.

## Memory in multi-user contexts — team and enterprise

Consumer memory is a one-user, one-agent relationship. Team and enterprise contexts add structure:

- **Per-user vs. shared memory.** A memory that "you prefer Oxford commas" is per-user. A memory that "the team's deploys happen on Tuesdays" is shared. These need different surfaces: the user sees their own and the shared; shared edits are admin-gated.
- **Admin visibility and controls.** Enterprise admins may need the ability to audit memories for compliance (not necessarily read them, but confirm their existence and categories), set retention limits, and purge on employee offboarding. Coordinate with `ai-privacy-engineer-learning` for the audit surface.
- **Role-sensitive capture.** An agent assisting a manager on a performance conversation should not commit the specifics to memory. An agent assisting an employee with their own development plan might. Context-sensitive capture rules are both a safety and a product differentiator.

## Companion-app / emotional-memory caveats

A class of AI products (Replika, Character.AI, and companion apps generally) use memory as a core product feature — "the agent remembers you, so it feels like a relationship". The design implications amplify:

- **The emotional weight of forgetting.** Deleting a memory in a companion app is categorically different from deleting a memory in a productivity tool. The surface has to acknowledge the emotional cost, not just the functional one. A "this will reset the agent's memory of you" confirmation is appropriate; a bland "Are you sure?" is tone-deaf.
- **Risk of user harm from inappropriate recall.** The agent recalling a sensitive detail from months ago in an unexpected context can be distressing. Consent to store does not mean consent to recall everywhere. The surface should let the user mark memories as "don't bring this up unprompted".
- **Age and vulnerability considerations.** Memory of under-13 users (in US COPPA jurisdiction) or users flagged as vulnerable has heightened legal and ethical weight. Defer to the deeper treatment in `ai-privacy-engineer-learning` and to qualified legal counsel.

These surfaces are design-adjacent to the frontier safety / ethics work that lives in `agentic-safety-engineer`; the Founding Designer stays shallow here but does not ignore the class.

## Accessibility implications

- **The memory list is a list, not a visual diagram.** Each memory is a list item with an accessible name, provenance, and action buttons (edit, delete).
- **Capture confirmation chips are polite live-region announcements.** The user does not need to be interrupted for each save; a polite notification is enough. The chip itself should be focusable on tab for keyboard users who want to interact.
- **The "turn memory off" and "delete all" surfaces must be keyboard-navigable and clearly labelled.** Critical destructive actions need the WAI-ARIA alertdialog pattern.
- **Screen-reader-usable provenance.** The "where did this come from" link should be announced with enough context for an audio user to decide whether to follow it.

## What NOT to carry at this chapter's altitude

- **Tool-level consent (OAuth scopes, tool-call authorisation).** Chapter 02.
- **Trace-level persistence and sharing.** Chapter 03.
- **Voice-specific memory affordances (how to show / correct memory by voice).** Chapter 05.
- **Deep privacy-engineering treatment, formal data-protection impact assessments, GDPR / CCPA / state-law legal detail.** Defer to `ai-privacy-engineer-learning` and qualified legal counsel.

## Summary

- **Three kinds of agent memory** — session context, project / short-term, long-term personal — need distinct surfaces and distinct retention.
- **The memory surface** is a CRUD list: human-readable facts with provenance, edit, delete, export, global off, delete-all.
- **Capture** is a consent event: inline confirmation for inferential writes, pre-capture ask for sensitive categories, no silent capture, no sensitive-category inference.
- **Deletion and editing** are as prominent as capture; the right-to-erasure UI is findable, honest about scope and reversibility, and acknowledges retention windows truthfully.
- **The context boundary** is visible — composer chips for active context, annotations on replies that cite memory, surfaced truncation when the window overflows, "temporary chat" modes that cannot be mistaken for the default.
- **Multi-user contexts** split per-user and shared memory, with admin visibility and offboarding.
- **Companion-app memory** has heightened emotional and vulnerability concerns; stay shallow and defer to safety and privacy peers.
- **Regulatory anchors:** GDPR Articles 15 (access), 16 (rectification), 17 (erasure); EU AI Act Article 50 for transparency-of-interaction; US state-law overlay. Coordinate with privacy engineering and legal counsel.
- **Accessibility:** memory list as list, capture chips as polite live regions, destructive actions as alertdialogs, screen-reader-usable provenance.

[Chapter 05](05-voice-agent-barge-in-and-turn-taking.md) picks up the voice-agent surface — the modality where none of the visual affordances above apply by default, and where new discipline (barge-in, turn-taking, latency tolerance, visual-when-headless companions) is required.
