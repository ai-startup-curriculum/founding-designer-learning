# quiz-01: Scope Compression, Heuristics, Signification, Fidelity, States, Critique, and Ship-vs-Polish

**Estimated effort:** 15–20 minutes

Covers all seven chapters of `mod-103-zero-to-one-product-design`. Each question tests understanding, not recall of wording. Pick the single best answer. Answer key with chapter citations is at the bottom.

---

## Q1 — The load-bearing words in Ries's MVP definition

Chapter 01 quotes Eric Ries's MVP definition verbatim and names three load-bearing words in it that are routinely dropped in practice. A CEO proposes: "*the MVP is the first version we are willing to show*." According to the chapter, which word or discipline does that framing most obviously drop?

- A. "Minimum" — the proposed framing drops the compression discipline and treats the MVP as an aesthetic bar.
- B. "Product" — the proposed framing turns the MVP into a demo, not a product.
- C. "Validated learning" — the proposed framing turns the MVP into a launch rather than a hypothesis test, so the output is a user-facing release rather than an evidence-producing experiment.
- D. "Viable" — the proposed framing drops the viability gate and treats the first version as shippable regardless of value.

---

## Q2 — Naming the core bet before you draw

Chapter 01 names four shapes of core bet an AI-startup MVP can be testing. A founding team is debating whether to prioritise a "jump to source paragraph" affordance or an "export to PDF" affordance on the summary view of an AI legal-summary tool. According to the chapter, what determines the right call?

- A. Whichever affordance scored higher in the discovery interviews — the quantitative lean settles the UX.
- B. Which of the four core-bet shapes the MVP is testing — a trust bet weights "jump to source"; a workflow bet weights "export" — the primary action is downstream of the bet.
- C. Whichever affordance is cheaper to engineer, so the MVP ships sooner and more learning is collected.
- D. The CEO's call — all four shapes converge on the same primary action, and the surface-level choice is a brand / voice matter rather than a product-direction one.

---

## Q3 — The AI-era delta on recognition rather than recall

Chapter 02 argues that AI products regularly fail Nielsen's "recognition rather than recall" heuristic in a specific way the plain heuristic does not anticipate. Which failure is the chapter describing?

- A. The product's navigation hides URLs, so expert users cannot bookmark specific routes.
- B. Modal dialogs lose the context of the page behind them, forcing the user to recall values they just saw.
- C. The surface has no memory of what the user did one turn ago, so every follow-up prompt ("regenerate but shorter") has to be typed from scratch instead of surfaced as a button — and attached documents are referenced by name only if the user types the name.
- D. Autocomplete suggestions are ranked by recency rather than relevance, so experienced users cannot find older entries.

---

## Q4 — Running a founding-stage heuristic evaluation

Chapter 02 argues that NN/g's canonical heuristic-evaluation method (three-to-five evaluators, independent walks, merged findings) rarely survives founding stage. What is the chapter's prescribed compression?

- A. Have the CEO, the founding engineer, and the designer each walk the surface once and merge findings into a three-evaluator pass.
- B. Have the single designer walk the primary user flow end-to-end in the live product (not the Figma file), score each heuristic on the four-level severity scale, run the walk a second time a day later, and hand findings into the weekly design-critique ritual.
- C. Skip heuristic evaluation entirely at founding stage — it is a mid-stage ritual and will catch nothing that five-user testing would not catch earlier.
- D. Replace the heuristic evaluation with a one-page accessibility audit against WCAG 2.2, which is a strictly stronger filter at founding stage.

---

## Q5 — Which signification failure is worse, and why

Chapter 03 names two kinds of affordance / signifier failure. A designer ships a styled button that looks clickable but is actually disabled until a form is completed — the disabled state is identical to the enabled state, and clicking it does nothing with no explanation of what is missing. According to the chapter, which is this, and how does it rank against the opposite failure?

- A. Affordance without signifier — power users eventually learn the pattern, so it is the less costly of the two failures.
- B. Signifier without affordance — the user wastes a click and learns to distrust the surface, which is worse than the opposite failure because the trust cost compounds.
- C. Signifier without affordance — but equivalent in cost to the opposite failure, because both produce one failed interaction per confused user.
- D. Neither — a disabled button is a correct application of Nielsen heuristic 5 (error prevention) and is outside the Norman affordance / signifier frame.

---

## Q6 — The four quick signification audits

Chapter 03 names four audits that catch most signification failures a founding-stage team ships without noticing. A designer is about to ship a surface with the following state: every hover-based signifier works perfectly on desktop, there are no signifiers on the resting (non-hover) state for key interactive elements, and the layout is responsive. Which audit will catch the problem?

- A. The 5-second test — a stranger shown a screenshot cannot name the primary action in 5 seconds.
- B. The alt-text walk — the designer describing the surface aloud will find themselves saying "this icon is actually clickable."
- C. The keyboard walk — tabbing through the surface will reveal interactive elements with no focus state.
- D. The mobile walk — loading the surface on a phone exposes every interactive element that relied on hover to signify its affordance.

---

## Q7 — Which rung belongs in which conversation

Chapter 04 argues that over-fidelity is an attention tax and under-fidelity is a comprehension tax. For a Monday kickoff where the question is "which bet are we testing this week," which fidelity is the chapter's prescribed stopping point, and what is the failure mode of ignoring it?

- A. Sketch — a hi-fi mockup would pull the debate into visual detail when the question is actually about which bet the week serves.
- B. Wireframe — a sketch underfits the structural review a bet discussion requires.
- C. Lo-fi mockup — the Monday conversation needs enough visual commitment to evaluate feel.
- D. Hi-fi mockup — only hi-fi carries enough signal for a founding-team decision of this weight.

---

## Q8 — When to walk the ramp vs. jump

Chapter 04 gives a default rule and an exception for how to move through the five fidelity rungs. Which pairing is correct?

- A. Default: walk every rung sequentially on every project. Exception: jump straight to hi-fi when deadline pressure forces it.
- B. Default: jump to the highest rung that will answer the current conversation. Exception: walk the ramp sequentially when the surface is structurally novel to the team, because each rung forces a distinct decision the next rung depends on.
- C. Default: jump to the highest rung. Exception: walk sequentially when the CEO has requested a hi-fi review, because the CEO reads hi-fi as decided and walking produces more conversation.
- D. Default: walk every rung sequentially, because each rung is cheap enough that the full walk is always correct. Exception: for pure variants of a known surface, you can skip the wireframe rung only.

---

## Q9 — One error screen for all errors

Chapter 05 names three state-coverage anti-patterns. The team ships a surface where every error — network drop, rate-limit, context-window, model refusal — routes to a single "Something went wrong. Please try again." screen. According to the chapter, what is the specific problem?

- A. The screen fails Nielsen heuristic 5 (error prevention), because the generic surface does not teach the user how to avoid future errors.
- B. The screen fails Nielsen heuristic 9: users who could distinguish "the model refused" from "my internet dropped" make different next decisions, and a single screen collapses the taxonomy so users who could recover specifically cannot.
- C. The screen is correct at MVP scope because error sub-taxonomy work is Day 2; the fix is to add the sub-states only when a specific error type is observed in production.
- D. The screen fails the HIG — both Apple and Material Design 3 require a dedicated dialog shape per error category, and the generic screen does not match either.

---

## Q10 — Premature containers at founding stage

Chapter 05 argues against introducing a container layer (workspace, team, organisation) in the MVP unless a specific condition is met. What is the chapter's test?

- A. The container is required by the design system — if `shadcn/ui` or Material 3 patterns assume workspaces, the MVP should mirror the convention.
- B. The container shows up in two or more discovery interviews — qualitative repetition is enough signal to include it in v1.
- C. The core bet demands it — containers commit the team to permissions work, invitation flows, and admin surfaces that may not belong in the MVP, so the container is deferred unless the specific bet the MVP tests depends on it.
- D. The engineering team has bandwidth — the primary cost of a container layer is engineering time, and if the team has spare cycles the layer can be included defensively.

---

## Q11 — The async critique ritual's four moves

Chapter 06 names a four-move async critique ritual. A designer posts a Figma link in Slack with "feedback welcome" and no deadline, gets three thumbs-up emojis and one pixel-level comment from the engineer, and the thread goes quiet. According to the chapter, which of the four moves did the designer most obviously skip?

- A. Move 1 — the written frame, which should have stated specifically what the artifact was, what feedback was being requested, what was *not* being requested, and a deadline.
- B. Move 2 — role-routing, which should have tagged the engineer on feasibility and the CEO on brand feel.
- C. Move 3 — the bounded window and decision log, which should have closed the thread with explicit adopt / defer / reject calls on each piece of input.
- D. Move 4 — surfacing the hard calls into a 30-minute sync, which should have been scheduled when the thread went quiet.

---

## Q12 — The four-question ship-vs-polish framework

Chapter 07's four-question framework is applied to this specific rough edge: on the permission-denied screen for a shared-link flow, the copy reads "Access denied" with no explanation of what the user tried to access or who to ask for access. The team is debating whether to ship it or hold for a day's fix. What does the chapter's framework prescribe?

- A. Ship with an acknowledgment banner — permission-denied is an off-bet surface and a 24-hour fix does not justify holding.
- B. Ship as-is — early adopters tolerate rough edges per Hoffman, and the permission-denied path is minute 10, not the first 60 seconds.
- C. Hold — the surface shows up in the first-share experience (first 60 seconds for a shared-link recipient), is trust-adjacent (reads as a security concern), fails Nielsen heuristic 9 (no recovery path), and a bare "Access denied" cannot be meaningfully acknowledged without being fixed.
- D. Defer indefinitely — permission-denied belongs to the admin / settings surface and chapter 01's compression explicitly defers settings work; the copy will be rewritten when sharing is formalised in v2.

---

## Answer key

1. **C.** Chapter 01, "The MVP as Ries defined it" — the three load-bearing words are *validated*, *learning*, and *least effort*. "The first version we are willing to show" collapses the MVP into a launch rather than a hypothesis test; the chapter calls out this specific dysfunction by name.
2. **B.** Chapter 01, "The 'core bet'" and compression pass 2 — the primary action is a *product-direction* decision downstream of the core bet. A trust bet weights the citation / source affordance; a workflow bet weights the export / throughput affordance. The chapter uses the "jump to source vs. export" example directly to illustrate the point.
3. **C.** Chapter 02, heuristic 6 AI-era delta — the AI-specific failure is that the surface has no memory of the last turn, forcing re-prompting instead of surfacing a button; attached-document references require recall rather than recognition. The chapter cites Microsoft HAX guidelines 11–13 and specifically calls out that chat-only interfaces are prone to this failure.
4. **B.** Chapter 02, "How to run a heuristic evaluation at founding scale" — the compression is a single-evaluator two-pass walk of the live surface (not the Figma file), scored on NN/g's four-level severity scale, routed into the weekly design-critique ritual. Option A describes a non-designer-led review, which is not the compression the chapter prescribes.
5. **B.** Chapter 03, "The two most common failures" — signifier without matching affordance is the chapter's second failure, and the chapter explicitly ranks it as worse than affordance without signifier because the user wastes a click and learns to distrust the surface. The styled-disabled-button scenario is a standard instance.
6. **D.** Chapter 03, "How to audit signification" — the mobile walk is specifically the audit that surfaces hover-only signification: hover does not exist on touch, so every element that relied on hover to signify its affordance becomes invisible. The chapter's principle "hover is an affordance signifier on desktop, not on mobile" is the frame.
7. **A.** Chapter 04, "Which rung in which conversation" (decision table) — a Monday kickoff where the question is which bet to test belongs at sketch fidelity; hi-fi is called out explicitly as the wrong fidelity for this conversation because it pulls debate into visual detail.
8. **B.** Chapter 04, "When to walk the ramp fully and when to jump" — the default is to jump to the highest rung that answers the current conversation; the exception is a structurally novel surface, which should walk sequentially because each rung forces a distinct decision (IA → component selection → brand feel → state coverage → interaction model). Option D inverts the default.
9. **B.** Chapter 05, anti-pattern 2 ("One 'generic error' screen for all errors") and the AI error sub-taxonomy — a single catch-all error screen fails Nielsen heuristic 9 because users who could distinguish refusal from network drop make different next decisions. The fix is a dedicated screen per category.
10. **C.** Chapter 05, "No premature containers" — the chapter frames container introduction as an explicit commitment to permissions work, invitation flows, and admin surfaces. The container is deferred unless the core bet specifically demands it; the other options are not the chapter's test.
11. **A.** Chapter 06, "The async critique ritual" and anti-pattern 1 ("The hallway Slack critique") — the written frame (move 1) is specifically called out as "the single biggest lever for getting useful async critique." Without it, founders and engineers drop 👍 and move on — exactly the scenario in the question. The other moves matter, but move 1 is the one most obviously skipped here.
12. **C.** Chapter 07, "A decision framework for the rough edge" — the surface is on the bet (trust-bet) surface for a shared-link recipient, in the first 60 seconds of their session, trust-adjacent (permission errors read as security), and cannot be meaningfully acknowledged without being fixed. The craft-bar invariant on error messages with no recovery path (invariant 2) applies on top. The combination forces a hold. Chapter 07's worked table has this exact row.
