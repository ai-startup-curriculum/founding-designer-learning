# exercise-05: Motion Signature Primitive Set

**Estimated effort:** 3 hours

## Objective

For the product you have been building across exercises 01–04, author the motion system: seven or eight motion primitives, the duration-and-curve token set, and one custom "model is thinking" animation at founding-stage fidelity. Ship all motion as CSS variables with a `prefers-reduced-motion` override; produce one Lottie or Rive asset for a marketing hero.

## Prerequisites

- Exercises 01–04 complete — direction, mark, type, colour.
- Read [chapter 05 — Motion Signature](../05-motion-signature.md) and skim [`mod-104 chapter 04`](../../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md) for the AI-UX framing.
- A working web environment to prototype motion (CodePen, CodeSandbox, local).
- Optional: [LottieFiles](https://lottiefiles.com/), [Rive](https://rive.app/), or [After Effects](https://www.adobe.com/products/aftereffects.html) <!-- needs-research: confirm current Adobe After Effects URL --> for the one authored asset.

## Problem statement

Motion is the brand decision most founding-stage products either over-invest in or skip. Produce the middle version: a small, consistent primitive set on a shared token spec, with the one AI-specific "thinking" animation that marks the product's identity. The whole system should be shippable and `prefers-reduced-motion`-compliant.

## Requirements

### Part 1 — the primitive set (~30 min)

Author seven or eight primitives from chapter 05's vocabulary. For each, write:

- **Primitive name** (fade-in, slide-in-down, scale-in, expand, reorder, loading-shimmer, feedback-pulse, streaming-cursor).
- **Transform spec** (what properties animate — opacity, transform, height, etc.).
- **Duration band** (micro / short / standard / emphasised / ambient).
- **Curve** (ease-out / ease-in / ease-in-out / linear / spring).
- **Intended use** (one line).
- **Composes-with** notes (e.g., "modal entrance = slide-in-down + fade-in").

Document as a table in `brand.md` plus a `motion.css` with the implementation. Keep the list minimal; chapter 05's claim is that seven or eight cover the whole need.

### Part 2 — the duration-and-curve token set (~20 min)

Produce the token set:

```css
:root {
  --motion-duration-micro:       100ms;
  --motion-duration-short:       150ms;
  --motion-duration-standard:    300ms;
  --motion-duration-emphasised:  500ms;
  --motion-duration-ambient:    1500ms;

  --motion-ease-out:    cubic-bezier(0, 0, 0.2, 1);
  --motion-ease-in:     cubic-bezier(0.4, 0, 1, 1);
  --motion-ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
  --motion-ease-linear: linear;
  /* Optional: --motion-ease-spring (if your product uses spring accents) */
}
```

Add the `prefers-reduced-motion` override block that collapses durations to effectively instant (1 ms) and replaces easing with `step-end`.

Document the token values in `brand.md` with a one-line rationale per band.

### Part 3 — three live primitive demos (~45 min)

Build three working prototypes (CodePen / HTML / React — anything that runs). Each should demonstrate one primitive composed from your tokens:

1. **A modal entrance / exit.** `fade-in + scale-in-from-95%` on enter (~250 ms, ease-out); `fade-out + scale-out-to-95%` on exit (~150 ms, ease-in).
2. **A toast enter-and-auto-dismiss.** `slide-in-down + fade-in` on enter; `fade-out + slide-up` on exit after 3 seconds. Include a manual-dismiss button that exits the toast faster.
3. **A row-reorder animation (FLIP).** A list of 4–6 items that re-order when the user clicks a "sort" button; the rows animate from their old positions to their new positions. See [Paul Lewis's FLIP post](https://aerotwist.com/blog/flip-your-animations/) <!-- needs-research: confirm Paul Lewis's original FLIP post URL --> for the technique.

Each demo should respect `prefers-reduced-motion`. Test by enabling the OS setting (macOS → Accessibility → Display → Reduce Motion, or Chrome DevTools's rendering emulation) and verifying the animations collapse without breaking the UI.

### Part 4 — the "model is thinking" signature (~45 min)

Design and prototype the signature animation for the product's AI-thinking state. This is the chapter-05 brand-defining motion decision.

Produce:

- **A one-paragraph description** of the animation and how it connects to the product's direction from exercise 01. Example: "A slow (2 Hz), low-amplitude gradient pulse along the message's left border. The gradient is the brand-400 → brand-600 ramp. Matches the Linear-plus-softer-edges direction — present enough to indicate liveness, quiet enough to recede when content arrives."
- **A working prototype** of the animation in CSS or Motion One. The animation should:
  - Loop at 1.5–2.5 seconds per cycle.
  - Use `linear` or `ease-in-out` (not ease-out / ease-in — this is a continuous loop, not a transition).
  - Collapse to a static, low-amplitude visual indicator under `prefers-reduced-motion: reduce` (not a disabled state — the user still needs to know the model is thinking; just quieter).
  - Not block the UI — the user can click and interact while it is active.
- **A second variant for the streaming-cursor state.** The thinking animation ends when tokens start arriving; the cursor animates during the stream. Typically a 2–3 Hz blink, no fade; sometimes a trailing `▍` or `|` character; sometimes a subtle colour pulse.

Do not over-author. A 3-hour exercise budget cannot produce a bespoke custom thinking animation at the fidelity of ChatGPT's or Claude's — nor should it. Produce the founding-stage version: recognisable, consistent with the brand, reduced-motion-safe. The custom-polished version is a post-validation investment.

### Part 5 — one Lottie or Rive hero asset (~30 min)

Produce one richer motion asset for the marketing-site hero — a Lottie file or a Rive file. Realistic founding-stage options:

- **Browse LottieFiles' free library** ([lottiefiles.com/free-animations](https://lottiefiles.com/free-animations) <!-- needs-research: confirm current LottieFiles free-animations URL -->) for an animation that fits the direction. Pick one, recolour it to the brand palette (via the LottieFiles editor or by hand-editing the JSON), export.
- **Author a simple Rive animation** of 10–20 seconds for a hero interaction. Simple shapes, a state machine (idle → hover → active). Export the `.riv` file and embed with the Rive web runtime.
- **Author a simple After Effects animation** and export via [Bodymovin](https://aescripts.com/bodymovin/) <!-- needs-research: confirm current Bodymovin URL --> to Lottie JSON.

Document file size (if over 100 KB, question whether it is justified), the colour palette used (must match your brand palette), and `prefers-reduced-motion` behaviour (replace with a static image under reduced-motion).

### Part 6 — ship as CSS + the updated specimen (~10 min)

Add `motion.css` (or extend `tokens.css`) with the full token set and the `prefers-reduced-motion` override.

Extend `/design-system` with a "motion" section:

- The token values labelled.
- Interactive previews of each primitive (click a button, see the modal; click a button, see the toast).
- The thinking animation playing live.
- The Lottie / Rive asset playing live.
- A note on `prefers-reduced-motion` behaviour and how to test it.

The motion specimen is the single reference a new designer or engineer visits to answer "what does our motion look like now?".

## Starter guidance

- **Primitives over choreography.** The exercise asks for seven or eight primitives, not seven or eight choreographed moments. If you find yourself writing a 1.2-second "modal opens as the background dims as the toast slides in", step back — you have composed the primitives into a moment, which is fine, but the primitives themselves should be short and single-property.
- **Durations under 600 ms.** For interactive transitions. If a modal is taking 800 ms to open, something is wrong — either the duration or the composition.
- **Test `prefers-reduced-motion` from the first primitive, not at the end.** Chrome DevTools → Rendering panel → emulate prefers-reduced-motion. Keep it toggled on and verify every primitive still produces usable UI.
- **The thinking animation is the signature.** Spend your care budget here. Three hours is tight for everything plus a thinking animation; if something gets short-changed, let it be the Lottie hero (reuse a free asset) and not the thinking animation.
- **Do not animate layout properties.** `height`, `width`, `margin` are performance traps — they trigger layout. Prefer `transform` and `opacity`. If you must animate height (for an accordion), use a known technique (max-height tween, grid-rows tween, or `calc()` with ResizeObserver) and test for jank.
- **Spring selectively.** Framer Motion's spring is fine for a feedback pulse; it is not fine for every entrance in the product.

## Acceptance criteria

The deliverable is complete when:

- The primitive set is documented (seven or eight primitives, each with transform / duration / curve / use / composes-with).
- The duration-and-curve token set is authored in `motion.css` with the `prefers-reduced-motion` override.
- Three live primitive demos (modal, toast, reorder) exist and work.
- The "model is thinking" animation prototype exists, loops correctly, and respects `prefers-reduced-motion`.
- A streaming-cursor variant exists.
- One Lottie or Rive hero asset exists, is recoloured to the brand palette, and has a reduced-motion fallback.
- The `/design-system` motion specimen renders live.
- `brand.md` is updated with the motion token table and the "deferred / killed" notes (which richer motion investments were out of scope).

## Stretch goals

- **Design two alternate thinking animations** — one more energetic, one more quiet. Argue which one you would ship and under what positioning. This clarifies the direction and is the kind of artefact a founder conversation benefits from.
- **Prototype the streaming-text-plus-cursor surface in full.** A streaming LLM response with the cursor keeping pace, the correct timing, and the correct `prefers-reduced-motion` handling. Tie back to [`mod-104 chapter 04`](../../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md).
- **Run performance diagnostics.** Open Chrome DevTools's Performance panel on the live demos. Confirm the primitives animate at 60 fps and do not trigger layout thrash. Fix anything that drops below.
- **Author the motion tokens in W3C Design Tokens Format Module JSON** (preview of [`mod-107`](../../mod-107-design-system-and-tokens-at-small-team-scale/)). Transform through Style Dictionary into `motion.css` and an iOS Swift animation set as a dry run.
- **Record a one-minute video of the whole motion system in use** — primitives, thinking animation, Lottie hero. The video is the easiest handoff artefact to a marketing team or a brand consultant.
