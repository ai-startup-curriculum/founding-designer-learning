# quiz-01: The Four References, Confidence, Hallucination, Streaming, Refusal, and Disclosure

**Estimated effort:** 15–20 minutes

Covers all six chapters of `mod-104-ai-specific-ux-patterns`. Each question tests understanding, not recall of wording. Pick the single best answer. Answer key with chapter citations is at the bottom.

---

## Q1 — The working order of the four references

Chapter 01 prescribes a specific working order for using PAIR, HAX, Apple HIG, and IBM Design for AI on a new surface. A founding team is at the brief stage — before any Figma file exists — on a search surface that will cite sources and route to a human when it cannot. According to the chapter, which reference should the team reach for first, and why?

- A. **PAIR** — its Attribution and Explainability patterns are the fastest route to a concrete citation UX and should anchor the brief.
- B. **HAX** — the 18 guidelines are the heuristic checklist and give the brief the most defensible frame.
- C. **Apple HIG** — platform conventions (motion signature, inline-intelligence placement) are the first decision on any AI surface.
- D. **IBM Design for AI** — at the brief stage, the question is which of IBM's five principles (explainability, accountability, user data rights, fairness, value alignment) are load-bearing on the surface; that shapes scope before patterns are chosen.

---

## Q2 — The cherry-picking anti-pattern

Chapter 01 names a specific anti-pattern in the use of the four references. At a design review, a designer argues: "PAIR's patterns say we should cite sources, therefore we're citing sources." According to the chapter, what is wrong with that defence?

- A. PAIR does not actually cover citation — that is a HAX-only topic.
- B. Citing a single reference as ammunition is weaker than triangulating across the four; the defensibility of the design comes from the triangulation, not from any one reference.
- C. Citation is an engineering decision; the designer should defer it to the backend.
- D. Apple HIG supersedes PAIR on platform surfaces and should be the citation given.

---

## Q3 — Calibration and what-form

Chapter 02 names the *calibration* question — does the displayed confidence match the empirical frequency of being right? — as the gating one for numeric confidence displays. A team wants to ship a per-clause confidence score on a contract-extraction surface; calibration has not been measured on their task. According to the chapter, what should the team do?

- A. Ship a numeric 0–100 score — the model emits a number, which is enough.
- B. Defer the display, or use a categorical band / binary flag instead, or measure calibration before any numeric score ships — the chapter is explicit that you should not display a number you cannot defend.
- C. Use a natural-language hedge ("I'm pretty sure…") regardless of calibration, because language carries less commitment than a number.
- D. Use a visual hedge (dashed border) alone — it is strictly safer than any other form.

---

## Q4 — High- vs. low-confidence affordance differentiation

Chapter 02 argues that high- and low-confidence states should not merely *look* different — they should *afford* different actions. A designer differentiates the two states solely by lowering the opacity of the low-confidence component. According to the chapter, what is the specific problem?

- A. Opacity differentiation is fine as long as a numeric score accompanies it.
- B. Users read a low-opacity element as *disabled* (cannot do this), not as low-confidence (can do this but should verify); the two states must differ on at least a second channel — icon, outline style, microcopy — to avoid the signifier collision. The chapter cites Norman's signifier discipline for exactly this reason.
- C. Opacity is correct — HAX G2 endorses saturation as the canonical signal.
- D. The two states should have identical affordances to avoid steering the user.

---

## Q5 — When to hide confidence

Chapter 02 lists specific conditions under which confidence should be *hidden*. A team is debating whether to display a 60% confidence score on an output in a high-stakes legal domain. Which of the chapter's reasons to hide most directly applies?

- A. A score that would push the user to *overrely* — a visible number in a high-stakes domain can lower the user's own verification effort more than the signal warrants, so a verification affordance is preferable to a confidence number.
- B. The task has no ground truth — legal analysis is creative, so confidence is undefined.
- C. The user is a lay audience and cannot read probabilistic numbers.
- D. There is no reason to hide; 60% is specific enough to act on.

---

## Q6 — What a good citation points to

Chapter 03 lists characteristics of a *good* citation. A product shows a footnote marker that, when clicked, opens a 40-page PDF to the first page without scrolling or highlighting. According to the chapter, what is the specific failure?

- A. Nothing — linking out to the source document satisfies the citation obligation.
- B. The product used the wrong citation pattern; a hover-expand quote is strictly better than an inline footnote marker here.
- C. Good citations point to the *specific span*, not just the document; opening a 40-page PDF with no scroll or highlight is barely better than no citation at all, because the user cannot verify without re-reading the whole source.
- D. The citation should have been a per-claim provenance card; inline footnote markers are reserved for low-stakes surfaces.

---

## Q7 — Recovery UX ordering

Chapter 03 argues that the ordering of recovery affordances on an output trains the user's behaviour. A product places *Regenerate* as the visually primary action and buries *Edit-in-place* as a tertiary icon-only button. According to the chapter, what is the specific trade-off being set wrong?

- A. The surface trains users to re-roll the dice instead of fixing the thing — wastes tokens and often produces a new wrong output. When the human is the ground truth, Edit-in-place should be primary and Regenerate secondary.
- B. Regenerate as primary is correct — it is the industry convention and the chapter endorses it.
- C. Undo should be primary over both; the current ordering is off only on that count.
- D. Both affordances should carry equal visual weight so neither is steered toward.

---

## Q8 — Latency bands and the shape of feedback

Chapter 04 extends Nielsen's response-time thresholds into four AI-streaming latency bands. A chat surface's measured TTFT is consistently 4–6 seconds. According to the chapter's bands, what does the feedback at that latency need to look like?

- A. Nothing — the user has already lost flow past 1s, so feedback is wasted.
- B. A generic spinner is sufficient at any latency above Nielsen's 1s threshold.
- C. Specific feedback — "Searching 4 sources…" or "Reading your document…" — because in the 3–10s band generic spinners read as *hung* and the feedback has to name what is happening.
- D. An explicit cancel affordance is strictly mandatory and is the only requirement above 3s.

---

## Q9 — The common default cancel semantics

Chapter 04 says "cancel" on an AI stream is not a single action but a family of decisions. For most chat / generation surfaces, which set of behaviours does the chapter name as the common default?

- A. **Abort and discard** — the stream is cancelled and the partial output is removed from the surface.
- B. **Pause and resume** — the user can pick up the generation later.
- C. **Stop generation and keep what was generated**, with the cancel affordance occupying the submit button's position (so the user's cursor does not move), the cancel feeling instant even if the backend teardown is slower, and the post-cancel state being unambiguous about what was saved.
- D. **Stop generation and refund tokens** — cost refund is the load-bearing default.

---

## Q10 — The opaque refusal

Chapter 05 names three failure modes in refusal wording — scolding, opaque, and over-cautious — and prescribes a four-move template (acknowledge, name the reason, offer an alternative, make dismissal quick). A product ships a refusal that reads only "Sorry, I can't help with that." According to the chapter, which failure is this, and which of the four moves are missing?

- A. The scolding refusal — missing the reason sentence only.
- B. The over-cautious refusal — missing the dismissal path only.
- C. The opaque refusal — missing acknowledgement, a specific reason, and an adjacent alternative; only the dismissal path is implicit. The refusal reads as "the product is broken."
- D. A correct four-move refusal — "Sorry, I can't help with that" is a valid acknowledgement on its own.

---

## Q11 — Consent gates vs. refusal surfaces

Chapter 05 is specific that consent gates and refusal surfaces are different design surfaces and should not be stacked. A product prompts for training-data consent on top of a refusal message in the same modal. According to the chapter, what is the specific problem?

- A. The stacking is efficient — using one modal for two prompts is good surface economy.
- B. The consent surface and the refusal surface say different things — "I will do this if you grant me access" vs. "I will not do this" — and stacking them confuses the user about what is being asked. The chapter is explicit that the two surfaces should not be stacked.
- C. The consent should appear *after* the refusal, not simultaneously.
- D. GDPR mandates that consent prompts appear at refusal moments; the product is correct.

---

## Q12 — Art. 50(1) and the "obvious from the circumstances" exception

Chapter 06 covers EU AI Act Article 50. Art. 50(1) allows an exception from the chatbot-disclosure obligation when AI interaction is "obvious from the circumstances and context." A support chatbot is embedded in the customer-service page of a non-AI brand, with no AI product branding on the widget. According to the chapter, does the exception apply?

- A. Yes — the user is on a customer-service page and should expect automation.
- B. The exception is narrow: a chatbot inside a clearly-labelled AI product (Claude, ChatGPT) meets it, but a chatbot embedded in a support widget on a corporate site does not. When in doubt, disclose.
- C. Yes, if the widget uses any non-human avatar.
- D. The exception applies only once the user has clicked an "I understand" interstitial.

---

## Q13 — Deepfake disclosure, layered

Chapter 06 names deepfake disclosure as the hardest of the four disclosure surfaces because the disclosure has to be unmistakable, robust against cropping / re-encoding, and not easily defeatable. According to the chapter, which combination is the current near-default best practice?

- A. **SynthID alone** — a steganographic watermark is invisible and robust, so no other layer is needed.
- B. **A caption-level label on the platform only** — Facebook / Instagram / LinkedIn / X labels suffice.
- C. **C2PA signature + visible on-content watermark + platform cooperation** (e.g., a detection API the platforms can call). Each layer closes a different adversarial path; no single layer is sufficient.
- D. **A pre-generation modal** the user clicks through; no watermark required once consent is recorded.

---

## Answer key

1. **D.** Chapter 01, "The triangulation — how to use the four references together" — the prescribed working order is *IBM at brief, PAIR at patterns, HAX at heuristic audit, Apple HIG at platform grounding*. At the brief stage, IBM's principles frame which concerns are load-bearing before any scope decisions are made.
2. **B.** Chapter 01, "The triangulation" and the anti-pattern paragraph at the end of that section — "PAIR says X therefore we're doing X" is called out specifically as the weaker defence; the triangulation across the four references is what produces defensible design.
3. **B.** Chapter 02, "What 'confidence' is — and the calibration problem" and Decision 1 — the chapter is explicit that you should not display a number you cannot defend; the alternatives are defer, use a categorical band / binary flag, or measure calibration first.
4. **B.** Chapter 02, Decision 3, "the two states should not be a linear slider across saturation or opacity alone" — users read low-saturation as *disabled* (cannot do this), not low-confidence; a second channel (icon, outline, microcopy) is required to avoid the collision. The chapter cites Norman's signifier discipline from mod-103 chapter 03.
5. **A.** Chapter 02, Decision 4 — the chapter names the overreliance failure mode explicitly, citing PAIR: in high-stakes contexts (medical, legal, financial) a visible score can lower the user's own verification effort more than the signal warrants. A verification affordance ("review and confirm each line") is preferred to a number.
6. **C.** Chapter 03, "What a good citation does" — the first bullet is *points to the specific span, not just the document*. A footnote that opens a 40-page PDF is "barely better than no citation" in the chapter's own words, because the user cannot verify the claim without re-reading the whole source.
7. **A.** Chapter 03, "Recovery UX — undo, regenerate, retry" — the chapter is specific that a surface with Regenerate as primary and Edit-in-place buried trains users to re-roll the dice instead of fixing the thing, wasting tokens and time. When the human is the ground truth (most cases), Edit-in-place should be primary.
8. **C.** Chapter 04, "The latency budget — borrowed and extended" — the TTFT 3–10s band requires *specific* feedback ("Searching 4 sources…", "Reading your document…") because generic spinners in that band read as hung. An explicit cancel affordance becomes mandatory only above 10s, not at 3–10s.
9. **C.** Chapter 04, "Cancel semantics — stop, abort, keep" — the chapter names *stop generation, keep what was generated* as the common default for most chat / generation surfaces, with the submit-to-stop button position, the instant-feeling cancel, and the unambiguous post-cancel state all called out as the surrounding invariants.
10. **C.** Chapter 05, "The three failure modes in refusal wording" and "Refusal wording — the four-move template" — "Sorry, I can't help with that" is the chapter's canonical opaque-refusal example; the acknowledgement, specific reason, and adjacent alternative are all absent, which is why the surface reads as "the product is broken."
11. **B.** Chapter 05, "Consent gates — for data use beyond the request" — the chapter's invariant is "the consent surface is not the refusal surface. Do not stack them." The two surfaces say different things ("I will do this if you grant access" vs. "I will not do this") and conflating them confuses the user.
12. **B.** Chapter 06, "EU AI Act Article 50 — the specific obligations" — the chapter is explicit that the "obvious from the circumstances" exception is narrow, with the exact example of the clearly-labelled AI product meeting it and the corporate-site support widget not. The default disposition is "when in doubt, disclose."
13. **C.** Chapter 06, "Deepfake disclosure — the hardest surface" — the chapter lists the four current patterns (visible watermark, platform label, C2PA, steganographic / SynthID-style) and names the current near-default as the *layered* combination of C2PA + visible watermark + platform-detection cooperation. The chapter also notes no single layer is sufficient against a motivated adversary.
