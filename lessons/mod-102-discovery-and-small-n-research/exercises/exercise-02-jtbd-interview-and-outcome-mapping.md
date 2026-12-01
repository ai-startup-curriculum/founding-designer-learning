# exercise-02: JTBD Interview And Outcome Mapping

**Estimated effort:** 3 hours

## Objective

Design and run **one JTBD switch interview** for an AI product, synthesise the three jobs (functional, emotional, social), and translate them into a list of **5–8 measurable desired outcomes** using the minimise / maximise pattern from [chapter 02](../02-jtbd-for-ai-products.md). The output is a short artifact that could be filed in Dovetail and cited in a design brief.

## Prerequisites

- Read [chapter 02 — JTBD for AI Products](../02-jtbd-for-ai-products.md) and [chapter 05 — The Research-Tool Stack](../05-research-tool-stack.md) sections on Lookback and Dovetail.
- Read Rob Fitzpatrick's [*The Mom Test*](https://www.momtestbook.com/) (short — ~150 pages) or the summary essays on [momtestbook.com](https://www.momtestbook.com/).
- Line up **one participant**. Either:
  1. A user of an existing AI product you can plausibly ask (a colleague who uses ChatGPT / Claude / Cursor / Copilot / Perplexity / an AI vertical tool for real work), or
  2. A user of a hypothetical AI product you can role-play (acceptable for self-paced learning; note in the deliverable that the interview was role-played and have the "interviewer" keep a straight line — no leading, no pitching).

## Problem statement

Conduct a 45–60 minute JTBD switch interview focused on **the moment the participant switched to using an AI tool for a specific functional job**. Follow the four-phase structure from chapter 02:

1. The switch (15 min) — the trigger, the alternatives, the first use.
2. The current workflow (20 min) — the last actual session, what they did to the output, who else saw it.
3. The latent wish list (10 min) — what they wish the AI could do, what they now do that they did not before.
4. The social and emotional frame (10 min) — explicit naming of the emotional and social jobs.

Then synthesise the interview into:

- A one-page interview summary with the three jobs separated.
- A list of 5–8 measurable desired outcomes.
- A set of 3–5 Dovetail-style tags with the specific quotes they apply to.

## Requirements

### The interview

- Record audio (with explicit spoken consent at the start). A free [OBS Studio](https://obsproject.com/) recording or a Zoom-recorded call is fine for the exercise.
- Prepare an **interview guide** before the call — not a script, but the question list for each of the four phases. Submit the guide with the deliverable.
- Keep the think-aloud / silence discipline: when the participant gives a surprising answer, *do not jump in* — leave space, let them keep going. Note in the deliverable one place during the interview where silence produced more signal than a follow-up question would have, or one place where you failed the silence test and jumped in too early.

### The three-jobs synthesis

A one-page summary structured as:

- **Functional job(s).** One sentence each, 1–3 jobs. "The participant hires [AI tool] to [verb phrase] so that [desired condition]."
- **Emotional job(s).** One sentence each, 1–2 jobs. "The participant wants to feel [emotional state] when they [situation]." Cite the specific phrasing the participant used.
- **Social job(s).** One sentence each, 1–2 jobs. "When [audience] sees the output, the participant wants to be perceived as [identity]." Cite the specific phrasing.
- **New / latent jobs.** 1–3 jobs the participant hires the AI tool for that they did *not* previously hire any tool for (per chapter 02's dynamic 3). If you found none, say so — it is also a result.

### The outcome list

5–8 measurable desired outcomes using the minimise / maximise / reach pattern from chapter 02:

- Each outcome starts with "Minimise …", "Maximise …", or "Reach …".
- Each outcome is linked to at least one job above (functional, emotional, or social).
- Each outcome is phrased so that *you could instrument it* — specific sub-step, specific undesired consequence, specific condition.

### The Dovetail tags

A short list of 3–5 tags you would apply to the recording if you filed it in Dovetail, each paired with the exact timestamp or quoted sentence it tags. Use the tag taxonomy from [chapter 05](../05-research-tool-stack.md) (`role::`, `opportunity::`, `job::`, `emotion::`, `ai-behaviour::`, etc.) or justify any custom tag you add.

## Starter guidance

- The hardest part of a JTBD interview is **not pitching**. Every time you feel the pull to say "oh we are building something like that" — do not. Let the participant stay in their own story. If you cannot resist, note where you slipped in the deliverable.
- **Ask about the last time**, not "typically". "Typically" questions produce averaged, sanitised answers; "last time" questions produce specific, recoverable details. Train yourself to phrase every question as a "last time" variant.
- The participant's language is the primary data. Capture *exact quotes* for the emotional and social jobs, not paraphrases. "I was anxious the client's name would be wrong" is evidence; "the user was concerned about accuracy" is you making it up.
- The latent-jobs phase (phase 3) is the one most often rushed. Protect the ten minutes; use silence.

## Acceptance criteria

The deliverable is complete when:

- An interview guide covering all four phases is submitted with the recording / transcript.
- The recording is 45–60 minutes with explicit spoken consent at the start.
- The three-jobs synthesis names at least one functional, one emotional, and one social job, each citing a specific quote.
- The outcome list has 5–8 outcomes, each using the minimise / maximise / reach pattern, each linked to a job.
- The tag list has 3–5 Dovetail-style tags with their timestamp / quote anchors.
- The deliverable includes one note on either a successful or a failed silence / don't-pitch moment during the interview.
- A reader unfamiliar with the interview can read the one-page synthesis and correctly describe (a) what the participant was trying to accomplish and (b) how they wanted to feel about accomplishing it.

## Stretch goals

- Run a **second interview** with a different participant hiring the *same AI tool for the same functional job*. Compare: do the functional jobs align? Do the emotional / social jobs align? Where they diverge, you have a *segmentation hypothesis*; note it.
- Convert the outcome list into an OST opportunity list ([exercise-01](exercise-01-opportunity-solution-tree-for-one-bet.md)) and flag which outcomes are the most promising candidates for an assumption test next week.
- Write a one-paragraph **anti-finding** — a specific thing you *thought* you would hear in the interview that you did not. Anti-findings are often more important than findings because they prevent premature conviction.
- Transcribe the recording with [Whisper](https://openai.com/research/whisper) or an equivalent tool and run a pass with an LLM assistant to extract candidate emotional / social quotes — then audit which ones the LLM over-interpreted vs. which it genuinely caught. The audit is the learning, not the automation.
