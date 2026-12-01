# Inclusive Design Beyond Compliance — Cognitive, Situational, Network, and Language

## Why this chapter

Chapters 01–05 established the **legally-defensible floor** — WCAG 2.2 AA, Radix as the component foundation, automated and manual audits, the ADA / EAA framing. A product that lands all of that is accessible in a procurement sense and will survive a VPAT review.

It can still be hostile.

- To a user with dyslexia who cannot parse the microcopy on the signup page.
- To a user on a train platform at noon holding a phone in one hand against glare.
- To a user in São Paulo on a 3G connection whose first language is Brazilian Portuguese and whose browser is Chrome 95.
- To a parent with a sleeping infant on one arm, trying to navigate the product one-handed without waking the child.
- To the user with a sprained wrist, a migraine, or a recent eye-surgery recovery — not permanently disabled, but situationally or temporarily so.
- To a user who processes language differently, or who is reading late at night after a full day, or who grew up bilingual and defaults to a different pattern-recognition mode.

None of these are WCAG failures. All of them are design failures.

Inclusive design is **the discipline of designing for the full range of human variability — permanent, temporary, and situational — beyond the legally-defined accessibility floor**. The frame is grounded in work by [Heydon Pickering](https://inclusive-components.design/) <!-- needs-research: confirm current Inclusive Components URL -->, [Kat Holmes (Mismatch, 2018)](https://mitpress.mit.edu/9780262038881/mismatch/) <!-- needs-research: confirm current MIT Press Mismatch URL -->, [Microsoft's Inclusive Design Toolkit](https://inclusive.microsoft.design/) <!-- needs-research: confirm current Microsoft Inclusive Design URL -->, and decades of practice around universal design (Mace, Mueller, et al.).

This chapter covers:

- **The persistent / temporary / situational frame** from Microsoft's toolkit, grounded in a vocabulary for talking about disability that is not binary.
- **Heydon Pickering's Inclusive Components** as the component-level craft reference.
- **Cognitive accessibility** — reading level, memory load, interruption tolerance, time pressure.
- **Non-English users and localisation shape** — RTL, locale defaults, machine-translation-ready content.
- **Slow-network and low-end-device users** — bandwidth, performance, progressive enhancement.
- **AI-specific inclusive patterns** — language choice, model refusal behaviour, cultural bias, inclusive defaults.

Chapter 05 is the legal floor this sits above; chapter 07 is the handoff checklist this feeds.

## The persistent / temporary / situational frame

[Microsoft's Inclusive Design Toolkit](https://inclusive.microsoft.design/) <!-- needs-research: confirm current Microsoft Inclusive Design toolkit URL --> frames disability as a **mismatch between a person and their environment**, not an attribute of the person. The framing gives three axes:

- **Persistent disability.** A permanent condition — blindness, deafness, one-arm amputee, non-verbal.
- **Temporary disability.** A transient state — a broken arm in a cast, a sprained wrist, recovery from eye surgery, a serious infection that reduces cognition.
- **Situational disability.** A context that produces the same functional limitation — holding a baby one-handed in the same way a one-arm amputee experiences, trying to read a screen in direct sunlight the same way a user with low vision does, using a product in a quiet library the same way a user with hearing impairment relies on captions.

Microsoft's canonical example: **one arm**. A persistent one-arm user is someone whose amputation or birth-difference means they have one arm. A temporary one-arm user is someone with a broken arm in a cast. A situational one-arm user is a parent holding a baby. All three need **a product operable one-handed**, regardless of which path brought them to that context. Designing for the persistent user solves for all three.

The implication for a founding team: **designing for the WCAG-defined permanent disability categories produces solutions that serve the much larger population of temporary and situational cases**. A product that is operable one-handed is a better product for everyone; a product with excellent keyboard-only operability is a better product for a user with a wrist injury; a product with high contrast is a better product in bright sunlight.

This is the reframing that makes inclusive design a business argument, not a charity argument. The user base you reach by designing inclusively is **much larger than the permanent-disability population alone** <!-- needs-research: confirm Microsoft's Inclusive Design "one arm / 26,000 / 20 million / 8 million" population-breakdown figure or current cite -->.

## Heydon Pickering's Inclusive Components

[Heydon Pickering](https://heydonworks.com/) <!-- needs-research: confirm current Heydon Pickering site URL --> has authored two canonical books on inclusive-design practice:

- **[Inclusive Design Patterns](https://www.smashingmagazine.com/printed-books/inclusive-design-patterns/)** <!-- needs-research: confirm current Smashing Magazine Inclusive Design Patterns URL --> (Smashing Magazine, 2016). Patterns for page-level accessibility.
- **[Inclusive Components](https://inclusive-components.design/)** <!-- needs-research: confirm current Inclusive Components URL --> (2017; also available as a blog). Component-by-component walkthrough: toggle buttons, collapsible sections, menu buttons, tooltips, data tables, notifications, tab interfaces, cards, data visualisations, image grids, content sliders, autocomplete.

Each component chapter follows a consistent shape:

- **Common broken implementation.** Usually a `<div onclick>` and a prayer.
- **Semantic markup.** The right HTML elements with correct roles.
- **Keyboard interaction.** What the user expects to press.
- **Screen-reader experience.** What the user should hear.
- **Visual presentation.** How the component looks without undoing the semantic work.
- **Progressive enhancement.** How the component degrades gracefully when JavaScript is off, slow, or failed.

The founding-stage reading list:

- **The Menu Button and Combobox chapters** for component-level depth beyond what chapter 02's Radix framing provides.
- **The Notifications chapter** for toast / live-region handling.
- **The Data Tables chapter** for anything table-shaped in the product (dashboards, lists, pricing comparison tables on the marketing site).
- **The Tab Interfaces chapter** for the tabs patterns [chapter 02](02-aria-authoring-practices-and-radix.md) covered mechanically.

Pickering's writing is **both the right level of detail and short enough to read in a week**. Two hours of reading Inclusive Components lifts the founding designer's component accessibility discernment noticeably.

## Cognitive accessibility

Cognitive accessibility is the widest and least-specified part of accessibility. WCAG 2.2 adds only partial support — **3.1.5 Reading Level (AAA)**, **3.2.6 Consistent Help (A)**, **3.3.7 Redundant Entry (A)**, **3.3.8 Accessible Authentication (AA)**. The rest is design practice.

### The user populations

Cognitive accessibility touches:

- **Learning disabilities** — dyslexia, dyscalculia.
- **Attention disorders** — ADHD.
- **Memory impairments** — early-stage dementia, post-concussion recovery, chronic fatigue.
- **Autism spectrum** — sensitivity to overload, literal interpretation.
- **Anxiety and depression** — reduced executive function.
- **First-language-not-English users** — processing cost of a second language.
- **Any tired human** — the single most common cognitive-accessibility population; everyone belongs to it occasionally.

### The design practices

The practices overlap substantially between populations. A product that is cognitively accessible for a user with ADHD is a product that is also more accessible for a tired user.

- **Plain language.** Short sentences. Common words. No jargon unless the audience knows it. Not "utilise" when "use" is right. Not "leverage" when "use" is right. The [Hemingway editor](https://hemingwayapp.com/) <!-- needs-research: confirm current Hemingway editor URL --> or [Readability.io](https://readable.io/) <!-- needs-research: confirm current Readable.io URL --> can score reading level; aim for grade 8 or below for consumer copy, grade 10–12 for technical copy.
- **One primary action per surface.** A screen with four CTAs of equal weight produces decision paralysis. Pick one. Everything else is secondary.
- **Visible process state.** "Step 2 of 4". "Processing — this takes about 10 seconds". "Saved — last change 2 minutes ago". The user who loses track of state is the user who gives up.
- **Confirm before destructive actions.** A destructive action (delete, archive, cancel subscription) should require a second interaction — not for rate-limiting, but for cognitive load. The confirm step is also where you provide the undo window.
- **Forgiveness.** A good product has reversible actions. The user who mis-clicks a button, mis-selects a model, mis-types a prompt should be able to undo in one action.
- **Reduce memory load.** Do not require the user to remember things across screens. Show the context. Pre-fill what you know. Reference what the user said two steps ago.
- **No time pressure unless necessary.** Session timeouts, auto-dismissing error messages, countdown prompts — cognitively hostile. Let the user read at their own pace.
- **Consistent patterns.** The same action appears in the same place across surfaces. The user does not have to re-learn each page.

### AI-specific cognitive load

AI products have specific cognitive-load traps.

- **Streaming responses that make the user wait before they can act.** If the user can't cancel, re-prompt, or copy mid-stream, they are blocked for seconds or minutes on every turn. Fix: cancel / stop button on every stream; copy becomes available at the first stable sentence.
- **Unbounded conversation history that the user must scroll through to find yesterday's answer.** Search, pin, and summary surfaces reduce memory load.
- **Model-pickers with ambiguous names.** "Claude 3.5 Sonnet" vs "Claude 3 Opus" vs "GPT-4o" means nothing to a tired non-expert; provide a human-readable descriptor ("Fast everyday model", "Deep reasoning model"). Advanced users can still see the full model name.
- **Tool calls that run autonomously without explaining what they did.** The user who watches "Running web search… Done" six times does not know what happened. Each step needs a 1-line summary ("Checked example.com for current pricing").
- **Confidence surfaces that are only shown when confidence is low.** Users do not learn to read the signal; they are surprised when it appears. Better: always show confidence, with low-confidence visually emphasised.

The pattern language in [mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/) sits inside the cognitive-accessibility frame.

## Non-English users and localisation shape

### The reality

The product's first users may be English speakers; the product's thousandth users will not all be. A founding-stage startup that has thought even lightly about non-English users ships a product that scales to multilingual markets without a 6-month rewrite.

### The baseline (no full i18n yet)

Even without full internationalisation, the floor:

- **`lang` attribute on `<html>` and on any text in a different language.** `<html lang="en">`; `<blockquote lang="fr">`. Screen readers switch voices when `lang` changes; machine translators use it.
- **Content written for translation.** Short sentences. No idioms. No puns. No pop-culture references that assume a locale. The content that is fun in English and painful to translate is not actually fun; it is a future liability.
- **Avoid baking text into images.** Text in images cannot be translated. Text as actual text can.
- **Locale-aware formatting.** Dates, numbers, currency. `Intl.DateTimeFormat`, `Intl.NumberFormat` are the baseline; a hard-coded "2 Jan, 2026" that renders wrong for 90% of the world is a signal of monolingual design.
- **RTL readiness.** Design decisions that assume left-to-right text (icons anchored to the left, progress bars that fill rightward) break for Arabic, Hebrew, Persian, Urdu. Modern CSS logical properties (`margin-inline-start`, `padding-block-end`) are RTL-friendly; absolute positioning with `left: 0` is not.
- **Non-Latin typography.** The brand font ([mod-106](../mod-106-founding-stage-brand-identity/)) may not cover Cyrillic, Greek, CJK, Devanagari glyphs. If the product will ever ship in those scripts, the fallback font strategy is a founding decision, not an afterthought.

### When full i18n becomes the right investment

Full i18n (translation pipeline, locale negotiation, locale-aware content, review by native speakers) is usually a Series A investment — the decision falls out of go-to-market.

What a founding designer does before that investment: **do not introduce surfaces that are structurally hostile to translation**. A homepage with "Try our mind-blowing AI copilot today!" is not translatable without rewrite in any language. A homepage with "AI assistant for your team" is.

### AI-specific language considerations

- **Which languages the model can use well.** Claude, GPT-4, Gemini all handle major languages well; smaller / open models have language-coverage variability. The product's practical language coverage is the model's language coverage, not the UI's.
- **Right-to-left streaming text.** Streaming a right-to-left response is a different rendering problem than streaming left-to-right. Verify on a real Arabic / Hebrew prompt before shipping an RTL version.
- **Code-switching users.** A bilingual user may prompt in English and expect a response in Spanish, or mix within a single message. Model behaviour on this is variable; the UI should not strip or normalise.
- **Translation of UI vs model output.** The UI chrome (buttons, menus, errors) is translated by your team. The model output is produced by the model. A product translated to French where the UI is French but every model response is English is inconsistent; the answer is to include the user's locale in the model's system prompt and set a locale preference.

## Slow networks and low-end devices

### The reality

The founding team is probably on a 1 Gbps Wi-Fi connection using M-series MacBooks and the latest iPhone. The median global web user is on a much slower connection and a cheaper device.

- **The HTTP Archive reports** <!-- needs-research: confirm current HTTP Archive Web Almanac URL and specific statistics on median page weight, median device --> show the median mobile page is substantially heavier than it needs to be, and median mobile network conditions are substantially slower than the founding team's test environment.
- **A product that takes 8 seconds to load on a mid-tier Android on 3G** is a product most users in India, Indonesia, Nigeria, Brazil, and much of Latin America will not use.

### The practices

- **Measure on a throttled device.** Chrome DevTools has "Slow 4G" and "Low-end mobile" simulation; Lighthouse / PageSpeed Insights include a "Mobile" score computed under those conditions. The founding team's test matrix should include "slow 4G, low-end mobile" as a standard pre-ship check.
- **Keep bundle size honest.** [Next.js analyzer](https://www.npmjs.com/package/@next/bundle-analyzer) <!-- needs-research: confirm current Next.js bundle analyzer URL --> or similar on every major change. The target: no route exceeds the budget you set (common founding-stage number: < 200 KB JavaScript per route, < 50 KB CSS).
- **Server-render what can be.** The marketing site, the auth pages, the default dashboard view — all candidates for server rendering / static generation. A client-rendered SPA with 400 KB of JS before the user sees anything is a product the slow user leaves.
- **Progressive enhancement.** The signup form submits via a standard HTML POST if JavaScript fails. The dashboard shows at least a text-level fallback. The marketing hero has a static image fallback behind the auto-playing video. This is table stakes in 2026 and still routinely skipped.
- **Images sized to the viewport.** A 2000×1500 hero image rendered at 800 × 600 wastes 60% of the download. Modern `<picture>` and `<img srcset>` handle this; [Next.js Image](https://nextjs.org/docs/app/building-your-application/optimizing/images) <!-- needs-research: confirm current Next.js Image docs URL --> handles it automatically.
- **Avoid blocking auth / onboarding on heavy bundles.** The signup flow should be served from a lean route; the full-fat dashboard bundle loads after sign-in, not before.

### The device axis

Modern JavaScript performance on a $150 Android is not like performance on a MacBook Pro. A dashboard that is "snappy enough" on your M-series laptop can be "unusable" on a mid-range Android phone. Chrome DevTools "CPU throttling" to 4x or 6x slower approximates this; running on an actual sub-$200 device every month catches what simulation misses.

### Who this serves

Slow networks and low-end devices disproportionately affect:

- Users outside wealthy urban centres.
- Users in emerging markets.
- Low-income users in every market.
- Users on mobile data in rural areas.
- Users whose device has aged 3+ years.
- Users at a conference venue, airport, or hotel with saturated Wi-Fi.
- Everyone, some of the time.

Shipping a product that only works on new, premium devices on fast networks is a product that excludes an enormous population. It is not a WCAG failure; it is a market and ethics failure.

## Inclusive defaults — the daily practice

A product's defaults are the choices made for the user before the user makes a choice. Default choices affect every user who does not change them, which is most users.

- **Default to dark-mode-respected.** The user's OS setting is the first signal; do not override.
- **Default to reduced-motion-respected.** Already covered in [chapter 01](01-wcag-22-aa-baseline.md).
- **Default to the user's locale.** Date formats, number formats, currency (where applicable). Not "detect once and freeze"; respect the browser locale on each load.
- **Default sensible inclusive content.** Signup forms that ask "name" (not "first name" + "last name", which breaks for users whose names don't fit that structure). Pronoun fields that accept free text. Country dropdowns that start at the user's country.
- **Default to accessible model behaviour where possible.** A model-picker that defaults to a well-tested, non-experimental model. A prompt that defaults to a conservative tone until the user specifies otherwise.
- **Default to privacy-respecting choices.** Not an accessibility concern strictly, but an inclusive-design concern — the user who does not change the defaults should not be worse off than the user who does.

## Inclusive language and content

- **Avoid metaphors that exclude.** "Sanity check" has fallen out of favour in some contexts; "sense check" or "quick check" is a safe alternative. "Grandfathered" has a specific pejorative US history; "legacy" or "existing" work. "Blind spot" as metaphor is widely used but worth considering per audience.
- **Avoid ableist idiom.** "This design is tone-deaf" (consider: "out of touch"). "Falling on deaf ears" (consider: "unheard"). "That's crazy" (consider: "surprising", "unexpected"). These idioms are deeply embedded in English and perfect replacement is both impossible and not the goal; the goal is awareness that lets you make the small substitution where it matters.
- **Gender-neutral by default.** "They" over "he/she". The user who wrote their first name as "Kim" is not a "he" or a "she" to the product.
- **Non-ableist imagery.** Stock-photo inclusivity is cheap now; the avatar library on the signup page should reflect a spectrum of bodies, abilities, ages, and skin tones. Representation is a product decision, not a diversity-week decision.

## The spec-doc addition

The [mod-108 handoff spec template](../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md) has an **Accessibility** section. Expanding it with inclusive-design items turns the handoff into an inclusive-handoff:

```markdown
## Accessibility

- WCAG 2.2 AA conformance for every state (contrast, keyboard, focus-visible,
  labels, alt, reduced motion, target size).
- Radix primitives used for all interactive widgets.
- Automated audit pass (axe DevTools + WAVE) with zero Critical / Serious.
- Manual screen-reader walkthrough on the critical journey.

## Inclusive design

- Cognitive: reading level grade 8 or below for consumer copy. Session
  timeouts generous or warning-before-logout.
- Localisation: `lang` attribute set; no text baked into images; RTL-ready
  (logical CSS properties, mirrored icons where directional).
- Network: route stays under 200 KB JS budget; works on throttled "Slow 4G".
- Device: tested on a low-end Android ($200 range, 3+ years old).
- Content: reviewed for ableist idiom and exclusionary metaphor.
- Defaults: respects OS dark mode and reduced-motion; honours browser locale.
```

Chapter 07 picks this up in detail — the inclusive-handoff checklist as a required field in the acceptance review.

## What NOT to carry at this chapter's altitude

- **The WCAG mechanics** — chapters 01–04.
- **The legal baseline** — chapter 05.
- **The handoff integration** — chapter 07.

## Summary

- **Inclusive design extends the legally-defensible accessibility floor** to cover cognitive, situational, temporary, network, device, and language dimensions.
- **Microsoft's persistent / temporary / situational frame** rearticulates disability as a mismatch between a person and their environment. Designing for the persistent user solves for the much larger temporary and situational populations.
- **Heydon Pickering's Inclusive Components** is the two-hour read that lifts component-level accessibility craft; pair with the Radix / APG work from chapter 02.
- **Cognitive accessibility is practice, not spec.** Plain language, one primary action, visible state, forgiveness, no time pressure, consistent patterns. AI-specific traps include streaming that blocks the user, unbounded history, ambiguous model-pickers, silent tool calls.
- **Non-English users are coming.** Even before full i18n: `lang` attribute, translation-ready content, locale-aware formatting, RTL-safe layout, non-Latin font fallbacks. Avoid baking structural hostility to translation into founding-stage surfaces.
- **Slow networks and low-end devices are the norm outside the founding team's test environment.** Throttled testing, bundle budgets, server rendering, progressive enhancement, responsive images. The "works great on a new MacBook" bar excludes an enormous population.
- **Defaults are inclusive-design decisions.** Dark mode, reduced motion, locale, naming fields, model-pickers, privacy. Users who do not change defaults should not be worse off than users who do.
- **Inclusive language is a small daily substitution.** Awareness, not a vocabulary ban.
- **The spec template grows an Inclusive-design section.** Handoff checklists become inclusive-handoff checklists; chapter 07 closes the loop.

Chapter 07 picks up **accessibility and inclusion in the handoff** — the spec-template changes, acceptance-review additions, and 'done-done' expansions that bake this module's work into the mod-108 contract.
