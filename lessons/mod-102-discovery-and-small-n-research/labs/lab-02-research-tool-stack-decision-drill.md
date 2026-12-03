# lab-02: Research-Tool-Stack Decision Drill

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair with a cross-check at the end).

## Objective

Walk the chapter-05 decision table against **eight concrete research scenarios**, pick a primary tool + method for each, name the secondary signal, and justify the choice in one sentence per scenario. Produce a short decision log that doubles as reference material next time a cofounder asks "which tool should we use for this?" in the middle of a weekly OST review.

The muscle this lab exercises is *not* interviewing or test-running (exercises 02 and 03 do that). It is the *earlier* step: given a research question, deciding which of Dovetail / User Interviews / Maze / Lookback / PostHog / FullStory to reach for, and — just as important — recognising when the question actually defers sideways to `startup-product-gtm-curriculum`.

## Prerequisites

- Read [chapter 05 — The Research-Tool Stack](../05-research-tool-stack.md) in full.
- Skim [chapter 01](../01-continuous-discovery-at-founding-scale.md) (for the five-category assumption-test list), [chapter 03](../03-five-user-usability-tests.md) (for the usability vs. desirability distinction), and [chapter 04](../04-small-n-analytics-and-session-replay.md) (for the triangulation discipline).
- A plaintext editor. The deliverable is a single Markdown file.

## What you will produce

One file: `tool-stack-decision-log.md`, roughly one page, structured per the steps below. Suitable to paste into a Notion page as the first entry of a running "which tool for which question" log you can grow over the next month.

---

## Steps

### Step 1 — Scaffold the decision log (5 min)

Create a working directory and scaffold the file.

```bash
mkdir -p ~/mod-102-labs/lab-02 && cd ~/mod-102-labs/lab-02
touch tool-stack-decision-log.md
```

Paste in the scaffold. The scenarios below are drawn from the chapters' running examples (meeting-notes agent, AI writing tool, AI Q&A product) plus a few generic shapes:

```markdown
# Tool-stack decision log

Chapter reference: `05-research-tool-stack.md` (decision table).
Secondary references: chapters 01 (assumption-test categories), 03 (lo-fi vs. hi-fi), 04 (triangulation legs).

## Scenario 1 — "Is the confidence pill UX earning its keep?"
Context: We shipped a per-sentence confidence indicator two weeks ago on the meeting-summary surface. We want to know whether users actually interact with it when confidence is low.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test (desirability / viability / feasibility / usability / ethics):
- Why this tool and not its neighbour (1 sentence):

## Scenario 2 — "Would users switch to our AI meeting-notes agent from a human notetaker?"
Context: Pre-launch; we have an MVP waitlist of ~30 users, none of whom are using the product yet. The CEO wants to know whether this is a real market before we spend six more weeks hardening the build.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour:

## Scenario 3 — "Where in the onboarding funnel are we dropping users?"
Context: Week 6 of launch. 40 weekly actives. Activation rate "looks like 35%" in PostHog but it moves ten points week to week.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour:

## Scenario 4 — "Which of two homepage copy variants converts better?"
Context: Pre-sign-up marketing page. We have an audience of ~200 visitors per week. We want a quick read before the Series A deck goes out next week.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour:

## Scenario 5 — "Does the refusal UX land, or do users bounce?"
Context: Our AI Q&A product refuses roughly 8% of queries for policy reasons. PostHog shows a 25% session drop-off within 60 seconds of a refusal event. We want to know why.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour:

## Scenario 6 — "Should the next tier be team-seat or usage-based?"
Context: The CEO is choosing between two pricing models for the paid plan. She wants evidence before Friday.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour — OR — why this defers sideways:

## Scenario 7 — "Do users understand what the new agent-trace panel is for?"
Context: The agent-trace panel is in Figma, not yet built. We have a three-screen prototype and want to know whether users read it as a debugger, a timeline, or something else.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour:

## Scenario 8 — "Why did the LinkedIn Ads campaign bring in 300 free trials that all churned in week 1?"
Context: Marketing ran a channel experiment. The acquired users all behave differently from organic users. Someone needs to figure out what happened.
- Primary method:
- Primary tool:
- Secondary signal:
- Assumption category under test:
- Why this tool and not its neighbour — OR — why this defers sideways:

## Cross-check summary
- Which scenarios defer sideways to `startup-product-gtm-curriculum`, and why:
- Which scenarios required **triangulation across two or more tools**, and why one tool alone would have been insufficient:
- Which single scenario was hardest to call, and what additional information would have made it easier:
- One tool I would remove from the stack if I could keep only three, and the trade-off I would accept:
```

**Expected output:** `tool-stack-decision-log.md` scaffolded with eight scenarios and a cross-check section, all prompts empty.

### Step 2 — Fill scenarios 1–4 (20 min)

Work through scenarios 1–4 in order. For each, decide on:

- **Primary method** — JTBD switch interview, lo-fi usability test, hi-fi usability test, unmoderated prototype, analytics + replay, fake-door landing page, etc.
- **Primary tool** — Dovetail, User Interviews, Maze, Lookback, PostHog / Amplitude / Mixpanel, FullStory. Pick one. Resist naming three; "it depends" is a non-answer for this drill.
- **Secondary signal** — the second leg of the triangulation (chapter 04). Which tool is checking the primary tool?
- **Assumption category** — desirability, viability, feasibility, usability, or ethics (chapter 01). If you cannot decide, you probably have the method wrong.
- **One-sentence justification** — specifically, *why this tool and not its neighbour*. Why Lookback and not Maze. Why Maze and not Lyssna. Why PostHog and not Mixpanel. The "not its neighbour" framing is the discipline — picking a tool is cheap; naming its neighbour and rejecting it is where the understanding lives.

Calibration anchors from chapter 05's decision table — use these to check your answers, but write your answers first:

- Scenario 1 is "Is the AI confidence / refusal / citation UX working?" → Moderated task on a working build in Lookback, with FullStory flagged sessions as the secondary signal. **Not** Maze — unmoderated tests cannot react to the actual model output. Category: usability.
- Scenario 2 is "Should we build this?" → JTBD switch interview in Lookback, with a fake-door landing page + analytics as the secondary signal. **Not** Maze (Maze cannot answer desirability). Category: desirability.
- Scenario 3 is "Where in the funnel are we losing users?" → Analytics (PostHog / Amplitude) + FullStory replay, with a Lookback follow-up with 3 users as the secondary signal. All three legs of the triangulation have to fire. Category: usability (or a feasibility question hiding as a usability one — be honest).
- Scenario 4 is "Which copy variant wins?" → Unmoderated A/B in Maze or Lyssna, with a PostHog event-level funnel at scale as the secondary signal. But flag the small-N caveat from chapter 04 — with 200 visitors per week, the A/B is still underpowered; the drill is to pick the tool and note the caveat, not pretend you have statistical significance.

Do not look at the anchors above until after you have filled scenarios 1–4 for yourself. Then compare. If you disagreed, write a one-sentence justification; disagreement with the anchor is fine as long as it is reasoned against chapter 05's decision table.

**Expected output:** Scenarios 1–4 filled in end to end; your justifications name a rejected neighbour tool, not just the chosen one.

### Step 3 — Fill scenarios 5–8 (20 min)

Scenarios 5–8 are harder. Two of them defer sideways to `startup-product-gtm-curriculum` and the drill is partly to *recognise* that. Chapter 05 is explicit that pricing, packaging, and channel questions are not the Founding Designer's scope, even when the evidence passes through research tools.

Calibration anchors — again, do not look until you have answered:

- Scenario 5 is the AI refusal UX question. → Moderated Lookback session on the working build, scripted to force a refusal; FullStory flagged-session trigger list extended to capture every refusal and the subsequent 60 seconds of behaviour; three Dovetail-tagged interview quotes from the last month as the qualitative leg. This is a pure chapter-04 triangulation. Category: usability + ethics (the refusal itself is correct; the *response to* the refusal is the usability question).
- Scenario 6 is pricing. **Defer sideways.** Log in Dovetail if evidence turns up tangentially during a JTBD interview, tag for the GTM peer, do not own the research design. Chapter 05's decision table has an explicit "Defer to GTM" row for pricing and for channels; chapter 01 reinforces it.
- Scenario 7 is a mental-model question on a lo-fi prototype. → Lo-fi usability test in Maze (if you want quick quant) or Lookback (if you want depth); Dovetail tag `confusion` across prior sessions as the secondary signal. **Not** a hi-fi build — the prototype is still Figma and you want to change it between users 2 and 3. Category: usability.
- Scenario 8 is a channel question with a retention tail. **Defer sideways** on the strategic call, but note that the *churn behaviour* in week 1 is a legitimate chapter-04 triangulation subject for the Founding Designer — the question "why did they churn" is a design-ready evidence question, while "which channel do we spend the next $10k on" is a GTM strategy question. Write the split explicitly.

Scenarios 6 and 8 are the subtle ones. Chapter 01 warns specifically against carrying GTM research — you will *see* the evidence during your own work, and the discipline is to route it, not own it.

**Expected output:** Scenarios 5–8 filled in; scenarios 6 and 8 explicitly flagged as deferrals (or partial deferrals), with a one-sentence routing note each.

### Step 4 — Cross-check (10 min)

Fill the cross-check section at the bottom of the log:

- **Which scenarios defer sideways** — list scenario numbers and one-sentence reasons each.
- **Which scenarios required triangulation across two or more tools** — list them. Chapter 04 argues that *every* pre-ship decision should pass the three-leg test; so almost every scenario should appear here. The ones that do not are ones where the question is cheap enough that a single tool is defensible (scenario 4 copy A/B, arguably).
- **Hardest call.** Honest answer. What additional information would have made the call unambiguous? Usually the answer is "knowing the live N" or "knowing whether the CEO already has an opinion on this."
- **One tool to remove.** The chapter argues the *roles* are stable but the *vendors* are substitutable. If budget forced you to drop one of the four tools (Dovetail / User Interviews / Maze / Lookback), which would you drop, and what substitute from chapter 05 would cover the role? Example answer: "Drop Maze; substitute Lyssna for unmoderated and absorb the longer session time of Lookback for any question I cannot answer in Lyssna." Trade-off: slower weekly cycle, better moderated-session depth.

**Expected output:** The cross-check section is a real self-audit of the eight calls, not a restatement of chapter 05.

### Step 5 — Checkpoint (10 min)

Re-read the whole log end-to-end. Verify:

- [ ] Every scenario names exactly one primary tool. Not two, not "either".
- [ ] Every scenario names a rejected neighbour tool in the justification, not just the chosen one.
- [ ] Every scenario names one of the five assumption categories from chapter 01.
- [ ] At least one scenario is a `defer sideways` call, with explicit routing to `startup-product-gtm-curriculum`.
- [ ] The cross-check section names a real "hardest call" with a real "what-would-have-helped" answer.
- [ ] The whole log fits on one page (roughly 500–800 words). If it is longer, your justifications are too long, not your reasoning too deep; compress.

If any checkbox fails, go back and tighten before counting the lab as complete.

---

## Stretch

- **Pair cross-check.** Swap logs with a peer Founding Designer. The interesting finding is usually where you both chose different tools for the same scenario — that is where your tool-fit instincts diverge. Discuss one scenario where you disagreed until you can describe what evidence would settle it.
- **Add two scenarios from your current work.** The eight scenarios above are canonical; the ninth and tenth are yours. Running the drill on real questions you have open this week is the point of the lab compounding into your practice.
- **Build the live decision page.** Lift the eight scenarios + your two into a real Notion or Linear doc called "tool-stack decisions." Add a column: *what we actually did*. Over the next month, fill it in. In six weeks, audit the delta between what the lab recommended and what the team actually did — that delta is either a tooling gap or a discipline gap, and both are worth naming.
- **Reverse the drill.** Pick one of the four tools (say, Lookback) and list *every* scenario shape it is the right answer for. Then list every scenario shape it is the *wrong* answer for. This is the complement of the drill above and produces a usable tool-selection cheat sheet.

## What this lab is not

- It is not exercise 05 (evidence to design brief). Exercise 05 integrates the full evidence trail. This lab exercises the much earlier step of picking the tool — before any evidence has been collected.
- It is not a procurement guide. The lab assumes chapter 05's four-tool stack is the default; if your team has different vendors (Condens for the repository, Respondent for recruitment, Lyssna for unmoderated, Zoom for moderated), substitute those in. The *roles* are what the drill is about, not the specific SKUs.
- It is not a one-time deliverable. The decision log is explicitly designed to grow — add scenarios as they arise in real weeks, and re-audit the earlier ones quarterly.
