# exercise-01: Pricing Page Tier Layout Drill

**Estimated effort:** 2 hours

## Objective

Design the pricing page for a real (or chosen reference) founding-stage AI product end-to-end — tier cards, mid-tier anchor, feature comparison table, contact-sales pivot, and FAQ — grounded in [chapter 01](../01-pricing-page-surface.md). Produce a Figma file (or equivalent) with light + dark themes and a critique memo that argues the layout decisions against the three visitor jobs.

The exercise is scoped to one pricing page to fit two hours. The deliverable is the layout *shape*, not the numbers — pricing-strategy choices belong to the founders and peer [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL --> ([chapter 06](../06-ownership-boundary-with-gtm.md)); work with placeholder prices throughout.

## Prerequisites

- Read [chapter 01 — The Pricing Page Surface](../01-pricing-page-surface.md).
- Pick one of: (a) your actual founding-stage product, (b) a chosen reference AI product you want to redesign the pricing for, or (c) the fictional product "Scribe" — an AI meeting-notes agent with usage-based billing on top of a free tier.
- A design tool (Figma recommended) with the design-system tokens from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug --> available, or a project-scoped stand-in.
- Access to competitor pricing pages at [Linear](https://linear.app/pricing) <!-- needs-research: confirm Linear pricing URL -->, [Vercel](https://vercel.com/pricing) <!-- needs-research: confirm URL -->, [Stripe](https://stripe.com/pricing) <!-- needs-research: confirm URL -->, [OpenAI API](https://openai.com/api/pricing/) <!-- needs-research: confirm URL -->, [Anthropic](https://www.anthropic.com/pricing) <!-- needs-research: confirm URL -->, [Notion](https://www.notion.so/pricing) <!-- needs-research: confirm URL -->, or any 2–3 pricing pages representative of the chosen audience, open in separate tabs for scan reference.

## Problem statement

The founder has asked you to ship the pricing page in a sprint. The business has agreed to **hybrid pricing** — a free tier, a Pro tier at a fixed monthly fee with usage included, a Team tier priced per seat with higher usage, and an enterprise pivot. The numbers are still moving. The surface is not.

The specific question: **does the pricing page in its first-shipped form serve the three visitor jobs (self-serve evaluator, team-lead buyer, enterprise evaluator) honestly and in the order a reader scans the page?**

## Requirements

### Part 1 — pick the pricing model and the four tiers (~15 min)

Document the choices before you design anything.

- Pricing model shape: **hybrid** (per chapter 01). Fill in the specifics for your product: what is the unit the usage meter counts (messages, tokens, API calls, automations, projects)?
- Tier names and audience lines: write the one-sentence audience statement for each of the four tiers (Free, Pro, Team, Enterprise). "For solo developers shipping side-projects" beats "For individuals".
- Placeholder prices: $0, $20/mo, $60/user/mo, Custom. Note explicitly in the deliverable that these are placeholders set by the chapter, not by the business. (In a real project these would come from the founder or [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL -->.)
- 3–5 feature bullets per tier. Use the `Everything in <prior tier> +` pattern on the upper tiers.

### Part 2 — design the tier card row (~45 min)

Design the three primary tier cards side-by-side plus the enterprise row below. At minimum:

- Three tier cards with: tier name, headline price, audience line, feature list, CTA.
- Mid-tier anchor — border emphasis + "Most popular" badge + slight elevation, per chapter 01.
- Billing-cycle toggle above the cards (monthly / annual, annual discounted by a plausible 15–20%).
- Enterprise row below the three, with its own visual separation and the "Contact sales" CTA.
- CTA verbs match visitor intent — `Start free`, `Start Pro`, `Start team`, `Contact sales`.
- Light theme and dark theme. Both must meet the contrast floor from [mod-109 chapter 01](../../mod-109-accessibility-and-inclusive-design/01-wcag-22-aa-baseline.md) <!-- needs-research: confirm mod-109 chapter 01 slug -->; verify the mid-tier anchor is still legible in dark mode.

### Part 3 — design the feature comparison table (~30 min)

Below the cards, design the full feature comparison table. At minimum:

- 12–18 rows, grouped by section (Core, Collaboration, Admin & Security, Support).
- Columns match the card order; mid-tier column emphasised consistently with the card.
- Cells use `✓`, `—`, or a small numeric value. No `Yes` / `No`.
- At least 3 numeric limit rows (project count, message quota, guest seats) rendered with specific numbers.
- At least 3 Enterprise-only rows (SSO, SCIM, HIPAA BAA) showing `—` in Free/Pro/Team and `✓` in Enterprise.
- Mobile fallback for the table: decide between horizontal scroll, stacked-per-tier, or hide-on-mobile and design the chosen one.

### Part 4 — design the enterprise pivot and FAQ (~15 min)

- A pivot banner below the comparison table with a short enterprise pitch and a clear "Contact sales →" CTA pointing at a short form (fields: name, work email, company, team size, "what are you trying to do?").
- An FAQ accordion covering the **six founding-stage questions** from chapter 01 (billing, over-limit, cancellation, trial, discounts, sales contact), plus 2–4 product-specific questions you think your chosen product's visitors would ask. Each answer 2–4 sentences.
- The accordion is Radix `Collapsible` or APG `Disclosure` pattern; every question deep-linkable.

### Part 5 — write the critique memo (~15 min)

A 400–600 word memo arguing the layout decisions against the three visitor jobs. Structure:

- **The three visitor jobs.** One paragraph each on self-serve, team lead, enterprise — what each lands on first, what answers them above the fold, where they go next.
- **The mid-tier anchor.** One paragraph on why Pro (or whichever tier you anchored) is the anchor and what makes it visually dominant.
- **The feature table shape.** One paragraph on why the groupings and the numeric-limit rows are the ones you chose.
- **The enterprise pivot.** One paragraph on where self-serve ends and enterprise begins, and why that handoff is where it is.
- **What you cut.** One paragraph listing at least two things you considered adding (hero re-pitch, customer logo strip, testimonials, screenshot, feature deep-dive panels) and why you cut them.

## Starter guidance

- **Design the sketch first.** A quick paper or Figma-rectangle wireframe, no colour, no type, no logos. Argue the layout against the three visitor jobs. Only then colour-in.
- **Pull 3 competitor references open.** Do not copy their copy; *compare their scanning sweep*. Where does each one lose you? The strongest pricing pages are a sensible middle of the ones you compared.
- **Verify contrast at token-definition time** — the mid-tier anchor border, the badge, the price text in dark mode. These are the common contrast fails on pricing pages.
- **Write the audience lines as sentences you would actually say to a visitor.** If you can imagine saying "For solo developers" to the visitor, keep it; if it sounds like a brochure, rewrite.
- **Numbers are placeholders.** Flag this explicitly at the top of the Figma file so a reviewer doesn't critique the $20 price point.
- **The FAQ is not an afterthought.** Six questions minimum, deep-linkable, 2–4 sentence answers. If an answer is long, you are papering over a confusing pricing model.
- **Spot-check mobile.** 375 px width. Tier cards stack; the feature table hits whichever fallback you picked. Verify the Contact Sales form fits.

## Acceptance criteria

The exercise is complete when:

- A Figma file (or equivalent) contains the full pricing page at desktop and mobile widths, in light and dark themes.
- Tier card row: four tiers (three primary + enterprise), with mid-tier anchor, billing-cycle toggle, audience line, feature list, intent-matched CTAs.
- Feature comparison table: 12–18 rows across 4 columns with the correct cell shapes, section headers, and a defined mobile strategy.
- Enterprise pivot banner with short pitch and Contact Sales CTA pointing at a form stub (fields listed in the file).
- FAQ accordion with the six founding-stage questions plus 2–4 product-specific ones, each answered in 2–4 sentences.
- Critique memo (400–600 words) covering three visitor jobs, mid-tier anchor rationale, feature-table shape, enterprise pivot, and what you cut.
- Placeholder prices flagged explicitly as placeholders, with a pointer to who would actually set them (founder / [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm -->).
- All text / non-text pairings in both themes meet WCAG 2.2 AA contrast.

## Stretch goals

- **A usage estimator / calculator** for the usage-based part of the hybrid model — slider for expected volume, projected monthly bill. Add it to the Figma file.
- **An annual-vs-monthly cost-savings callout** next to the toggle. Design the delta so it reads honestly without overselling.
- **A "Why we price this way" one-pager** attached to the pricing page (link in the FAQ). Explains the hybrid model's reasoning. Demonstrates the voice work from [mod-106](../../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug -->.
- **Competitor comparison matrix.** A 3-column scanning compare of your page against two competitor pricing pages, with notes on what you kept, what you cut, and what you did differently.
- **A spec-document companion.** Write the mod-108 handoff spec <!-- needs-research: confirm mod-108 chapter on handoff spec --> for the pricing page's engineering build: component list, token-set used, interaction states, analytics events (from [chapter 05](../05-analytics-funnel-and-cohort-wire.md)'s baseline), accessibility checklist.
- **A/B test candidates.** List 2–3 A/B test candidates that would be worth running on the pricing page *if* the traffic supported it, with hypothesis and primary metric per chapter 05's experimentation guidance.
