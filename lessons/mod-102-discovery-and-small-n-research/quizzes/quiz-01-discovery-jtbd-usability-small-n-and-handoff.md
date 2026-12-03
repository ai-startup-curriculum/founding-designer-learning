# quiz-01: Discovery, JTBD, Usability, Small-N Analytics, and Evidence Handoff

**Estimated effort:** 15–20 minutes

Covers all six chapters of `mod-102-discovery-and-small-n-research`. Each question tests understanding, not recall of wording. Pick the single best answer. Answer key with chapter citations is at the bottom.

---

## Q1 — What makes discovery "continuous" rather than episodic

Chapter 01 names three structural commitments without which "continuous discovery" is marketing, not practice. Which combination is correct?

- A. A dedicated UX researcher, a quarterly report, and a steering-committee roadmap review.
- B. Weekly customer touchpoints, a living opportunity solution tree, and assumption testing before build.
- C. A monthly interview wave, a persona library, and a prioritised backlog of validated features.
- D. A biweekly discovery sprint, a Figma prototype gallery, and a Jobs-to-be-Done survey panel.

---

## Q2 — The fallback when the weekly interview falls through

Chapter 01's compression 2 reserves a 60-minute weekly interview slot on the calendar. The recruited participant for this week has just no-showed. According to the chapter, what is the correct response?

- A. Cancel the slot and reschedule when a participant is confirmed — the calendar time has no value without a live user in it.
- B. Fill the slot by running an impromptu internal design review with a cofounder, since the time is already reserved for research work.
- C. Use the slot to watch one FullStory session replay from the preceding seven days and treat it as a silent touchpoint, so the practice survives the no-show.
- D. Move the weekly cadence to biweekly for the month, because weekly cadence cannot survive recruitment variance at founding stage.

---

## Q3 — What a Founding Designer does not carry

A CS manager, mid-JTBD interview, says "honestly I'd pay anything for this tool." Chapter 01 places pricing-strategy and lifecycle research in the sideways-deferral column. What is the chapter's instruction for this piece of evidence?

- A. Add a pricing-strategy node to the opportunity solution tree and run an assumption test on willingness-to-pay next week.
- B. Log the quote in Dovetail tagged for the GTM peer and continue on the designer's scope; pricing strategy lives in `startup-product-gtm-curriculum`.
- C. Hand the quote to the CEO verbally in the next 1:1 — pricing evidence belongs in a private channel until packaging is finalised.
- D. Ignore it — a single quote about willingness-to-pay is noise and does not meet the three-legs-of-evidence bar.

---

## Q4 — The verification tax and what to design for

Chapter 02 describes trust and verification cost as an emotional job that the deterministic predecessor did not create. A user tells you "I paste the AI-generated formula into Google Sheets, then re-read it twice and change one word before I run it." Which interpretation does the chapter argue for?

- A. The functional job "produce a working formula" is incomplete; the user is doing extra work the product should automate.
- B. The emotional job is "feel confident enough to send this"; the design response is to invest in confidence cues, source citation, and jump-to-source — the trust UX is where the emotional job gets paid.
- C. The user is a poor fit for the product; segment them out and target users who accept outputs unchanged.
- D. The functional job has shifted to "edit AI output"; the roadmap should optimise the editing surface and de-prioritise generation quality.

---

## Q5 — The job the deterministic predecessor never had

Chapter 02 names four AI-specific dynamics that shift the emotional / social job load. A participant tells you: *"I never wrote one-pagers before because they would have taken four hours. Now I draft one for every Monday meeting."* Which dynamic is this an instance of?

- A. The trust and verification cost.
- B. The "cheating" / credit dynamic.
- C. New latent jobs that only the AI version makes possible.
- D. The unpredictability emotional response.

---

## Q6 — What distinguishes an outcome from a job

Chapter 02 argues that JTBD alone describes *what the customer is trying to accomplish* and outcome mapping (Ulwick) turns that into *measurable desired outcomes*. Which of the following is a correctly-phrased desired outcome under the chapter's rules?

- A. Produce a shareable meeting summary.
- B. Help users forward accurate meeting summaries to their directors.
- C. Minimise the likelihood that a client name is misspelled in the summary.
- D. Make summaries that users feel confident about.

---

## Q7 — Matching fidelity to the question

Chapter 03 argues that prototype fidelity should match the research question. For which of the following questions is a lo-fi Figma prototype the *wrong* tool?

- A. Does the user understand what this surface is for?
- B. Does the user know where to click first on the main screen?
- C. Does the AI-specific streaming / refusal behaviour land as intended?
- D. Does the mental model match the task ("this is a chat"; "this is a form")?

---

## Q8 — Three rounds of five, not one round of fifteen

Chapter 03 explicitly argues against collapsing three rounds of five users into one round of fifteen. What is the chapter's stated reason?

- A. Fifteen users in one round take longer to recruit than five, and the schedule cost outweighs the extra signal.
- B. Statistical power at N=15 is still below the threshold needed for a confident claim, so the extra ten users do not buy you anything.
- C. The compounding happens *between* rounds — you redesign after five, which reveals and fixes problems the next round can no longer see. One round of fifteen cannot do that.
- D. Participant fatigue in a long round degrades data quality after roughly five users.

---

## Q9 — Counts, not percentages

Chapter 04 says to show "2 of 5" rather than "40%" below ~50 weekly active users. Which of the following best captures the chapter's reason?

- A. Percentages are harder for a founding team to read than counts, so counts beat percentages on readability alone.
- B. Percentages at small N look like precise measurements they are not and lead to shipping decisions the data does not support; counts resist that over-interpretation.
- C. Analytics tools under-report the denominator at small N; writing the count exposes the under-reporting.
- D. Counts are easier to compare week-over-week because the numerator moves on integer steps.

---

## Q10 — Finding vs. question under triangulation

Chapter 04's triangulation discipline requires quantitative, behavioural (replay), and qualitative legs for any pre-ship decision. The funnel shows a 40% drop at "connect calendar"; session replay shows nothing unusual; no user has mentioned the step in any interview or support ticket. According to the chapter, what is the correct response?

- A. Ship a redesign of the "connect calendar" step — a 40% drop is load-bearing by itself.
- B. Treat the drop as a *question*, not a finding; investigate (funnel definition, event coverage, background process) before any design change.
- C. Run a Maze unmoderated test on the "connect calendar" step to generate the missing qualitative leg.
- D. Record the drop as a finding on the OST under a new opportunity and brief next week's sprint against it.

---

## Q11 — Picking the wrong tool for a desirability question

A founder runs a Maze unmoderated prototype with 20 participants and reports "72% of users completed the task, so the feature is desirable." According to chapter 05, what is the correct critique of this inference?

- A. 72% is below the chapter's stated desirability threshold of 80%, so the test failed on its own terms.
- B. Maze cannot answer desirability — it can tell you whether users can *operate* a surface, not whether they *want* it. Desirability belongs with a JTBD switch interview in Lookback or a fake-door landing page.
- C. 20 participants is below Maze's minimum valid N; the test should be re-run with at least 40 before any inference is drawn.
- D. Unmoderated tests over-report completion because panel participants are incentivised to finish; the real figure is probably closer to 40%.

---

## Q12 — The role of each tool in the four-tool stack

Chapter 05 argues that mixing roles between the four tools (Dovetail / User Interviews / Maze / Lookback) almost always produces a worse outcome than keeping them in lane. Which pairing of role → tool is correct?

- A. Research repository → Maze; recruitment → Lookback; unmoderated tests → Dovetail; moderated sessions → User Interviews.
- B. Research repository → Dovetail; recruitment → User Interviews; unmoderated tests → Maze; moderated sessions → Lookback.
- C. Research repository → User Interviews; recruitment → Dovetail; unmoderated tests → Lookback; moderated sessions → Maze.
- D. Research repository → Notion; recruitment → LinkedIn; unmoderated tests → Figma; moderated sessions → Zoom.

---

## Q13 — When a kill is cleaner

Chapter 06 argues that kill notes are easier to write when a specific thing is in place before the bet starts. Which is it?

- A. A majority vote across the founding team, so the kill is not a single person's call.
- B. A pre-stated set of kill criteria inside the roadmap bet, so a kill is *a decision honouring an earlier decision*, not a reversal.
- C. A written sunset-communication template, so the user-facing kill message is already drafted when the trigger fires.
- D. A second concurrent bet already producing results, so the team has a visible alternative to redirect toward.

---

## Q14 — Why the brief without a measurement plan fails

Chapter 06's design-brief template has a measurement-plan section (section 7). The chapter names an anti-pattern where the section is omitted. What specifically breaks when the brief ships without it?

- A. The brief fails the 15-minute CEO audit, because the audit opens from the measurement plan backwards.
- B. The engineers do not know which events to instrument, so analytics is never wired up and the feature cannot be measured.
- C. Two sprints later the team cannot say whether the shipped thing worked, so the next brief is written on vibes rather than evidence.
- D. The brief is no longer a legitimate PRD substitute, because PRDs require instrumentation specs by convention.

---

## Answer key

1. **B.** Chapter 01, "What continuous discovery actually is" — the three legs are weekly touchpoints, the opportunity-solution tree as a living artifact, and assumption testing before build. Drop one and the practice collapses back to episodic research in disguise.
2. **C.** Chapter 01, compression 2 — the slot is reserved; the fallback is one FullStory session replay from the preceding seven days treated as a silent touchpoint, specifically because the *time* is what keeps the practice alive even when a participant fails to turn up.
3. **B.** Chapter 01, "What NOT to carry at this level" — growth-loop and lifecycle research defer sideways to `startup-product-gtm-curriculum`; the designer's discipline is to log pricing / willingness-to-pay evidence in Dovetail tagged for the GTM peer, not to own the strategic response.
4. **B.** Chapter 02, dynamic 1 ("Trust and verification cost") — the user's post-output re-reading is the emotional job "feel confident enough to send this"; the design implication is confidence cues, source citation, and jump-to-source (the AI-UX surface in `mod-104`).
5. **C.** Chapter 02, dynamic 3 ("New jobs that only the AI version makes possible") — the constraint drop (four hours → a few minutes) opens a latent job that was never hired for under the deterministic predecessor. Dynamic 1 is verification tax; dynamic 2 is credit / "cheating"; dynamic 4 is unpredictability.
6. **C.** Chapter 02, "Outcome mapping — the jobs-to-outcomes bridge" — a desired outcome uses the minimise / maximise / reach pattern with a specific sub-step, undesired consequence, or condition. Options A, B, and D are either functional-job statements or vague wishes; only C fits the pattern.
7. **C.** Chapter 03, "Lo-fi vs. hi-fi" — AI-specific behaviour (streaming, confidence, refusal) requires a working build or a Wizard-of-Oz simulation; a Figma prototype cannot stream, hallucinate, or refuse. A, B, and D are all canonical lo-fi questions.
8. **C.** Chapter 03, "Five users, three rounds — the compounding pattern" and anti-pattern 3 — the compounding happens *between* rounds because the design changes; one round of fifteen cannot exploit that, which is why the chapter says one round of fifteen is strictly worse than three rounds of five.
9. **B.** Chapter 04, habit 1 ("Numerators, not percentages") — the percentage frame makes small N look precise, which leads to shipping decisions the data does not support. The chapter is explicit that this is not a cosmetic change.
10. **B.** Chapter 04, "The triangulation discipline" — when the three legs do not all agree, you have a *question*, not a finding, and the question goes on the OST under an opportunity rather than into a design brief. The chapter uses almost this exact counter-example.
11. **B.** Chapter 05, "Maze — when *not* to use it" and the decision table — Maze answers can-they-operate questions, not do-they-want questions. Desirability belongs with a JTBD switch interview in Lookback or a fake-door landing page. (The 80% threshold in A is invented; no such minimum N as in C exists in the chapter.)
12. **B.** Chapter 05, "Four roles, four tools" table — Dovetail is the repository, User Interviews is recruitment, Maze is unmoderated, Lookback is moderated. The chapter also explicitly argues against the Notion-for-everything substitution in option D (anti-pattern 1).
13. **B.** Chapter 06, "What makes kills emotionally sustainable" — pre-stated kill criteria (roadmap-bet section 4) convert a kill from a reversal into a decision honouring an earlier decision. Teams that write kill criteria in advance kill more cleanly than teams that do not.
14. **C.** Chapter 06, anti-pattern 2 ("The brief without a measurement plan") — without the measurement-plan section, two sprints later the team cannot say whether the thing worked, and the next brief is written on vibes rather than evidence. The audit framing in A and the PRD-convention framing in D are not what the chapter argues.
