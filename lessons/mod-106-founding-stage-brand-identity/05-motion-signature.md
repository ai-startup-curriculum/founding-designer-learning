# Motion Signature — Primitives, Timing Curves, and Vocabulary

## Why this chapter

Motion is the brand decision most founding-stage products either over-invest in or skip entirely. Over-investment produces a product that feels like a motion-graphics reel — every transition is a staged choreography, the user's attention is pulled to transitions rather than to content, and the product reads as performative. Skipping motion produces a product that feels mechanical — state changes snap into place with no interpretive cushion, loading states flicker, and the surface reads as unfinished.

The motion signature is the middle discipline: **a small, consistent vocabulary of entrance, exit, loop, and feedback animations, authored on a shared set of timing curves and durations, that gives the product a kinetic identity without competing with content**. For an AI product in particular, the motion signature also carries a specific brand job that non-AI products do not have — the *"model is thinking"* indicator (the streaming cursor, the ambient glow, the breathing dot) that reads as the product's personality in a way nothing else does.

This chapter is the founding-stage version of the discipline. It covers the primitives (what you actually need to design), the timing curves and durations (the math that makes it consistent), the "model is thinking" motion-signature decision in particular, the three working motion-tooling references (Lottie, Rive, Motion One) and when each applies, and the accessibility obligations (`prefers-reduced-motion`) that make motion safe to ship.

[`mod-104 chapter 04`](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md) covered motion signature from the AI-UX perspective — specifically, the streaming / loading animation as a product-identity cue. This chapter picks up the broader motion system that signature lives inside.

## The motion primitives — the vocabulary you actually need

A founding-stage product does not need twenty distinct animations. It needs a small, consistent vocabulary — seven or eight primitives — that every component in the product uses. If a new animation is needed, it is almost always composable from the existing primitives rather than requiring a new one.

A workable founding-stage primitive set:

- **Fade in / out** — opacity 0 → 1 or 1 → 0. The most-used primitive. Toasts, tooltips, dropdowns, side-sheet contents.
- **Slide in / out (from a direction)** — translate and fade. Modals, side sheets, drawer surfaces, stacked notifications.
- **Scale in / out** — grow or shrink from a point. Popovers, context menus, "created" confirmations. Almost always paired with a fade.
- **Expand / collapse** — height (or width) 0 → auto or reverse. Accordion sections, "show more" rows, expandable cards.
- **Reorder / position** — translate from position A to position B with the rest of the layout filling in. List sorting, drag-and-drop. [FLIP animation](https://aerotwist.com/blog/flip-your-animations/) <!-- needs-research: confirm Paul Lewis's original FLIP post URL --> is the canonical implementation technique.
- **Loading pulse / shimmer** — a repeating low-amplitude animation on a placeholder (see [`mod-104 chapter 04`](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md) for the skeleton / shimmer treatment). The *waiting* animation.
- **Feedback micro-pulse** — a small scale or opacity shift on a successful action (button press, star-favouriting, copying). Signals "the system heard you".
- **Streaming cursor / thinking indicator** — the AI-specific primitive: a cursor that blinks or breathes while tokens stream, and a "thinking" indicator (often a breathing dot or gradient shimmer) while the model is pre-stream processing. The chapter's brand-signature decision.

Everything else is a composition. A modal entrance is `fade-in + scale-in from 95%`. A toast enter-and-exit is `slide-in-down then fade-out-up`. An expanding card is `expand + fade-in of revealed content`.

A rule: **if a surface needs a motion that is not expressible as a composition of the primitives, either revise the design or extend the primitive set deliberately**. One-off animations proliferate quickly and produce a visibly inconsistent surface by month six.

## Timing curves and durations — the math

Motion feels right not because of what animates but because of *how fast* and *with what easing*. Getting the math right makes a small primitive set feel professional; getting it wrong makes even a rich animation set feel amateur. Three choices, each on a short list.

### Durations

| Duration band    | Range       | Use                                                           |
|------------------|-------------|---------------------------------------------------------------|
| `instant`        | 0 ms        | Reserved for `prefers-reduced-motion: reduce` fallbacks       |
| `micro`          | 80–120 ms   | Feedback pulses, hover state, focus transitions               |
| `short`          | 150–200 ms  | Tooltip / popover enter, small element fade                   |
| `standard`      | 250–350 ms  | Modal / drawer / sheet open, expand / collapse                 |
| `emphasised`     | 400–600 ms  | Hero animation, page-level transition, celebratory feedback   |
| `ambient`       | 1500+ ms    | Loops (loading pulse, breathing indicator, streaming cursor)  |

Three cross-cutting rules:

- **Exits are 50–80% of the duration of their entrances.** An exit that takes as long as the entrance feels slow; a user dismissing a modal expects the modal gone, not escorted out. This is the [Material Design 3 motion](https://m3.material.io/styles/motion/overview) convention <!-- needs-research: confirm current Material 3 motion URL and the exit-shorter-than-enter guidance -->.
- **Durations scale with distance.** A 20 px slide at 150 ms looks fine; a 600 px slide at 150 ms is a blur. Longer travel = longer duration.
- **Never over 600 ms for interactive transitions.** Anything longer either needs a loading state (the transition is implying work is happening), or it is too slow — users notice above 600 ms and begin reading transitions as lag.

### Timing curves (easing)

The timing curve is the shape of the animation's acceleration. Three curve types cover almost every founding-stage need:

- **Ease-out** (`cubic-bezier(0, 0, 0.2, 1)` — Material's "deceleration") — fast at start, slows at end. Used for entrances. The element is already moving when the user's eye catches it, then settles. Feels responsive.
- **Ease-in** (`cubic-bezier(0.4, 0, 1, 1)` — Material's "acceleration") — slow at start, fast at end. Used for exits. The element lingers briefly before accelerating away. Feels decisive.
- **Ease-in-out** (`cubic-bezier(0.4, 0, 0.2, 1)` — Material's "standard") — slow-fast-slow. Used for in-place transitions (reorder, size change, position change) where there is no clear entrance or exit direction.

Three more specialised curves, used sparingly:

- **Spring** — a physics-based curve with a slight overshoot. Available directly in Motion One, iOS UIKit, and Framer Motion. Useful for feedback micro-pulses and for a specific brand feel (Apple's UIKit animations are predominantly spring-based). Use for occasional accents, not everywhere — a product where every transition springs feels bouncy and unserious.
- **Linear** — no easing. Only correct for continuous indeterminate motions: a streaming cursor blink, a continuous progress bar, a loop that is meant to feel mechanical. Interactive transitions on linear feel robotic; never use linear for enter / exit.
- **Custom brand curve** — a `cubic-bezier` tuned for your product specifically. Rarely worth the effort at founding stage; the Material three-curve set covers 95% of needs.

[Material Design 3 Motion](https://m3.material.io/styles/motion/easing-and-duration/applying-easing-and-duration) <!-- needs-research: confirm current M3 easing-and-duration page URL -->, [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion), and [Microsoft Fluent Motion](https://fluent2.microsoft.design/motion) <!-- needs-research: confirm current Fluent Motion URL --> are the three big-platform anchors; they converge on the same three-curve set with small cosmetic differences.

### The duration + curve table — the whole motion spec in one view

| Primitive                    | Duration     | Curve             |
|------------------------------|--------------|-------------------|
| Fade in                      | 150–200 ms   | Ease-out          |
| Fade out                     | 100–150 ms   | Ease-in           |
| Slide in (modal / drawer)    | 250–300 ms   | Ease-out          |
| Slide out                    | 200 ms       | Ease-in           |
| Scale in (popover)           | 150 ms       | Ease-out          |
| Expand (accordion)           | 250 ms       | Ease-in-out       |
| Reorder (FLIP)               | 300 ms       | Ease-in-out       |
| Feedback micro-pulse         | 80–120 ms    | Ease-in-out or spring |
| Loading shimmer loop         | 1500 ms (loop)| Linear           |
| Streaming cursor blink       | 1000 ms (loop) | Steps or linear |
| Breathing "thinking" indicator| 2000 ms (loop)| Ease-in-out      |

This table *is* the motion spec for most founding-stage products. Encoded as design tokens — `--motion-duration-short: 150ms`, `--motion-ease-out: cubic-bezier(0, 0, 0.2, 1)` — and consumed by components, the spec produces consistent motion without per-component authorship.

## The "model is thinking" signature — the AI-specific move

Every AI product makes a motion-signature decision for the *"model is thinking"* state — either deliberately or by default. This is the small animation (gradient, breathing dot, shimmer, pulsing shape) that marks the AI is working, pre-stream or mid-stream. It is the most-watched animation in the product by orders of magnitude, and the one users associate most strongly with product identity.

[`mod-104 chapter 04`](../mod-104-ai-specific-ux-patterns/04-streaming-cancel-and-motion-signature.md) covered this from the AI-UX angle. Picking up from a brand perspective:

- **A product-specific motion signature is cheaper to produce than a product-specific symbol and carries more brand weight.** A good signature animation becomes recognisable in a loading GIF embedded in a tweet, in a product-launch video, in a demo on a phone across a room. A symbol has to be taught; a motion signature teaches itself because the user watches it repeatedly during normal use.
- **The current public references in 2025–2026:** the ChatGPT streaming cursor (blinking block), Claude's gradient-shimmer "thinking" pulse <!-- needs-research: confirm exact Claude thinking-state animation and version; it has changed across releases -->, Perplexity's four-dot bounce <!-- needs-research: confirm Perplexity's current loading / thinking animation -->, Gemini's gradient-sweep. Each is recognisable to its user base and connects to the broader brand.
- **Trade-offs at founding stage.** A custom "thinking" animation takes a day or two of focused motion work; a generic shimmer takes an hour. The former is a brand-defining investment; the latter is adequate. Most products start with the latter and upgrade when the product is validated. There is no wrong answer here — the wrong answer is to invest six weeks on a thinking animation before the product has an onboarding flow.
- **The streaming cursor is a separate decision.** The thinking animation ends when tokens start arriving; the streaming cursor animates during the stream. A product can have a signature thinking animation and use a default cursor; or a default thinking state and a custom cursor; or both custom; or neither. The recommended founding-stage default: a tuned blinking cursor (2 or 3 Hz, no fade) and a generic shimmer for thinking, with the option to invest in a custom thinking animation once the product is launched.

## Working motion-tooling references — Lottie, Rive, Motion One

At founding stage, three tools cover ~95% of the motion authoring work. Each has a different strength.

### Motion One (and Framer Motion) — in-product UI motion

[Motion One](https://motion.dev/) is a small, modern web animation library built on the Web Animations API. [Framer Motion](https://www.framer.com/motion/) <!-- needs-research: confirm current Framer Motion URL; Framer has rebranded Motion several times --> is the React-specific library from the same author with a declarative component API. Use either (or the lower-level Web Animations API directly) for **in-product UI motion** — the entrance / exit / feedback primitives that every component uses.

Reasons to use it:

- **Declarative, token-friendly.** Durations and curves can come from CSS variables / token values; components animate without one-off code.
- **Performant.** Uses the Web Animations API under the hood, which runs on the compositor thread (off the main JS thread) for transform and opacity animations. No `requestAnimationFrame` overhead.
- **Framework-friendly.** Framer Motion is the React-ecosystem default; `motion-dev` the framework-agnostic one.

The founding-stage default stack for in-product motion is Framer Motion if the product is React (which it almost always is), and `motion` or the Web Animations API directly otherwise.

### Lottie — illustration / icon animations, marketing

[Lottie](https://airbnb.design/lottie/) is Airbnb's JSON-based vector-animation format, exported from After Effects (via the [LottieFiles Bodymovin plugin](https://lottiefiles.com/)) and played in a lightweight web / iOS / Android runtime. Use it for **pre-rendered, non-interactive animations** — the hero illustration on the marketing site, the icon that plays when onboarding completes, the 404 page animation.

Reasons to use it:

- **Portable.** One JSON file plays identically on web, iOS, and Android.
- **Scalable.** Vector, so no pixel loss at any size.
- **Small.** JSON compresses well; a complex Lottie is often smaller than the equivalent GIF.
- **Friendly to the motion-design workflow**: a motion designer works in After Effects (or [Haiku](https://www.haiku.ai/) <!-- needs-research: confirm Haiku Animator current URL and status; Haiku has been through multiple ownership changes -->, or now in [LottieFiles' own authoring tool](https://lottiefiles.com/)) and exports; no code needed from the author side.

Reasons to be careful:

- **Not interactive.** Lottie is a playback format, not an animation runtime you can drive with gestures. For interactive motion, use Rive or Framer Motion.
- **JSON bloat.** A complex After Effects composition can produce a 500 KB JSON file. Check file size before shipping.

### Rive — interactive animations with state

[Rive](https://rive.app/) is a vector-animation tool with a built-in state-machine graph; animations can transition based on inputs, hover, scroll position, data values, or component state. Use it for **interactive animations** — the illustration that animates in response to user input, the thinking animation that varies with the model's confidence, the custom loading animation that responds to progress.

Reasons to use it:

- **State machines built in.** You can author "idle → hover → active → success" as graph transitions without writing imperative animation code.
- **Runtimes for every platform.** Web, iOS, Android, Flutter, Unity.
- **Smaller than Lottie for interactive cases.** Where Lottie would ship multiple files for multiple states, Rive ships one.

Reasons to be careful:

- **Learning curve.** Rive's editor is distinct from After Effects; motion designers may need a ramp.
- **File-size / CPU cost on complex animations.** Simpler is better; a Rive animation with 50 state-machine inputs and 1000 keyframes will tax the browser.

### Which tool when

| Need                                                | Tool                              |
|-----------------------------------------------------|-----------------------------------|
| Component entrance / exit, feedback, hover          | Framer Motion / Motion One / CSS  |
| Marketing hero illustration, static animation       | Lottie                            |
| Interactive illustration, state-machine behaviour   | Rive                              |
| Streaming cursor, thinking shimmer                  | CSS / Motion One (keep it cheap)  |
| Icon micro-interaction                              | Lottie or CSS depending on complexity |

A founding-stage product can often ship with **just CSS animation + Framer Motion**. Lottie and Rive are optional investments for the first custom illustration beat.

## Encoding motion as tokens — the design-system integration

Motion is encoded alongside colour and typography as design tokens. A minimal shape:

```css
:root {
  /* Durations */
  --motion-duration-micro:    100ms;
  --motion-duration-short:    150ms;
  --motion-duration-standard: 300ms;
  --motion-duration-emphasised: 500ms;

  /* Easing */
  --motion-ease-out:    cubic-bezier(0, 0, 0.2, 1);
  --motion-ease-in:     cubic-bezier(0.4, 0, 1, 1);
  --motion-ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
  --motion-linear:      linear;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration-micro:    1ms;
    --motion-duration-short:    1ms;
    --motion-duration-standard: 1ms;
    --motion-duration-emphasised: 1ms;
    --motion-ease-out:    step-end;
    --motion-ease-in:     step-end;
    --motion-ease-in-out: step-end;
  }
}
```

Two layers: **primitive tokens** (durations and curves) and **role usage** (components reference the tokens). The `prefers-reduced-motion` media-query block collapses motion to effectively-instant across the whole system with a single override — more below.

The W3C Design Tokens Format Module shape, picked up in [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/), extends this to cross-platform motion tokens (iOS `.animation`, Android `Duration`, CSS variables) through [Style Dictionary](https://amzn.github.io/style-dictionary/) <!-- needs-research: confirm Style Dictionary motion-token support --> or similar transformer.

## Accessibility — `prefers-reduced-motion`

Motion has an accessibility obligation that is easy to meet and widely skipped. [WCAG 2.2 SC 2.3.3 (Animation from Interactions, AAA)](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) recommends that motion triggered by interaction can be disabled unless essential; [SC 2.2.2 (Pause, Stop, Hide, A)](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) requires that auto-playing motion over 5 seconds can be paused.

The practical rules:

- **Respect `prefers-reduced-motion: reduce` everywhere.** Users with vestibular disorders, migraine triggers, or attention-related conditions can toggle "reduce motion" in their OS. Your motion system must respond. The CSS media query (see the token block above) is the easiest pattern; it collapses durations to effectively zero and replaces easing with `step-end` so animations snap rather than tween.
- **Do not just disable motion — replace it.** A motion-reduced user still needs feedback that a state has changed. Instead of a 300 ms slide-in, show the element at final position with a short opacity fade (under 100 ms, which many users with vestibular sensitivity can tolerate). Instead of a scroll-triggered animation, show the element in its final state. The reduced-motion mode should feel decisive, not broken.
- **Essential motion that cannot be reduced** (a loading indicator — the user has to know something is happening) still minimises amplitude. A pulsing dot can pulse less; a spinning loader can spin slower. Do not disable it outright.
- **Test with the system setting on.** macOS → Accessibility → Display → Reduce Motion. Windows → Settings → Accessibility → Visual Effects → Animation. iOS → Accessibility → Motion → Reduce Motion. [Chrome DevTools has a Rendering emulation for it](https://developer.chrome.com/docs/devtools/rendering/) <!-- needs-research: confirm current Chrome DevTools emulate-reduced-motion URL -->.
- **Auto-playing animations over 5 seconds need a pause control.** A hero-video loop on the marketing site needs a pause button, or it needs to auto-pause when out of viewport.

Shipping a product without a `prefers-reduced-motion` handler is both an accessibility defect and — increasingly — a legal risk; the [EU Accessibility Act (EAA)](https://ec.europa.eu/social/main.jsp?catId=1202) <!-- needs-research: confirm current EAA reference URL; deadline for application was 28 June 2025 --> brings WCAG 2.2 AA into enforceable scope for many products in the EU. Deeper accessibility treatment is in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

## Common anti-patterns

- **Scroll-driven parallax everywhere.** A hero with a parallax scroll looks sophisticated the first time and reads as vestibular-trigger noise the fifth. Reserve parallax for a single distinct marketing moment, not for every scroll surface.
- **Spring everywhere.** Spring easing on every component produces a product that feels like a toy. Use spring for occasional feedback accents; keep everything else on the three-curve Material set.
- **Different durations across components.** A modal opens in 250 ms, a drawer in 400 ms, a toast in 180 ms — none deliberately. The user does not consciously notice but the product reads as unpolished. Tokens prevent this.
- **Over-authoring the streaming cursor.** The streaming cursor has one job (confirm the stream is alive). A cursor that pulses in three colours, rotates, and sweeps is distracting. Keep it under-designed.
- **No `prefers-reduced-motion` handler.** The single most common accessibility defect in motion. A one-time 10-line CSS block fixes most of it; shipping without it is embarrassing.
- **Six-week custom thinking animation before shipping the MVP.** Scope-creep. Use a generic shimmer first; invest in the custom thinking signature after product validation.
- **Motion that blocks interaction.** A 500 ms modal-close animation that disables the "close" button for 500 ms feels broken even if visually smooth. Motion runs; the user can click.

## What NOT to carry at this chapter's altitude

- **Deeper motion-design craft** — character-animation, sophisticated camera moves, cinematic transitions. Belongs to a motion-design specialist role.
- **Scroll-driven storytelling at marketing-site scale** — belongs to marketing-site design; covered in [`mod-111`](../mod-111-marketing-site-and-content-design/).
- **Motion-tokens engineering at scale** — W3C Design Tokens Format Module, Style Dictionary transformers. [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).
- **Accessibility beyond `prefers-reduced-motion`.** [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- **Agent-run / voice-agent motion UX.** [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).

## Summary

- **Seven to eight motion primitives** (fade, slide, scale, expand, reorder, pulse, feedback, streaming / thinking) cover almost every founding-stage need. Everything else is composition.
- **Three timing curves (ease-out for enter, ease-in for exit, ease-in-out for in-place)** and **six duration bands (micro, short, standard, emphasised, ambient)** — a minimal, consistent, token-encoded spec.
- **Exits are 50–80% of entrances.** Durations scale with distance. Nothing interactive over 600 ms.
- **The "model is thinking" signature** is the AI-specific brand move — recognisable, learned-through-use, higher-leverage than a symbol. Start generic, invest in custom after validation.
- **Three motion tools, picked by use case** — Framer Motion / Motion One for UI, Lottie for pre-rendered illustration, Rive for interactive / state-machine animation. Most founding-stage products ship with just CSS + Framer Motion.
- **Encode motion as design tokens** (durations and curves) consumed by components. The `prefers-reduced-motion` override collapses the whole system with one media-query block.
- **Respect `prefers-reduced-motion` everywhere.** Replace motion, do not just disable it. Minimise amplitude for essential motions.

Chapter 06 closes the module — fencing off the parts of brand craft that belong to a later role (deeper brand architecture, naming, brand strategy) and defending the founding-stage scope you just authored.
