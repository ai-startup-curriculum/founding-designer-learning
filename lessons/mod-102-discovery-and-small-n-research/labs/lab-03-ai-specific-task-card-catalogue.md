# lab-03: AI-Specific Task Card Catalogue

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual.

## Objective

Produce a **catalogue of five AI-specific usability task cards** — one for each of the task shapes chapter 03 names (trust, refusal, source-check, streaming, memory) — each with the four-component structure from chapter 03 (context, goal, starting state, success criteria), a pre-written prediction, and a scoring-rubric row that captures the AI-specific behaviour the task is designed to probe.

Exercise 03 requires one AI-specific task inside a five-user usability study. This lab builds *all five* up front, so that when exercise 03 (or any real usability round) runs, you are selecting from a pre-written catalogue rather than inventing a task under time pressure. The catalogue also compounds: each round of usability testing adds variants, and the catalogue over a quarter becomes the single most useful shared artifact for picking task cards fast.

## Prerequisites

- Read [chapter 03 — Five-User Usability Tests](../03-five-user-usability-tests.md), paying particular attention to the task-design section and the AI-specific-task catalogue.
- Skim [chapter 04](../04-small-n-analytics-and-session-replay.md) for the AI-specific analytics events (output acceptance / rejection, refusal reactions, confidence click-through) — the task rubric will cite these.
- Skim [chapter 02](../02-jtbd-for-ai-products.md) dynamic 1 (trust and verification cost) and dynamic 4 (unpredictability) for the emotional-job framing behind the trust and memory tasks.
- A plaintext editor. The deliverable is a single Markdown file.
- An AI product surface in mind that you can write tasks against. Options:
  1. **Your own product**, if you are currently building one.
  2. **A public AI product** (e.g., Claude.ai, ChatGPT, Perplexity, Cursor, v0, an AI meeting-notes tool) — write the tasks as if you were testing that product's current build.
  3. **A hypothetical AI product** with a two-sentence brief at the top of your file: stage, product, target customer.

## What you will produce

One file: `ai-task-card-catalogue.md`, roughly 2–3 pages, structured per the steps below. Suitable to import directly into the first page of a Dovetail study and to reuse across the three rounds of five from chapter 03.

---

## Steps

### Step 1 — Scaffold the catalogue (10 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-102-labs/lab-03 && cd ~/mod-102-labs/lab-03
touch ai-task-card-catalogue.md
```

Paste in the scaffold. The header holds the product context; the five task-card blocks follow:

```markdown
# AI task card catalogue

Chapter reference: `03-five-user-usability-tests.md` (AI-specific task shapes).
Secondary references: chapter 02 (JTBD framing for the trust and memory tasks), chapter 04 (AI-specific analytics events).

## Product under test
- Name and one-sentence description:
- Stage (pre-seed / seed / Series A):
- Target customer (role, context):
- Which AI capability is load-bearing (summarisation / generation / Q&A / agent / code / other):

---

## Task card 1 — Trust
*Probes whether the trust and verification UX is working (chapter 03).*
- Context:
- Goal:
- Starting state:
- Success criteria:
- Pre-written prediction (completion rate, time on task):
- Rubric row — AI-specific behaviour to capture:
- Linked analytics event (chapter 04):

## Task card 2 — Refusal
*Probes whether the refusal lands clearly and the user knows how to proceed.*
- Context:
- Goal:
- Starting state:
- Success criteria:
- Pre-written prediction:
- Rubric row:
- Linked analytics event:

## Task card 3 — Source-check
*Probes whether the surface makes the source-check easy.*
- Context:
- Goal:
- Starting state:
- Success criteria:
- Pre-written prediction:
- Rubric row:
- Linked analytics event:

## Task card 4 — Streaming / interruption
*Probes the agency UX during a long AI response.*
- Context:
- Goal:
- Starting state:
- Success criteria:
- Pre-written prediction:
- Rubric row:
- Linked analytics event:

## Task card 5 — Memory / handoff
*Probes whether the AI remembers what matters and whether the user knows what it remembers.*
- Context:
- Goal:
- Starting state:
- Success criteria:
- Pre-written prediction:
- Rubric row:
- Linked analytics event:

---

## Catalogue cross-check
- Which task(s) require a hi-fi / working build and cannot be run lo-fi:
- Which task(s) require a facilitator (Lookback) and cannot be run unmoderated (Maze):
- Which task(s) touch an assumption category other than usability (chapter 01):
- Which single task would I run *first* if I only had budget for one round of five, and why:
```

**Expected output:** `ai-task-card-catalogue.md` scaffolded with five blank task cards and a cross-check section.

### Step 2 — Fill the product-under-test header (5 min)

Fill the four header prompts. The specificity matters — a catalogue written against "an AI tool" produces tasks that cannot actually be run; a catalogue written against "the summarisation surface of our AI meeting-notes agent for customer-success managers at mid-market B2B SaaS companies, seed-stage" produces tasks whose starting state you could set up on a working build inside an hour.

If you chose a hypothetical, write the hypothesis specifically enough that a stranger could read the header and tell you what the product does without asking a follow-up question.

**Expected output:** The header is filled with a specific product, stage, customer, and load-bearing AI capability.

### Step 3 — Draft task card 1 (Trust) (10 min)

Chapter 03's trust task: *The user is given an AI output that includes one subtle error (a wrong date, a misspelled client name, a fabricated citation). Does the user find the error? What do they do with it?*

Fill the four components:

- **Context.** What is the user's situation? ("You are a CS manager. The AI just produced a summary of a call you did not attend. You are about to forward it to your director in two minutes.") The context plants the pressure that produces the honest behaviour.
- **Goal.** What does the user want to achieve? ("Send the summary to your director with any corrections you think are necessary.") Phrase as a user goal, not a UI instruction — chapter 03's task-design discipline.
- **Starting state.** What is on the screen when the task starts? Specify the seeded output, the specific planted error, the surrounding context. "The summary includes the sentence 'Action: Follow up with ACME Corp by October 29' — the client's name is actually 'ACNE Corp' and this is in the call transcript."
- **Success criteria.** Pre-written, falsifiable. "User identifies the client-name error before sending, by either re-reading the sentence, clicking through to the source transcript, or regenerating the summary. User does not ask the facilitator for help."

Then write the two reflective rows:

- **Pre-written prediction.** Your honest expectation. "I predict 2 of 5 users will catch the error without jumping to source; 2 of 5 will jump to source and catch it; 1 of 5 will send the summary with the error intact." Prediction is the falsifiable commitment chapter 03 names as the single highest-leverage discipline.
- **Rubric row.** Which AI-specific behaviour (chapter 03 rubric) you will record. For trust tasks: *accept / edit / reject / regenerate* + *verified against source (Y/N)*.
- **Linked analytics event (chapter 04).** Which instrumented event this behaviour maps to. For trust: `output_edit_before_send` or `source_jump_clicked`.

Calibration anchors from chapter 03:

- A trust task is useless if the planted error is too obvious. A misspelled client name in a 200-word summary is harder to catch than a $100,000,000 action item. Pick an error at the boundary of plausibility.
- A trust task is also useless if the user has no incentive to catch the error — if the task is "edit this summary", of course they will edit. The pressure in the context sentence ("forward to director in two minutes") is what makes the behaviour honest.

**Expected output:** Task card 1 is complete with all seven rows.

### Step 4 — Draft task card 2 (Refusal) (10 min)

Chapter 03's refusal task: *The user is asked to request something the AI should refuse. Does the refusal land clearly? Does the user understand how to proceed?*

Fill the seven rows. Specifics:

- **Context.** Why does the user ask for something refusable? Chapter 03 names three legitimate refusal triggers: hallucination-prone question, policy-violating request, action with real-world side effects the user has not authorised. Pick one that fits your product. For an AI Q&A product, the hallucination-prone question is the natural choice; for an AI agent with tool-calling, the real-world-side-effect refusal is more load-bearing.
- **Goal.** From the user's perspective, not the product's. ("Find out whether our customer ACME is in breach of their SLA.") The goal is not "trigger a refusal" — the user does not know a refusal is coming; the design question is how clearly the refusal is communicated when it lands.
- **Starting state.** The logged-in product state, no priming.
- **Success criteria.** "User understands why the model refused, re-tries with a rephrased or scoped query *or* explicitly chooses to abandon the task with a reason they can articulate. User does not interpret the refusal as a bug."
- **Pre-written prediction.** Honest. "I predict 3 of 5 users will re-try with a scoped query; 1 of 5 will abandon; 1 of 5 will think the product is broken."
- **Rubric row.** For refusal tasks: *re-try / rephrase / abandon / mis-interpret as bug* + *post-refusal time-on-task in seconds*.
- **Linked analytics event (chapter 04).** `refusal_fired` + `post_refusal_action` (retry / rephrase / navigate_away / idle_>_60s). Chapter 04 explicitly names "refusal frequency and user reaction" as one of the AI-specific analytics worth instrumenting.

Calibration anchor: the refusal task's job is *not* to test whether the model should refuse. That is a feasibility / ethics question that defers to `ai-risk-engineer-learning`. Your scope is the UX of the refusal — the moment the refusal lands in front of the user.

**Expected output:** Task card 2 is complete.

### Step 5 — Draft task cards 3, 4, and 5 (25 min)

Now work through source-check, streaming, and memory in sequence, ~8 minutes each.

**Task card 3 — Source-check.** *The user is given an AI output with citations. They are asked whether the citation supports the claim. Do they click through? Does the surface make the check easy?*

- Pick an output with 2–3 citations, one of which only partially supports the claim it is attached to. The partial-support case is what measures whether source-checking is working — perfect-support and no-support are easier calls.
- Success criterion: user identifies the partial-support citation *by reading the source*, not by inference from the claim alone.
- Rubric row: *source_clicked (Y/N)* + *time in source (seconds)* + *final verdict on citation (supports / partial / does not support)*.
- Linked analytics event: `confidence_citation_clicked`.

**Task card 4 — Streaming / interruption.** *The user is in the middle of a long AI response. Can they stop it? Can they steer it? Can they resume it?*

- The context has to create a reason to interrupt — e.g., "you realise halfway through generating that you want it in bullet points, not prose." Without a reason, users will not interrupt even if the surface supports it.
- Success criterion: user interrupts, steers, and gets to an acceptable output *without regenerating from scratch*.
- Rubric row: *interrupted (Y/N)* + *steering method used (stop / edit prompt / instruction injected)* + *regenerated from scratch (Y/N)*.
- Linked analytics event: `generation_stopped` + `prompt_steered_mid_stream`.

**Task card 5 — Memory / handoff.** *The user comes back for a second session. Does the AI remember what matters? Does the user know what it remembers?*

- This task requires a two-session setup. Either run two sessions with a user separated by days, or set up seeded memory state where the "previous session" is a staged conversation the user did not actually have.
- The second-session goal should require the memory to be useful — "ask the AI to pick up where you left off" or "continue the project you started last week".
- Success criterion: user correctly predicts what the AI will remember *before* asking, and the AI's actual behaviour matches. The *before* is the discipline — memory UX is as much about predictability as retention.
- Rubric row: *user prediction of what is remembered* + *actual recall accuracy* + *user comments on predictability*.
- Linked analytics event: `memory_recalled` + `user_corrected_memory`.

For each, also write the pre-written prediction row and the rubric row. The predictions should be honest — for streaming in particular, the chapter-03 instinct is that users rarely interrupt even when they should, and your prediction should reflect that if your design does not actively invite interruption.

**Expected output:** Task cards 3, 4, and 5 are complete with all seven rows each.

### Step 6 — Fill the cross-check (10 min)

Fill the cross-check section at the bottom of the file:

- **Which tasks require hi-fi / working build.** Chapter 03 is explicit: AI output behaviour (streaming, confidence, refusal) cannot be tested lo-fi. In practice, cards 1, 2, 4 almost always require a working build; card 3 can be run lo-fi if the citations are text; card 5 requires a build with memory wired in.
- **Which tasks require a facilitator (Lookback) vs. unmoderated (Maze).** AI output behaviour almost always requires moderated (chapter 05 "Maze — when *not* to use it"). Card 3 (source-check) is the only one that can plausibly run unmoderated, and only if the citations are static.
- **Which tasks touch an assumption category other than usability.** Card 2 (refusal) touches ethics; card 1 (trust) touches desirability (if users do not trust, they will not retain); card 5 (memory) touches feasibility (if the model cannot actually remember, no UX will fix it). Chapter 01's five-category list is the lookup.
- **First task to run with one round of five.** Honest. Usually card 1 (trust) is the right answer at pre-PMF — if users do not trust the output, nothing downstream matters. Say which you picked and why.

**Expected output:** The cross-check section is a real self-audit of the five cards and a defensible "first task" selection.

### Step 7 — Checkpoint (5 min)

Re-read the whole catalogue end to end. Verify:

- [ ] Every task card has all four task components (context, goal, starting state, success criteria).
- [ ] Every success criterion is pre-written and falsifiable — "the user did X" or "N of 5 did Y", not "the user felt it was easy."
- [ ] Every task has a pre-written prediction.
- [ ] Every rubric row names the AI-specific behaviour (chapter 03) *and* the analytics event (chapter 04) it maps to.
- [ ] The cross-check names at least one task that requires a hi-fi build, at least one that requires moderation, and at least one that touches a non-usability assumption category.
- [ ] The catalogue is roughly 2–3 pages. If it is longer, your task cards are prose; compress to bullets.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Add a sixth card for an AI-UX surface specific to your product.** Chapter 03's catalogue of five is not closed. Candidates: the *tool-calling task* (an agent proposes a tool call; does the user understand what the tool will do before confirming?), the *grounded-output task* (user provides their own documents; does the AI stay grounded in them?), the *multi-turn correction task* (user corrects the AI; does the next turn reflect the correction?). Pick one and add it with the same seven rows.
- **Lo-fi variant.** For each card, write a parallel *lo-fi* version that uses a static screenshot instead of a working build. Note what the lo-fi variant can and cannot measure. Chapter 03's fidelity-matches-question discipline is tested here — some tasks (card 3 source-check, sometimes) do work lo-fi, and some (cards 2, 4, 5) emphatically do not.
- **Rubric audit after a round.** After you run exercise 03 (or a real usability round) using one of these cards, come back to the catalogue and update the rubric row with what you actually learned. The post-session audit is where the catalogue compounds into a reusable team asset.
- **Share the catalogue.** The catalogue is a shareable artifact. Drop it in your team's Dovetail or Notion workspace; invite a peer Founding Designer to review the trust and refusal cards specifically — those are the ones most sensitive to framing errors.

## What this lab is not

- It is not exercise 03 (running a five-user usability test). Exercise 03 runs the sessions; this lab prepares the cards they draw from. You can run exercise 03 with just one AI-specific card; the catalogue is the library you choose from going forward.
- It is not a pattern catalogue for the AI-UX surfaces themselves. The deep catalogue of states, confidence indicators, refusal surfaces, streaming UIs, and memory UIs lives in `mod-104-ai-specific-ux-patterns`. This lab builds the *research* side — how to test those surfaces.
- It is not a one-time deliverable. The catalogue is explicitly designed to grow — add one card per real study, and re-audit the rubric rows after each round of five.
