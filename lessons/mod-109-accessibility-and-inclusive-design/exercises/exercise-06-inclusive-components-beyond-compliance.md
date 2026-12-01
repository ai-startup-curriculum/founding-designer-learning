# exercise-06: Inclusive Components Beyond Compliance

**Estimated effort:** 2 hours

## Objective

Apply the inclusive-design practices from [chapter 06](../06-inclusive-design-beyond-compliance.md) to **one real product surface** — pushing beyond the WCAG floor into cognitive, situational, network, device, and language considerations. Produce concrete improvements, not a list of principles.

The exercise is the muscle-building for designing above the legally-defensible floor in a way the team can repeat.

## Prerequisites

- Read [chapter 06 — Inclusive Design Beyond Compliance](../06-inclusive-design-beyond-compliance.md).
- Completed [exercise 01](exercise-01-wcag-22-aa-journey-audit.md) at minimum (you need the WCAG floor established on the surface you will push beyond).
- Pick a surface: a signup form, a settings page, an onboarding step, a chat / agent interaction surface, the pricing page, or the empty state of a dashboard.
- 20–30 minutes reserved for a cold browser test on a throttled connection and a non-English language.

## Problem statement

Your product passes WCAG 2.2 AA on the surface you picked. It still fails a tired user, a non-English user, a user on a 3G connection in Jakarta, and a user with a sprained wrist holding a phone with one hand. "Passing WCAG" and "usable by these people" are different bars. This exercise is the second bar.

The specific question: **what are the 5–10 concrete changes to one real surface that materially expand who can use it, above the legally-defensible accessibility floor?**

## Requirements

### Part 1 — pick and profile the surface (~10 min)

- **Name the surface.** One screen or one short flow.
- **Define its job.** "Signup form; collects email + password + name; delivers the user into onboarding."
- **Who is currently well-served?** A broadband, English-speaking, two-handed, focused user on a current-gen laptop with a mouse.
- **Who is less well-served, and by what?** Pre-enumerate the inclusive-design axes you'll push on — cognitive load, language, network, device, situational.

### Part 2 — the cognitive pass (~20 min)

Walk the surface asking cognitive-load questions.

- **Reading level**: run the copy through [Hemingway editor](https://hemingwayapp.com/) <!-- needs-research: confirm URL --> or equivalent. Consumer copy ≤ grade 8, technical ≤ grade 12. Where does it sit? Revise where above target.
- **Decision count**: how many primary + secondary actions are visible? One primary is ideal; two is tolerable; three or more is paralysis.
- **Jargon and idiom**: list every term that would be opaque to a smart-but-not-domain-expert reader. Replace or define.
- **Visible state**: is the user always told where they are in a multi-step process, how long the process will take, what was saved, what is loading? Add where missing.
- **Reversibility**: destructive or significant actions — can the user undo in one step? A confirm step is a form of undo.
- **Memory load**: does the user have to remember anything across screens that the product could show?
- **Time pressure**: any countdown, auto-dismissing message, forced progression? Remove or extend where possible.
- **Consistency**: does the primary action appear in the same place as on other similar surfaces?

Write the cognitive findings into a change list:

```markdown
### Cognitive findings
1. Signup headline reads at grade 11 ("Accelerate your workflow with
   agentic AI"); revise to grade 7 ("Set up your AI assistant").
2. Four equally-weighted CTAs on the hero (Sign up, Book demo, See pricing,
   Watch video); demote all but Sign up to secondary visual weight.
3. "Onboarding step 2 of 4" not shown; add progress indicator.
4. Password-strength indicator is uninformative; add specific requirements
   met / unmet, rendered in plain language, not icon-only.
5. Error message reads "ERR_INVALID_EMAIL_FORMAT"; revise to "That doesn't
   look like an email address — try again".
```

### Part 3 — the language and localisation pass (~15 min)

- **`lang` attribute** set on `<html>`? Any non-English content explicitly marked?
- **Baked-in text in images or SVGs**? Audit the surface; flag any that cannot be translated.
- **Hard-coded formats** (dates, numbers, currency) that would break for a non-US locale? Replace with `Intl.*` APIs.
- **RTL readiness**: temporarily add `dir="rtl"` to `<html>`. Does the layout mirror correctly? Note what breaks.
- **Non-Latin typography**: does the current font cover the scripts the product will eventually ship in? Flag where fallback-font strategy is missing.
- **Translation-hostile copy**: idioms, puns, pop-culture references, verbose constructions that assume English grammar. Rewrite for translatability.
- **Machine-translate the surface** (Google Translate, DeepL) into a non-English language you can at least spot-read (or a colleague can). Does any UI break — text overflow, concatenation issues, broken CSS anchoring?

Write the findings:

```markdown
### Language and localisation findings
1. `<html>` has no `lang` attribute; add `lang="en"`.
2. Hero graphic has "Faster" rendered as a baked-in SVG text; re-render
   as HTML text over the image.
3. "Sign up" button in Spanish becomes "Registrarse" — 11 characters vs 7.
   The current button width is fixed at 120px; let it auto-size.
4. `<p>Updated {date}</p>` uses `date.toString()`; replace with
   `Intl.DateTimeFormat(user.locale).format(date)`.
5. "Press start to begin — let's get this show on the road!" is
   translation-hostile. Replace with "Press Start to begin."
```

### Part 4 — the network and device pass (~20 min)

- **Open DevTools, enable "Slow 4G" throttling**. Reload the surface. How long until first paint? Until interactive? Is any UI visibly broken (CLS, missing fonts, images-loading-slowly)?
- **Enable "Low-end mobile" (CPU throttle 4x or 6x)**. Can you interact smoothly? Where does interaction lag?
- **Check the bundle size for this route.** `next build` or your framework's equivalent reports it. Is it under your budget (default 200 KB JS)?
- **Server-rendered or client-rendered?** If client-rendered and could reasonably be SSR'd, flag it.
- **Images**: are they appropriately sized with `srcset` / `<picture>` / Next.js Image? Any over-rendering?
- **Progressive enhancement**: disable JavaScript in DevTools. Does the surface show something useful? (For a form, does it submit via plain POST?)
- **Runs on a real sub-$200 device**? If you have access, test on one.

Findings:

```markdown
### Network and device findings
1. Slow 4G: first paint at 6.2s, interactive at 11s. Bundle is 420 KB JS
   for this route; target 200 KB.
2. Hero image is 3200px wide on a 900px viewport; add `sizes` attribute
   and multiple `srcset` entries.
3. Signup form is a client-rendered React component; make it SSR with
   progressive enhancement.
4. CPU throttle 4x: scroll-triggered animations drop to 15fps and feel
   unresponsive. Reduce animation complexity or disable for throttled CPUs.
5. JavaScript disabled: signup button does nothing. Form should post
   directly to /signup on submit.
```

### Part 5 — the situational / temporary pass (~15 min)

- **One-handed use**: operate the surface with one hand (phone screen or laptop trackpad only). Where does it break? Are primary actions reachable without a two-handed stretch?
- **Direct sunlight / high ambient light**: take the laptop or phone into a bright window and operate. Which low-contrast surfaces become invisible?
- **Quiet environment**: operate without sound. Any audio-only signal? Any error indicator that depends on an audio cue?
- **Interrupted use**: open the surface, start a task, switch to another app for 30 seconds, return. Did the state persist? Was the user prompted for anything that would be lost?

Findings:

```markdown
### Situational / temporary findings
1. Password-visible toggle requires precise cursor placement; on a phone
   held one-handed, mis-taps are common. Enlarge the hit area.
2. The muted help-text under form fields has 3.1:1 contrast; works in
   normal light, invisible in direct sun. Darken the token.
3. Form input is lost on browser back navigation; persist to local
   storage with a 1-hour TTL.
4. The toast announcing "saved" plays a sound; make sound optional
   (audio should not be the primary signal).
```

### Part 6 — the AI-specific pass (if applicable, ~10 min)

If the surface is AI-aware (chat, agent, generator), add:

- **Streaming**: cancel button keyboard-accessible, copy-while-streaming available, scroll behaviour respects user's scroll position.
- **Model picker**: human-readable labels; advanced model names are a disclosure.
- **Tool calls**: silent transitions eliminated; each step gets a 1-line human summary.
- **Confidence surfaces**: always shown (not only for low confidence); announced to AT.
- **Refusal**: text looks like any other response; not an AT-skipped aside.

### Part 7 — consolidate and file (~10 min)

Combine the findings from all passes into a single change list, prioritised:

- **Ship this sprint** (small, high-impact).
- **Ship this quarter** (requires design time or token changes).
- **Discussion with team** (strategic — i18n pipeline, SSR migration, model-picker UX).

File tickets or add to the spec of the surface's next iteration. Share with the team.

Update the handoff spec template ([chapter 07](../07-accessibility-in-the-handoff.md)): any practice that showed up as a finding and is likely to repeat across surfaces gets promoted into the required-field template.

## Starter guidance

- **Observe your own cognition.** The best starting point for cognitive accessibility is noticing when you yourself are confused or tired on the surface.
- **Non-English testing does not require fluency.** Machine translation plus visual comparison catches 80% of layout and content issues; a native-speaker review catches the remaining 20% but is not required for the first pass.
- **Slow-network testing is mandatory.** Not "nice to have". A product the founding team has never used on Slow 4G is a product serving an incomplete audience.
- **Situational-disability framing is persuasive.** When you need to argue for an inclusive change internally, frame it as "this change helps the parent one-handed with a baby, plus the user with a sprained wrist, plus the permanent one-arm user"; the business case appears quickly.
- **Resist the ten-year inclusive-design TODO list.** A dozen prioritised changes you will actually ship beats a 60-item ideal list that becomes decoration.
- **Not every surface is in-scope for every axis.** A backend admin page used by five employees may not need the full language pass; a public marketing page absolutely does. Scope the pass to the surface.
- **The findings often point to design-system-level work.** A contrast issue on muted help-text affects every form; a text-in-image issue affects every illustration. Promote to design-system work where the fix cascades.

## Acceptance criteria

The exercise is complete when:

- A named surface has been passed through at least the cognitive, language / localisation, network / device, and situational / temporary axes.
- A consolidated change list exists with at least 5 concrete, shippable improvements.
- Each change has a priority (this sprint / this quarter / discussion) and an owner.
- Tickets or spec additions are filed.
- Any design-system-level or token-file-level changes are flagged for broader impact.
- The relevant handoff-spec template ([chapter 07](../07-accessibility-in-the-handoff.md)) is updated if practices should repeat across future surfaces.

## Stretch goals

- **Run the full pass on a second surface.** The second pass is faster and surfaces team-level patterns across surfaces.
- **Session with a real user from a less-well-served population.** A tired user at the end of the day. A non-English-speaking colleague. A user on a borrowed low-end Android. One session per population; invaluable signal.
- **Measure the bundle-size and performance impact of inclusive changes over a quarter.** If SSR and image optimisation were the big wins, lift the whole product's performance budget using the same patterns.
- **Add an "inclusive design" section to the Accessibility Statement.** Many products conflate inclusive design with WCAG conformance; separating them in the statement is honest and distinguishing.
- **Expand the handoff spec template.** The chapter-07 template already has an Inclusive Design section; after this exercise, refine it with the specific items that generated findings on your product.
- **Build a two-minute "inclusive design office hours"** monthly ritual — pick one surface, do a lightweight pass, file what you find. Keeps the practice alive beyond the single exercise.
