# Labs for mod-104-ai-specific-ux-patterns (AI-Specific UX Patterns — Confidence, Hallucination, Streaming, Safety)

Guided, step-by-step hands-on sessions that exercise the practices the chapters introduce. Labs are deliberately distinct from the module's [exercises](../exercises/) — exercises produce the operating artefacts a Founding Designer carries into a company (heuristic audit findings, confidence-display pattern library, hallucination-and-citation flow, streaming state machine and motion signature, refusal taxonomy, disclosure stack and compliance memo); labs exercise the *reading*, *decoding*, and *pattern-fluency* muscles those artefacts rely on.

## Labs

- [lab-01 — Primary-Source Extraction Notebook for the AI-UX Canon](lab-01-primary-source-extraction-notebook-for-the-ai-ux-canon.md). 120–150 min. Read the six primary references the module points at (Google PAIR, Microsoft HAX 18 Guidelines, Apple HIG — Machine Intelligence, IBM Design for AI, EU AI Act Article 50, C2PA) against a structured extraction prompt per source and produce a reusable notebook of the AI-UX canon. The *reader* companion to the module's exercises.
- [lab-02 — Streaming State Machine and Motion-Signature Reverse-Engineering](lab-02-streaming-state-machine-and-motion-signature-reverse-engineering.md). 75–90 min. Decode the six-state streaming surface (idle, waiting, streaming, done, cancelled, failed), the placeholder pattern, the cancel semantics, and the motion signature of four live AI products. Build the state-machine fluency the next cofounder conversation about "should our thinking animation be more like ChatGPT or more like Apple Intelligence" assumes.
- [lab-03 — Article 50 and C2PA Disclosure Decoding Across Live Products](lab-03-article-50-and-c2pa-disclosure-decoding.md). 75–90 min. Walk the five sub-clauses of EU AI Act Article 50 plus the C2PA provenance stack against five live AI products; produce a decoded grid plus a short "where the field is converging / drifting / absent" synthesis. The compliance-and-disclosure-fluency companion to exercise-06.

## How these relate to the exercises

| Exercise | Companion lab(s) | What the lab adds |
|---|---|---|
| exercise-01 (PAIR + HAX heuristic audit of one AI product) | lab-01 | Reads PAIR, HAX, Apple HIG, and IBM directly so the audit's "triangulate across references" discipline is grounded in the sources, not just in the compressed chapter. |
| exercise-02 (confidence-display pattern library) | lab-01 | lab-01 reads PAIR's Explainability + Trust and HAX G1 / G2 / G11 directly; the pattern library's "defensibility against a review" rests on that reading. |
| exercise-03 (hallucination-and-citation flow) | lab-01 | lab-01 reads PAIR's Attribution and Errors + Graceful Failure directly and the HAX G9–G18 guidelines that frame correction loops. |
| exercise-04 (streaming, skeleton, and cancel UX) | lab-01, lab-02 | lab-01 reads Apple HIG — Machine Intelligence / Motion directly; lab-02 builds the state-machine and motion-signature decoding fluency upstream of the design. |
| exercise-05 (refusal and safe-completion surface) | lab-01 | lab-01's optional-step read of the OpenAI Model Spec and Anthropic Usage Policies / Claude Constitution gives the refusal taxonomy its model-provider context. |
| exercise-06 (EU AI Act Article 50 and C2PA disclosure) | lab-01, lab-03 | lab-01 reads Article 50 and the C2PA spec overview directly; lab-03 decodes the current state of the field across five live products so the exercise's design stack is grounded in what has actually shipped, not just in the chapter's framing. |
