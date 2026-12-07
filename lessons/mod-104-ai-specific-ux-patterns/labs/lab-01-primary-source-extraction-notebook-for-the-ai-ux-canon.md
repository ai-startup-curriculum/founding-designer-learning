# lab-01: Primary-Source Extraction Notebook for the AI-UX Canon

**Estimated duration:** 120–150 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Read the primary references the six chapters of this module point at — [Google PAIR](https://pair.withgoogle.com/guidebook), [Microsoft HAX — the 18 Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [Apple Intelligence HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), [IBM Design for AI](https://www.ibm.com/design/ai/), [EU AI Act — Article 50](https://artificialintelligenceact.eu/article/50/), and the [C2PA specification overview](https://c2pa.org/) — against a structured extraction prompt per source, and produce a single notebook that captures *what each source actually says* for a Founding Designer. The output is a reusable reference you keep open during a design review when a cofounder pushes on citation, confidence, cancel semantics, refusal wording, or disclosure obligations.

The chapters compress; this lab does the raw reading. The six module exercises then apply the results to real surfaces (heuristic audit, confidence-display library, hallucination-and-citation flow, streaming state machine, refusal taxonomy, disclosure stack).

## Prerequisites

- Read the six chapters of mod-104 once in full. You do not need to have run any exercise first.
- 120 minutes of uninterrupted reading time. Treat this lab as a maker block.
- Web access, or local copies of each source. The reading list is in the next section; all are free or linkable.
- A plaintext editor. The entire deliverable is a single Markdown file.

## The reading list

Six primary references. Total raw reading time: roughly 90 minutes.

Required:

1. **[Google PAIR — People + AI Guidebook](https://pair.withgoogle.com/guidebook).** Read the chapter index and open the three chapters most load-bearing for this module — *Mental Models*, *Explainability + Trust*, *Errors + Graceful Failure*. Scan the [Patterns library](https://pair.withgoogle.com/guidebook/patterns) and bookmark five patterns you expect to use (candidates: *Attribution*, *Partial Explanation*, *Thoughtful Defaults*, *Graceful Failure*, *Progressive Disclosure*). ~20 min.
2. **[Microsoft HAX — 18 Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).** Read the Amershi et al. CHI 2019 paper or the [HAX Toolkit guidelines page](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/). <!-- needs-research: confirm current HAX Toolkit guidelines index page URL --> Keep the one-line summary for each of G1–G18 at hand. ~20 min.
3. **[Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence)** (plus the adjacent [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) page). Read end to end. Skim the related [Motion](https://developer.apple.com/design/human-interface-guidelines/motion) and [Loading](https://developer.apple.com/design/human-interface-guidelines/loading) pages as references for the chapter-04 motion-signature and skeleton-state decisions. ~15 min.
4. **[IBM Design for AI](https://www.ibm.com/design/ai/).** Read the framework overview and open the [Everyday Ethics for AI](https://www.ibm.com/design/ai/ethics/everyday-ethics/) <!-- needs-research: verify current IBM Design for AI structure; IBM reorganises these pages periodically --> field guide. Focus on the five principles — *accountability*, *value alignment*, *explainability*, *fairness*, *user data rights*. ~15 min.
5. **[EU AI Act — Article 50](https://artificialintelligenceact.eu/article/50/).** Read the full article. Clauses 50(1) through 50(5) are the ones chapter 06 names clause-by-clause; be able to paraphrase each. Cross-reference the [implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/) <!-- needs-research: confirm current implementation-timeline page URL and phase dates --> for the enforcement dates. ~10 min.
6. **[C2PA — specification overview](https://c2pa.org/specifications/)** <!-- needs-research: confirm current C2PA spec overview page URL --> plus the [Content Authenticity Initiative "how it works" page](https://contentauthenticity.org/how-it-works). Read both. You do not need the full technical spec; the overview of the manifest, signing chain, and verification badge is enough. ~10 min.

Optional (skim):

7. **[OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/)** and **[Anthropic Usage Policies / Claude's Constitution](https://www.anthropic.com/news/claudes-constitution)** <!-- needs-research: confirm current Anthropic constitutional-AI page URL --> — supplementary references from chapters 01 and 05 that inform refusal / safe-completion surfaces. ~15 min combined. Chapter 01 explicitly defers depth here to [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) at level 40, so skim rather than close-read.
8. **[Nielsen Norman Group — AI & Machine Learning topic](https://www.nngroup.com/topic/ai-machine-learning/)** — a running catalogue of applied AI-UX research. Skim the three most recent articles. ~10 min.

## What you will produce

One file: `ai-ux-canon-extraction-notebook.md`, structured per the steps below. Roughly 3–4 pages. Suitable to keep open as a reference tab during an AI-UX heuristic audit, a confidence-display design review, or an EU AI Act Article 50 compliance check.

---

## Steps

### Step 1 — Scaffold the notebook (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-104-labs/lab-01 && cd ~/mod-104-labs/lab-01
touch ai-ux-canon-extraction-notebook.md
```

Paste in the scaffold:

```markdown
# AI-UX canon extraction notebook

Primary-source extractions for the mod-104 AI-UX canon.
Chapter cross-references: 01 (all four references), 02 (HAX G1/G2/G11 + PAIR Explainability + IBM explainability), 03 (HAX G9–G18 + PAIR Attribution + Errors + Graceful Failure), 04 (HAX G3 + PAIR Feedback + Control + Apple HIG Machine Intelligence + Motion), 05 (HAX G1/G7/G11 + PAIR Errors + OpenAI Model Spec + Anthropic policies + IBM accountability), 06 (EU AI Act Art. 50 + C2PA + IBM accountability).

## Source 1 — Google PAIR (People + AI Guidebook)
- Core framing (one sentence — what the guidebook's audience is and what altitude it operates at):
- The three chapters most load-bearing for this module (one line each on what each chapter is for):
  - Mental Models:
  - Explainability + Trust:
  - Errors + Graceful Failure:
- The five patterns I bookmarked (one line each on what each pattern solves):
  1.
  2.
  3.
  4.
  5.
- Specific Founding-Designer implication (one sentence — must be specific to a surface on my current product, not a generic observation about "being user-centred"):

## Source 2 — Microsoft HAX (18 Guidelines for Human-AI Interaction)
- Core claim (one sentence — what the 18 guidelines collectively are *for*):
- The four phase groups, one line each:
  - Initially (G1–G2):
  - During interaction (G3–G6):
  - When wrong (G7–G11):
  - Over time (G12–G18):
- The single guideline I most often under-apply on real AI surfaces (name G# + one sentence on where I under-apply it):
- The guideline that most directly maps to chapter 03's hallucination-and-citation surface (one line):
- The guideline that most directly maps to chapter 05's refusal surface (one line):
- Specific Founding-Designer implication:

## Source 3 — Apple HIG — Machine Intelligence
- Core framing (one sentence — what Apple's HIG prescribes vs. describes):
- The motion-signature decision Apple is making (one sentence — what the pulsing-rainbow-gradient border communicates and what kind of product it signals):
- One Apple-HIG decision I would NOT carry over to a web surface (name it; reference chapter 04 if applicable):
- Specific Founding-Designer implication (for a web product, not an Apple-platform product):

## Source 4 — IBM Design for AI
- Core framing (one sentence — what altitude IBM operates at vs. PAIR / HAX / Apple):
- The five principles, one line each:
  - Accountability:
  - Value alignment:
  - Explainability:
  - Fairness:
  - User data rights:
- The principle most load-bearing on my current surface (one sentence on why):
- Specific Founding-Designer implication:

## Source 5 — EU AI Act — Article 50
- Core framing (one sentence — what Article 50 governs and who it applies to):
- The five sub-clauses, one line each in my own words:
  - 50(1):
  - 50(2):
  - 50(3):
  - 50(4):
  - 50(5):
- The "obvious from the circumstances" exception of 50(1) — one sentence on where it applies and where it does not:
- The single sub-clause most load-bearing on my current product (one sentence on why):
- Enforcement timeline note — the applicable date for the clause above (verify from the implementation-timeline page):

## Source 6 — C2PA + Content Authenticity Initiative
- Core framing (one sentence — what C2PA is and what problem it solves):
- The signing chain (one line — what a C2PA manifest contains):
- The three display states a reader of a C2PA-signed artefact should see, one line each:
  - Valid signature:
  - Provenance unknown:
  - Signature failed:
- The sub-clause of Art. 50 that C2PA most directly implements (one line):
- Specific Founding-Designer implication:

## Source 7 (optional) — OpenAI Model Spec + Anthropic Claude Constitution
- OpenAI Model Spec core claim (one sentence on what intended-behaviour document says):
- Anthropic constitutional AI core claim (one sentence):
- The refusal-surface implication of each, one line each:
- Why chapter 01 defers depth here to agentic-safety-engineer at level 40 (one sentence):

## Source 8 (optional) — NN/g AI & Machine Learning topic
- Three most recent articles I skimmed (title + URL):
  1.
  2.
  3.
- One NN/g finding that would add a seventh row to my notebook if it were a primary reference:

## Synthesis
- The single sentence that captures how the four core references (PAIR, HAX, Apple HIG, IBM) *differ in altitude* (should not look at chapter 01's triangulation table):
- The single sentence that captures the triangulation discipline (should not look at chapter 01):
- The single discipline these readings most sharpened for me:
- Three questions these sources did *not* answer:
```

**Expected output:** `ai-ux-canon-extraction-notebook.md` scaffolded; every section has empty prompts.

### Step 2 — Read and extract PAIR (20 min)

Open [the PAIR guidebook](https://pair.withgoogle.com/guidebook). You do not need to read every chapter in full in this pass; focus on the three chapters chapter 01 of this module names as the most load-bearing: *Mental Models*, *Explainability + Trust*, *Errors + Graceful Failure*.

Rules for the extraction:

- **Core framing** is one sentence on who the guidebook is for and at what altitude. Chapter 01 of this module places PAIR at the *mid (patterns)* altitude; verify that reading against the actual guidebook.
- **Three chapters** — one line each on what the chapter is *for*, not what it says. "Explainability + Trust is PAIR's set of patterns for justifying model output to a sceptical user" is a shape to aim at.
- **Five patterns** — walk the [Patterns library](https://pair.withgoogle.com/guidebook/patterns). Bookmark five you expect to use. Candidates from this module's chapters: *Attribution and provenance* (chapter 03), *Partial explanation* (chapter 02), *Thoughtful defaults* (chapter 02), *Graceful failure* (chapters 03 and 05), *Progressive disclosure* (chapters 03 and 04).
- **Founding-Designer implication** must name a specific surface on your current product (or on a canonical starter from the exercises — e.g., the contract-review tool from exercise-02) and the PAIR pattern you would apply to it.

**Expected output:** Section 1 filled in, roughly 100 words.

### Step 3 — Read and extract HAX (20 min)

Open the [Amershi et al. CHI 2019 paper](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) or the [HAX Toolkit guidelines page](https://www.microsoft.com/en-us/haxtoolkit/). <!-- needs-research: confirm HAX Toolkit guidelines landing URL --> Read the 18 guidelines once with the phase grouping in mind — *initially (G1–G2), during (G3–G6), when wrong (G7–G11), over time (G12–G18)*.

Fill in section 2. The "guideline I most often under-apply" prompt is the lab's forcing function. Specific candidates:

- **G1 (make clear what the system can do)** — often under-applied at onboarding; the chapter-02 calibration-statement-at-onboarding pattern is the chapter's prescription.
- **G7 (support efficient dismissal)** — often under-applied on refusal surfaces (chapter 05); a refusal with no quick dismissal path reads as a trap.
- **G11 (make clear why the system did what it did)** — often under-applied on confidence display (chapter 02) and on hallucination recovery (chapter 03).
- **G14 (update and adapt cautiously)** — often under-applied in correction loops (chapter 03); a silent personalisation drift is the chapter's canonical anti-pattern.
- **G18 (notify users about changes)** — often under-applied on both safe-completion (chapter 05) and correction loops (chapter 03).

Pick one and name it specifically on your own current surface or a public AI surface you use regularly.

Calibration anchor from chapter 01: HAX is at the *low (heuristic)* altitude. If your extraction reads HAX as a high-level framework, re-read the one-line summaries until the audit-checklist shape surfaces.

**Expected output:** Section 2 filled in, roughly 120 words. The under-applied guideline is specific.

### Step 4 — Read and extract Apple HIG (15 min)

Read [Apple HIG — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence) end to end, then the [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) page, then skim [Motion](https://developer.apple.com/design/human-interface-guidelines/motion) and [Loading](https://developer.apple.com/design/human-interface-guidelines/loading) as references.

Fill in section 3. The "Apple-HIG decision I would NOT carry over" prompt is the lab's forcing function. Specific candidates:

- **The pulsing-rainbow-gradient motion signature** — Apple's is identity-coded; copying it on a non-Apple product borrows the identity signal and is usually a mistake. Chapter 04 is explicit that motion signature is an identity move, picked once early.
- **Inline-intelligence placement conventions** — Apple assumes an OS-level affordance (Writing Tools, Image Playground invocations). A web product has no equivalent and should not simulate one.
- **"Intents" as the primary interaction language** — Apple's intent system is tied to the OS; useful as conceptual reading, not directly portable.

Calibration anchor from chapter 01: Apple HIG is at the *low (platform)* altitude. Prescriptive on Apple platforms, informative on web. Chapter 04 calls out which specific Apple HIG patterns are portable (motion-signature *shape*, reduced-motion treatment) and which are not (platform-specific placement).

**Expected output:** Section 3 filled in, roughly 80 words.

### Step 5 — Read and extract IBM Design for AI (15 min)

Open [IBM Design for AI](https://www.ibm.com/design/ai/) and the [Everyday Ethics for AI](https://www.ibm.com/design/ai/ethics/everyday-ethics/) <!-- needs-research: verify current IBM Design for AI page structure --> field guide. The IBM framework operates at a higher altitude than PAIR, HAX, or Apple HIG; the five principles are the extraction target.

Fill in section 4 with one line per principle. The "principle most load-bearing" prompt depends on surface:

- **Accountability** — load-bearing on any surface that produces artefacts that leave the product (chapter 06 disclosure; chapter 03 citation).
- **Value alignment** — load-bearing on refusal / safe-completion surfaces (chapter 05).
- **Explainability** — load-bearing on confidence display (chapter 02) and hallucination UX (chapter 03).
- **Fairness** — load-bearing on automated-decision disclosure (chapter 06) and model-output bias surfaces (HAX G6).
- **User data rights** — load-bearing on consent gates (chapter 05) and training-data consent (chapter 06).

Name the one principle that lands hardest on your current surface and write one sentence on why.

Calibration anchor from chapter 01: IBM is *high (principles)*. If your extraction reads as component-level advice, re-read until the framework-level shape surfaces.

**Expected output:** Section 4 filled in, roughly 100 words.

### Step 6 — Read and extract EU AI Act Article 50 (10 min)

Read [the full article](https://artificialintelligenceact.eu/article/50/). Paraphrase each of 50(1)–50(5) in one sentence in your own words — this is the forcing function.

Fill in section 5. The "obvious from the circumstances" exception from 50(1) is the one most Founding Designers get wrong; chapter 06 is explicit that it is narrow (clearly-labelled AI products meet it; embedded support widgets do not).

The "sub-clause most load-bearing" depends on product type:

- A chatbot / assistant → 50(1).
- An AI image / video / text / audio generator → 50(2).
- An image / video generator that produces real-person likenesses → 50(4) on top of 50(2).
- Anything with "clear and distinguishable at first interaction" ambiguity → 50(5).

Verify the enforcement date for your load-bearing clause from the [implementation timeline](https://artificialintelligenceact.eu/implementation-timeline/) <!-- needs-research: confirm current implementation-timeline page URL and phase dates --> page; most of Art. 50 applies from 2026-08-02 but confirm against the current page.

**Expected output:** Section 5 filled in, roughly 120 words. The five paraphrases are in your own words; the exception sentence is specific.

### Step 7 — Read and extract C2PA + CAI (10 min)

Open the [C2PA specification overview](https://c2pa.org/specifications/) <!-- needs-research: confirm current C2PA spec overview page URL --> and the [Content Authenticity Initiative "how it works" page](https://contentauthenticity.org/how-it-works). The extraction targets are the manifest shape, the signing chain, the three display states a reader should see (valid / unknown / failed), and the Art. 50 sub-clause C2PA implements.

Chapter 06 names the three states explicitly:

- **Valid signature** — signed by a known issuer, chain verifies, manifest is intact.
- **Provenance unknown** — the file has no C2PA data; the surface honestly says so rather than pretending.
- **Signature failed** — C2PA data present but verification failed (tampered, revoked, broken chain); the surface explains without alarm.

The Art. 50 link is specific: C2PA is one implementation of 50(2)'s machine-readable mark requirement. (It is not the only one — [SynthID](https://deepmind.google/technologies/synthid/) is a steganographic complement — but it is the current near-default for image / video artefacts.)

**Expected output:** Section 6 filled in, roughly 80 words.

### Step 8 — Optional skim of OpenAI Model Spec + Anthropic policies (15 min, skip if time-bound)

Open the [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/) and [Claude's Constitution / Constitutional AI page](https://www.anthropic.com/news/claudes-constitution). <!-- needs-research: confirm current Anthropic constitutional-AI page URL --> Both are supplementary references from chapter 01; chapter 05 cites them for refusal surface context.

The extraction target for each is one sentence on what the document *is for* (intended-behaviour document, not a product spec) and one sentence on how that surfaces in the product's refusal / safe-completion UX. Chapter 05 is explicit that *the model refuses, the product surfaces the refusal* — the Model Spec and constitutional-AI pages clarify what the model will and will not do, which in turn shapes what refusal surfaces the product needs to design for.

Chapter 01 defers deeper reads to [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) at level 40. The one-sentence "why deferred" prompt is where you capture that scope boundary.

**Expected output:** Section 7 filled in, or marked `skipped — will return`.

### Step 9 — Optional skim of NN/g AI topic (10 min, skip if time-bound)

Visit [the NN/g AI topic page](https://www.nngroup.com/topic/ai-machine-learning/) and skim the three most recent articles. NN/g is supplementary per chapter 01 — shorter pieces than PAIR, more applied than IBM. The extraction target is one article finding that would add a row to your notebook if NN/g were a primary reference.

**Expected output:** Section 8 filled in, or marked `skipped — will return`.

### Step 10 — Synthesise (15 min)

Return to the bottom of the notebook and complete the synthesis section:

- **The four references *differ in altitude*, in your own words.** Do not look at chapter 01's triangulation table. If you cannot restate the altitude distinction without looking it up, you did not internalise it. Target shape: "PAIR is the patterns altitude; HAX is the heuristics altitude; Apple HIG is the platform altitude; IBM is the principles altitude."
- **The triangulation discipline, in your own words.** Same rule. Target shape: "On a new surface, run it against each reference in turn — IBM at brief, PAIR at patterns, HAX at audit, Apple HIG at platform — rather than cherry-picking one as ammunition."
- **The single discipline these readings most sharpened for me.** Be specific. Not "I will cite sources more carefully" — "On the clause-extraction surface, I will show *quoted directly* vs. *paraphrased from* chips on every citation because PAIR's Attribution patterns and HAX G11 both demand the distinction, and because without it the user cannot tell retrieval citations from model-paraphrased citations." This is the sentence that makes the lab change your week.
- **Three questions these sources did not answer.** Real open questions — e.g., "How do I defend the decision to *hide* confidence against a CEO who sees a number as the professionalism signal?" or "Where does my product's deepfake policy live when Art. 50(4) is in scope but the engineering team has not shipped the SynthID-equivalent watermark?" These become seeds for a conversation with the CEO, the engineering counterpart on `ai-risk-engineer-learning`, or a chapter re-read.

**Expected output:** Synthesis section filled in with two own-words restatements, one specific discipline change, and three real open questions.

### Step 11 — Checkpoint (5 min)

Re-read the whole notebook end-to-end. Verify:

- [ ] Every "Core framing" is one sentence.
- [ ] Every "Founding-Designer implication" is specific enough to be actionable on *your current surface*.
- [ ] Every paraphrase of a 50(x) sub-clause is in your own words — it will diverge from the legal text intentionally.
- [ ] The three C2PA display states (valid / unknown / failed) each have one-line copy you could paste into a chapter-06 mockup.
- [ ] The synthesis section's two restatements do not use any phrase longer than five consecutive words from chapter 01 — if they do, you copied instead of internalising.
- [ ] The "single discipline" line names *one* change on *one* specific surface, not a list of three.
- [ ] The notebook is roughly 3–4 pages. If it is longer, your extractions are too long, not your reading too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Second-pass re-read in 30 days.** Schedule a 30-minute slot one month out to re-read the notebook. Update any entry that no longer rings true. The canonical references compound against real operating experience; if a month of running an AI-UX surface falsifies an extraction (most likely in the HAX under-application line or the Art. 50 sub-clause line), the notebook has done its job.
- **Pair-read with a peer.** Swap notebooks with a peer Founding Designer who read the same sources. The interesting finding is usually where you both extracted different "most load-bearing" principles from IBM, or different "most under-applied" guidelines from HAX — that is where your operating theories about AI-UX risk diverge.
- **Add a product-example column.** For every PAIR pattern, HAX guideline, and IBM principle in your notebook, add a one-line example from a real AI product you use this week ("Perplexity's numbered-citation chip is an implementation of PAIR Attribution plus HAX G11"). Builds a pattern-fluency sheet that is useful for the next heuristic audit (exercise-01).
- **Read the supplementary references in full.** The level-40 [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) track reads the OpenAI Model Spec and Anthropic policies more deeply. If your product's refusal surface (exercise-05) is already load-bearing, bring the deeper read forward. Note the depth split that chapter 01 draws with the level-40 track.
- **Decode three competitors' disclosure stacks.** Open three live AI products that generate image or text content, and reverse-engineer which Art. 50 sub-clauses each is honouring and where each is leaving a gap. This feeds directly into lab-03 if you run it next.

## What this lab is not

- It is not a book-review exercise. The point is specifically *extraction for a Founding Designer's own AI-UX practice*, not a general summary of each reference's work.
- It is not a substitute for the exercises. The six module exercises run the applied practice; this lab builds the reference material underneath it.
- It is not a legal interpretation of Article 50. The chapter is explicit: the design discipline is to produce clearly legible disclosure surfaces; the legal discipline is to interpret the regulatory requirement. Where a decision has legal consequences, bring legal into the review. The extraction notebook is your design-side reference, not your legal-side.
- It is not a one-time deliverable. The notebook is explicitly designed to be re-opened in 30 and 90 days when the field reality has pushed back on your extractions — especially the HAX under-application line and the Art. 50 "obvious from the circumstances" call, both of which change with product and regulatory drift.
