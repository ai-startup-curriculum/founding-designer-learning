# exercise-01: Landing Page Hero And Conversion Pattern

**Estimated effort:** 2 hours

## Objective

Design a full founding-stage marketing homepage end-to-end — hero, feature band, social proof, FAQ, CTA pair, footer — grounded in [chapter 02](../02-landing-page-hero-and-conversion.md). Pick a hero shape (demo-first, docs-first, or video-first) and defend it; pick a CTA pattern (self-serve vs. request-access) and defend it; pick an audience split (single-audience, dual-audience, or enterprise-pivot) and defend it. Deliverable is a Figma file (or equivalent) in light + dark themes plus a short critique memo.

The exercise is scoped to one homepage. Pricing design is scoped out (see [mod-110 exercise 01](../../mod-110-pricing-onboarding-and-activation-design/exercises/exercise-01-pricing-page-tier-layout-drill.md)); docs design is scoped to [exercise 02](exercise-02-docs-and-quickstart-ia.md).

## Prerequisites

- Read [chapter 01 — The Marketing Site as a Founding-Stage Surface](../01-marketing-site-surface.md) and [chapter 02 — Landing Page Hero and Conversion Pattern](../02-landing-page-hero-and-conversion.md).
- Pick one of: (a) your actual founding-stage product, (b) a chosen reference AI product you want to redesign, or (c) the fictional product **Groundline** — an agent-evaluation harness for teams shipping LLM features, with a Python and TypeScript SDK and a hosted dashboard.
- A design tool (Figma recommended) with the design-system tokens from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) available, or a project-scoped stand-in.
- Access to competitor homepages at [Linear](https://linear.app/), [Vercel](https://vercel.com/), [Stripe](https://stripe.com/), [Resend](https://resend.com/), [Anthropic](https://www.anthropic.com/), [v0](https://v0.dev/), open in separate tabs for scan reference.

## Problem statement

The founder has asked you to ship the homepage in a sprint. The product is live, developer-facing, has a free tier and a paid tier (placeholder pricing), and will have an enterprise motion by month three but does not yet. There is no existing homepage.

The specific question: **does the homepage in its first-shipped form honestly answer the three visitor jobs (curious reader, evaluator, forwarder) and does the hero pattern match the shape of the product?**

## Requirements

### Part 1 — pick the hero shape and audience split (~15 min)

Document these choices in writing *before* opening the design tool.

- **Hero shape.** Demo-first, docs-first, or video-first — per chapter 02. Write two to three sentences arguing the pick against your product's shape (one legible interaction? developer-facing with an API? multi-step workflow?). Note any constraints you're accepting (a demo endpoint will need rate-limiting; a video needs re-shooting cadence; a code snippet needs to stay current). Example shapes:
  - ✅ *"Docs-first. Groundline's primary surface is the SDK, and the three-line `score_run()` call is the most-persuasive artifact for the target evaluator. Accepting the cost of keeping the snippet in sync with the published Python version each release."*
  - ❌ *"We'll do a demo because demos are more engaging."* (no argument against product shape, no cost acknowledged)
- **Audience split.** Single-audience (one path), dual-audience (two CTAs, one page), or developer-first-with-enterprise-pivot. Argue the pick in one paragraph. If you include an `Enterprise` nav link or CTA, name the real enterprise conversations that justify it (per chapter 02's Shape 3 rule — a desired audience is not a current audience).
  - ✅ *"Developer-first with enterprise-pivot. Primary IA serves the self-serve developer; the `Enterprise` nav link routes to a thin stub page that ships because three design-partner enterprise conversations are already in flight (one procurement-stage, two in mutual-NDA), referenced by name in this month's roadmap review. The stub form routes to the CEO's inbox until a sales motion exists, and the link is pulled if no conversation converts by month three."*
  - ❌ *"Dual-audience because we want to attract enterprises eventually."* (No current enterprise conversation named, so the `Enterprise` link will be a dead placeholder — the exact failure chapter 02's Shape 3 rule tells you to omit. A desired audience is not a current audience; wanting one is not the same as serving one.)
- **CTA pair.** Primary (self-serve or request-access) and secondary (read the docs, book a demo, see how it works, view on GitHub, watch a demo). One sentence per choice. Flag the auto-fail: a *"Join the waitlist"* primary on a product that is already self-serve is wrong per chapter 02; if that is what you picked, re-pick.

### Part 2 — design the hero (~30 min)

Design the top 600 vertical pixels of the homepage at desktop (1440 px wide) and mobile (375 px wide), in both light and dark themes. At minimum:

- **Category pre-headline** (if used): one phrase naming the category.
- **Headline:** six to twelve words, verb-forward, names the transformation. Run your draft against chapter 02's test: *can a cold visitor tell, from the headline alone, roughly what the product does?* If the answer is "only if they already know the category," the headline is a slogan — rewrite it.
- **Subhead:** one to two sentences, 15–30 words. Must *not* paraphrase the headline, lead with three adjectives, or hedge with *"the easiest way to..."* — the three failures called out in chapter 02.
  - ✅ *"Score, replay, and regression-test agent runs instead of grepping prod logs. One SDK import, no instrumentation, first run rendered inside thirty seconds of install."* (Expands the headline with *what*, *how*, and the cost of adopting — none of which the headline already said. Does not open with adjectives, does not hedge.)
  - ❌ *"The fastest, simplest, most reliable way to ship AI with confidence."* (Opens with three adjectives *and* hedges on "the fastest ... way to ..." — two of chapter 02's three named failures compressed into one sentence. The reader learns nothing the headline didn't already imply, and every founding-stage competitor is making the identical claim.)
- **Hero visual:** the chosen shape — a live demo embed sketch (what surface, what input, what output), a code snippet (six to twelve lines, in the primary language, syntax-highlighted), or a product-recording placeholder with duration noted.
  - ✅ *A seven-line Python snippet labelled `quickstart.py`: `pip install groundline` as a comment on line 1, `from groundline import score_run` on line 3, three lines wiring a stored agent into `result = score_run(agent, prompt, expected)`, and a `print(result.breakdown)` closer — syntax-highlighted, with a tab switcher between `python` and `typescript` that renders the equivalent TS surface. The package name, import path, and function signature match the live SDK release.*
  - ❌ *A twenty-line pseudocode block in a made-up language with `# ... your agent code here` placeholders in the middle, no tab switcher, and a function name (`groundline.evaluate()`) that does not exist in the shipped SDK.* (Beyond the 6–12 line budget, dishonest about the surface, and un-copy-pasteable — the developer evaluator who tries to run it hits an `ImportError` in the first ten seconds and leaves. A hero snippet that does not survive a copy-paste is worse than no snippet.)
- **Primary CTA** with the chosen verb; secondary CTA with the chosen verb.
- **Top nav:** logo, 3–5 links (likely `Docs`, `Pricing`, `Changelog`, and one of `Blog` / `Customers` / `Enterprise` if applicable), one sign-in / sign-up control. Verify the nav shape is sustainable per [chapter 01](../01-marketing-site-surface.md)'s pitfalls (no empty `Enterprise` link on a product without enterprise, etc.).

### Part 3 — design the three sections below the hero (~45 min)

- **Feature band.** Three to five features. Each has: icon or small illustration, verb-forward heading, two-sentence description. No icon-strip-only layout; no six-feature grid. The heading names an outcome or an action, not a noun.
  - ✅ *"Replay any agent run — Step through a stored run frame-by-frame with inputs, intermediate tool calls, and model outputs on a single timeline. No instrumentation beyond the one-line SDK import."*
  - ❌ *"Replay — Our replay feature lets you see what happened."* (noun-only heading; description restates the heading)
- **Social proof.** Pick one shape: logo strip, named testimonials (1–2), or metric callout. If no honest social proof exists yet, *omit the section* and note the omission in the critique memo. A testimonial without a named person and a named company reads as fabricated per chapter 02; a logo strip of four unknown startups is worse than no strip.
  - ✅ *"Groundline's replay took my debugging loop from an hour to five minutes." — Priya Shah, Staff Engineer, Hearth AI.*
  - ❌ *"This tool changed how our team works." — A happy customer.*
- **FAQ.** Four to eight questions. At minimum cover: what is it, who is it for, how does it compare to the nearest adjacent tool, do you use my data to train models, pricing (one-line + link to `/pricing`), how to contact you. Each answer deep-linkable (anchor ID on each question) and 2–4 sentences. Accordion pattern (Radix `Collapsible` or [APG `Disclosure`](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)). Each answer must be *self-contained* — the forwarder visitor will Slack `/#training-data` into a conversation and the reader will land on just that answer with no preceding context.
  - ✅ *"Do you use my data to train models? — No. Prompts, completions, and traces sent to Groundline are stored only to render your run history and are never used to train Groundline's models or any third party's. See our [data-handling policy](/legal/data) for the full retention and deletion schedule."*
  - ❌ *"As mentioned above, we take privacy seriously and follow industry best practices."* (references prior context; no concrete answer)

### Part 4 — design the footer (~15 min)

Four columns per chapter 01. Each column has 3–5 links. Columns empty of real surfaces are *omitted*, not padded with placeholders. Plus:

- Logomark + one-line tagline on the left.
- Social icons on the right — only the ones that have real activity. A dead X account with four posts from 2024 is a trust leak, not a social proof.
- Copyright line, small, bottom row.

The four columns usually resolve to **Product** (Pricing, Docs, Changelog, Security if real), **Company** (About, Careers, Contact — only the ones that resolve to a real page), **Resources** (Blog, Case studies, Community — omit the column if none are real), and **Legal** (Terms, Privacy, DPA). At founding-stage, three honest columns beats four padded ones.

- ✅ A Resources column omitted entirely because there is no blog yet.
- ❌ A Resources column with "Blog (coming soon)", "Case studies (coming soon)", and a dead Community link.

### Part 5 — write the critique memo (~15 min)

A 400–600 word memo arguing the homepage decisions against the three visitor jobs. Structure:

- **The three visitor jobs** (curious reader, evaluator, forwarder) — one paragraph each on what each visitor lands on, what above the fold answers them, what below the fold reassures, which URL they go to next. Example shape for one visitor: *"The evaluator — an infra engineer sent a link in Slack — lands on the hero and reads the code snippet in two seconds; the subhead confirms this is an eval harness, not an observability tool; the FAQ anchor `#training-data` reassures legal-adjacent concerns; they leave to `/docs/quickstart` to run the snippet on their own key."*
- **Hero shape rationale.** Why demo / docs / video, and the specific trade-offs accepted.
- **CTA pair rationale.** Why self-serve or request-access as primary; why the specific secondary.
- **Audience split rationale.** How the page handles the developer and enterprise audiences; where they diverge in the IA; whether an `/enterprise` landing page exists in month-three plans.
- **What you cut.** At least two sections considered and rejected (hero re-pitch, customer-case-studies archive carousel, testimonials wall, feature comparison matrix, newsletter signup) with a sentence each on why. A good cut names the *section a plausible reader would have expected* and the specific reason it was wrong at this stage — not just what the page is missing.
  - ✅ *"Cut the comparison matrix (Groundline vs. LangSmith vs. Arize). Rejected because at ten paying customers we do not have the operational data to defend a feature-by-feature matrix honestly, and a half-honest matrix invites the competitor to publish a rebuttal we cannot win. Revisit at month six when the feature surface has stabilized."*
  - ❌ *"Didn't add testimonials because we don't have any yet."* (true, but not a decision — this is the omitted-social-proof rule from chapter 02, not a considered cut)

## Starter guidance

- **Sketch first, colour later.** Figma rectangles with placeholder text. Argue the structure before committing to typography.
- **Open 3 competitor homepages side by side.** Scan each: what's the hero shape, what does the headline say, what's the primary CTA. Note the strongest homepages' similarities. Your homepage should be a sensible middle of the ones you compared, not a copy of any one.
- **Write the headline eight different ways.** Keep the one that names the *transformation* in the fewest words. A good headline is usually the fifth draft, not the first. A worked iteration for Groundline:
  1. *"The agent-evaluation harness."* (category, no verb — this is the pre-headline, not the headline)
  2. *"Groundline: agent evaluation built for shipping teams."* (two nouns, no verb)
  3. *"Stop grepping prod logs to debug your agent."* (verb-forward, names the old pain, but the "new thing" is implicit)
  4. *"Score, replay, and regression-test your agent runs."* (three verbs — closer, but "runs" is category-internal jargon)
  5. *"Ship your LLM feature with the same confidence as your API."* (verb-forward, names the transformation, reads to a cold evaluator) — keeper.
- **Verify the hero in both themes together.** Light-only hero designs often hide dark-mode contrast fails behind brand-color-on-dark gradients. Test contrast on the headline, the CTA, and the feature-band icons.
- **Check the fold.** The visible part on a 1440 × 900 laptop monitor must include the headline, subhead, primary CTA, and enough of the hero visual to be recognizable. If anything load-bearing slips below, resize.
- **The mobile hero is a distinct design, not a resize.** The hero visual usually stacks below the headline; the CTA is usually full-width; the nav is a hamburger. Design this explicitly.
- **Do not ship empty sections.** If social proof is absent, omit. If no case studies exist, omit. "Trusted by" with four unknown logos is worse than no logos.
- **Dry-run the forwarder test.** Pick one FAQ answer (e.g. the training-data one) and imagine Slacking its anchor URL into a conversation where someone just asked that exact question. If the anchor-linked answer is not self-contained — if it starts with *"As we mentioned above..."* or requires the reader to scroll for context — rewrite the answer so it stands alone. The forwarder visitor job depends on this.

## Acceptance criteria

The exercise is complete when:

- A Figma file (or equivalent) contains the full homepage at desktop (1440 px) and mobile (375 px) widths, in light and dark themes.
- Hero includes category pre-headline (if chosen), headline, subhead, chosen hero visual with the correct shape (demo / docs / video), primary + secondary CTAs with verbs that match visitor intent, and top nav. The hero visual actually delivered matches the shape argued for in Part 1 — a Part-1 defense of "docs-first" that ships a product-recording in the final file is an incomplete exercise, not a pivot.
- Feature band with 3–5 features, each with icon / illustration + verb-forward heading + two-sentence description.
- Social proof present *with honest content* or deliberately omitted (and the omission noted in the memo).
- FAQ with 4–8 questions covering the six founding-stage topics plus product-specific ones; accordion pattern; deep-linkable.
- Footer with four columns (or fewer if columns are honest about being empty), real social icons, copyright line.
- Critique memo (400–600 words) covers three visitor jobs, hero-shape rationale, CTA-pair rationale, audience-split rationale, what you cut.
- All text / non-text pairings in both themes meet WCAG 2.2 AA contrast per [mod-109](../../mod-109-accessibility-and-inclusive-design/).
- No `TBD`, `lorem ipsum`, or placeholder-only sections — every section either ships or is honestly omitted with a note.

## Stretch goals

- **Design the `/enterprise` dedicated landing page** that the developer-first homepage's enterprise pivot leads to. Different language (per chapter 02's vocabulary swap), security-first framing, "Contact sales" CTA. Covered at founding-stage shape.
- **Design the OG image** for the homepage using the chapter 05 template. 1200 × 630. Verify it renders as a Slack preview.
- **A/B test candidates.** List 2–3 A/B test candidates worth running on the hero when traffic justifies it — different headline, different hero visual, different primary CTA. Hypothesis and primary metric per surface.
- **A prototype of the hero in code.** Build the hero as a React component (or Framer / v0 prototype) and deploy to a staging URL. Reveal any design decisions that don't survive the code pass.
- **Monthly re-skin plan.** A month-by-month shape of how the homepage evolves (month one: launch; month three: add `/customers` card when there are case studies; month six: first homepage refresh when a dedicated marketing designer is hired). Pulls forward from [chapter 06](../06-depth-cap-and-handoff.md).
