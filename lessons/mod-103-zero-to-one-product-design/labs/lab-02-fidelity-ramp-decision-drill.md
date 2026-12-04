# lab-02: Fidelity-Ramp Decision Drill

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Walk the chapter-04 fidelity-ramp decision table against **eight concrete founding-stage conversations**, pick the right stopping rung for each, name the fidelity you would reject, and justify the choice in one sentence per scenario. Produce a short decision log that doubles as reference material next time a cofounder asks "can you just put a quick mockup together for X?" in the middle of a Tuesday standup.

The muscle this lab exercises is *not* drawing at any specific rung (exercise-03 walks the whole ramp). It is the *earlier* step: given a specific conversation, deciding which rung answers it with the least over-fidelity and the least under-fidelity.

## Prerequisites

- Read [chapter 04 — The Fidelity Ramp](../04-the-fidelity-ramp.md) in full.
- Skim [chapter 01](../01-scope-compression-and-galls-law.md) (for the one-page MVP shape), [chapter 05](../05-information-architecture-flow-and-state-coverage.md) (for the state-coverage artifact shape), and [chapter 06](../06-async-design-critique-without-peers.md) (for the weekly design-critique rhythm the ramp feeds into).
- A plaintext editor. The deliverable is a single Markdown file.

## What you will produce

One file: `fidelity-ramp-decision-log.md`, roughly one page, structured per the steps below. Suitable to paste into a Notion / Linear page as the first entry of a running "which rung for which conversation" log you can grow over the next month.

---

## Steps

### Step 1 — Scaffold the decision log (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-103-labs/lab-02 && cd ~/mod-103-labs/lab-02
touch fidelity-ramp-decision-log.md
```

Paste in the scaffold. The scenarios below are drawn from the module's running examples (AI legal-summary tool, AI meeting-notes agent, AI search-answer surface) plus a few generic founding-stage shapes:

```markdown
# Fidelity-ramp decision log

Chapter reference: `04-the-fidelity-ramp.md` (the five rungs + decision table).
Secondary references: chapter 01 (one-page MVP shape), chapter 05 (state coverage), chapter 06 (weekly critique).

## Scenario 1 — "Should we even test this bet this week?"
Context: Monday kickoff. CEO wants to decide whether this week's bet is the citation-affordance test or the export-affordance test on the summary surface. The surface itself is already shipped; the question is which affordance to re-work.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification (why this rung, not the neighbour):
- Timebox at this rung:

## Scenario 2 — "Can the engineer start building Monday?"
Context: Friday. Engineering has spare bandwidth from Monday for a new route — the "share summary" drawer. The design decision is already made (it's a drawer, not a modal). Engineering needs the artifact to build from.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 3 — "Does the brand feel trustworthy enough for the enterprise pilot?"
Context: The CEO is prepping a demo for a legal-ops buyer next week. She wants a feel-check on the summary surface — does the visual language read enterprise or does it read consumer?
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 4 — "What are the parts of this screen?"
Context: Monday afternoon. The product team has committed to a new "agent trace" surface — the user sees the AI's tool-call sequence on long operations. Nobody on the team has shipped a trace panel before. The question is the shape of the surface — a timeline, a list, a graph, something else.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 5 — "Will users actually understand the streaming cancel affordance?"
Context: The summary surface streams token-by-token for 10+ seconds. We want to know whether a prospective user, seeing it for the first time, intuits that the ✕ button in the composer cancels the generation mid-stream. Research wants one pre-ship session with one participant on Friday.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 6 — "Can you ship a hero screenshot for the Series A deck by Thursday?"
Context: The CEO needs one hero image of the summary surface for the pitch deck. The deck ships Thursday; the image goes in front of investors on Friday.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 7 — "The 'processing' screen on upload — how does it feel?"
Context: The upload flow on the legal-summary tool shows a processing screen for 20–40 seconds while the model reads the document. The static hi-fi of the screen looks fine; the team wants to decide whether the real sense-of-progress treatment (intermediate step labels, cancel affordance, elapsed-time counter) works in practice.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Scenario 8 — "A tweak to an existing surface — can you just update the Figma?"
Context: The summary view already ships at hi-fi. Engineering wants to move the primary button from the header to the footer on mobile. The hi-fi exists; the design change is a 10-pixel reposition. The CEO sees the Slack thread.
- Stopping rung:
- Rejected neighbour rung:
- One-sentence justification:
- Timebox at this rung:

## Cross-check summary
- Which scenarios called for **sketch** and why — list numbers + one-line reasons:
- Which scenarios called for **hi-fi** and why — list numbers + one-line reasons:
- Which scenarios called for **clickable prototype** and why — list numbers + one-line reasons:
- Which scenario was hardest to call, and what additional information would have made it easier:
- The single rung I most often over-reach for by default, and the cost of that habit:
```

**Expected output:** `fidelity-ramp-decision-log.md` scaffolded with eight scenarios and a cross-check section, all prompts empty.

### Step 2 — Fill scenarios 1–4 (20 min)

Work through scenarios 1–4 in order. For each, decide on:

- **Stopping rung** — sketch, wireframe, lo-fi mockup, hi-fi mockup, or clickable prototype. Pick one. "It depends" is a non-answer for this drill.
- **Rejected neighbour rung** — the adjacent rung you considered and rejected. Picking the rung is cheap; naming the rejected neighbour is where the understanding lives. If you chose sketch, the neighbour is wireframe; if you chose hi-fi, the neighbour is either lo-fi (under-reach) or clickable prototype (over-reach).
- **One-sentence justification** — why this rung, not the neighbour. The chapter's framing is "the right fidelity is the one that just barely answers the question the conversation is about to have." Your justification should be in that shape.
- **Timebox** — a realistic estimate of how long this rung should take you. Over-timeboxing a rung is the ramp failing; if you budget 2 hours for a sketch, you have drifted into wireframing without noticing.

Calibration anchors from chapter 04's decision table — use these to check your answers, but write your answers first:

- Scenario 1 is "which bet are we testing this week?" → **Sketch**. The conversation is about which bet; hi-fi would pull the debate into visual detail. 10–15 minutes.
- Scenario 2 is engineering handoff. → **Hi-fi mockup (Dev Mode)**. Lo-fi forces the engineer to guess component state and invites bugs; the chapter is explicit that "any surface going into production should pass through hi-fi before being built." The clickable prototype rung is not required for handoff when the hi-fi already exists.
- Scenario 3 is a brand / feel check. → **Lo-fi mockup**. Wireframe underfits the feel question; hi-fi over-commits to component states the question is not about. ~30 minutes if the colour palette already exists.
- Scenario 4 is a structurally novel surface the team has not shipped before. → **Walk the ramp sequentially starting from sketch**, because each rung forces a distinct decision (IA → component selection → brand → state coverage → interaction). The *stopping* rung for the first conversation is still sketch — 3–5 alternative layouts on paper, picking one — but the signal that triggers the sequential-walk discipline is that the surface is novel to this team.

Do not look at the anchors above until after you have filled scenarios 1–4 for yourself. Then compare. If you disagreed, write a one-sentence justification; disagreement with the anchor is fine as long as it is reasoned against chapter 04's decision table.

**Expected output:** Scenarios 1–4 filled in end to end; your justifications each name a rejected neighbour rung, not just the chosen one.

### Step 3 — Fill scenarios 5–8 (20 min)

Scenarios 5–8 are harder. Two of them specifically test the clickable-prototype rung (because AI-UX surfaces under-serve at static hi-fi), one tests the hi-fi-for-external-audience rung, and one tests the discipline of *not* walking the ramp because the surface is a known variant.

Calibration anchors — again, do not look until you have answered:

- Scenario 5 is a pre-ship usability session on an AI-specific interaction (streaming cancel). → **Clickable prototype**. The chapter is explicit that AI-specific behaviour (streaming, confidence, refusal) requires a working build or a Wizard-of-Oz simulation; a static hi-fi cannot stream or be cancelled. ~30–45 minutes if building in Figma prototype mode; faster with an AI prototyping tool from [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/) (v0, Lovable, Figma Make).
- Scenario 6 is an investor-deck hero screenshot. → **Hi-fi mockup**. Lo-fi is explicitly flagged as the wrong fidelity for external audiences in chapter 04's decision table; a clickable prototype is over-reach for a static deck image. ~60 minutes if the component library is already in place.
- Scenario 7 is a sense-of-progress loading pattern that depends on timing and motion. → **Clickable prototype**. Static hi-fi cannot evaluate the "feel" of intermediate step labels appearing over 20 seconds; the chapter notes specifically that "you cannot evaluate streaming motion in a static frame." ~30–45 minutes.
- Scenario 8 is a known variant of an already-shipped surface (button reposition). → **Hi-fi mockup, jumping the ramp**. Sketches / wireframes / lo-fi are over-process for a 10-pixel move on an existing hi-fi. The chapter: "variants skip the ramp; novelties walk it." ~5 minutes — much of the discipline here is not over-budgeting the artifact.

Scenarios 5 and 7 are the subtle ones. The chapter's note on AI prototyping tools (Figma Make / v0 / Lovable / Anthropic Artifacts) is what makes the clickable-prototype rung reachable at these timeboxes; if you budgeted 2+ hours for scenario 5, you are using the old Figma-prototype economics and under-using the AI-prototyping tools from [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/).

**Expected output:** Scenarios 5–8 filled in; every rejected-neighbour line names a specific adjacent rung and the reason it was rejected.

### Step 4 — Cross-check (10 min)

Fill the cross-check section at the bottom of the log:

- **Which scenarios called for sketch** — list scenario numbers and one-sentence reasons. Chapter 04's two sketch cases are early-idea exploration and structurally novel surface at the first conversation. If you have more than two sketch scenarios, you may be under-reaching; if zero, you may be over-reaching by default.
- **Which scenarios called for hi-fi** — list them. Chapter 04's hi-fi cases are engineering handoff, external-facing surfaces, and the state-coverage decision. Usability testing on AI-specific behaviour goes past hi-fi to clickable.
- **Which scenarios called for clickable prototype** — list them. The chapter's cases are usability testing, live customer demo, and anything that depends on interaction / motion / streaming to be evaluated.
- **Hardest call.** Honest answer. What additional information would have made the call unambiguous? Usually the answer is "knowing how novel the surface is to this team" or "knowing who the audience for the next conversation is" — and the lab's point is that these are the two questions to ask before reaching for the Figma tool.
- **One rung I over-reach for by default.** The chapter names "hi-fi by default" as anti-pattern 1 for designers trained in mid-stage orgs. If this is your default, the cost is the Monday kickoff debates that get pulled into pixel detail. Name the cost honestly.

**Expected output:** The cross-check section is a real self-audit of the eight calls, not a restatement of chapter 04.

### Step 5 — Checkpoint (10 min)

Re-read the whole log end-to-end. Verify:

- [ ] Every scenario names exactly one stopping rung. Not two, not "either".
- [ ] Every scenario names a rejected neighbour rung in the justification, not just the chosen one.
- [ ] Every scenario has a realistic timebox — one you would actually hold yourself to in a founding-stage week.
- [ ] At least one scenario stops at **sketch** and at least one stops at **clickable prototype** — if all eight landed on hi-fi, the drill is not working.
- [ ] The cross-check section names a real "hardest call" with a real "what-would-have-helped" answer.
- [ ] The whole log fits on one page (roughly 500–800 words). If it is longer, your justifications are too long, not your reasoning too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Pair cross-check.** Swap logs with a peer Founding Designer. The interesting finding is usually where you both chose different stopping rungs for the same scenario — that is where your fidelity instincts diverge. Discuss one scenario where you disagreed until you can describe what would settle it.
- **Add two scenarios from your current work.** The eight scenarios above are canonical; the ninth and tenth are yours. Running the drill on real conversations you have open this week is the point of the lab compounding into your practice.
- **Build the live decision page.** Lift the eight scenarios + your two into a real Notion or Linear doc called "fidelity-ramp decisions". Add a column: *what rung I actually stopped at*. Over the next month, fill it in. In six weeks, audit the delta between what the lab recommended and what you actually shipped — that delta is a muscle gap, and the lab's point is to close it.
- **Reverse the drill.** Pick one rung (say, lo-fi mockup) and list *every* conversation shape it is the right answer for. Then list every conversation shape it is the *wrong* answer for. The complement of the drill above; produces a usable per-rung cheat sheet.
- **Cross the drill with AI-prototyping tools.** For every scenario where you chose clickable prototype, note whether you would reach for Figma prototype mode or an AI-tool (v0 / Lovable / Figma Make / Anthropic Artifacts). The crossing is the prep for [`mod-108`](../../mod-108-prototyping-with-ai-and-code-handoff/).

## What this lab is not

- It is not exercise-03 (the full fidelity-ramp walk). Exercise-03 produces all five artifacts on a single surface and documents what each rung locks; this lab exercises the much earlier step of *picking* the rung — before any artifact has been drawn.
- It is not a procurement guide. The lab assumes Figma is the default tool for rungs 2–5 and that pen-and-paper is the sketch tool; if your team has different vendors (Framer for prototypes, Sketch / Affinity for mockups), substitute those in. The *rung choices* are what the drill is about, not the specific tool SKUs.
- It is not a one-time deliverable. The decision log is explicitly designed to grow — add scenarios as they arise in real weeks, and re-audit the earlier ones quarterly. The log also pairs with the Thursday-review ship-vs-polish log from [chapter 07](../07-ship-vs-polish-at-founding-stage.md) — the two together are the week's design-decision trail.
