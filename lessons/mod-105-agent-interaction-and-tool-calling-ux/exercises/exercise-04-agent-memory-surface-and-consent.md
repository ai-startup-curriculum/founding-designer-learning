# exercise-04: Agent Memory Surface and Consent

**Estimated effort:** 3 hours

## Objective

Produce the full memory-management surface for one agent product — a readable CRUD list with provenance, capture confirmation chips, a right-to-erasure flow, the context-boundary visibility (composer chips, used-memory annotations, temporary-chat mode) — mapped clause-by-clause to the relevant GDPR articles. The deliverable is a hi-fi mockup set *and* a one-page coordination memo for the peer `ai-privacy-engineer-learning` team.

## Prerequisites

- Read [chapter 04 — Agent Memory, Consent, and the Context Boundary](../04-agent-memory-and-consent.md).
- Scan the current implementations of long-term memory: [ChatGPT Memory](https://openai.com/index/memory-and-new-controls-for-chatgpt/), Claude memory / Projects knowledge (if available to you), [Gemini personal context](https://gemini.google.com/) <!-- needs-research: confirm current Gemini personalisation / memory controls --> , and (if sensitive-category memory applies to your product) [Replika](https://replika.com/) or a companion app.
- Read the relevant GDPR articles in summary form: [Art. 9 — Special categories](https://gdpr-info.eu/art-9-gdpr/), [Art. 15 — Right of access](https://gdpr-info.eu/art-15-gdpr/), [Art. 16 — Right to rectification](https://gdpr-info.eu/art-16-gdpr/), [Art. 17 — Right to erasure](https://gdpr-info.eu/art-17-gdpr/).
- EU AI Act [Article 50](https://artificialintelligenceact.eu/article/50/) for transparency-of-interaction.
- The [WAI-ARIA alertdialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/) for destructive-action confirmations.

## Problem statement

Pick an agent product and commit to its altitude ([chapter 06](../06-consumer-prosumer-devtool-depth-cap.md)). Memory looks different at each altitude; name yours before you design.

Suggested products:

- **Consumer-tier productivity assistant.** Memory is a lightweight "knows you" feature.
- **Consumer companion app.** Memory is the product (bear in mind the heightened emotional and vulnerability care from chapter 04).
- **Prosumer / professional writing assistant.** Memory includes project-scoped knowledge in addition to personal preferences.
- **Developer-tool agent.** Memory is both a per-user feature and a per-project / per-repo knowledge store the user operates on programmatically.

The deliverable is a set of mockups plus a coordination memo. Both are required.

## Requirements

### Part 1 — the memory inventory (~30 min)

Write a short inventory of **what memories your agent will store, grouped by category**. For each category:

- **Name.** "Core preferences" / "Biographical facts" / "Project context" / "Communication style" / "Recent conversation summaries", etc.
- **Capture source.** Explicit user command only, inferential, or both.
- **Sensitive-category flag.** Does any part of this category fall under GDPR Art. 9 (health, political, religious, sexual orientation, genetic, biometric)? If yes, the capture rule is explicit opt-in only; name that in the inventory.
- **Retention policy.** Forever / N days / per-project-lifetime / until-user-deletes.
- **Scope.** Per-user, per-project, or shared (team / organisation).

This is the schema the surface will render. Keep it under 8 categories; a memory product with 20 categories is unusable.

### Part 2 — the memory surface mockup (~70 min)

Produce 5 mockups of the memory surface:

- **State A — Empty state.** Before any memory has been captured. What does the surface say? Does it explain the feature? Is the off switch visible?
- **State B — Populated memory list.** 15–25 memories across your categories. Each memory is a sentence, has a visible provenance (timestamp, source conversation), and has edit / delete controls. Topic groups / tabs if your categories justify them.
- **State C — Edit a memory.** The user corrects a wrong fact. Show the inline edit UI and the result.
- **State D — Delete a memory.** The user removes a single memory. Confirmation or no? (justify your choice). The "don't re-capture this" flag — where does it live?
- **State E — Right-to-erasure.** The user wants to delete *all* memory. The alertdialog, the scope statement (memories only vs. including chat history vs. including the account), the retention-window honesty ("30-day abuse-detection retention"), the success confirmation.

Each mockup must show:

- Human-readable facts (no JSON).
- Provenance visible on each item.
- Edit and delete as prominent as save.
- At least one accessibility annotation.

### Part 3 — capture and context visibility (~40 min)

Produce 4 mockups of how capture and context look *outside* the dedicated memory surface:

- **F — Capture chip (inline).** Mid-conversation, the agent captures a new memory from the user's statement. The inline "Memory saved: 'You prefer Oxford commas'" chip with dismiss / undo.
- **G — Sensitive-category pre-capture ask.** The user mentioned a GDPR Art. 9 category. The agent asks before storing. The modal (or inline card) design, the explicit yes / no / "not for now" options.
- **H — Composer context chips.** Above the message input, chips for what memory / project context is active for this turn. One is dismissible for the turn.
- **I — Used-memory annotation in reply.** The agent cited a memory in its response ("I remember you prefer the Oxford comma, so…"). The reference is a clickable chip that opens the memory surface to the cited item.

### Part 4 — temporary-chat / memory-off mode (~20 min)

Produce 2 mockups:

- **J — Entering temporary-chat mode.** Clear activation, clear visual state (colour, icon, banner), one-click return to normal.
- **K — Mid-temporary-chat state.** The banner is persistent; no capture happens; a user on the surface for three minutes cannot forget they are in it.

### Part 5 — the GDPR coordination memo (~20 min)

Produce a 1-page memo addressed to the `ai-privacy-engineer-learning` counterpart. The memo:

- **Maps each memory category to the GDPR articles that apply** (Art. 9 special categories, Art. 13/14 information at capture, Art. 15 access, Art. 16 rectification, Art. 17 erasure, Art. 18 restriction).
- **Names the engineering invariants the design depends on** — e.g., "delete is synchronous; a memory removed from the UI must be removed from the backing store within N seconds; abuse-retention logs are redacted by the configured timeline."
- **Names the open questions** that need legal review — e.g., "if the user resides in the EU but the inference is based on a conversation held in English with a US-based admin, which jurisdiction's erasure obligation applies?"
- **Names what the design cannot fix** — e.g., "if the model's training data already contained the user's information, erasure of the memory does not remove it from the model."

## Starter guidance

- **The inventory is the lever.** A good inventory makes the surface design easy; a sloppy inventory produces a muddled surface. Spend 30 minutes on it even if it feels like non-design work.
- **Companion-app memory is a different discipline.** If you chose a companion app, add at least one mockup for the emotional-weight-aware deletion flow (chapter 04 named this).
- **Don't invent GDPR interpretations.** The exercise does not require legal expertise; it requires you to know *which clause* applies and route to legal counsel for *how*.
- **The memo is the realistic deliverable.** In a founding role, the memory UX is co-owned with privacy engineering. The memo is how the ownership gets formalised.
- **Children and vulnerable users are a separate case.** If your product has any under-13 scope (effectively any US consumer product; see [COPPA](https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa)), note it in the memo and defer the detail to legal counsel.

## Acceptance criteria

The deliverable is complete when:

- Part 1 is a memory inventory with ≤8 categories, each with capture source, Art. 9 flag, retention, and scope.
- Part 2 has 5 memory-surface mockups (A–E), each showing human-readable facts, provenance, edit, delete, and the right-to-erasure flow with honest retention-window language.
- Part 3 has 4 capture / context mockups (F–I) — inline chip, sensitive-category pre-capture ask, composer context chips, used-memory annotation.
- Part 4 has 2 temporary-chat mockups (J–K) — entering, mid-mode.
- Part 5 is a 1-page memo mapping categories to GDPR articles, naming engineering invariants, open legal questions, and the model-training caveat.
- Every destructive-action mockup carries an accessibility annotation (alertdialog, focus trap, keyboard-reachable).
- A reader on the privacy-engineering team can pick up the memo and produce an implementation ticket from it.

## Stretch goals

- **Design the enterprise / admin layer.** Per-tenant memory visibility, retention policy controls, offboarding-driven deletion, audit export. One or two mockups.
- **Produce a memory-export mockup (GDPR Art. 15).** The JSON / CSV shape the user receives, plus the confirmation screen before sending.
- **Red-team the delete flow.** What happens if the user deletes a memory, the agent re-infers the same fact within the same session, and re-captures? Design the "delete and suppress" flag and the user-facing explanation.
- **Prototype the surface in code.** A minimal React page where the memory list is editable, delete is immediate, and the state persists to localStorage (or a toy backend). Prototyping surfaces engineering invariants the mockup hides.
