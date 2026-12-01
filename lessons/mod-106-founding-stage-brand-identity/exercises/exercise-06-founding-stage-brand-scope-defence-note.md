# exercise-06: Founding-Stage Brand-Scope Defence Note

**Estimated effort:** 1 hour

## Objective

Write the one-page `brand.md` for the product you have been designing across exercises 01–05. The note is the artefact the Founding Designer uses to defend scope in founder / investor / team conversations and to hand off to the first brand hire at Series A. It names what has shipped, what has been deferred and why, what has been actively killed, and the trigger conditions under which each deferral would be revisited.

## Prerequisites

- Exercises 01–05 complete. The note is a synthesis; it cannot be written without the underlying decisions.
- Read [chapter 06 — Founding-Stage Scope and Defence](../06-founding-stage-scope-and-defence.md).

## Problem statement

Chapters 01–05 produced a defensible founding-stage brand system. Chapter 06 argued that the system has a limited shelf-life and will be extended (or partially replaced) by a dedicated brand practice at Series A or B. The scope-defence note is the artefact that (a) makes the pressure to over-invest in brand pushable-back on today, and (b) makes the Series A hand-off cheap. Produce the note.

## Requirements

### Part 1 — the invested / shipped section (~15 min)

Write a ~200-word summary of what you have shipped across exercises 01–05. Specifically name:

- **Mark system** — wordmark + lettermark; where the assets live; the sizes they work at; the colour variants.
- **Type system** — the family (or pair); the licence; the scale; where `typography.css` lives; the specimen page URL.
- **Colour system** — the brand hue + neutral + semantic palette; the role-token layer; where `colour.css` lives; the audit table; the specimen page URL.
- **Motion system** — the primitive set; the token values; the thinking-animation reference; the Lottie / Rive hero asset location.
- **Voice-and-tone** — the one-page document location; the primary voice principle; the three or four tonal modifiers.

Each line is a pointer, not a re-explanation. The note refers to the artefacts; it does not re-author them.

### Part 2 — the deferred section (~20 min)

Write a ~250-word summary of what you *deliberately did not do*. Chapter 06 lists the common deferrals; pick the ones that apply to your product and write one short entry per item.

For each deferred item, include:

- **What was deferred.** ("Pictorial brand symbol", "custom letterform drawing on the wordmark", "dedicated illustration system", "mascot", "secondary brand colour", "audio-brand identity", etc.)
- **Why deferred at founding stage.** One sentence, grounded in chapter 02 / 06 arguments. ("No distribution yet to teach a symbol on"; "typography craft not yet worth typographer engagement".)
- **Trigger condition for revisiting.** The concrete event or metric that would change the answer. ("Revisit at Series A, or after 10k WAU, whichever comes first"; "Revisit when we add a second product"; "Revisit if we hire a brand designer.")

The deferred section is the single most important part of the note. It is what the Founding Designer points to when the founder asks "when are we going to get a real logo?" or "why don't we have illustrations yet?". A deferred item with a clear trigger condition is defensible; an item that is "deferred because I didn't get to it" is a vulnerability.

### Part 3 — the killed section (~15 min)

Write a ~150-word summary of what you actively killed — the directions you ruled *out*, not just the ones you did not pursue. For each:

- **What was killed.** ("Gradient-orb pictorial symbol"; "Rejected direction B from exercise 01 — warm pastel palette with hand-drawn display font"; "Purple-to-blue AI-startup hero gradient on the marketing page".)
- **Why killed.** Specific, grounded in one of the chapter-01 / chapter-02 lenses (Zag test fail, Rams #6 honesty fail, compare-point mismatch, over-claim of maturity, locked to an unsettled positioning, etc.).

The killed section is the receipts: it is what you point to six months later when a founder says "didn't we try X?". Killed items do not get revisited lightly; a revisit requires evidence the original argument was wrong, not a vibes-change.

### Part 4 — the trigger-conditions and handoff section (~10 min)

Close the note with ~100 words on:

- **Review cadence.** When the Founding Designer revisits this note (quarterly is a reasonable default, or on specific milestones — funding round, major product launch, first enterprise customer).
- **Handoff conditions.** The trigger for engaging a brand practice / hiring a brand designer. ("At Series A", "when we open a second product", "when WAU exceeds [number]", etc.).
- **What the first brand hire inherits.** Pointers to the Figma file, the code repo (`brand.md`, `tokens.css`, `typography.css`, `colour.css`, `motion.css`, the specimen pages), the direction-board rejections from exercise 01, and this note.

### Part 5 — the one-paragraph elevator defence (~5 min)

Write the single paragraph the Founding Designer says out loud when challenged ("why don't we have a real logo yet?" / "why is the brand so minimal?"). 60–80 words. Should name:

- The scope decision ("wordmark-plus-lettermark at founding stage, deeper identity deferred").
- One grounded reason (compare-point, Zag test, Rams principle, or stage-appropriate investment argument).
- The trigger condition for revisiting.
- Tone: confident, not defensive; brief; invites follow-up without opening the whole scope conversation.

This paragraph goes at the top of `brand.md` as the TL;DR. The rest of the note is the supporting detail if the conversation goes deeper.

## Starter guidance

- **Write as if the reader is the Series A brand hire.** Not the founder. Not an investor. A designer who has just been hired, needs to pick up the brand in two days, and wants to know what to trust and what to question. This framing produces the clearest note.
- **Be specific.** "Deferred illustration system" is a weaker entry than "Deferred an illustration system — tried a 3-day exploration in week 4 (link to Figma archive); concluded it required a commissioned illustrator and was not the right founding-stage investment. Revisit at Series A or when the content-marketing engine warrants." Specificity makes the note defensible.
- **Do not re-make the decisions in the note.** The decisions were made in exercises 01–05. The note documents them. If writing the note surfaces an actual disagreement with an earlier exercise, loop back and fix the exercise; do not paper over it in the note.
- **Keep it one page.** If it is longer than ~1200 words, you are over-writing. The whole note should be readable in 5 minutes.
- **Markdown, in the repo, in `brand.md`.** Not a Notion page. Not a Google Doc. Not a PDF brand book. The surface the brand is actually governed on is a text file living next to the code.

## Acceptance criteria

The deliverable is complete when:

- `brand.md` exists in the project repo (or exercise sandbox) with five sections: Elevator defence (top), Invested, Deferred, Killed, Review cadence / handoff.
- Every section is specific to the product — no generic language, no copy-paste from chapter 06.
- Deferred items each have a trigger condition.
- Killed items each have a grounded why (one of the chapter-01 / 02 lenses).
- The elevator-defence paragraph exists and is 60–80 words.
- The whole note is readable in 5 minutes.
- A reader who has not seen exercises 01–05 can understand, from the note alone, what the brand is and is not — and could step into the role tomorrow.

## Stretch goals

- **Pair the note with a one-slide "why this brand, why this scope" deck** for a founder or investor conversation. Same content, different surface. The slide is sometimes the only thing a founder will read; make it carry.
- **Red-team the note.** For each deferred item, write one scenario in which the trigger condition fires *earlier* than expected. For each killed item, write one scenario in which revisiting is actually warranted. The red-team notes stay private but sharpen your own thinking.
- **Draft the hand-off conversation.** The 30-minute walkthrough you would run with the first brand hire — order of topics, specific pages / files to open, questions to invite. Embed as an appendix.
- **Author a lightweight *revisit log*** for the note. Each quarterly review adds a dated entry: what changed, what triggered revisit, what shifted from deferred to invested (or vice versa). The log is the audit trail of the brand's evolution and is a cheap institutional memory asset.
