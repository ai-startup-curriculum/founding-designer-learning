# lab-01: Primary-Source Extraction Notebook for the Discovery Canon

**Estimated duration:** 90–120 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Read the primary references the six chapters point at — Torres on continuous discovery, Christensen / Klement on Jobs-to-be-Done, Nielsen on five-user usability, Ulwick on outcome mapping, Fitzpatrick on honest interviewing, and one Cagan piece on bets and kills — against a structured extraction prompt per source, and produce a single notebook that captures *what each source actually says* for a Founding Designer. The output is a reusable reference you can quote back when a cofounder pushes on why your research cadence is shaped the way it is.

The chapters compress; this lab does the raw reading. The five module exercises then apply the results to real artifacts (OST, interview, test, instrumentation, briefs).

## Prerequisites

- Read the six chapters of mod-102 once in full. You do not need to have run any exercise first.
- 90 minutes of uninterrupted reading time. Treat this lab as a maker block.
- Web access, or local copies of each source. The reading list is in the next section; all are free or linkable.
- A plaintext editor. The entire deliverable is a single Markdown file.

## The reading list

Six primary texts. Total raw reading time: roughly 70 minutes.

Required:

1. Teresa Torres, overview and one post of your choice from the [Product Talk blog](https://www.producttalk.org/blog/) — ~15 min. Book-level reference: [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/).
2. Clayton Christensen or Alan Klement — one chapter / essay on JTBD. Starting points: [Christensen Institute on JTBD](https://www.christenseninstitute.org/books/competing-against-luck/) or Klement's [*When Coffee and Kale Compete*](https://www.whencoffeeandkalecompete.com/) — ~15 min.
3. Jakob Nielsen, [*Why You Only Need to Test with 5 Users*](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) + [*Severity Ratings for Usability Problems*](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/) — ~10 min combined.
4. Tony Ulwick, overview of Outcome-Driven Innovation at [Strategyn](https://strategyn.com/outcome-driven-innovation-process/) — ~10 min.
5. Rob Fitzpatrick, [*The Mom Test*](https://www.momtestbook.com/) summary (or the first two chapters if you have the book) — ~10 min.
6. Marty Cagan, one SVPG article on product bets or on kill criteria from [svpg.com/articles](https://www.svpg.com/articles/) — ~10 min.

Optional (skim):

7. Microsoft [HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) principles page, for an AI-UX cross-check against chapter 03's AI-specific task shapes — ~5 min.

<!-- needs-research: confirm the single Cagan SVPG article most load-bearing for pre-PM-hire Founding Designer bet framing. The site is correct; the chapter cites Inspired and Empowered at book level, not a specific article. -->

## What you will produce

One file: `discovery-canon-extraction-notebook.md`, structured per the steps below. Roughly 2–3 pages. Suitable to keep open as a reference tab during an OST review, a JTBD interview design session, or a kill-note write-up.

---

## Steps

### Step 1 — Scaffold the notebook (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-102-labs/lab-01 && cd ~/mod-102-labs/lab-01
touch discovery-canon-extraction-notebook.md
```

Paste in the scaffold:

```markdown
# Discovery canon extraction notebook

Primary-source extractions for the mod-102 discovery canon.
Chapter cross-references: 01 (Torres), 02 (JTBD + Ulwick + Fitzpatrick), 03 (Nielsen), 06 (Cagan).

## Source 1 — Teresa Torres (Product Talk / Continuous Discovery Habits)
- Core claim (one sentence):
- Specific Founding-Designer implication (one sentence):
- One quote to keep:
- Which chapter-01 leg this most informs (weekly touchpoints / OST / assumption testing):

## Source 2 — Christensen or Klement (JTBD canon)
- Core claim:
- Specific Founding-Designer implication:
- One quote to keep:
- Which of the three jobs (functional / emotional / social) the source emphasises most:

## Source 3 — Jakob Nielsen (Five Users + Severity Ratings)
- Core claim (five users):
- Core claim (severity ratings):
- Specific Founding-Designer implication:
- Which of the four severity levels I most often mis-score, and why:

## Source 4 — Tony Ulwick (Outcome-Driven Innovation)
- Core claim:
- Specific Founding-Designer implication:
- One desired outcome I can lift from the source and rewrite in the chapter-02 minimise / maximise / reach pattern:

## Source 5 — Rob Fitzpatrick (The Mom Test)
- Core claim:
- Specific Founding-Designer implication:
- One pitching habit I catch myself doing and will now watch for:

## Source 6 — Marty Cagan (SVPG, one article)
- Title / URL:
- Core claim:
- Specific Founding-Designer implication (for bets or for kills):
- Which of the three chapter-06 artifacts this most informs (design brief / roadmap bet / kill note):

## Source 7 (optional) — Microsoft HAX Toolkit
- One AI-UX principle that cross-checks chapter 03's AI-specific task shapes:

## Synthesis
- The three legs of continuous discovery, restated in my own words:
  1. Weekly touchpoints:
  2. Opportunity solution tree:
  3. Assumption testing before build:
- The three jobs of a JTBD framing, in my own words:
  - Functional:
  - Emotional:
  - Social:
- The single discipline these readings most sharpened for me:
- Three questions these sources did *not* answer:
```

**Expected output:** `discovery-canon-extraction-notebook.md` scaffolded; every section has empty prompts.

### Step 2 — Read and extract Torres (15 min)

Read the [Product Talk blog](https://www.producttalk.org/blog/) overview page and pick one specific post. Chapter 01 describes Torres's practice as three structural commitments (weekly touchpoints + OST + assumption testing). Fill in section 1 *as you read*.

Rules for the extraction:

- **Core claim** is one sentence, not a paragraph. If you cannot compress, re-read.
- **Founding-Designer implication** must be specific to the role in this track — specifically, specific to the single-operator compressions in chapter 01. "Talk to customers weekly" is too generic. "Reserve a 60-minute weekly interview slot and use a FullStory replay as the silent-touchpoint fallback when the participant no-shows" is specific.
- **Quote** must be a real quote, not a paraphrase. Keep it under 30 words.
- **Which leg** must be one of weekly touchpoints, OST, or assumption testing. If the post covers multiple, pick the dominant leg and note the secondary in a sub-bullet.

Calibration anchor from chapter 01 you can check against: Torres's whole argument depends on *all three* legs being present; if your extraction only names one, re-read until you catch the other two.

**Expected output:** Section 1 filled in, under ~80 words.

### Step 3 — Read and extract the JTBD canon (15 min)

Read either a Christensen chapter (via the [Christensen Institute](https://www.christenseninstitute.org/books/competing-against-luck/)) or an Alan Klement essay from [*When Coffee and Kale Compete*](https://www.whencoffeeandkalecompete.com/). Chapter 02 draws on both; Christensen is the canonical origin, Klement is often the more compact modern restatement.

Fill in section 2. The "which of the three jobs the source emphasises" prompt is load-bearing — Christensen tends to foreground the functional and social; Klement foregrounds the emotional and the *progress-making* framing. Name which your chosen source weights toward.

Calibration anchor: chapter 02 argues that AI products shift the emotional and social jobs in ways the deterministic predecessor did not. If your extraction only names the functional job, you are reading as if AI and non-AI products were the same.

**Expected output:** Section 2 filled in, under ~80 words.

### Step 4 — Read and extract Nielsen (10 min)

Read both Nielsen pieces back to back: [*Why You Only Need to Test with 5 Users*](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) and [*Severity Ratings for Usability Problems*](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/).

Fill in section 3 with two separate core-claim lines (one per piece), the Founding-Designer implication, and an honest note on which of Nielsen's four severity levels (cosmetic / minor / major / catastrophic) you have historically mis-scored. The honest answer is usually "I over-rate minor as major" (because you are embarrassed on behalf of the product) or "I under-rate major as minor" (because fixing a major is scope you do not want this sprint). Either is a finding; naming it is the lab's point.

Calibration anchor from chapter 03: three rounds of five beats one round of fifteen, because you redesign between rounds. If your Nielsen extraction treats five as a magic number, re-read — the mechanism is the between-round redesign, not the N.

**Expected output:** Section 3 filled in; the severity-self-audit line is a real self-observation, not a generic answer.

### Step 5 — Read and extract Ulwick (10 min)

Read the [Outcome-Driven Innovation overview](https://strategyn.com/outcome-driven-innovation-process/). Ulwick's contribution to the module is specifically the minimise / maximise / reach outcome phrasing that chapter 02 uses to convert a job into a measurable desired outcome.

Fill in section 4. The "one desired outcome I can lift from the source and rewrite" prompt is the muscle — find any outcome Ulwick uses in his example material, and rewrite it in the chapter-02 pattern. If the original already uses minimise / maximise phrasing, rewrite it for a hypothetical AI product in your current working context instead.

**Expected output:** Section 4 filled in with a real rewritten outcome, not a placeholder.

### Step 6 — Read and extract Fitzpatrick (10 min)

Read a [*Mom Test*](https://www.momtestbook.com/) summary — or, if you own the book, the first two chapters. Fitzpatrick's whole argument is that compliments from customers are worse than useless and that the interviewer's job is to prevent the customer from pitching their own pitch back at them.

Fill in section 5. The "one pitching habit I catch myself doing" prompt is the lab's forcing function. Specific candidates from your own practice:

- Ending a JTBD question with "right?" (invites agreement, not information).
- Mentioning the thing you are building before the customer has described their own workflow.
- Smiling and nodding when the customer says something flattering about the product.
- Reframing a complaint as a "great point for the roadmap" and moving on.

Pick the one that lands hardest and name it. Chapter 02 names this directly (failure mode 2 — the interview that confirms the roadmap).

**Expected output:** Section 5 filled in with a specific self-observation, not a generic rule.

### Step 7 — Read and extract Cagan (10 min)

Pick one SVPG article from [svpg.com/articles](https://www.svpg.com/articles/) that specifically touches product bets, discovery, or kill criteria. If nothing jumps out, [*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and [*Empowered*](https://www.svpg.com/books/empowered-ordinary-people-extraordinary-products/) are the book-level references chapter 06 uses — a book-chapter extraction is also fine.

Fill in section 6. The "which of the three chapter-06 artifacts this most informs" prompt is the mapping back into practice — Cagan's bets vocabulary informs the roadmap-bet artifact, his assumption-testing vocabulary informs the design brief, and his writing on sunk cost informs the kill note.

**Expected output:** Section 6 filled in with the article's title/URL and a chapter-06 mapping.

### Step 8 — Optional HAX skim (5 min, skip if time-bound)

Skim the [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) principles page. The question is narrow: *which of the HAX principles cross-checks one of the AI-specific task shapes (trust, refusal, source-check, streaming, memory) from chapter 03?*

Fill in section 7 with one sentence. Or explicitly mark `skipped — will return` and continue.

**Expected output:** Section 7 filled in, or marked skipped.

### Step 9 — Synthesise (15 min)

Return to the top of the notebook and complete the synthesis section:

- **Restate the three legs of continuous discovery in your own words.** Do not look at chapter 01. If you cannot restate a leg without looking it up, you did not internalise it; go back to the chapter and re-read that section.
- **Restate the three jobs (functional, emotional, social) in your own words.** Same rule — no looking at chapter 02.
- **The single discipline these readings most sharpened for me.** Be specific. Not "I will do more research" — "I will write success criteria before the first session of every usability test, because I have been inferring them after the fact and Nielsen says that is the most common failure mode." This is the sentence that makes the lab change your week.
- **Three questions these sources did not answer.** Real open questions — e.g., "How do you run weekly touchpoints when half your design partners are in time zones ten hours away?" These become seeds for a conversation with the CEO, a peer Founding Designer, or chapter re-reads.

**Expected output:** Synthesis section filled in with three own-words restatements of the discovery legs, three own-words restatements of the JTBD jobs, one specific discipline change, and three real open questions.

### Step 10 — Checkpoint (5 min)

Re-read the whole notebook end-to-end. Verify:

- [ ] Every "Core claim" is one sentence.
- [ ] Every "Founding-Designer implication" is specific enough to be actionable in your next weekly cycle.
- [ ] Every quote is real (you can locate it in the source without searching twice).
- [ ] The synthesis section's three-leg and three-job restatements do not use any phrase longer than five consecutive words from chapters 01 or 02 — if they do, you copied instead of internalising.
- [ ] The "single discipline" line names *one* change, not a list of three.
- [ ] The notebook is roughly 2–3 pages. If it is longer, your extractions are too long, not your reading too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Second-pass re-read in 30 days.** Schedule a 30-minute slot one month out to re-read the notebook. Update any entry that no longer rings true. The canonical readings compound against real operating experience; if a month of running your own cadence falsifies an extraction, the notebook has done its job.
- **Pair-read with a peer.** Swap notebooks with a peer Founding Designer who read the same sources. The interesting finding is usually where you both extracted different core claims from the same essay — that is where your operating theories about discovery diverge.
- **Trace-back pass.** For each of the three legs of continuous discovery in your synthesis, note which source most contributed to your restatement. If Torres dominates all three (she wrote the chapter-01 vocabulary, so this is likely), spend the next re-read deliberately weighting the other sources.
- **Add a seventh source of your own choice.** The canon is not closed. If a book or essay has been load-bearing for your own practice — [Erika Hall's *Just Enough Research*](https://abookapart.com/products/just-enough-research), [Steve Portigal's *Interviewing Users*](https://rosenfeldmedia.com/books/interviewing-users/), [Indi Young's work on listening](https://indiyoung.com/) — add it as source 8 with the same extraction prompts.

## What this lab is not

- It is not a book-review exercise. The point is specifically *extraction for a Founding Designer's own discovery practice*, not a general summary of each author's work.
- It is not a substitute for the exercises. The exercises run the practice; this lab builds the reference material underneath it.
- It is not a one-time deliverable. The notebook is explicitly designed to be re-opened in 30 and 90 days when the field reality has pushed back on your extractions.
