# lab-03: Write a Design Decision Record and Run Delayed Self-Critique

**Estimated duration:** 60 minutes active + a scheduled 30-minute follow-up ~72 hours later.

**Mode:** Guided, hands-on, individual (follow-up slot should be on the calendar before you start).

## Objective

Produce one real **design decision record (DDR)** using chapter 03's template, then — three days later — run a **delayed self-critique** against it using the method chapter 03 proposes. Together they instantiate two of the five parts of the design-of-one operating contract: *legibility* (DDR artifact) and *critique practice* (delayed self-critique).

Exercise 04 writes the operating contract. This lab does the *work* the contract commits you to, on a single decision, so the rituals are a muscle you have exercised at least once before you ship them.

## Prerequisites

- Read chapter 03 — [The Design-of-One Operating Contract](../03-design-of-one-operating-contract.md) — in full, paying particular attention to Part 3 (critique practice) and Part 5 (legibility).
- A **real design decision** you have made in the past 30 days, or a current one you are about to make within the next 24 hours. The decision does not have to be at a startup — it can be from a freelance project, a personal project, a portfolio case, or a hypothetical you can construct in enough detail to argue about. Guidance on sizing in step 1 below.
- A plaintext editor. The DDR file is Markdown.
- A calendar app. **Before you begin**, block a 30-minute slot roughly 72 hours out and label it `lab-03 delayed self-critique`. If you cannot schedule the slot, do not start the lab — the delayed re-read is the point.

## What you will produce

Two files:

1. `ddr-001-<short-decision-slug>.md` — the design decision record, written in step 2.
2. `ddr-001-critique.md` — the delayed self-critique note, written in step 6.

Each is under one page. Both suitable to post into a real Notion page or Linear doc as the first entries of your actual legibility practice.

---

## Steps

### Step 1 — Choose a decision at the right size (10 min)

The hardest part of this lab is sizing. Chapter 03 names the DDR as a 2-page artifact for "structurally load-bearing" decisions — specifically brand direction, pricing-page architecture, design-system component promotion, and similar. Pick a decision at that altitude. Examples of good sizes:

- "Should the pricing page use a 3-tier or usage-based layout?"
- "Does the agent trace UI live inline with chat or on a separate canvas?"
- "Do we introduce a dedicated `Card.Elevated` variant or keep elevation as a prop?"
- "Does the empty-state illustration move into the design system, or stay bespoke per surface?"

Examples of *wrong* size:

- "What padding should the button use?" (visual-detail; no DDR needed per chapter 03.)
- "Should we pivot the product?" (business-model-level; not a design decision, belongs with the CEO per chapter 01.)

Write the decision at the top of a fresh file:

```bash
mkdir -p ~/mod-101-labs/lab-03 && cd ~/mod-101-labs/lab-03
```

```markdown
# DDR-001 — <short decision slug>

**Decision in one sentence:** <the actual question, phrased as a decision>
```

**Expected output:** One file with a decision statement that passes the "load-bearing but a design call" test.

### Step 2 — Write the DDR body using the chapter-03 template (25 min)

Chapter 03 defines a short DDR template: *Context. Options considered. Decision. Trade-offs. Review date.* Fill each in. A working shape:

```markdown
## Context
<2–4 sentences. What is the surface, what stage is the startup at, what forced this decision this week?>

## Options considered
1. <Option A, named in one phrase>
   - Pros:
   - Cons:
2. <Option B>
   - Pros:
   - Cons:
3. <Option C — optional. Include a third only if it is real; three forced options is worse than two real ones.>
   - Pros:
   - Cons:

## Decision
<One paragraph. Which option, by whom, on what date. If you are the Decider per chapter 03's decision rights matrix, say so. If a cofounder is the Decider, say so and name them.>

## Trade-offs
<2–4 bullets. The specific things this decision costs you that the losing options would not have. Be honest — "no trade-offs" is almost always wrong.>

## Review date
<A specific date, 30–60 days out. The date you will re-open this DDR and ask "was this still the right call?">
```

Three rules to hold yourself to while writing:

- **The options section has to include a losing option you took seriously.** If the "other options" are strawmen, the DDR is performance, not reasoning. Future-you cannot tell whether past-you considered the alternatives unless past-you wrote them down fairly.
- **The decision section names a Decider by name.** "The team decided" is not legible; "I decided, with CEO consulted on [date]" is.
- **The review date is a real calendar date, not "later" or "when we scale."**

**Expected output:** `ddr-001-<slug>.md` is complete, under ~500 words, with all five sections filled in and the review date set.

### Step 3 — Add the decision tag (5 min)

Chapter 03's async/sync defaults section specifies decision tags of the form `DECIDE(@name, by [date]): [question]`. Even for a decision you are making alone, add one at the top of the DDR to practise the syntax:

```markdown
`DECIDE(@self, by <YYYY-MM-DD>): <short decision question>` → **Resolved** in the Decision section below on <YYYY-MM-DD>.
```

**Expected output:** The DDR opens with a decision-tagged line that is now marked resolved. The syntax should be identical to how you would use it in a real team channel.

### Step 4 — Save, timestamp, do not re-read (5 min)

Save the file, note the current timestamp at the bottom of the DDR as a comment, and close it. Do not re-read. The whole point of delayed self-critique is that your visual and verbal memory of this file has to decay before the critique is meaningful.

```markdown
<!-- Drafted: YYYY-MM-DD HH:MM local time. Do not re-open before <YYYY-MM-DD, 72h out>. -->
```

Set a calendar reminder for the slot you booked in prerequisites.

**Expected output:** DDR saved, calendar reminder confirmed, file closed.

### Step 5 — Wait 72 hours

This step is not optional. Chapter 03's delayed self-critique practice works *because* of the delay — your visual memory has to reset. If you cannot wait 72 hours, do not run the critique on 24 hours or 12; postpone the slot and come back when you can give it the full gap.

During the wait, do not look at the file. If you cannot resist, move it into an archive folder or close the editor tab.

**Expected output:** Time passes.

### Step 6 — Run the delayed self-critique (20 min)

At the scheduled slot, open the DDR cold. Spend the first 5 minutes reading it as if a peer wrote it — specifically, as if you were an external peer-circle critique member (chapter 03, section 3a). Then open a second file:

```bash
cd ~/mod-101-labs/lab-03
touch ddr-001-critique.md
```

Fill it with:

```markdown
# DDR-001 critique note (delayed self-critique, +72h)

**Reviewed:** YYYY-MM-DD, approx 72h after draft.

## What the DDR gets right (2–3 bullets)
- 

## What the DDR gets wrong, misses, or glosses over (2–4 bullets)
- 

## Options the DDR did not consider that I now see (0–2 bullets)
- 

## If I had to decide again today, would I decide the same way?
<Answer: Yes / No / Qualified yes. One paragraph explaining — specifically what in the DDR would have to change to flip the answer.>

## Changes I will make to the DDR
- 

## What this delayed-critique round taught me about the DDR process itself
<2–3 sentences. The meta-finding — this is the part that compounds across DDRs.>
```

Three rules while writing the critique:

- **Craft-first, not strategy debates.** Chapter 03's external peer-circle rule applies here too — do not re-prosecute whether the decision should have been made. Critique how the artifact *reasons*, not whether you like the outcome.
- **The "what I now see" section is the one most people skip.** It is also where the delay pays off. If it is empty, you did not actually wait long enough.
- **Apply the changes.** Open `ddr-001-<slug>.md` and edit it. The DDR is a living document; critique only counts if it is reflected back.

**Expected output:** `ddr-001-critique.md` is complete, and the original DDR file has been edited based on the critique. If the critique did not surface at least one change to the DDR, the delayed-critique practice did not land — chapter 03 says critique that produces no edits is doing a different job than critique.

### Step 7 — Checkpoint (5 min)

End-of-lab verification:

- [ ] `ddr-001-<slug>.md` has all five sections (Context, Options, Decision, Trade-offs, Review date), a decision tag, and a review date that is a real calendar date.
- [ ] The Options section includes a losing option you took seriously.
- [ ] The Decision section names a Decider by name.
- [ ] `ddr-001-critique.md` was written at least 72 hours after the DDR draft timestamp.
- [ ] The critique note includes a `Yes / No / Qualified yes` answer to "would I decide the same way today?"
- [ ] The DDR has been edited at least once based on the critique.
- [ ] Both files together are under 2 pages.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Repeat weekly for a month.** Chapter 03 names Thursday as the natural slot for delayed self-critique in the weekly cadence. Run this lab's loop every Thursday for 4 weeks against four different decisions, and track whether the critique notes shorten (you internalise the pattern) or lengthen (you find more).
- **Engineer-as-reviewer pass.** Chapter 03 names the frontend engineer as a first-class reviewer during handoff. Share the DDR with the engineer who would implement it, and add a short section at the bottom capturing their feedback. This is a second substitute for peer critique running in parallel with your delayed self-critique.
- **External peer-circle dry run.** If you have one peer Founding Designer willing to pair, bring both the DDR and the critique note to them cold. Ask them to find the one thing both you and your delayed self missed. This is a 20-minute version of the standing peer-circle call chapter 03 describes.

## What this lab is not

- It is not a decision-making framework course. The DDR is a legibility artifact; the question of *how to decide* is a separate (and broader) skill.
- It is not exercise 04. Exercise 04 writes the operating contract that commits you to running DDRs and delayed self-critiques at a cadence. This lab runs the loop once, end-to-end, so when the contract commits you to it, the first ten iterations are not unknown territory.
- It is not a Figma exercise. The DDR is text; if your decision truly requires visuals, inline frames or screenshots, but keep the prose load-bearing — a DDR that is three embedded Figma frames and one sentence is a Figma file, not a decision record.
