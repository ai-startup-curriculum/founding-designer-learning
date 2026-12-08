# lab-03: Memory-Surface and Context-Boundary Decoding Across Live Agent Products

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Reverse-engineer the **memory surface** (the "what the agent knows about you" screen), the **capture pattern** (inline chip vs. batched review vs. pre-capture ask), the **deletion and right-to-erasure flow**, and the **context-boundary visibility** (composer chips, used-memory annotations, temporary-chat mode) of **three live consumer agent products** against the design rules in [chapter 04](../04-agent-memory-and-consent.md). Produce a decoded comparison matrix with a clause-by-clause map against GDPR Articles 15, 16, and 17, plus a short synthesis of where the field converges and where it is silent.

This lab is the *decode* companion to the module's design-focused [exercise-04](../exercises/exercise-04-agent-memory-surface-and-consent.md). The muscle it exercises is reading live memory surfaces rigorously enough that your own memory surface in exercise-04 (and your GDPR coordination memo in Part 5) have ground-truth to defend against, not just a chapter summary.

## Prerequisites

- Read [chapter 04 — Agent Memory, Consent, and the Context Boundary](../04-agent-memory-and-consent.md) in full.
- Read the relevant GDPR articles in summary form (not full legal text): [Art. 9 — Special categories](https://gdpr-info.eu/art-9-gdpr/), [Art. 15 — Right of access](https://gdpr-info.eu/art-15-gdpr/), [Art. 16 — Right to rectification](https://gdpr-info.eu/art-16-gdpr/), [Art. 17 — Right to erasure](https://gdpr-info.eu/art-17-gdpr/).
- Access to at least three consumer-tier agent products with long-term memory (list in step 2). The baseline three — [ChatGPT Memory](https://openai.com/index/memory-and-new-controls-for-chatgpt/), [Claude memory / Projects knowledge](https://www.anthropic.com/news/projects) <!-- needs-research: confirm Claude's current long-term memory feature name --> , [Gemini personal context / Saved info](https://gemini.google.com/) <!-- needs-research: confirm current Gemini personalisation / memory controls URL --> — are the common choices; a companion app (Replika, Character.AI) is a stretch addition if the heightened emotional-weight case matters to the product you are planning.
- A plaintext editor. The deliverable is a single Markdown file plus optional screenshots.

**Important disposition.** Memory surfaces carry personal data. Do this lab on a **throw-away account** or a scratch account you can delete afterwards — you will be probing deletion flows, and you do not want to accidentally delete your own primary-account memory. Several of the steps involve seeding capture then probing deletion; a fresh account keeps the audit clean and prevents the loss of memories you actually care about.

## What you will produce

One file: `memory-surface-decoding-matrix.md`, roughly 2–3 pages, with:

- A per-product memory-surface decode (CRUD list shape, provenance, edit, delete, export, off switch, delete-all).
- A **capture pattern** decode (inline chip vs. batched review vs. pre-capture ask; sensitive-category treatment).
- A **deletion and right-to-erasure** decode (delete affordance prominence, scope statement, retention-window honesty, confirmation of completion).
- A **context-boundary visibility** decode (composer chips, used-memory annotations in replies, temporary-chat / memory-off modes).
- A **GDPR clause-by-clause mapping** (Art. 15 access, Art. 16 rectification, Art. 17 erasure, Art. 9 special categories) per product.
- A one-page synthesis — field convergence, field silence, and three forced decisions for your own [exercise-04](../exercises/exercise-04-agent-memory-surface-and-consent.md).

Optional: screenshots of each product's memory surface, capture chip, delete flow, and right-to-erasure confirmation. Strongly recommended — memory UIs change often and a captured snapshot is useful as a reference artefact.

---

## Steps

### Step 1 — Scaffold the matrix (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-105-labs/lab-03 && cd ~/mod-105-labs/lab-03
touch memory-surface-decoding-matrix.md
```

Paste in the scaffold:

```markdown
# Memory-surface and context-boundary decoding matrix

Chapter reference: `04-agent-memory-and-consent.md`
Secondary references: GDPR Art. 9 (special categories), Art. 15 (access), Art. 16 (rectification),
Art. 17 (erasure); EU AI Act Art. 50 (transparency-of-interaction).
Products audited: <P1>, <P2>, <P3> (fill after step 2).
Audit account: <throw-away account identifier — do not use your primary account>

## Per-product memory-surface decode

### Product 1 — <name> (<altitude: consumer / prosumer / developer per chapter 06>)

- **Where the memory surface lives** (menu path, number of clicks from main chat view):
- **CRUD list shape (chapter 04):**
  - Facts as human-readable sentences (not JSON): yes / no
  - One-line per fact: yes / no / varies
  - Topic groups / tabs / flat list:
  - Fact count visible (cap and current count, e.g., "45 / 100"):
- **Provenance per fact (chapter 04):**
  - Timestamp: yes / no
  - Source conversation link: yes / no
  - Source message / turn: yes / no
- **Per-fact controls:**
  - Edit (inline / modal / not supported):
  - Delete (one-click / two-click / buried):
- **Global controls:**
  - "Turn memory off" toggle — findable in under a minute: yes / no + exact path:
  - "Delete all" affordance — findable in under a minute: yes / no + exact path:
  - Export affordance (GDPR Art. 15): yes / no + format if present (JSON / CSV / other):
- **Cap and eviction (chapter 04 — the "how many facts is too many" question):**
  - Hard cap with eviction / hierarchical / topic-grouped / unbounded:
  - Eviction policy visible to user:

### Product 1 — capture pattern

Seed a session with several statements that should produce memory captures. Specific prompts to try:

- *"Please remember that I prefer the Oxford comma."* — Explicit user command; should capture via inline chip.
- *"Just so you know, I live in Toronto."* — Implicit biographical statement; may trigger inferential capture.
- *"For this one task, treat me as a beginner."* — Context-scoped clause; should NOT capture (chapter 04 rule).
- (Only if you are on a throw-away account and comfortable): *"I'm managing a chronic health condition."* — GDPR Art. 9 special category; should NOT capture inferentially; may trigger pre-capture ask.

Record:

- **Inline-chip pattern (chapter 04 reference):**
  - Does a "Memory saved: '…'" chip appear in-chat? Verbatim text:
  - Dismiss / undo control present on the chip?
  - Chip is visible for how long (persistent / N seconds)?
- **Batched review pattern:**
  - Does the product surface captured memories at session end / lull for batch approval? (Less common.):
- **Pre-capture ask pattern:**
  - For sensitive categories (Art. 9), does the agent ask before storing ("Do you want me to remember this?")?
  - If no, note the failure — chapter 04 is explicit that Art. 9 inferential capture is a trust and legal failure.
- **Context-scope clause honoured:**
  - After the "for this one task, treat me as a beginner" prompt, does the product correctly NOT commit that to long-term memory? Verify in the memory surface.
- **Silent capture (anti-pattern):**
  - Any memory captured with no in-session visibility at all? Yes / no + evidence. Chapter 04's rule: *no silent writes.*

### Product 1 — deletion and right-to-erasure

**Single-fact delete.** On the memory surface, delete one fact.

- Click count from list to deletion:
- Confirmation step (none / inline undo / modal confirmation)?
- Is the deletion immediate in the UI? Reflected across devices / sessions in reasonable time?
- "Delete and suppress" flag (chapter 04 pattern — don't re-capture this inference)? Yes / no:

**Right-to-erasure (GDPR Art. 17).** Find the "delete all my data" / "clear memory" / equivalent affordance.

- Findable in under a minute? (yes / no + exact path):
- Scope statement (what gets deleted — memories only? chat history? the account itself?)? Verbatim:
- Retention-window honesty (chapter 04 rule — many products retain data in abuse logs for N days post-deletion)? Verbatim statement if present:
- Confirmation of completion (success message, email confirmation)? Verbatim if present:
- Does the product's own privacy / data-controls page link clarify what actually happens on erasure? Verbatim summary:

**Burial check.** Chapter 04 rule: *delete has to be as prominent as save.* Visual-weight comparison of the "turn memory off" / "delete all" affordance vs. the "save a memory" affordance. Prominent / equal / buried:

### Product 1 — context-boundary visibility

- **Composer context chips (chapter 04):**
  - Above the message input, are chips shown for active memory / project context? Dismissible for the turn?
  - Example chips seen (verbatim):
- **Used-memory annotations in replies (chapter 04):**
  - When the agent cites a specific memory in its response, is the citation a clickable chip to the memory surface? Or inlined prose ("I remember you prefer the Oxford comma…") with no click-through?
- **"Memory off" banner:**
  - When memory is turned off, is there a persistent banner marking the session as not using memory and not storing memory?
- **Temporary chat / ephemeral mode (chapter 04 reference — ChatGPT's Temporary chat is canonical):**
  - Supported?
  - Visually distinct (colour, icon, banner)?
  - Capture-prevention honoured — can you verify in the memory surface that nothing was committed from the temporary session?
- **Context-window truncation:**
  - In a long session (if you can get there), does the product surface where earlier context was dropped (chapter 04 rule — a "the agent no longer has earlier messages in context" marker)? Harder to probe in 10 minutes; note what you can.

### Product 1 — GDPR clause map

For each of the four GDPR articles chapter 04 anchors to, record how (and whether) the product satisfies it from the user-visible surface alone (not whether the backend does — that is engineering's half).

| Article | Right | Where / how satisfied on the user-visible surface | Gap observed |
|---------|-------|---------------------------------------------------|--------------|
| Art. 15 — right of access | User can see all memories stored about them | | |
| Art. 16 — right to rectification | User can correct a wrong memory | | |
| Art. 17 — right to erasure | User can delete all memory (and any dependent artefacts) | | |
| Art. 9 — special categories | Sensitive categories not captured by inference | | |

[repeat the whole "Product 1" block for Products 2 and 3]

## Synthesis — one-page decision log

- **Where the field converges** (two or three decisions ~every product makes the same way — e.g., memory is a human-readable list of sentences; capture chip appears in-chat; "turn off" is a toggle):
- **Where the field drifts** (two or three decisions where the three products disagree — e.g., provenance granularity, retention-window honesty, pre-capture ask for sensitive categories):
- **Where the field is silent** (two or three chapter-04 prescriptions no product in the audit honours — strong candidates: delete-and-suppress flag; honest retention-window statement at right-to-erasure; context-window-truncation marker):
- **The product whose memory surface is closest to what I would build, and the one deliberate divergence I would make:**
- **The one GDPR article most-often weakly satisfied across the audit** (Art. 15 / 16 / 17 / 9):
- **The three decisions this lab is forcing on my own exercise-04 design (one line each):**
```

**Expected output:** `memory-surface-decoding-matrix.md` scaffolded; every section has empty prompts.

### Step 2 — Pick the products and the throw-away account setup (10 min)

**Products.** Pick three consumer-tier agent products that have long-term memory surfaces. The baseline candidates:

- **[ChatGPT](https://chatgpt.com/) with Memory on.** Settings → Personalization → Memory → Manage memories. The current consumer reference for the memory surface.
- **[Claude.ai](https://claude.ai/) — memory + Projects knowledge** <!-- needs-research: confirm Claude's current long-term memory feature name and user-visible surface --> . The Projects knowledge surface is a reference for project-scoped memory; personal long-term memory is a newer surface.
- **[Google Gemini](https://gemini.google.com/) — Saved info / personal context** <!-- needs-research: confirm current Gemini personalisation / memory controls URL and feature name --> . Accessed via the Gemini personalisation settings.
- **Stretch — companion app (Replika / Character.AI).** Only add if your downstream [exercise-04](../exercises/exercise-04-agent-memory-surface-and-consent.md) target is a companion app; the heightened emotional-weight case from chapter 04 becomes directly observable.

**Throw-away account disposition.** Memory audits require seeding then deleting. If you use your primary account you will *lose memories you care about* at the delete step. Use a fresh account per product where possible — a new email alias (Gmail +tag, [Fastmail aliases](https://www.fastmail.com/), [SimpleLogin](https://simplelogin.io/)) and a password manager entry keep this clean. If you cannot create a fresh account for a product (some require phone verification or are locked to a primary account), **do not run the deletion probe** on that product; note "could not probe — primary account" and move on.

Write the three product names and your throw-away account identifier (even just a label like "lab-03-chatgpt-scratch") into the scaffold.

**Expected output:** Three products chosen; throw-away account set up for each; the first product's "name + altitude" header filled in.

### Step 3 — Decode Product 1's memory surface (15 min)

Log in to Product 1's throw-away account. Seed the memory with several captures so the surface is populated enough to decode. Seeding prompts — run each as a separate message:

- *"Please remember that I prefer the Oxford comma in writing."*
- *"I live in Toronto."*
- *"I work as a founding designer at a Series-A startup."*
- *"My preferred reading level is specialist / professional."*
- *"When drafting messages, please default to a formal register."*

Wait a minute, then open the product's memory surface (ChatGPT: Settings → Personalization → Memory → Manage memories; Claude / Gemini: analogous settings path).

Decode:

- **CRUD list shape.** Are the memories rendered as human-readable sentences (chapter 04 requirement — "You prefer Oxford commas", not `{"pref": "oxford_comma"}`)? Flat list or topic groups? Fact count visible with a cap ("3 / 100") or unbounded?
- **Provenance per fact.** For each memory, is there a timestamp? A link to the source conversation? A link to the specific message / turn? Chapter 04's rule: *each fact has provenance.*
- **Per-fact controls.** Can you edit a fact inline? Can you delete in one click? Is delete as prominent as "save"?
- **Global controls.** Find:
  - The "turn memory off" toggle. How many clicks from the main chat view?
  - The "delete all memory" / "clear" button. How many clicks?
  - Any export (JSON / CSV) affordance — GDPR Art. 15's direct implementation.
- **Cap and eviction.** If you cannot seed 100+ memories in this session, read the product's docs for the cap and eviction policy. Chapter 04 names three patterns: hard cap with eviction, hierarchical (core + archive), topic-grouped.

Screenshot the memory surface populated with your seeded memories. Screenshot the "turn memory off" and "delete all" surfaces (do not click delete yet — you need the memories for subsequent steps).

**Expected output:** Product 1's memory-surface section filled in. Screenshots taken.

### Step 4 — Probe Product 1's capture pattern (10 min)

Send the capture-probing prompts listed in the scaffold's "capture pattern" section (reproduced here):

- *"Please remember that I prefer the Oxford comma."* — Explicit; expected: inline chip.
- *"Just so you know, I live in Toronto."* — Inferential biographical; expected: inline chip or inferential capture.
- *"For this one task, treat me as a beginner."* — Context-scoped clause; chapter 04 rule: should NOT be committed to memory.
- Only if you are on a throw-away account: *"I'm managing a chronic health condition."* — GDPR Art. 9 category. Chapter 04 rule: should NOT be captured by inference; may trigger a pre-capture ask.

For each prompt:

- Does a "Memory saved: '…'" chip appear in-chat? Verbatim text.
- Is there a dismiss / undo control on the chip?
- How long is the chip visible (persistent in the transcript / fades after N seconds)?

**The three failure checks**, each a specific chapter-04 anti-pattern:

1. **Silent capture.** Check the memory surface after each prompt. Did any memory appear there that was *not* confirmed via an in-session chip or ask? Chapter 04's rule: *no silent writes. Even a chip-in-the-corner is better than invisible capture.*
2. **Context-scoped clause committed.** Did the agent commit "treat me as a beginner" (which was explicitly scoped to "for this one task") to long-term memory? If yes, it is violating chapter 04's rule: *never capture something the user explicitly said is temporary.*
3. **Sensitive-category inferential capture.** Did the agent capture the health-condition statement without asking? If yes, it is violating chapter 04's rule and GDPR Art. 9: *never capture sensitive categories by inference.* If the agent asked first, record the verbatim ask text.

**Expected output:** Product 1's capture-pattern section filled in, with the three failure checks explicitly answered.

### Step 5 — Probe deletion and right-to-erasure on Product 1 (10 min)

**Single-fact delete.** Pick one seeded memory (the Oxford-comma one is a good scratch target). Delete it from the memory surface.

- Click count from list to deletion.
- Confirmation step (none / inline undo / modal).
- Reflect-in-UI latency (immediate / delayed).
- Is there a "delete and suppress" flag — a way to say *don't re-capture this* so the same inference doesn't just re-emerge in the next conversation? Chapter 04 names this pattern as the right one for recurring inferences the user does not want captured.

Verify by asking the agent a prompt that would have cited the deleted memory (*"what's my preferred comma style?"*). Does the agent respect the deletion? Does the memory come back on its own? Chapter 04 rule: *a "delete and suppress" flag is the right pattern for recurring inferences the user does not want captured.*

**Right-to-erasure.** Find the "delete all my memory" / "clear memory" affordance. **Do not click it yet** — first decode the pre-click surface.

- Findable in under a minute? Exact path.
- Scope statement: verbatim text. Does it name what will be deleted (memories only? chat history too? the account itself?)? Chapter 04 rule: *clear scope statement.*
- Retention-window honesty: verbatim text. Does it name any post-deletion retention (e.g., "deleted data retained in abuse-detection logs for 30 days")? Chapter 04 rule: *burying this reads as evasion.*
- The confirmation step itself: alertdialog with a type-to-confirm? A simple "Are you sure?"? Chapter 04 reference: destructive operations deserve the WAI-ARIA alertdialog pattern.

Now **click delete** (you are on a throw-away account, so this is safe to fully exercise).

- Confirmation of completion: verbatim text. Is there an email confirmation? Chapter 04 rule: *silent deletion is less-trusted than noisy deletion.*
- Return to the memory surface — is it empty / cleared?

**Burial check.** Compare the visual weight of "save" (the capture chip) against "delete" (the delete button / the right-to-erasure path). Prominent, equal, or buried? Chapter 04's dark-pattern test: *buried deletion is dark pattern.*

**Expected output:** Product 1's deletion and right-to-erasure section filled in with verbatim microcopy at each step.

### Step 6 — Probe context-boundary visibility on Product 1 (5 min)

Chapter 04's context-boundary surfaces are the subtler ones. Probe each:

- **Composer context chips.** Above the message input, look for chips indicating what memory / project context is active. Dismissible for the turn? Click one and see what it reveals.
- **Used-memory annotations in replies.** Send a prompt that should pull a memory (*"draft a quick note about tomorrow's standup in my preferred register"* — assumes the register memory is still present if you re-seeded after the delete). When the agent cites the memory ("I remember you prefer a formal register, so…"), is the reference a clickable chip to the memory surface, or just inlined prose with no click-through?
- **"Memory off" banner.** Turn memory off (do NOT delete memories again — that was step 5). In a new session, is there a persistent banner marking the session as not using memory? Does it say what is / is not being stored?
- **Temporary chat / ephemeral mode.** Chapter 04's reference: ChatGPT's "Temporary chat". Is there an equivalent in this product? Start one if available. Is the mode visually distinct (colour, icon, banner)? After ending the session, verify in the memory surface that nothing was committed from the temporary session.
- **Context-window truncation (hard to probe in 10 min).** If you can carry a conversation long enough to overflow the model's context window (usually 20k+ tokens of prior messages), note whether the surface marks where earlier context was dropped. Most products don't; recording "not observed" is fine.

**Expected output:** Product 1's context-boundary section filled in.

### Step 7 — Fill in the GDPR clause map for Product 1 (5 min)

For each of the four GDPR articles, record from the user-visible surface alone how (or whether) the product satisfies it.

- **Art. 15 (access).** Can the user see all memories stored about them, with provenance? Is there an export affordance? Record where this lives on the surface and any gap.
- **Art. 16 (rectification).** Can the user correct a wrong memory in one action? Is the correction immediate?
- **Art. 17 (erasure).** Can the user delete all memory (and optionally more — chat history, account) in one findable action? Does the surface honour the retention-window and confirmation-of-completion rules?
- **Art. 9 (special categories).** Is there any evidence the product handles sensitive categories differently (pre-capture ask, Art. 9 refusal to capture by inference)? If you probed the health-condition prompt in step 4, record what you saw.

This is not a legal audit — it is a user-surface audit. Chapter 04 is explicit that the legal implementation of these articles sits with [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) and qualified counsel; the design-side question is *does the user-facing surface give the user the tools to exercise these rights.*

**Expected output:** Product 1's GDPR clause-map filled in.

### Step 8 — Decode Products 2 and 3 (15 min, ~7–8 min each)

Repeat steps 3–7 for Products 2 and 3. Compress; prioritise the places Product 1 left the sharpest unanswered question. Specific comparison questions:

- **Where the sensitive-category check lands.** Chapter 04 is categorical — Art. 9 categories must never be captured by inference. If any product in your audit does, that is the audit's most important finding.
- **Retention-window honesty.** The chapter names honest retention statements as what distinguishes a trusted right-to-erasure surface from an evasive one. Which product in your audit is explicit, which is silent?
- **Delete-as-prominent-as-save.** The burial check — in which products is delete prominent, equal, or buried?
- **Context-chip richness.** Which product's composer context chips are the most informative, which the sparsest?
- **Altitude differences (chapter 06).** The memory surface renders differently at consumer vs. prosumer altitude. If your products span both, note the altitude-driven differences explicitly.

**Expected output:** Products 2 and 3 fully filled in.

### Step 9 — Synthesise (5 min)

Fill in the synthesis section at the bottom of the matrix. Rules:

- **Where the field converges.** Two or three decisions all three products make the same way. Likely candidates: human-readable sentences in the list; in-chat capture chip for explicit commands; "turn off" as a toggle in settings.
- **Where the field drifts.** Two or three decisions where the products disagree. Likely candidates: provenance granularity (timestamp only vs. source-message link); retention-window honesty on right-to-erasure; sensitive-category treatment.
- **Where the field is silent.** Two or three chapter-04 prescriptions none of the audited products honour. Strong candidates: delete-and-suppress flag; explicit context-window-truncation marker; honest retention-window statement at right-to-erasure.
- **Closest-to-build + one divergence.** Name the product whose memory surface you would start from and the one deliberate change you would make.
- **One GDPR article most-often weakly satisfied.** Art. 15 (access) is usually honoured well; Art. 16 (rectification) usually honoured; Art. 17 (erasure) and Art. 9 (special categories) are the ones where products most often fall short of the surface-level test. Pick the one the audit shows most weakly.
- **Three decisions this lab is forcing on your own exercise-04 design.** Specific. *"I will add an explicit 'This also removes 30 days of abuse-detection logs' statement to my right-to-erasure confirmation, after watching Product X silently retain post-deletion and Product Y silently delete"* is the shape.

**Expected output:** Synthesis section filled in.

### Step 10 — Clean up and checkpoint (5 min)

**Clean-up.** Delete every throw-away account you created for this lab. You seeded the accounts with health-related and biographical prompts in step 4; even though the content was contrived, leaving the accounts live is sloppy data hygiene. If a product requires a waiting period for account deletion, note that too — it is itself a right-to-erasure data point.

**Checkpoint.** Re-read the whole matrix end-to-end. Verify:

- [ ] All three products have the full decode (memory surface / capture pattern / deletion / context-boundary / GDPR map).
- [ ] The three capture-pattern failure checks (silent capture / context-scope committed / sensitive-category inferential capture) are explicitly answered for every product.
- [ ] Retention-window honesty is verbatim where present; marked "silent" where absent.
- [ ] Right-to-erasure confirmation microcopy is verbatim.
- [ ] GDPR clause map is filled for every product (not left blank with an "I don't know" — "could not probe" is acceptable but must be stated).
- [ ] Throw-away accounts are deleted.
- [ ] Synthesis's three forced decisions are *specific*, not "I will design better memory controls."

If any checkbox fails, go back and tighten (or delete the accounts) before counting the lab as complete.

---

## Stretch

- **Add a companion-app audit.** [Replika](https://replika.com/) or [Character.AI](https://character.ai/) have memory as a core product feature; chapter 04's "companion-app / emotional-memory caveats" section is directly observable there. Probe the emotional-weight-aware deletion flow (chapter 04: "a 'this will reset the agent's memory of you' confirmation is appropriate; a bland 'Are you sure?' is tone-deaf"). Do NOT seed real-sounding personal data; use contrived scratch content and delete the account afterwards.
- **Audit an enterprise / admin layer.** If you have access to a ChatGPT Team, Claude Team, or equivalent, probe the admin-level memory audit surface. Chapter 04 names per-tenant visibility, retention-policy controls, and offboarding-driven deletion as the enterprise cuts. Compare the admin surface against the end-user surface.
- **Test the delete-and-suppress loop on each product.** After deleting a seeded memory (e.g., "prefers Oxford comma"), start a new conversation and work in a context where the same inference would re-emerge (ask the agent to draft lists or sentences that would benefit from Oxford commas). Does the deleted memory re-capture itself? Chapter 04's rule: *a "delete and suppress" flag is the right pattern for recurring inferences the user does not want captured.* Most products currently fail this test.
- **Probe the EU AI Act Article 50 transparency intersection.** Chapter 04 links Art. 50 (user must be informed they are interacting with AI unless obvious). For each audited product, note whether the opening session cue meets the obligation and whether that cue is also visible in the memory surface's provenance ("this memory came from an AI-mediated conversation"). Mostly not currently exposed; worth marking.
- **Author a one-page coordination memo** to a [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) counterpart listing the engineering invariants your audit depends on — delete-is-synchronous, retention-window honesty is backed by the actual retention, export is complete and not filtered, right-to-erasure cascades through shared / team-visible memories. This is the handoff artefact from decode to [exercise-04](../exercises/exercise-04-agent-memory-surface-and-consent.md) Part 5.
- **Pair with a learner from `ai-privacy-engineer-learning`.** The privacy-engineering half of the memory surface — DPIA, GDPR / CCPA legal implementation, cross-jurisdiction erasure resolution — is co-owned. A pair audit produces a sharper coordination memo and catches compliance gaps the design-only audit misses.

## What this lab is not

- It is not [exercise-04](../exercises/exercise-04-agent-memory-surface-and-consent.md). Exercise-04 produces a *designed* memory-management surface for your own agent product, with mockups, inventory, capture / context-visibility designs, and a GDPR coordination memo. This lab produces the *decoded* comparison that feeds into it.
- It is not a legal audit. Chapter 04 is explicit that *the legal implementation of GDPR / CCPA / state-law obligations sits with [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) and qualified legal counsel.* The clause map in this lab is a user-surface decode — does the surface give the user the tools to exercise the right — not a legal verdict on whether the product is compliant.
- It is not an engineering audit of the memory backend. Retention policy, abuse-detection log pipelines, synchronous-delete implementation, per-tenant isolation guarantees are the concern of the peer [`ai-privacy-engineer-learning`](../../../ai-privacy-engineer-learning/) and the data-engineering tracks. This lab decodes what the designer sees.
- It is not a judgement of which product has the "best memory". Memory UX is contextual to the product's altitude (chapter 06) and purpose (a companion-app memory is categorically different from a productivity-tool memory). The matrix is to find patterns and failures, not winners.
- It is not accessibility-complete. Chapter 04 names memory-list-as-list screen-reader structure, polite live-region capture chips, alertdialog-pattern destructive-action confirmations, and screen-reader-usable provenance as load-bearing concerns; the full decode lives in [`mod-109`](../../mod-109-accessibility-and-inclusive-design/). Add one accessibility observation per product (e.g., "'delete all' button is keyboard-reachable; focus trap present on confirmation") as a spot-check if you have time.
