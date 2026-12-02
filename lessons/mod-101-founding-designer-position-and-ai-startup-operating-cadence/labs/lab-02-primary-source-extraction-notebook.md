# lab-02: Primary-Source Extraction Notebook for the Five Forces

**Estimated duration:** 90–120 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Read the primary references chapter 02 points at — Paul Graham's essays, the Linear Method, a First Round Review piece, and one Stripe Press title — against a structured extraction prompt per source, and produce a single notebook that captures *what each source actually says* for a Founding Designer. The output is a reusable reference you can quote back in conversations with a CEO or peer about operating cadence.

Chapter 02 does the compression; this lab does the raw reading. Exercise 02 then applies the result to a specific company. The three artifacts (chapter, notebook, exercise map) are different jobs on the same material.

## Prerequisites

- Read chapter 02 — [Reading the AI-Startup Operating Cadence](../02-ai-startup-operating-cadence.md) once in full.
- 90 minutes of uninterrupted reading time. Treat this lab as a maker block (chapter 02's own vocabulary).
- Access to the web, or a local copy of each source. The reading list is in the next section — all are free / linkable.
- A plaintext editor. The entire deliverable is a single Markdown file.

## The reading list

Four primary texts, two shorter supporting ones. Total raw reading time: roughly 60 minutes.

Required:

1. Paul Graham, [Maker's Schedule, Manager's Schedule](https://paulgraham.com/makersschedule.html) — ~5 min.
2. Paul Graham, [Do Things That Don't Scale](https://paulgraham.com/ds.html) — ~15 min.
3. Paul Graham, [Founder Mode](https://paulgraham.com/foundermode.html) — ~10 min.
4. [The Linear Method](https://linear.app/method) — ~15 min end to end.

Plus one of:

5a. Shishir Mehrotra, [Rituals for Hypergrowth](https://review.firstround.com/the-rituals-every-leader-needs-to-adopt-for-hypergrowth-from-coda-ceo-shishir-mehrotra/) on First Round Review — ~15 min.
5b. Any Julie Zhuo piece on First Round Review from the [design-leadership archive](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/) — ~10 min.

Plus optional (skim):

6. The introduction (or any one chapter) of Nadia Eghbal's [Working in Public](https://press.stripe.com/working-in-public) — ~10 min of skim.

<!-- needs-research: confirm the specific First Round Review Julie Zhuo piece most load-bearing for Founding Designer critique practice. The archive link is correct; the specific sub-piece is not pinned in chapter 02. -->

## What you will produce

One file: `cadence-extraction-notebook.md`, structured per the steps below. Roughly 2 pages. Suitable to keep open as a reference tab during an operating-contract or cadence conversation.

---

## Steps

### Step 1 — Scaffold the notebook (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-101-labs/lab-02 && cd ~/mod-101-labs/lab-02
touch cadence-extraction-notebook.md
```

Paste in the scaffold:

```markdown
# Cadence extraction notebook

Primary-source extractions for the five forces of founding-stage cadence.
Chapter reference: `02-ai-startup-operating-cadence.md`.

## Source 1 — Paul Graham, Maker's Schedule, Manager's Schedule
- Core claim (one sentence):
- Specific Founding-Designer implication (one sentence):
- One quote to keep:
- Which of the five forces this maps to:

## Source 2 — Paul Graham, Do Things That Don't Scale
- Core claim:
- Specific Founding-Designer implication:
- One quote to keep:
- Which force:

## Source 3 — Paul Graham, Founder Mode
- Core claim:
- Specific Founding-Designer implication:
- One quote to keep:
- Which force:

## Source 4 — The Linear Method
- Core claim:
- Specific Founding-Designer implication:
- Three operating rules I will adopt:
  1.
  2.
  3.

## Source 5 — First Round Review piece
- Title / author:
- Core claim:
- Specific Founding-Designer implication:
- Which force:

## Source 6 (optional) — Stripe Press skim
- Title:
- Specific Founding-Designer implication for writing-forward operations:

## Synthesis
- The five forces, restated in my own words:
  1. Pre-PMF search:
  2. Direct customer contact:
  3. Weekly release:
  4. Founder-Mode interruptions:
  5. Writing-forward operations:
- The one habit I am changing in my week as a result of these readings:
- Three questions these sources did *not* answer:
```

**Expected output:** `cadence-extraction-notebook.md` scaffolded; every section has empty prompts.

### Step 2 — Read and extract Paul Graham (30 min)

Read all three Paul Graham essays back-to-back, in the order above. Fill in sections 1–3 of the notebook *as you read*, one essay at a time. Do not try to synthesise across essays yet.

Rules for the extraction:

- **Core claim** is one sentence, not a paragraph. If you cannot compress, re-read.
- **Founding-Designer implication** must be specific to the role in this track. "Protect maker time" is too generic. "Protect at least two half-day maker blocks per week, both on Tuesday and Wednesday, because Monday is kickoff and Thursday is review" is specific.
- **Quote** must be a real quote, not a paraphrase. Keep it under 30 words.
- **Which force** must be one of the five from chapter 02. If an essay maps to multiple, pick the dominant one and note the secondary in a sub-bullet.

Calibration anchors from chapter 02 you can check your extractions against:

- *Maker's Schedule* → force 3 (weekly release) + force 4 (Founder-Mode interruptions) — a maker-schedule week is what Founder-Mode interruptions threaten.
- *Do Things That Don't Scale* → force 2 (direct customer contact) + force 1 (pre-PMF search behaviour).
- *Founder Mode* → force 4 (Founder-Mode interruptions), directly.

Your extractions can disagree with the anchors; if they do, write a one-sentence justification.

**Expected output:** Sections 1–3 of the notebook filled in, each under ~80 words.

### Step 3 — Read and extract the Linear Method (20 min)

Read [The Linear Method](https://linear.app/method) end-to-end. It is short but packed; do not skim.

Fill in section 4. The "three operating rules I will adopt" prompt is the load-bearing one. Chapter 02 names three specific ones (*Build for the fast, not the average*, *Momentum over process*, *One concept per cycle*); use those as the starting point, but swap in a different rule if a different one landed harder on your read. Write each rule as a verb phrase you could paste into your own operating contract.

**Expected output:** Section 4 filled in, with three concrete rules not three abstract values.

### Step 4 — Read and extract one First Round Review piece (20 min)

Pick either 5a (Mehrotra on rituals) or 5b (any Julie Zhuo piece from the design-leadership archive) based on what you already read for chapter 02. If you have not read either, Mehrotra is the better choice for this lab — rituals vocabulary ties most directly to the five forces.

Fill in section 5. The "which force" prompt is strongest here on force 3 (weekly release) for Mehrotra or force 4+critique for Zhuo. Say which, and in one sentence, why.

**Expected output:** Section 5 filled in with the piece's title, author, and a chapter-02-grounded force mapping.

### Step 5 — Optional Stripe Press skim (10 min, skip if time-bound)

Skim the first 15–20 pages (or one chapter) of [Working in Public](https://press.stripe.com/working-in-public). The question is narrow: *what does this book say about the maintainer load of being the single person who owns a public artifact over time?* That is the shape of a Founding Designer's public surfaces.

Fill in section 6 with one sentence on how this applies to force 5 (writing-forward operations).

**Expected output:** Section 6 filled in, or explicitly marked `skipped — will return` if you ran out of time.

### Step 6 — Synthesise the five forces (15 min)

Return to the top of the notebook and complete the synthesis section:

- **Restate the five forces in your own words.** Do not look at chapter 02. If you cannot restate a force without looking it up, you did not internalise it; go back to the chapter and re-read that section.
- **The one habit you are changing.** Be specific. Not "protect maker time" — "move the Thursday 4pm standup to Wednesday afternoon so Thursday is fully available for async critique."
- **Three questions these sources did not answer.** Each should be a real open question — e.g., "How does this cadence change when the founding team is distributed across three time zones?" These become seeds for chapter 02's own re-read or for a conversation with a peer.

**Expected output:** Synthesis section filled in with five own-words restatements, one specific habit change, and three real open questions.

### Step 7 — Checkpoint (10 min)

Re-read the whole notebook end-to-end. Verify:

- [ ] Every "Core claim" is one sentence.
- [ ] Every "Founding-Designer implication" is specific enough to be actionable this week.
- [ ] Every quote is real (you can locate it in the source without searching twice).
- [ ] Every force (1–5) is mentioned by at least one source.
- [ ] The synthesis section's five-forces restatement does not use any phrase longer than five consecutive words from chapter 02 — if it does, you copied instead of internalising.
- [ ] The notebook is roughly 2 pages. If it is longer, your extractions are too long, not your reading too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Second-pass re-read in 30 days.** Schedule a 30-minute slot one month out to re-read the notebook, and update any entry that no longer rings true. The five forces are supposed to be *observable in your own week*; if a month of real operating experience falsifies an extraction, the notebook has done its job.
- **Pair-read with a peer.** Swap notebooks with a peer Founding Designer who has read the same sources. The interesting finding is where you both extract different core claims from the same essay — that is where your operating theories diverge.
- **Trace back to chapter 02.** For each force in your synthesis, note which source most contributed to your restatement. If one source dominates four of the five restatements, your reading was unbalanced; return to the under-weighted sources.

## What this lab is not

- It is not a book review. The point is specifically *extraction for a Founding Designer's own operating cadence*, not a general summary.
- It is not exercise 02. Exercise 02 maps the five forces onto a specific target company. This lab builds your reference material from primary sources *before* you do that mapping.
- It is not a one-time deliverable. The notebook is explicitly designed to be re-opened in 30 and 90 days.
