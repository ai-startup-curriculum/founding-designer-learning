# lab-01: Pricing Page Tear-Down — Three Live Pages, One Decoded Crib Sheet

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (strong in a pair where one learner scans the live page aloud while the other maintains the decoded crib sheet). No codebase, no installs, no paid accounts — the whole lab is browser-only against public URLs and markdown writing.

## Objective

Tear down **three live founding-stage-adjacent pricing pages** into the chapter-01 extraction matrix — **model framing, three-visitor-job coverage, tier card layout, mid-tier anchor, feature comparison table, contact-sales pivot, FAQ shape** — and produce one `pricing-tear-down.md` with the three pages decoded in the same shape, each annotated with what to keep, what to cut, and the one-sentence design rule you would carry forward into your own pricing page.

This lab is the **pricing-page-reading muscle** for [chapter 01](../01-pricing-page-surface.md). Where [exercise 01](../exercises/exercise-01-pricing-page-tier-layout-drill.md) **designs a full pricing page end-to-end** (cards, feature table, contact-sales pivot, FAQ, critique memo), this lab runs **three paper-only tear-downs** of live competitor / reference pricing pages, producing a reusable scanning reference the designer consults on every future pricing-page build. The exercise is the design deliverable; the lab is the three-page tear-down that makes the subsequent design work faster and better-informed.

Doing this lab before exercise 01 means the exercise's "pull three competitor references open" step is already done and the layout-decision debates in the critique memo are grounded in observed patterns. Doing it after reinforces the scanning habit so the next pricing-page audit is a fifteen-minute pass, not a ninety-minute one.

## Prerequisites

- Read [chapter 01 — The Pricing Page Surface](../01-pricing-page-surface.md) in full.
- A web browser.
- A plaintext editor.
- Three pricing pages open in tabs. The chapter names several live references — treat these as **candidates** that may have changed since authoring; pick whichever three remain live and span the model-framing taxonomy:
  - **A usage-based reference** — e.g. [OpenAI API pricing](https://platform.openai.com/docs/pricing), [Anthropic pricing](https://claude.com/pricing), [Replicate pricing](https://replicate.com/pricing). <!-- needs-research: confirm each URL is live at lab date -->
  - **A seat-based reference** — e.g. [Linear pricing](https://linear.app/pricing), [Notion pricing](https://www.notion.com/pricing), [Figma pricing](https://www.figma.com/pricing/). <!-- needs-research: confirm each URL -->
  - **A hybrid / flat-with-usage reference** — e.g. [Vercel pricing](https://vercel.com/pricing), [Stripe pricing](https://stripe.com/pricing). <!-- needs-research: confirm each URL -->
- About 60 KB of disk for the deliverable. No `node_modules`.

## What you will produce

One file: `pricing-tear-down.md`, roughly 3–4 pages, with:

- **Page 1 — usage-based reference** decoded into the extraction matrix, with a keep / cut / forward-rule line.
- **Page 2 — seat-based reference** decoded the same way.
- **Page 3 — hybrid or flat reference** decoded the same way.
- A **synthesis** section naming the two things every page has in common and the two things the three pages disagree on.
- A **forward-rule library** — three verbatim-paste-able sentences you can drop into the critique memo for exercise 01 or your own pricing-page spec.

Optional stretch: a fourth page tear-down for an enterprise-only or developer-first reference, a dark-pattern audit of the three pages' contact-sales pivots, or a mobile-viewport pass against each page.

---

## Steps

### Step 1 — Scaffold the file (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-110-labs/lab-01 && cd ~/mod-110-labs/lab-01
touch pricing-tear-down.md
```

Paste the scaffold:

```markdown
# Pricing Page Tear-Down — Three Live Pages Decoded

Chapter references: `01-pricing-page-surface.md`.
Tear-down date: <YYYY-MM-DD>.

## Page 1 — <product name> (<model framing>)

### Source
- URL:
- Pricing model framing (usage / seat / flat / hybrid):
- Target audience signal (developer / SMB / enterprise / consumer):

### Three visitor jobs — coverage pass
- Self-serve evaluator — above-the-fold answer:
- Team-lead buyer — per-seat / admin / usage-cap answer:
- Enterprise evaluator — SSO / SOC 2 / contact-sales answer:

### Tier card row
- Number of visible tiers (target: 3 primary + enterprise below):
- Mid-tier anchor treatment (badge, border, elevation):
- Four parts in order per card (name, price, audience line, feature list, CTA)?
- Price-as-tallest-element discipline?
- Billing-cycle toggle (monthly vs. annual) with annual-default and what percentage saving?
- CTA verbs per tier — intent-matched?

### Feature comparison table
- Row count (chapter target: 8–25):
- Grouped by section (Core / Collaboration / Admin / Security / Support)?
- Numeric limits rendered or abstracted?
- Enterprise-only rows visible?
- Mobile strategy (horizontal scroll / stacked / hide)?

### Contact-sales pivot
- Placement (fourth tier / pivot banner / in the table / combination)?
- Pivot copy — short and specific?
- CTA destination (form / calendar / mailto / chat)?

### FAQ
- Accordion or inline wall of text?
- Six founding-stage questions covered (billing, over-limit, cancellation, trial, discounts, sales)?
- How many product-specific questions beyond the six?
- Deep-linkable?

### Keep / cut / forward-rule
- One thing I would keep:
- One thing I would cut:
- One-sentence forward rule for my own pricing page:

---

## Page 2 — <product name> (<model framing>)
... same shape ...

## Page 3 — <product name> (<model framing>)
... same shape ...

## Synthesis
- What all three pages have in common:
- Where the three pages disagree:

## Forward-rule library
1.
2.
3.
```

**Expected output:** `pricing-tear-down.md` scaffolded with three empty tear-down sections plus the synthesis and forward-rule library.

### Step 2 — Tear down Page 1: a usage-based reference (~15 min)

Open the usage-based reference page you picked. Read it top to bottom once before writing anything. Then fill each field in the scaffold.

Reference anchors from [chapter 01](../01-pricing-page-surface.md):

- **Usage-based surface consequences** — "the tier card has a unit price *and* a plan fee, two numbers per card not one; you need an estimator or calculator somewhere on the page; the FAQ answers how to estimate your bill, what happens on spike, cap behaviour, warning behaviour."
- **Three visitor jobs** — above-the-fold self-serve answer, team-lead per-seat / admin surface, enterprise pivot.
- **Anti-patterns to flag** — "`Contact us` where the price should be"; four or more tiers; a hidden free plan in the footer; "Most popular" on the cheapest tier; different CTA shape per tier.

A strong shape (yours will differ in phrasing and the specific product):

```markdown
## Page 1 — OpenAI API pricing (usage-based)

### Source
- URL: https://platform.openai.com/docs/pricing
- Pricing model framing: usage-based (per 1M input tokens, per 1M output tokens; per model)
- Target audience signal: developer / API consumer

### Three visitor jobs — coverage pass
- Self-serve evaluator: pricing landed in dollars-per-million-tokens by model, scannable in seconds;
  "free tier" story is via the Playground + credits, not a tier card.
- Team-lead buyer: no per-seat framing (API product, not seat-based); team-admin lives in
  the dashboard, not the pricing page.
- Enterprise evaluator: a Contact-sales pivot exists for custom contracts / higher rate limits.

### Tier card row
- Visible tiers: N/A — the page is a model-by-model price list, not a Free/Pro/Team card row.
  The tier structure for this product lives one layer above (free credits vs. paid API vs. enterprise).
- Mid-tier anchor: N/A (no tier cards).
- Price-as-tallest-element: yes — the per-token numbers dominate each row.
- Billing-cycle toggle: N/A — usage-based billing has no monthly/annual toggle;
  prepaid-credits option sits elsewhere.
- CTA verbs: "Get started" (self-serve) + "Contact sales" (enterprise) — intent-matched.

### Feature comparison table
- Not applicable in the classic sense; the "table" here is model × price matrix,
  which is the right shape for a usage-based developer product.
- Numeric limits rendered: yes, specific $-per-1M-token values; no "Starter" / "Basic" abstraction.

### Contact-sales pivot
- Placement: separate section / page for enterprise contracts and rate limits.
- Pivot copy: short, specific to rate-limit + custom-contract audience.
- CTA destination: form (name, company, use case).

### FAQ
- Format: inline doc sections rather than classic accordion.
- Six founding-stage questions: billing (usage billing, credit top-up), over-limit (rate limit vs. hard spend cap),
  cancellation (not quite applicable to API products the same way), trial (free credits), discounts (volume for enterprise), sales (yes).
- Product-specific: tokens, models, rate limits, fine-tuning, batch, context window.
- Deep-linkable: yes (documentation anchors).

### Keep / cut / forward-rule
- Keep: model-by-model price matrix as the self-serve surface — the developer audience wants numbers, not tier narratives.
- Cut: the Free/Pro/Team card pattern would be a worse fit here than the matrix is; don't force tier cards onto a usage product.
- Forward rule: "For usage-based pricing on a developer product, lead with a per-unit price table, not tier cards;
  reserve tier cards for products where capability bundles (not units) are the decision axis."
```

Write the Page 1 section in the shape above, using the live page as the source. Keep each field under two lines. The goal is scanability for a future reader, not completeness.

**Expected output:** Page 1 section fully filled in, with the URL, the model framing, every one of the six extraction blocks populated, and the keep / cut / forward-rule trailing lines.

### Step 3 — Tear down Page 2: a seat-based reference (~15 min)

Open the seat-based reference page you picked. Read it top to bottom once, then fill in the Page 2 section against the same scaffold.

Reference anchors from [chapter 01](../01-pricing-page-surface.md):

- **Seat-based surface consequences** — "one dominant number per tier (`$8 per user / month`), a billing-cycle toggle (monthly vs. annual, usually with a 15–20% annual discount), a seat count control so the team-lead visitor can jump to their likely cost, FAQ answers what counts as a user, do guests count, what happens when someone leaves, how pro-rating works."
- **Three tier cards is the scanning sweet spot** — observe whether the reference has exactly three primary tiers plus enterprise below, or deviates.
- **The mid tier is anchored** — note the specific anchor treatment (border colour, badge text, elevation, dominant CTA colour).

Emphases to pay attention to that the usage-based page does not have:

- **Seat count control** (slider or input) — is it on the page? Is it above or below the tier row?
- **Billing-cycle toggle** — is the default Monthly or Annual? What percentage does Annual save? Is the toggle above the cards, inside each card, or in both places?
- **"Everything in \<lower tier\> +" pattern** on the feature list of upper cards.
- **`✓` vs. `—` vs. numeric-limit** cell shape in the feature comparison table.

**Expected output:** Page 2 section fully filled in, with the per-seat framing, mid-tier anchor treatment, feature-table shape, and contact-sales pivot explicit.

### Step 4 — Tear down Page 3: a hybrid or flat reference (~15 min)

Open the third reference page you picked. Read it top to bottom once, then fill in the Page 3 section.

Reference anchors from [chapter 01](../01-pricing-page-surface.md):

- **The founding-call pattern** — "Most founding-stage AI products end up on a hybrid: a flat base plan (or free tier) plus a usage meter that kicks in above a threshold."
- **Flat / fixed-tier surface consequences** — "simplest tier card, one number per tier, no calculator needed; risk is the heaviest 5% of users eating all the margin; flat pricing usually comes with caps (seats, projects, API calls per month)."

Emphases to pay attention to that the first two pages may not have:

- **Overage behaviour** on the hybrid — is the overage rate rendered on the pricing page or hidden in the FAQ?
- **Calculator / estimator** — if the hybrid has usage, is there a visible estimator that lets the visitor type their expected volume?
- **Caps on each tier** — rendered with specific numbers or abstracted ("Basic limits")?
- **"Everything in Free +" vs. independent feature list** — do the upper cards lean on the cumulative pattern or restate the whole list?

**Expected output:** Page 3 section fully filled in; the hybrid overage behaviour (if applicable) is explicit; the calculator / estimator pattern (or its absence) is named; the forward-rule line names one deliberate choice from this page you would carry into your own hybrid design.

### Step 5 — Synthesis (~10 min)

Fill in the **Synthesis** section at the bottom of the file.

**What all three pages have in common.** Expect to name:

- All three present prices in **the user's words** (per 1M tokens, per seat, per month) and the dominant number is the tallest element.
- All three have a **Contact sales** pivot somewhere; even "developer-first" pages do not gate everything behind "contact us".
- All three are **decision pages, not marketing restatements** — the hero is thin and the price surface is the content.
- All three ship an **FAQ or equivalent** that answers at least four of the six founding-stage questions (billing, over-limit, cancellation, trial, discounts, sales).

**Where the three pages disagree.** Expect to name:

- **Tier-card vs. matrix presentation.** Usage-based developer products often ditch tier cards for a model × price matrix; seat-based and flat products keep the three-card row.
- **Mid-tier anchor strength.** Some pages anchor hard (badge, border, elevation); some leave all three cards visually equal and lose the compromise-effect nudge.
- **Billing-cycle default.** Some default to Annual (the discounted one), some to Monthly; the choice shapes which number the visitor sees first.
- **Feature-table completeness vs. collapsed disclosure.** Some pages render the full 20-row table inline; some collapse everything past the first eight rows behind a "Compare all plans" expander.
- **Contact-sales CTA destination.** Form vs. calendar vs. mailto vs. chat; the chapter argues **form beats chat** for the enterprise champion ("the champion wants to know they've reached the right place").

Two to four bullets each is enough. The synthesis is where the three pages' decoded cells teach you the shape of a pricing page in general — which is the point.

**Expected output:** Synthesis section filled in with 2–4 bullets per side.

### Step 6 — Forward-rule library (~10 min)

Fill in the **Forward-rule library** at the bottom. Three verbatim-paste-able sentences — one per decoded page — you can drop into the exercise-01 critique memo or your own pricing-page spec.

Each sentence should be a **pastable design rule**, not a summary. The reader of the memo (founder, PM, GTM, incoming designer) should get, in one sentence, what pattern applies, why it applies, and the specific discipline that enforces it.

A strong shape (yours will differ):

```markdown
## Forward-rule library

1. **Usage-based surface.** For a usage-based developer product, lead with a per-unit price table
   (model × $/1M tokens, or action × $/action) rather than tier cards; the developer audience
   decides on units, not capability bundles, and tier-card narratives add friction where a matrix
   would scan in seconds.

2. **Seat-based tier row.** For a seat-based B2B product, ship three visible tier cards with the
   mid tier visually anchored via border + "Most popular" badge + slight elevation; price-per-seat
   as the tallest element on the card; billing-cycle toggle above the row, defaulting to Annual
   with the 15–20% saving visible; `Everything in <lower tier> +` prefix on upper cards.

3. **Hybrid with usage overage.** For a flat-base-plus-usage hybrid, render both numbers per card
   (plan fee prominent, included-units subhead, overage rate in the feature list), ship a visible
   estimator / calculator so the visitor can type their expected volume, and answer the five FAQ
   questions usage-based plans reliably generate (how to estimate, what happens on spike, can I
   cap, do I get a warning, when does the meter reset).
```

Rules for writing yours:

- **Each snippet is one sentence (or one logical sentence with semicolons / em-dashes) and names: the model framing, the surface rule, the specific discipline that enforces it.**
- **Each snippet is paste-able verbatim into a design memo or spec.** No references to "the designer", "the engineer", or "we" — just the rule.
- **Each snippet is specific enough to argue against a bad draft.** "Price should be clear" is not a rule; "price is the tallest element on the card" is.

**Expected output:** Three forward-rule sentences, each pastable, each naming model framing + surface discipline + enforcing detail.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three pages have every field in the extraction matrix populated. No blank cells. `N/A` is allowed where the chapter pattern genuinely does not apply (e.g., billing-cycle toggle on a usage-based product) — but `N/A` is called out explicitly, not left blank.
- [ ] Every page names the URL, the model framing, and the target audience signal.
- [ ] Every page has the three trailing lines: keep, cut, forward rule.
- [ ] The synthesis has 2–4 bullets per side (common and disagreement).
- [ ] The forward-rule library has three sentences, each paste-able as-is into a design memo.
- [ ] The whole file is under 4 pages of Markdown and reads in ~5 minutes.
- [ ] Every chapter-01-named anti-pattern you spotted on any page is reflected in that page's "cut" line (Contact us where price should be, four-plus tiers, hidden free plan, "Most popular" on the cheapest tier, inconsistent CTA shape, enterprise-sales-only layout, developer-only layout missing SSO/SOC 2 mention).
- [ ] The three forward-rule sentences would survive being pasted into a future spec without the author in the room to explain them.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Tear down a fourth page**. Pick either (a) an enterprise-only pricing page ("contact us" everywhere, no tier cards) or (b) a developer-first page with no SSO / SOC 2 mention at all. Decoding one failure mode end-to-end makes the pattern-recognition sharper than three "mostly-reasonable" pages alone. Flag the specific chapter-01 anti-pattern it hits.
- **Deceptive-pattern pass on the contact-sales pivots.** [Chapter 03](../03-in-product-upgrade-moment.md) names the deceptive-pattern taxonomy. For each of the three pages, check the contact-sales pivot against the taxonomy: is the enterprise tier gated behind a "mystery meat" button with no indication of what it unlocks? Is the self-serve path hidden behind the enterprise pivot (Roach Motel in reverse)? Note one sentence per page.
- **Mobile-viewport pass.** Resize the browser to 375 px and re-scan each of the three pages. Does the tier card row stack cleanly? Does the feature comparison table hit its mobile strategy (horizontal scroll, stacked-per-tier, hide-on-mobile)? Does the "Most popular" badge survive the stack? Add a short "mobile notes" paragraph to each page's section.
- **Pair cross-check.** If you can pair with another learner, each of you tears down the three pages independently and then compares. Where you disagree on the keep / cut / forward-rule is the lesson — one of you likely read the page's model framing differently, or one of you scored a competitor pattern (hero re-pitch, customer-logo strip, testimonials) as acceptable when the chapter says to cut.
- **Add the tear-down to your design-system docs.** Commit `pricing-tear-down.md` to `docs/design-decisions/` or similar. Reference the three forward-rule sentences from your own pricing-page spec. When a founder next forwards a competitor pricing page with "why don't we do this?", the tear-down is the three-minute answer.

## What this lab is not

- **It is not [exercise 01](../exercises/exercise-01-pricing-page-tier-layout-drill.md).** Exercise 01 **designs a full pricing page** for your own (or a chosen reference) product — cards, feature table, contact-sales pivot, FAQ, both themes, critique memo. This lab **decodes three live pages on paper** and produces a reusable reference — no design file, no critique memo, no new surfaces. Doing both produces the tear-down (this lab) and one designed pricing page (the exercise) that reinforce each other.
- **It is not a competitive-analysis deck.** The lab is not building a marketing comparison or a feature parity grid for sales enablement. The output is a design-literacy artefact that lives with the designer.
- **It is not pricing-strategy work.** The lab does not critique the price points, the packaging, or the tiering choices on the three pages — those are deferred decisions ([chapter 06](../06-ownership-boundary-with-gtm.md)). The lab critiques the **surface shape**: layout, scanning order, anchor, CTA verbs, feature-table discipline, FAQ coverage.
- **It is not a usability test.** The lab does not involve real users, user-recorded sessions, or think-alouds. The three pages are tear-down surfaces, not user-research subjects — [exercise 02](../exercises/exercise-02-activation-funnel-first-session-design.md) and [chapter 02](../02-activation-funnel-first-session.md) cover the five-session discovery pattern on an actual product.
- **It is not the pricing-page spec.** The lab produces three forward-rule sentences that go **into** the Design Rationale or Decisions section of a future pricing-page spec. The spec itself follows the [mod-108 handoff contract](../../mod-108-prototyping-with-ai-and-code-handoff/) pattern.
