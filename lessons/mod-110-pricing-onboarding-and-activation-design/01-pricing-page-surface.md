# The Pricing Page Surface — Tier Layout, Model Framing, and the Contact-Sales Pivot

## Why this chapter

The pricing page is the **highest-leverage single page a founding-stage SaaS ships**. It is the page the enterprise champion forwards to procurement, the page the self-serve visitor lands on from a Hacker News post, the page the investor opens before the second meeting. It converts or it does not. The founder is not going to rebuild the model-of-the-business between the first visit and the signup click — but the pricing page can either land the model clearly in thirty seconds or send the visitor away to assume the product is "probably enterprise".

The Founding Designer does not set the pricing or pick the packaging tiers — that work lives with the founders and the peer [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm startup-product-gtm-curriculum repo URL --> ([chapter 06](06-ownership-boundary-with-gtm.md) draws that line). What the Founding Designer *owns* is the **pricing page as a surface** — the tier card layout, the model framing, the feature-comparison table, the contact-sales pivot, and the FAQ shape. The quality of that surface is often the difference between a confused bounce and a self-serve signup.

This chapter walks six sections.

- **What the pricing page is for.** Three visitor jobs; what "working" means for each.
- **The model framing decision.** Usage-based vs. seat-based vs. flat — the surface consequences of each.
- **The tier card layout.** Three tiers, the mid-tier anchor, the badge, the CTA.
- **The feature comparison table.** When to ship it; shape and anti-patterns.
- **The contact-sales pivot.** Where self-serve ends and "talk to us" begins.
- **The FAQ shape.** The six questions every founding-stage pricing page answers.

The reference points are the [OpenView 2023 SaaS Benchmarks Report](https://openviewpartners.com/benchmarks/) <!-- needs-research: confirm current OpenView benchmarks URL and most-recent published year, note that OpenView wound down in 2023 and the research was republished under new ownership --> and the usage-based pricing work OpenView published before the firm wound down, together with the [Stripe Atlas pricing guides](https://stripe.com/atlas/guides) <!-- needs-research: confirm current Stripe Atlas Guides URL -->. Comparison patterns throughout are drawn from publicly-observable pricing pages at [Linear](https://linear.app/pricing) <!-- needs-research: confirm Linear pricing URL and current structure -->, [Vercel](https://vercel.com/pricing) <!-- needs-research: confirm Vercel pricing URL -->, [Stripe](https://stripe.com/pricing) <!-- needs-research: confirm Stripe pricing URL -->, [OpenAI](https://openai.com/api/pricing/) <!-- needs-research: confirm OpenAI API pricing URL -->, and [Anthropic](https://www.anthropic.com/pricing) <!-- needs-research: confirm Anthropic pricing URL --> — treat those as live references that may have changed since authoring.

## What the pricing page is for

The pricing page serves **three distinct visitor jobs** and must work for all three without letting any one dominate.

- **The self-serve evaluator.** Developer or small-team buyer. Wants to know: can I start for free, what does it cost once I'm using it, is there a line past which I need to "talk to sales" (and if so, how far away is it). Decision horizon: minutes. Primary action: click **Start free / Sign up**.
- **The team-lead buyer.** Has a team of 3–50 people, probably already using a trial. Wants to know: per-seat cost, SSO/admin availability, invoice-vs-card billing, usage caps that apply to their likely volume. Decision horizon: days to weeks. Primary action: click **Start trial** or forward the URL internally.
- **The enterprise evaluator.** Procurement, security, or exec sponsor. Wants to know: is there an enterprise tier, does it include SOC 2 / HIPAA / BAA / DPA, is there a human to talk to, is the stack suitable for a serious contract. Decision horizon: weeks to months. Primary action: click **Contact sales** or forward to the champion with "do they have enterprise?".

**All three visitors land on the same URL.** The pricing page's job is not to pick one; it is to answer all three in the order a reader would scan the page. Self-serve above the fold, team context next, enterprise pivot at the end, FAQ to cover the common objections for each.

The anti-pattern: one visitor job wins the layout so completely that the others leave confused. The "enterprise sales only" pricing page (no numbers, "contact us" everywhere) loses every self-serve visitor; the "developer-only" pricing page (no SSO, no SOC 2 mention, no contact sales) makes enterprise bounce. Both failures are common.

## The model framing decision

The first design decision is not "what are the tiers" — it is **which pricing model the page is framed around**. The three dominant founding-stage patterns, with the surface consequences of each.

### Usage-based (per unit of product value)

The customer pays as they use — per API call, per token, per message, per MB ingested, per automation run. Common in AI products where the cost of serving scales with usage. [OpenView's 2023 report](https://openviewpartners.com/2023-saas-benchmarks-report/) <!-- needs-research: confirm OpenView 2023 SaaS Benchmarks Report URL and whether the research is still accessible post-OpenView wind-down --> documented usage-based pricing continuing its multi-year rise across the SaaS category and adopted by 61% of the sample at one point. AI-era startups ([OpenAI API](https://openai.com/api/pricing/) <!-- needs-research: confirm URL -->, [Anthropic API](https://www.anthropic.com/pricing) <!-- needs-research: confirm URL -->, [Replicate](https://replicate.com/pricing) <!-- needs-research: confirm Replicate pricing URL -->) ship almost exclusively usage-based.

**Surface consequences.**

- The tier card has a **unit price** (`$3 per 1M input tokens`) *and* a **plan fee** (`$0 to start` or `$20/mo for the Pro included credits`). Two numbers per card, not one.
- You need an **estimator or calculator** somewhere on the page — slider or input that lets the visitor type their expected volume and see a projected monthly bill. Without this the page fails the self-serve evaluator job.
- The FAQ has to answer: *how do I estimate my bill, what happens if I spike, is there a cap I can set, do I get a warning before charges*. If those questions are not answered on the page, every self-serve conversion that happens does so against the visitor's anxiety.

### Seat-based (per user)

The customer pays per team member. Standard for B2B collaboration tools (Linear, Notion, Figma, Slack). Easy to forecast ("50 seats × $10 = $500/mo"), easy for procurement to approve.

**Surface consequences.**

- The tier card has **one dominant number per tier** (`$8 per user / month`) and a billing-cycle toggle (monthly vs. annual, usually with a 15–20% annual discount).
- You need a **seat count control** somewhere (small input or slider) so the team-lead visitor can jump to their likely cost.
- The FAQ answers: *what counts as a user, do guests count, what happens when someone leaves, how does pro-rating work*.

### Flat / fixed-tier (per workspace or per plan)

The customer pays a fixed price per plan, with usage and seats bundled. Common in mid-market SaaS ([Linear's tiers](https://linear.app/pricing) have a mix <!-- needs-research: confirm Linear pricing mix of flat and per-seat as of authoring -->) and some freemium products.

**Surface consequences.**

- Simplest tier card — one number per tier, no calculator needed.
- Works well when the product's cost-to-serve does not scale linearly with usage (or when margins are so high that caps-per-tier are fine).
- Risk: the heaviest 5% of users on a flat tier eat all the margin. Flat pricing usually comes with **caps** (seats, projects, API calls per month) which turns the pricing page into a feature-and-cap comparison.

### The founding-call pattern

Most founding-stage AI products end up on a **hybrid**: a flat base plan (or free tier) *plus* a usage meter that kicks in above a threshold. Example shape:

| Tier | Monthly fee | Included | Overage |
|---|---|---|---|
| Free | $0 | 100 messages/mo | — (rate-limited) |
| Pro | $20 | 2,000 messages/mo | $0.02 / message |
| Team | $60 / user | 10,000 messages/user/mo | $0.015 / message |
| Enterprise | Custom | Custom | Custom |

That hybrid is more design work (two numbers per card, an estimator, overage behavior in the FAQ) but it is also what most of the audience will converge on. Pick a model with the founders early; **re-skinning the pricing page when the model changes from flat to usage-based is a two-week project, not a one-day re-render** — the calculator, FAQ, feature table, in-product usage affordances ([chapter 03](03-in-product-upgrade-moment.md)), and analytics wire ([chapter 05](05-analytics-funnel-and-cohort-wire.md)) all shift.

## The tier card layout

The tier card is the pricing page's hero unit. A workable founding-stage shape is **three cards, left to right, with the mid tier visually emphasised**.

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Free         │  │ Pro ★ popular │  │ Team         │
│              │  │              │  │              │
│ $0           │  │ $20 / month  │  │ $60 / user   │
│ forever      │  │              │  │ / month      │
│              │  │              │  │              │
│ For trying   │  │ For solo &   │  │ For teams    │
│ it out       │  │ power users  │  │ shipping     │
│              │  │              │  │ together     │
│ ✓ Feature    │  │ ✓ Everything │  │ ✓ Everything │
│ ✓ Feature    │  │   in Free    │  │   in Pro     │
│ ✓ Feature    │  │ ✓ Feature    │  │ ✓ Feature    │
│              │  │ ✓ Feature    │  │ ✓ Feature    │
│              │  │ ✓ Feature    │  │ ✓ Feature    │
│              │  │              │  │              │
│ [Start free] │  │ [Start Pro]  │  │ [Start team] │
└──────────────┘  └──────────────┘  └──────────────┘
                         ┌─────────────────────┐
                         │ Enterprise          │
                         │ Custom pricing      │
                         │ SSO, SOC 2, SLA...  │
                         │ [Contact sales]     │
                         └─────────────────────┘
```

Observations on the shape.

- **Three visible tiers, enterprise below.** Three cards is a scanning sweet-spot. Four is too many to compare in a glance; two forces false binary choice. Enterprise sits below as a secondary row — present for the champion but not competing for the self-serve eye.
- **The mid tier is anchored.** Visually emphasised (border colour, "★ Most popular" badge, slight elevation). This is the compromise-effect anchor from decision-science — when three options are shown with one in the middle, buyers disproportionately pick the middle one. It is also the tier the business most wants to sell.
- **Each card has four parts in order**: tier name, headline price, one-line audience statement, feature list, CTA.
- **The audience line is written**, not generic. "For solo developers shipping side-projects" beats "For individuals". The visitor self-identifies and the card wins.
- **Feature list uses `Everything in <lower tier> +` prefix** on upper cards. Avoids repeating the whole list; signals that the tiers are cumulative.
- **CTA verb matches the visitor's intent.** `Start free`, `Start Pro`, `Start team`, `Contact sales`. Not "Learn more" (ambiguous), not "Buy" (premature), not "Select" (vague).
- **No button on the free card is a rare choice.** Even if the free plan is sign-up-without-card, there is a CTA. The button drives the conversion.

### Spacing and hierarchy

- **Price is the tallest element on each card.** Larger than the tier name. Visitors scan prices.
- **"$20 per month"**, not "$240 per year billed annually". Lead with the monthly-equivalent. Put the annual-billed-equivalent next to or below the toggle, not as the headline.
- **Billing-cycle toggle above the cards.** Monthly / Annual. Default to Annual (the discounted one) so the cheaper number is seen first — but let the visitor flip without a page reload.
- **Currency is clear.** USD, EUR, GBP markers next to the price if the audience is multi-regional; geolocate only if the currency delta is small and the risk of mis-detection is low.

### Anti-patterns

- **"Contact us" where the price should be.** Lowers trust; signals the tier is not really self-serve. Acceptable only on the enterprise row.
- **Four or more tiers.** Visitor cannot compare them. Collapse to three with the fourth living in a "Compare all plans" table ([feature comparison section](#the-feature-comparison-table)).
- **A hidden free plan in the footer.** If free is on offer, it is a card, not a footnote.
- **"Most popular" on the cheapest tier.** Undermines the anchor; readers assume the cheap tier is good enough.
- **Different CTA shape per tier.** Button on two, text link on one. Inconsistent. Three buttons.

## The feature comparison table

When the pricing page has three or more tiers *and* tier-specific features matter (SSO, admin controls, audit log, SLA), ship a **feature comparison table** below the cards.

### Shape

A matrix of features (rows) × tiers (columns). Each cell is `✓`, `—`, or a small text value (`5 projects`, `Unlimited`, `Up to 50 users`). Section headers group features into categories (Core, Collaboration, Admin, Security, Support).

```
                        | Free   | Pro    | Team   | Enterprise |
------------------------|--------|--------|--------|------------|
Core                                                             
  Projects              | 3      | 50     | ∞      | ∞          
  Messages / mo         | 100    | 2,000  | 10,000 | Custom     
  Export                | ✓      | ✓      | ✓      | ✓          
------------------------|--------|--------|--------|------------|
Collaboration                                                    
  Shared workspaces     | —      | ✓      | ✓      | ✓          
  Comments & mentions   | —      | ✓      | ✓      | ✓          
  Guest access          | —      | 5      | 25     | ∞          
------------------------|--------|--------|--------|------------|
Admin & Security                                                 
  SSO (SAML)            | —      | —      | —      | ✓          
  SCIM                  | —      | —      | —      | ✓          
  Audit log             | —      | —      | 90 days| ∞          
  SOC 2 Type II         | —      | ✓      | ✓      | ✓          
  HIPAA / BAA           | —      | —      | —      | ✓          
```

### Design rules

- **Rows are features in the visitor's words**, not internal product names. "Email signup", not "AuthProviderEmail".
- **Columns match the card headers**, same order, same colours, same mid-tier emphasis.
- **Use `✓` and `—`, not `Yes` / `No` or `✔` / `✖`.** Shorter, scans faster.
- **Numeric limits are rendered, not abstracted.** `5 projects`, not "Basic". Visitors can only decide if they can see the number.
- **Section headers freeze on scroll** on long tables; otherwise the column header disappears when the reader has scanned 30 rows and they forget which tier is which.
- **Enterprise is a column, not a row.** Even if "Contact sales" is the only number, it is in the table; the alignment with the other tiers is part of what signals the enterprise tier exists.
- **Fewer than 8 rows is an anti-pattern.** If there are fewer than 8 differentiating features, you do not need a comparison table — the cards are enough. Shipping a sparse table makes the product look thin.
- **More than 25 rows is a design smell.** The audience will not read 40 rows. Collapse by feature group with a disclosure, or move minor features to a separate "all features" doc link.

### Mobile

The feature table does not fit on a 375 px phone. Three choices.

- **Horizontal scroll.** Fixed tier-name column, horizontally-scrolling tier-value columns. Most common. Acceptable but needs clear scroll affordance (shadow, scroll hint).
- **Stacked per tier.** One tier at a time, with a tier selector at the top. Loses comparison but preserves scanning.
- **Hide on mobile.** Only on products where the feature table is genuinely secondary to the cards.

Pick one explicitly in the spec, not accidentally.

## The contact-sales pivot

Every founding-stage product has a point where self-serve ends and "talk to us" begins. The pricing page is where that transition is made legible. Design the transition deliberately; do not leave it implicit.

### Where the pivot sits

Three common placements.

- **A fourth tier (Enterprise) below the main three.** Standalone row, visually separate, "Contact sales" CTA. Default for products that serve both self-serve and enterprise motions.
- **A pivot section below the comparison table.** Small banner — *"Need SSO, custom contracts, or volume pricing? Talk to sales →"* — with a prominent CTA. Used when the enterprise offering is genuinely different enough not to compare against free/pro/team on the same table.
- **In the feature comparison table itself.** Features flagged as "Enterprise only" (`—` in all other columns, `✓` in Enterprise) implicitly signal where self-serve ends.

Most founding products ship all three in combination.

### What the contact-sales surface says

The pivot's job is to make a **high-intent enterprise visitor click the CTA**, not to oversell. Two or three sentences are enough.

> **Enterprise**
> For teams with security reviews, custom contracts, or usage above 100k/mo.
> SSO, SCIM, SOC 2 Type II, HIPAA BAA, custom DPA, annual billing, dedicated support.
> [Contact sales →]

The CTA destination is **a form (calendar + fields) or a mailto**, not a chat widget. Chat is noisier than a form; the champion wants to know they have reached "the right place". The form fields are: name, work email, company, team size, "what are you trying to do?" — the last one is the single question that qualifies for the sales call.

### What not to do

- **Gate everything behind "contact us".** Fine for Fortune-500-only startups; disastrous for self-serve.
- **Hide the enterprise tier's CTA in a footer link.** The enterprise champion needs to find it in two seconds.
- **Promise the whole SOC 2 / HIPAA stack on a product that is not SOC 2.** The pivot is also the compliance claim; counsel and security need to sign off before it ships.

## The FAQ shape

Every founding-stage pricing page has an FAQ, because every visitor leaves the page with a question the layout did not answer. The FAQ is not an afterthought — it is the conversion-save for the 10–20% of visitors who would otherwise click away.

The **six questions every founding-stage pricing FAQ answers**:

1. **How does billing work?** Credit card / invoice; monthly / annual; proration; refunds.
2. **What happens if I go over my limit?** Hard cap, soft cap with overages, or usage pauses. (The in-product version of this answer is [chapter 03's](03-in-product-upgrade-moment.md) usage-approaching-limit affordance.)
3. **Can I cancel at any time?** Yes / no; is there a refund; when does the plan actually end.
4. **Is there a free trial on the paid plans?** How long; is a credit card required; what happens when the trial ends.
5. **Do you offer discounts for startups / non-profits / students / open source?** With a clear *how to apply* if yes.
6. **How do I talk to sales?** The link to the enterprise form, repeated.

Beyond those six, add 3–7 product-specific questions — common ones for AI products are: *is my data used to train models, where is data processed, do you support BYOK / self-hosted models, which models are supported on which tier, how does the message/token meter count*. Those are the questions your sales inbox is already answering; harvest them from the inbox into the FAQ and the inbox gets quieter.

### Design rules

- **Accordion disclosure**, not an inline wall of text. Collapsed by default; the question headings are the scanning surface.
- **Deep-linkable.** `#billing`, `#refund`, `#trial`. Sales and support should be able to send a link straight to the relevant answer.
- **Each answer is 2–4 sentences.** Longer answers are a signal that the pricing is confusing — fix the pricing model, not the FAQ.
- **"Still have questions?" footer** with the sales / support contact. Captures the long-tail.
- **Accessibility floor applies.** The accordion is a Radix `Collapsible` or APG `Disclosure` pattern ([mod-109 chapter 02](../mod-109-accessibility-and-inclusive-design/02-aria-authoring-practices-and-radix.md) <!-- needs-research: confirm mod-109 chapter 02 slug -->). Buttons, not divs; `aria-expanded` live; keyboard navigation.

## What the pricing page is *not*

Two common scope creeps worth resisting.

- **The pricing page is not the marketing homepage.** It is a decision page. The visitor arrived here after at least one touchpoint; they are not here to learn what the product does. A pricing page with a 500-word hero that re-pitches the product is an under-performing pricing page. One-sentence framing at the top is enough.
- **The pricing page is not the TOS or the DPA.** Links to those, yes. Content from those on the pricing page, no. The exception is the one line about SOC 2 / HIPAA / BAA that the enterprise champion is scanning for — a line, not a page.

## Summary

- **The pricing page serves three visitor jobs simultaneously** — self-serve evaluator, team-lead buyer, enterprise evaluator — and must work for all three in the order a reader scans the page.
- **Pick the pricing model with the founders first**; the surface design — tier cards, estimator, FAQ shape, in-product usage affordances — follows from usage-based vs. seat-based vs. flat vs. hybrid.
- **Three tier cards is the scanning sweet spot**, with the mid tier anchored (badge + emphasis) and enterprise as a secondary row below.
- **Each card has four parts in order** — name, price, audience line, feature list, CTA — and the CTA verb matches visitor intent.
- **The feature comparison table ships only if there are 8+ differentiating features**, with features in the visitor's words and numeric limits rendered, not abstracted.
- **The contact-sales pivot is designed deliberately** — enterprise-tier card, pivot banner, "Enterprise only" marks in the table — pointing to a short form, not a chat widget.
- **The FAQ answers the six founding-stage questions** (billing, over-limit, cancellation, trial, discounts, sales) plus 3–7 product-specific ones harvested from the sales inbox.
- **The pricing page is a decision surface**, not a marketing restatement and not the legal page.

[Chapter 02](02-activation-funnel-first-session.md) picks up what happens after the visitor clicks **Start free** on a tier card — the onboarding and activation funnel that gets a new signup to first value before the window closes.
