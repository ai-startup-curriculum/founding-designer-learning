# The Marketing Site as a Founding-Stage Surface — What to Ship Week One vs. Month Three

## Why this chapter

The marketing site is the first product the Founding Designer ships that is *not the product*. It is the surface the investor opens in the tab they already had in their browser from the intro email, the surface the Hacker News commenter screenshots, the surface the enterprise champion forwards with "take a look at this before the call". It carries the burden of answering *what is this, who is it for, do I keep reading* in the thirty seconds the visitor spends above the fold, and then every follow-on question across however many scrolls and clicks the visitor is willing to give.

A founding-stage marketing site is also the surface most likely to be **over-built**. At pre-PMF scale, the team does not have the visitor volume for a case-studies archive, the integrations library to justify a partners page, the podcast archive to justify a `/podcast` IA, or the SEO weight for a sixteen-article blog funnel. Shipping all of those at launch is a six-week project that pushes the product launch back and still fails because none of the surfaces have enough traffic to be worth the maintenance. The founding-stage question is not *what could a marketing site have*; it is *what is the smallest site that honestly answers the three visitor jobs and leaves the next round of surfaces buildable in a day each as they become justified*.

This chapter walks four sections.

- **Who the site is for.** Three audiences that land on the homepage and what each one needs the site to answer.
- **The week-one page inventory.** The minimum set of pages that must exist on launch day and what each one carries.
- **The month-three expansion.** The surfaces that earn their place after the first six to eight weeks of real traffic.
- **The site IA pitfalls at pre-PMF.** The common founding-stage over-builds and how to resist them.

Later chapters pick up the specifics: [chapter 02](02-landing-page-hero-and-conversion.md) on the hero and conversion patterns, [chapter 03](03-docs-and-dx-surface.md) on the documentation and DX surface, [chapter 04](04-stack-decision.md) on the stack trade-off, [chapter 05](05-seo-and-og-baseline.md) on SEO and metadata, and [chapter 06](06-depth-cap-and-handoff.md) on the handoff when a content designer or DX engineer eventually joins.

## Who the site is for

The marketing site, like the pricing page in [mod-110 chapter 01](../mod-110-pricing-onboarding-and-activation-design/01-pricing-page-surface.md), serves **three distinct visitors on the same URL**. The difference is that on the marketing site the visitor is colder — they are not yet deciding between tiers, they are deciding whether to care at all.

- **The curious reader.** Developer, designer, PM, or founder who heard the name once (tweet, HN comment, friend-of-a-friend, Discord drop) and typed the URL. Decision horizon: ninety seconds. Wants to know: what is this, is it for me, how do I try it, and are you serious (does the site feel like real people built it or is this a slideware startup).
- **The evaluator.** Someone who has decided they *might* use the product and is now scanning for the deal-breaker. For a developer that is: is there a real API, is the SDK something I recognize, how does pricing shape, what does your docs quickstart look like. For a team lead that is: SSO, SOC 2, a human to talk to, a believable customer list. The evaluator is the visitor the site has to *not lose*.
- **The forwarder.** Someone already using the product (or persuaded by a demo) who sends the URL to a colleague as context. They need the forwarded page to pre-answer the colleague's objections so the forwarder does not have to carry the whole conversation themselves. The forwarder is the quiet amplification engine of the marketing site; a page that is forwardable is one that keeps the loop going.

**All three visitors land on the same homepage.** The job of the site IA is to answer the curious reader above the fold, give the evaluator a scroll-length of evidence, and leave the forwarder a URL per topic they can send into a specific conversation (`/docs/quickstart`, `/pricing`, `/security`, `/blog/<the-launch-post>`).

The anti-pattern: a homepage that is designed exclusively for the curious reader (a demo reel, a headline, a sign-up form, and nothing else) ships fast but sends the evaluator and the forwarder away with nothing to work with. The symmetric anti-pattern is a homepage that is designed exclusively for the evaluator (feature table on the homepage, enterprise logos above the fold, "trusted by" strip before the explanation of what the product does) which fires too hard at a visitor who is still at *am I interested*.

## The week-one page inventory

The minimum founding-stage site is **seven URLs**. Not five, not twelve. Each of these has a job that is load-bearing on launch day.

### 1. `/` — the homepage

Owned by [chapter 02](02-landing-page-hero-and-conversion.md); here it is enough to say the homepage carries the hero, the "what it is" explanation, one feature band, a social-proof slot (if there is any to show), a secondary CTA, and the footer. Everything else in the inventory is supporting cast.

### 2. `/pricing`

Shipped from [mod-110 chapter 01](../mod-110-pricing-onboarding-and-activation-design/01-pricing-page-surface.md). The pricing page is not optional at launch. "We'll add pricing later" signals the product is not real; the evaluator leaves. If the tiers are not final, ship the shape with placeholder numbers and a "pricing is still in beta — reach out" footnote; the shape itself is the trust signal.

### 3. `/docs`

Owned by [chapter 03](03-docs-and-dx-surface.md). At minimum: a quickstart, an API-reference index, and a "what is this" overview. Even if the product is not developer-facing, a `/docs` or `/help` surface is the evaluator's canonical "is this product real" check. A product without documentation on launch day looks like a prototype; a product with eight pages of docs looks like a thing someone built.

### 4. `/changelog`

The lightest-weight trust surface a founding-stage product has. Three dated entries with one-line summaries are enough. The changelog is what a forwarded link opens to when the recipient wonders "when was this last updated" — and the answer "three days ago" is the entire argument for the product being alive. Covered in [chapter 03](03-docs-and-dx-surface.md) and [exercise 03](exercises/exercise-03-changelog-and-blog-system.md).

### 5. `/security` or `/trust`

A single page listing: current security posture (`SOC 2 Type II in progress, projected by Q3 2027`), encryption, data handling, model-training policy (*is my data used to train models — no, never, full stop*), subprocessors, and a `security@` contact. The evaluator opens this page before the second conversation with their security lead. Shipping it on day one, even in a thin form, is the difference between a serious company and a hobby.

The founding-stage shape: eight to fifteen bullets grouped into four sections (Data, Infrastructure, Policies, Contact). No need for the full PDF-trust-report shape of Enterprise-Stage SaaS; the one-page version signals seriousness without overclaiming. If a specific compliance credential is not yet live, name it as *in progress* with a date, not left blank.

### 6. `/contact` (or an in-site contact form)

One form, four fields (name, work email, company, "what are you trying to do"), one submit. Routed to a human. The contact form is the **enterprise pivot destination** from the pricing page (see [mod-110 chapter 01](../mod-110-pricing-onboarding-and-activation-design/01-pricing-page-surface.md)), the "something went wrong" fallback for the self-serve funnel, and the press/BD entry point. It does not need to be a Calendly embed at launch; a form that routes to a shared inbox is enough.

### 7. Legal — `/terms`, `/privacy`, `/dpa`

Three pages. Boilerplate-plus-review from counsel is fine on day one; founding-stage visitors do not read the full legal text but *not having it linked in the footer* is a trust signal failure. The DPA is the enterprise-champion flag — list it even if the body is a short "contact us for the signed version".

### What week-one does NOT include

- **A blog** with more than one post. See [chapter 03](03-docs-and-dx-surface.md) and [exercise 03](exercises/exercise-03-changelog-and-blog-system.md). One launch post is fine; a `/blog` index with four thin posts is worse than no blog at all because it signals the blog is dead.
- **A customer-case-studies archive.** Three customer logos on the homepage is enough social proof; a `/customers` index page with one case study on it looks under-built. Wait until there are three case studies worth linking.
- **A careers page beyond a `we're hiring, mail us` line.** A `/careers` index with four open roles is great; `/careers` with "No open roles" above the fold is anti-trust.
- **A partners page, an integrations library, a press kit, a podcast, a webinars archive, a resources library.** Each of these needs its own long-tail of traffic to justify maintenance. None of them exist at week one.

The seven URLs above are the **honest minimum**. Everything else is month-three-or-later.

## The month-three expansion

Between week one and month three the site has had six to ten weeks of traffic. At this point the team knows: which pages the visitors actually visit, which support questions are being re-asked often enough to deserve a `/docs/<slug>`, which customer is public enough to put on a case-studies card, and whether `/blog` is going to earn consistent writing or wither.

The month-three additions, in order of usual value.

- **The expanded docs surface.** More recipes, more API-reference depth, a `/docs/examples` gallery. Driven by the top support questions in the first six weeks. Covered in [chapter 03](03-docs-and-dx-surface.md).
- **A customers / case-studies surface** — once there are at least three customer stories worth telling with real metrics. One or two is a card on the homepage; three or more earns its own `/customers` index.
- **A blog with a real cadence.** Shipping takes ownership — not the Founding Designer's permanent job, but someone (founder, marketing hire, DevRel) committing to one post every two to three weeks. If no one can commit, do not ship `/blog`. See [chapter 03](03-docs-and-dx-surface.md).
- **An integrations / `/integrations` surface** — once there are more than four integrations and visitors are asking "do you have an <X> integration" in the sales inbox.
- **A press / `/press` kit** — once there has been coverage worth linking from, with media contact and logo downloads.
- **A `/compare/<competitor>` page** — once visitors are arriving on branded-competitor search terms and a direct comparison is the shape of the question. These are high-conversion pages at mid-stage SaaS; they are premature at pre-PMF.
- **A localized surface** — Spanish, Japanese, German — once a measurable fraction of traffic is from a specific region with low English-site conversion. [Chapter 05](05-seo-and-og-baseline.md) covers the `hreflang` baseline when this happens.
- **A deeper `/trust` surface** — SOC 2 report request form, DPA download, subprocessors table — once compliance is live.

The signal that any of these is ready: *the question is being asked often enough that the team is pasting the same answer into Slack / email twice a week*. The page is the one-write-many-read version of what is already happening. If no one is asking, the page is premature.

## The site IA pitfalls at pre-PMF

A handful of over-builds show up in founding-stage sites with enough frequency to warrant naming.

- **The ghost-city `/blog`.** An index with four posts, dates going back three months, "Welcome to our blog" as the top post. The site is advertising that the team is not writing. Either commit to a cadence or hide the index.
- **The "trusted by logo strip" of logos nobody recognizes.** Four unknown-company logos above the fold is worse than no social-proof row. Keep the logo strip until there are at least two recognizable names; otherwise use a one-liner testimonial from a named user.
- **The homepage demo video that is a slideshow.** A sixty-second demo is a brilliant social-proof unit when it is an actual product recording. A sixty-second slideshow-with-voiceover is an anti-proof unit; the visitor can tell the difference in three seconds. Covered in [chapter 02](02-landing-page-hero-and-conversion.md).
- **The IA that mirrors the engineering repo.** `/platform`, `/runtime`, `/orchestrator`, `/sdk-v2` — nouns from the eng team's architecture diagram. The visitor does not know these words. The IA should mirror the visitor's mental model, not the repo's. See [chapter 02](02-landing-page-hero-and-conversion.md) on the audience split.
- **The "Enterprise" top-nav link on a product with no enterprise tier.** Fine as a pricing-page row; bad as a top-nav link that leads to a 400-word page about "contact us for enterprise pricing". Unless there is a real enterprise offering, this is noise.
- **The `/resources` catch-all.** A dropdown containing blog, changelog, docs, webinars, podcasts, white-papers, and community — all surfaces that do not yet exist in meaningful volume. Resist until at least three of them have real content.
- **The newsletter signup in three places on the same page.** One place is enough. Three is a sign the team has not decided what the primary CTA is.

Resist all of these by **asking who the surface is for and whether the question it answers is already being asked**. If the answer is "no one yet", it is month-three-or-later work.

## The week-one scope in practice

A founding-stage team that is strict about the above ships a marketing site that looks something like this on day one:

```
www.product.com/
├── /                 homepage (hero, feature band, proof, FAQ, CTA)
├── /pricing          tier cards + FAQ (mod-110 chapter 01)
├── /docs             quickstart, API reference index, overview
│   ├── /docs/quickstart
│   ├── /docs/api
│   └── /docs/<3-5 topic pages harvested from support>
├── /changelog        3-5 dated entries
├── /security         one-page trust posture
├── /contact          one form, routed to a human
├── /terms            legal boilerplate, reviewed
├── /privacy          legal boilerplate, reviewed
└── /dpa              short + "contact for signed"
```

Seven top-level URLs plus the docs tree. **No `/blog`, no `/customers`, no `/integrations`, no `/partners`.** This site can be built in three to five days by one designer and one engineer using the stack from [chapter 04](04-stack-decision.md). It carries every one of the three visitor jobs honestly. The month-three expansion arrives on demand, one surface at a time, in the order the data asks for them.

## Summary

- **The marketing site serves three visitor jobs** on the same homepage — curious reader, evaluator, forwarder — and the IA must answer each in the order the visitor's horizon shortens.
- **Week-one is seven URLs**: `/`, `/pricing`, `/docs`, `/changelog`, `/security`, `/contact`, and the three legal pages. Everything else is month-three-or-later.
- **The `/security` or `/trust` page is non-negotiable** even at founding-stage — a one-page honest posture with "in progress" credentials dated.
- **The `/changelog` is the cheapest trust surface available** and signals a living product with three dated entries.
- **Month-three adds surfaces in the order the data justifies them** — customers when there are three stories, blog when someone owns cadence, `/integrations` when the inbox is asking.
- **The site IA pitfalls are all the same shape**: shipping a surface before the question it answers is being asked, and letting the surface decay into an under-populated graveyard that signals the team is not maintaining the site.
- **A founding-stage team that is strict about scope ships the marketing site in a week**, then grows one surface at a time on demand.

[Chapter 02](02-landing-page-hero-and-conversion.md) takes up the homepage's own design — the hero, feature band, social proof, FAQ, and CTA — and the hero-pattern decision (demo-first vs. docs-first vs. video-first) that the rest of the homepage follows from.
