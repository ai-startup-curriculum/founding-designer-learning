# exercise-02: Logo, Wordmark, and Symbol Scope Decision

**Estimated effort:** 2 hours

## Objective

For the product you picked in exercise 01, make and defend the mark-scope decision from chapter 02. Run the ten-minute scope interview, produce the wordmark + lettermark asset set at the correct sizes and formats, draft the "invested / deferred / killed" sections of `brand.md` with specific anti-patterns named, and — if an early symbol is justified — justify it as a distribution-constraint response, not a brand claim.

## Prerequisites

- Exercise 01 complete, with a chosen direction and tone-of-voice sample.
- Read [chapter 02 — Logo, Wordmark, and Symbol Scope at Founding Stage](../02-logo-wordmark-symbol-scope.md).
- Figma (or equivalent) for authoring; an SVG export path; access to a favicon preview (any web browser).
- A licensed typeface to set the wordmark in. The simplest path: pick an OFL / Apache-licensed family (Inter, IBM Plex Sans, Geist, Space Grotesk, Söhne-adjacent open-source fonts) for this exercise even if the final product may use a commercial one.

## Problem statement

Founders and investors drift toward "we need a logo" conversations as a shortcut for "the brand doesn't feel finished". The chapter-02 claim is that for 80%+ of founding-stage AI products, the right mark-scope is a wordmark + a lettermark built in a day, with explicit deferral of a pictorial symbol. Produce that scope for the product from exercise 01, built to the quality bar from chapter 02.

## Requirements

### Part 1 — the ten-minute scope interview (~10 min)

Answer the five scope-interview questions from chapter 02, as if interviewing the founder of the exercise-01 product. If you are stand-in for the founder, answer them as the founder would.

1. **What is the product called today, and how likely is the name to change in the next six months?** If unsettled, the mark is a placeholder — flag it.
2. **Where will the mark appear in the first six months?** List the surfaces (landing page hero, favicon, in-app logo, email signature, invoices, slide deck footer, social media avatar, OAuth-provider icon in a third-party app, etc.). If the list is under five surfaces, you do not need a secondary lockup.
3. **What is the smallest size the mark has to work at?** 16 px favicon, 20 px nav, 40 px avatar, 60 px app icon — write down the constraining case.
4. **Which compare-point from chapter 01 is this?** Different compare-points imply different mark scopes.
5. **Is there an existing wordmark or symbol that has to be preserved?** Founder sketch, trademark filing, landing-page screenshot in use.

Write the five answers in ~100 words total. These answers constrain everything downstream.

### Part 2 — wordmark (~45 min)

Produce the wordmark:

- **Set the product name in the chosen typeface at display size.** Pick one weight (medium or bold almost always; rarely regular). Lock case (all-lowercase, title-case, or all-caps — justify the choice in one line).
- **Tune the letter-spacing.** Default tracking on most families is set for body text; the wordmark will usually want 1–3% tighter than default. Eyeball, not auto.
- **Optical fixes on problem letter pairs.** Rr, fy, Tt, and similar visual-rhythm issues at display size. Kern specific pairs if needed; do not invent custom letter shapes.
- **Render at four sizes:** 16 px (favicon-adjacent), 24 px (nav), 48 px (hero on mobile), 96 px (hero on desktop and marketing site). Each size needs to be legible; if it falls apart at 16 px, the wordmark is not doing its full job (and you have a lettermark problem).
- **Two colour variants:** one-colour positive (black on white or your brand-900 on a near-white) and one-colour reversed (white on black or on brand-900). These are the two the product will actually ship first.

Export:

- SVG (primary, scales).
- PNG at 1x, 2x, and 3x for the 48 px and 96 px sizes.
- Deliverable sits in a `wordmark/` frame in Figma plus an `exports/` folder.

### Part 3 — lettermark (~30 min)

Produce the lettermark:

- **First letter (or first two letters) of the name**, set in the same type family, in a solid rounded-square or circle container. The container colour is the brand hue from exercise-01's direction board; the letter is a high-contrast neutral.
- **Render at three sizes:** 16 px (favicon), 40 px (avatar), 60 px (app icon). Each needs to be visually balanced — the letter should feel optically centred, which often means it is slightly off-centre geometrically.
- **Two colour variants** matching the wordmark's.
- **Favicon-specific export:** `.ico` with 16×16, 32×32, and 48×48 variants. Modern browsers support `.svg` favicons too; ship both.

Preview the favicon in an actual browser tab before marking the asset done. If it is indistinguishable from the next-door product's tab, keep tuning.

### Part 4 — the `brand.md` scope section (~30 min)

Write the mark-scope section of `brand.md`. Three sub-sections:

- **Invested** — what you produced. Paths to the Figma file and the exported assets, the minimum sizes, the approved colour pairings. Brief: 100–150 words.
- **Deferred** — what you deliberately did not produce. Pictorial symbol, custom letterform, illustration system, mascot, secondary lockups. For each, write a one-line *why deferred* ("no distribution yet to teach a symbol on", "typography craft not yet worth typographer engagement"). Include a trigger condition for revisiting — "revisit at Series A", "revisit if we add a second product".
- **Killed** — the specific anti-patterns you ruled out, with one line each. Name the actual rejected directions, not generic ones ("rejected the gradient-orb direction because we land on Linear-compare-point and dense beats glowy", not "rejected generic AI tropes").

If the ten-minute interview surfaced a narrow case for an early symbol (unpronounceable name, platform-required icon beyond what a lettermark can carry), include a fourth "Symbol — narrow case" section with the specific distribution-constraint justification. Do not include it if the case is not justified; shipping a symbol because "it would be cool" is the modal founding-stage failure.

### Part 5 — the one-browser-tab test (~5 min)

Open a new browser window with 5–7 tabs: your product's favicon and the favicons of 4–6 competitor / adjacent products from the exercise-01 inputs. Can you tell your tab from the others at a glance? Screenshot the tab row and annotate "this is us" vs. "this is them".

If your tab is indistinguishable, the lettermark is under-committed — more likely too similar in colour or shape to the dominant AI-product convention. Loop back to part 3 and adjust.

## Starter guidance

- **The entire asset production is one day in a real engagement.** This exercise compresses it into ~2 hours, which is realistic if you stay disciplined. If you drift past 2 hours, you are over-investing — likely trying to design a pictorial symbol or do custom letterform work. Stop.
- **Do not design a pictorial symbol in this exercise.** Chapter 02's claim is that it is wrong at founding stage; proving the claim is part of the exercise. If you feel the itch to design one, write it in the Deferred section instead.
- **Variable fonts save you.** A variable font (Inter Variable, IBM Plex Sans Variable, Geist Variable) lets you dial the wordmark weight by 0.5 steps, which often finds the right weight between Medium and Semibold. Use the control.
- **Write `brand.md` as if you are handing off to the Series A brand hire.** This is the handoff doc from chapter 06. Clear, brief, with specific decisions and rejected directions.
- **The favicon test is harder than it looks.** Most founding-stage lettermarks fail it. Budget time for 2–3 iterations on the colour choice and letterform.

## Acceptance criteria

The deliverable is complete when:

- The ten-minute scope-interview answers are written (five questions, ~100 words).
- The wordmark exists as a Figma frame at four sizes with tracking tuned, case locked, and one weight chosen, with two colour variants, and exported SVG + PNG assets.
- The lettermark exists at three sizes with two colour variants and a favicon `.ico` + `.svg`.
- `brand.md` has Invested / Deferred / Killed sections, each specific to the product (not generic).
- The browser-tab favicon test is run and the screenshot included.
- No pictorial symbol exists in the deliverable unless the narrow distribution-constraint case was explicitly justified in writing.
- The whole asset package can be handed to an engineer and shipped in the same day.

## Stretch goals

- **Author the SVG by hand** rather than exporting from Figma. SVG is the primary asset format for a wordmark; understanding the output (viewBox, paths, use of `currentColor` for dark-mode inheritance) is part of the craft.
- **Run the trademark search.** Use the [USPTO TESS](https://tmsearch.uspto.gov/) <!-- needs-research: confirm current USPTO TESS URL; the tool has been migrated / renamed --> or the equivalent in your jurisdiction to check for conflicting wordmarks. Flag anything with potential conflict to the founder (not to legal counsel directly; the founder decides whether to engage counsel).
- **Produce a one-page "kill criteria" memo.** For each of three plausible pictorial-symbol directions you did *not* ship, write one paragraph on what would have to be true for that direction to become justified. This is the trigger-condition work from chapter 06.
- **Design the second-product lettermark.** As a stress-test only — what would the lettermark for a sister-product look like, and does your choice for the first scale? Do not ship it; keep it as a design-system foresight exercise.
