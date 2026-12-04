# lab-01: Primary-Source Extraction Notebook for the Zero-to-One Canon

**Estimated duration:** 90–120 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Read the primary references the seven chapters of this module point at — Gall on simple-systems-first, Ries on the MVP, Norman on affordances and signifiers, Nielsen on heuristics and response-time limits, Rams on good design, Hoffman on shipping the embarrassing first version, and one Zhuo-or-Chesky piece on craft bar as a trust surface — against a structured extraction prompt per source, and produce a single notebook that captures *what each source actually says* for a Founding Designer. The output is a reusable reference you can quote back when a cofounder pushes on scope compression, heuristic evaluation, or the ship-vs-polish call.

The chapters compress; this lab does the raw reading. The five module exercises then apply the results to real artifacts (compressed MVP spec, heuristic evaluation, fidelity-ramp walk, state-coverage board, async critique run).

## Prerequisites

- Read the seven chapters of mod-103 once in full. You do not need to have run any exercise first.
- 90 minutes of uninterrupted reading time. Treat this lab as a maker block.
- Web access, or local copies of each source. The reading list is in the next section; all are free or linkable.
- A plaintext editor. The entire deliverable is a single Markdown file.

## The reading list

Seven primary texts. Total raw reading time: roughly 75 minutes.

Required:

1. John Gall — Gall's Law. Short-form statement via the [author overview](https://en.wikipedia.org/wiki/John_Gall_(author)); re-read the law in its original aphoristic form — ~5 min.
2. Eric Ries — the MVP definition and the broader "validated learning" frame from [*The Lean Startup*](http://theleanstartup.com/). Read Ries's own summary page, or the preface / chapter 1 of the book if you have it — ~15 min.
3. Don Norman — [*Signifiers, Not Affordances*](https://jnd.org/signifiers_not_affordances/). The essay that sharpens the distinction for software surfaces. Read whole — ~10 min. Book-level reference: [*The Design of Everyday Things*](https://www.basicbooks.com/titles/don-norman/the-design-of-everyday-things/9780465050659/).
4. Jakob Nielsen — [*10 Usability Heuristics for User Interface Design*](https://www.nngroup.com/articles/ten-usability-heuristics/) + [*Response Times: The 3 Important Limits*](https://www.nngroup.com/articles/response-times-3-important-limits/) + [*Severity Ratings for Usability Problems*](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/). Skim the ten-heuristics page as re-reference; read the response-times and severity pages in full — ~15 min combined.
5. Dieter Rams — [*Ten Principles for Good Design*](https://www.vitsoe.com/us/about/good-design). Read whole — ~10 min.
6. Reid Hoffman — the ["embarrassed by the first version"](https://www.linkedin.com/pulse/20140317114042-1213-the-iterative-approach-to-product-design/) formulation plus Paul Graham's [*Do Things That Don't Scale*](https://paulgraham.com/ds.html) as the operational companion — ~15 min combined.
7. Julie Zhuo or Brian Chesky on craft bar as trust surface — pick one. Options: a [Julie Zhuo First Round piece](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/) on design-review mechanics; Paul Graham's [*Founder Mode*](https://paulgraham.com/foundermode.html) essay for the Chesky-at-Airbnb framing — ~10 min.

Optional (skim):

8. Marty Cagan — one [SVPG article](https://www.svpg.com/articles/) on product bets or on discovery, as a cross-check against chapter 01's core-bet typology — ~5 min.

<!-- needs-research: Hoffman's "embarrassed" formulation is widely attributed but the specific LinkedIn URL above is one of several citations in circulation. If the link rots, a search for the exact phrase "If you're not embarrassed by the first version of your product, you've launched too late" lands on the original quote in several interview transcripts. -->

## What you will produce

One file: `zero-to-one-canon-extraction-notebook.md`, structured per the steps below. Roughly 2–3 pages. Suitable to keep open as a reference tab during an MVP-scope compression review, a heuristic evaluation, or a Thursday ship-vs-polish decision.

---

## Steps

### Step 1 — Scaffold the notebook (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-103-labs/lab-01 && cd ~/mod-103-labs/lab-01
touch zero-to-one-canon-extraction-notebook.md
```

Paste in the scaffold:

```markdown
# Zero-to-one canon extraction notebook

Primary-source extractions for the mod-103 zero-to-one canon.
Chapter cross-references: 01 (Gall + Ries + Graham/Cagan), 02 (Nielsen), 03 (Norman), 07 (Rams + Hoffman + Zhuo/Chesky).

## Source 1 — John Gall (Gall's Law)
- Core claim (one sentence, in the original aphoristic form):
- Specific Founding-Designer implication (one sentence — must be specific to the MVP scope decision, not a generic systems observation):
- One cut I made or would make on my current surface that Gall's Law directly supports:

## Source 2 — Eric Ries (The Lean Startup / MVP definition)
- Core claim (the MVP definition in one sentence):
- The three load-bearing words I most often drop in practice (pick the dominant one and name it honestly):
- Specific Founding-Designer implication:
- One quote to keep:

## Source 3 — Don Norman (Signifiers, Not Affordances + DOET)
- Core claim (one sentence):
- The two most common failures in software, in my own words:
  1. Affordance without signifier:
  2. Signifier without matching affordance:
- Specific Founding-Designer implication:
- One recent example of each failure I have personally shipped or seen shipped:

## Source 4 — Jakob Nielsen (ten heuristics + response times + severity)
- Core claim (ten heuristics, one sentence):
- Core claim (response-time limits — three thresholds):
- Core claim (severity ratings — four-level scale):
- Specific Founding-Designer implication (how the single-evaluator two-pass method compresses NN/g's canonical method):
- Which of Nielsen's heuristics I most often under-apply on AI surfaces, and why:

## Source 5 — Dieter Rams (Ten Principles for Good Design)
- Core claim (the principle most load-bearing for founding-stage craft bar):
- Specific Founding-Designer implication (how the principle informs chapter 07's craft-bar invariants):
- One quote to keep:
- One Rams principle I am currently *under*-applying and one I am *over*-applying:

## Source 6 — Reid Hoffman + Paul Graham (embarrassed first version + Do Things That Don't Scale)
- Hoffman core claim (one sentence):
- Graham core claim (one sentence):
- The specific chapter-07 tension between Hoffman and Rams (three sentences, in my own words):
- Specific Founding-Designer implication (how hand-crafted early-user support buys rough-edges tolerance):

## Source 7 — Julie Zhuo or Brian Chesky (craft bar as trust surface)
- Title / URL:
- Core claim:
- Specific Founding-Designer implication (how the craft bar reads to an early adopter you have not personally onboarded):
- One craft lapse that would most obviously violate the bar on my current surface:

## Source 8 (optional) — Marty Cagan (SVPG article on bets or discovery)
- Title / URL:
- Core claim:
- Which of chapter 01's four core-bet shapes (capability / workflow / trust / distribution) the article most clearly informs:

## Synthesis
- Gall's Law restated in my own words (no looking at chapter 01):
- Ries's MVP definition restated in my own words (no looking at chapter 01):
- Norman's affordance / signifier distinction restated in my own words (no looking at chapter 03):
- The single discipline these readings most sharpened for me:
- Three questions these sources did *not* answer:
```

**Expected output:** `zero-to-one-canon-extraction-notebook.md` scaffolded; every section has empty prompts.

### Step 2 — Read and extract Gall (5 min)

Re-read Gall's Law from the [author overview](https://en.wikipedia.org/wiki/John_Gall_(author)) — the single aphorism about complex systems evolving from simple ones. Chapter 01 quotes it in full; read it again in isolation.

Rules for the extraction:

- **Core claim** is Gall's one-sentence aphorism, written down in your own file (copy-pasteable) so you can quote it in a Monday review without opening a browser.
- **Founding-Designer implication** must be specific to a *scope* decision on *your current surface* — not a generic systems observation. "A complex system cannot be reasoned into existence" is a paraphrase; "I will cut the admin surface from the v0 MVP because it is a Day-2 complexity that will not survive the first simple working system" is the implication.
- **One cut** — name an actual cut (from exercise-01 if you ran it, or from your current real work). If you cannot name one, the extraction has not landed; re-read the chapter's compression anti-patterns (feature flags, admin surfaces, premature brand).

**Expected output:** Section 1 filled in, under ~60 words.

### Step 3 — Read and extract Ries (15 min)

Read Ries's own summary of the MVP on [The Lean Startup](http://theleanstartup.com/), or chapter 1 / the preface of the book. Chapter 01 names three load-bearing words the practice routinely drops: *validated*, *learning*, *least effort*.

Fill in section 2. The "three load-bearing words I most often drop" prompt is the lab's forcing function. Specific candidates from your own practice:

- Dropping *validated* — treating "we shipped it" as learning.
- Dropping *learning* — treating "we acquired a customer" as the point rather than "we answered the hypothesis."
- Dropping *least effort* — polishing the MVP past the point of the learning it was supposed to produce.

Pick the one that lands hardest and name it. All three are common; the specific failure is yours.

Calibration anchor from chapter 01: if your extraction treats the MVP as "the first version we are willing to show", you have dropped *validated learning* — re-read Ries's own framing until the hypothesis-test framing surfaces.

**Expected output:** Section 2 filled in, under ~80 words.

### Step 4 — Read and extract Norman (10 min)

Read the [Signifiers, Not Affordances](https://jnd.org/signifiers_not_affordances/) essay end to end. It is short and sharpens the distinction specifically for software. Chapter 03 draws on it directly.

Fill in section 3. The "one recent example of each failure" prompt is the lab's forcing function. Specific candidates:

- Affordance without signifier: a `div` that is secretly clickable, an icon with no label and no hover hint, a draggable element with no grip handle.
- Signifier without matching affordance: a styled button that is disabled with no explanation, a hover tooltip that implies an action the click does not perform.

Pick one example of each from code / Figma / live products you have seen in the last month. Specificity is the point — "a button somewhere that doesn't work" is not an example.

Calibration anchor from chapter 03: the chapter ranks signifier-without-affordance as the *worse* of the two failures because the user wastes a click and learns to distrust the surface. If your extraction ranks them equally, re-read until the asymmetry is clear.

**Expected output:** Section 3 filled in; both failure-example lines are real, specific references.

### Step 5 — Read and extract Nielsen (15 min)

Read all three Nielsen pieces back to back: [ten heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [response-time limits](https://www.nngroup.com/articles/response-times-3-important-limits/), [severity ratings](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/).

Fill in section 4 with three separate core-claim lines (one per piece). The "which heuristic I most often under-apply on AI surfaces" prompt is where the chapter-02 AI-era delta lands in your practice — specific candidates:

- Heuristic 1 (visibility of system status) — latency + confidence. You under-apply if your AI surface has no streaming, no confidence cue, and an opaque loading spinner.
- Heuristic 3 (user control and freedom) — cancel + agentic authorisation. You under-apply if the Send button can't be cancelled mid-stream.
- Heuristic 6 (recognition rather than recall) — model memory. You under-apply if every follow-up has to be re-typed from scratch instead of surfaced as a button.
- Heuristic 9 (help recognise / diagnose / recover from errors) — refusal / context / rate-limit. You under-apply if all errors route to "Something went wrong."

Pick one and name it specifically.

Calibration anchor from chapter 02: the five AI-era deltas are status (latency + confidence), control (cancel + agentic auth), recognition (model memory), error recovery (refusal / context / rate-limit), and documentation (prompt-teaching empty states). If your extraction names an under-applied heuristic that is not one of these five, cross-check — most AI-surface under-application is on these specific heuristics.

**Expected output:** Section 4 filled in; the under-applied heuristic is a specific one, not a generic answer.

### Step 6 — Read and extract Rams (10 min)

Read [Ten Principles for Good Design](https://www.vitsoe.com/us/about/good-design) end to end. All ten are quoted on the Vitsoe page.

Fill in section 5. The "one I am under-applying and one I am over-applying" prompt is the lab's forcing function. Specific candidates:

- Under-apply "Good design is thorough, down to the last detail" — if you ship empty states as success-path stubs, you under-apply.
- Over-apply "Good design is as little design as possible" — if you cut signifiers in the name of minimalism and the surface fails the 5-second test, you over-apply.
- Under-apply "Good design is honest" — if your acknowledgment banner has been up for six months, you over-apply "beta" and under-apply honesty.

Chapter 07 uses Rams specifically as the craft-bar counterweight to Hoffman's "ship rough." The extraction has to hold both principles at once.

**Expected output:** Section 5 filled in with one under-applied and one over-applied principle, each specific.

### Step 7 — Read and extract Hoffman + Graham (15 min)

Read the ["embarrassed by the first version"](https://www.linkedin.com/pulse/20140317114042-1213-the-iterative-approach-to-product-design/) formulation from Reid Hoffman; then read [*Do Things That Don't Scale*](https://paulgraham.com/ds.html) by Paul Graham. Chapter 07 uses these together — Hoffman makes the "ship rough" case, Graham gives the operational companion: the first users are hand-recruited and hand-supported, which is what buys the rough-edges tolerance.

Fill in section 6. The "specific chapter-07 tension between Hoffman and Rams" prompt is the synthesis move. Three-sentence target:

1. Hoffman applies to functional completeness — ship fewer features, ship earlier.
2. Rams applies to craft within scope — whatever you shipped, finish the details on it.
3. They are not symmetric; a Founding Designer holds both — ship fewer things, and finish what you ship.

If you can write those three sentences in your own words without looking at chapter 07, the synthesis has landed.

Calibration anchor from chapter 07: anti-pattern 2 is "early adopters won't notice." The tolerance for rough edges is not a general property of users; it is a specific property of users the founder is personally shaping the product with. If you cannot name every early adopter by first name, you cannot bank on the tolerance.

**Expected output:** Section 6 filled in; the three-sentence tension is in your own words, not a paraphrase of chapter 07.

### Step 8 — Read and extract Zhuo or Chesky (10 min)

Pick one. Both work for the extraction; the lab asks you to pick the one that lands hardest on *your* current surface.

- [Julie Zhuo's First Round piece](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/) frames craft bar as an organisational artifact — the bar is a team property you cannot lower without consequence.
- [Paul Graham's *Founder Mode*](https://paulgraham.com/foundermode.html) frames Chesky-at-Airbnb's craft as brand-adjacent — the product and the identity are one surface, and craft lapses in either erode trust in the other.

Fill in section 7. The "one craft lapse that would most obviously violate the bar" prompt is where the extraction commits — name a specific lapse on your current surface (if applicable) or on a public AI surface you use regularly.

**Expected output:** Section 7 filled in with a real source URL and a specific craft-lapse call-out.

### Step 9 — Optional Cagan skim (5 min, skip if time-bound)

Skim one [SVPG article](https://www.svpg.com/articles/) that touches product bets or discovery. Chapter 01 uses Cagan's core-bet typology (capability / workflow / trust / distribution — the AI-startup extension of Cagan's four-risk frame). The question is narrow: *which of the four shapes does the chosen article most clearly inform?*

Fill in section 8 with one sentence. Or explicitly mark `skipped — will return` and continue.

**Expected output:** Section 8 filled in, or marked skipped.

### Step 10 — Synthesise (15 min)

Return to the top of the notebook and complete the synthesis section:

- **Restate Gall's Law in your own words.** Do not look at chapter 01. If you cannot restate without looking it up, you did not internalise it.
- **Restate Ries's MVP definition in your own words.** Same rule.
- **Restate Norman's affordance / signifier distinction in your own words.** Same rule.
- **The single discipline these readings most sharpened for me.** Be specific. Not "I will scope more aggressively" — "I will cut the settings page from the v0 MVP, because Gall's Law plus Ries's 'least effort' both argue that the settings surface absorbs engineering time that belongs on the primary bet and the settings signalling matures the product past where its function has earned it." This is the sentence that makes the lab change your week.
- **Three questions these sources did not answer.** Real open questions — e.g., "How do I defend the cut-settings decision against a CEO who sees settings as the professionalism signal?" These become seeds for a conversation with the CEO, a peer Founding Designer, or chapter re-reads.

**Expected output:** Synthesis section filled in with three own-words restatements, one specific discipline change, and three real open questions.

### Step 11 — Checkpoint (5 min)

Re-read the whole notebook end-to-end. Verify:

- [ ] Every "Core claim" is one sentence.
- [ ] Every "Founding-Designer implication" is specific enough to be actionable on *your current surface*.
- [ ] Every quote is real (you can locate it in the source without searching twice).
- [ ] The synthesis section's three restatements do not use any phrase longer than five consecutive words from chapters 01 / 02 / 03 / 07 — if they do, you copied instead of internalising.
- [ ] The "single discipline" line names *one* change, not a list of three.
- [ ] The notebook is roughly 2–3 pages. If it is longer, your extractions are too long, not your reading too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Second-pass re-read in 30 days.** Schedule a 30-minute slot one month out to re-read the notebook. Update any entry that no longer rings true. The canonical readings compound against real operating experience; if a month of running your own cadence falsifies an extraction, the notebook has done its job.
- **Pair-read with a peer.** Swap notebooks with a peer Founding Designer who read the same sources. The interesting finding is usually where you both extracted different core claims from the same essay — that is where your operating theories about craft or compression diverge.
- **Add a signification-example pass.** For every pattern family in chapter 03 (buttons, inputs, selections, destructive, drag, shortcuts, chat composer), add a one-line "signifier-without-affordance" and "affordance-without-signifier" example from a live product you use this week. Builds a signification-fluency sheet that is useful for the next heuristic evaluation.
- **Add a Buxton or Roam read** on sketching to round out the fidelity-ramp side of the canon — [Bill Buxton — *Sketching User Experiences*](https://billbuxton.com/#SUEBook) or [Dan Roam — *The Back of the Napkin*](https://www.danroam.com/the-back-of-the-napkin/). Useful if you noticed resistance to the sketch rung during exercise-03.

## What this lab is not

- It is not a book-review exercise. The point is specifically *extraction for a Founding Designer's own zero-to-one practice*, not a general summary of each author's work.
- It is not a substitute for the exercises. The five module exercises run the practice; this lab builds the reference material underneath it.
- It is not a one-time deliverable. The notebook is explicitly designed to be re-opened in 30 and 90 days when the field reality has pushed back on your extractions — especially the Hoffman / Rams tension in section 6, which only becomes real once you have shipped a surface and watched an early adopter react to it.
