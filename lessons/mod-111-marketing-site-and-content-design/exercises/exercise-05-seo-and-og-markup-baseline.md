# exercise-05: SEO And OG Markup Baseline

**Estimated effort:** 2 hours

## Objective

Apply the founding-stage SEO, OpenGraph, and schema-markup baseline from [chapter 05](../05-seo-and-og-baseline.md) to a specific site — your real site or a scaffold of the exercise 04 spike — and produce the auditable artefacts: a per-page metadata matrix, an OG-image template plus three generated images, a `sitemap.xml` and `robots.txt`, the three load-bearing schema.org JSON-LD blocks, and a pre-flight checklist filled in for every page. The emphasis is on *baseline discipline*, not SEO strategy.

## Prerequisites

- Read [chapter 05 — SEO, OpenGraph, and Schema Markup](../05-seo-and-og-baseline.md) in full.
- A site to audit — either the exercise 04 spike, your real founding-stage marketing site, or a scaffold you build in Framer / Vercel in this exercise.
- Accounts on: [Google Search Console](https://search.google.com/search-console) <!-- needs-research: confirm URL -->, [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) <!-- needs-research: confirm URL -->, [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) <!-- needs-research: confirm URL -->, [X / Twitter Card Validator](https://cards-dev.twitter.com/validator) <!-- needs-research: confirm URL -->, [Google Rich Results Test](https://search.google.com/test/rich-results) <!-- needs-research: confirm URL -->.
- Design tool for the OG image template; code editor for the markup.

## Problem statement

The marketing site and docs ship this week. The founder wants to make sure *"links to the site render well in Slack and Twitter and don't look spammy on Google."* The specific question: **does every page on the week-one site carry the metadata, structured data, and operational baseline from chapter 05, and can the whole surface be re-audited in five minutes a month?**

## Requirements

### Part 1 — the per-page metadata matrix (~30 min)

Produce a table with one row per page on the site and these columns:

| URL | `<title>` | `<meta>` description | `<h1>` | `og:title` | `og:description` | `og:image` URL | `og:type` | Canonical | Notes |

Fill in values for every week-one page per [chapter 01](../01-marketing-site-surface.md): `/`, `/pricing`, `/docs`, `/docs/quickstart`, `/docs/api/<endpoint>`, `/changelog`, `/security`, `/contact`, `/terms`, `/privacy`, `/dpa`. At minimum 10 rows.

- Every title must be unique, 50–60 characters, with the brand suffix pattern (`<Page name> — <Brand>`).
- Every description must be 140–160 characters, natural prose ending in a period, not a keyword list.
- Every `<h1>` must match the visible page headline from the designs.
- Every canonical is the absolute URL for the page itself.
- Flag any blank cells with a `TODO:` note and the owner.

### Part 2 — the OG image template and three generated images (~30 min)

- Design the OG image template at 1200 × 630 px per [chapter 05](../05-seo-and-og-baseline.md). Include: brand logomark (consistent corner), background block or texture, slot for title (36–60 pt, 2 lines max), optional subtext or accent slot, optional per-page icon.
- Light + dark theme variants of the template (dark is a common fallback for X / Twitter preview on dark client).
- Produce three generated OG images from the template for three specific pages (e.g., homepage, pricing, one changelog entry or docs page). Export as PNG at 1200 × 630.
- Verify each image renders correctly in [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) <!-- needs-research: confirm URL --> and [X / Twitter Card Validator](https://cards-dev.twitter.com/validator) <!-- needs-research: confirm URL -->.
- Paste the three debugger-rendered previews into the deliverable.

### Part 3 — the three schema.org JSON-LD blocks (~20 min)

Write the actual JSON-LD markup for the three load-bearing types from [chapter 05](../05-seo-and-og-baseline.md):

- **`Organization`** block for the homepage — name, URL, logo, `sameAs` to real social accounts.
- **`WebSite`** block for the homepage — URL, name, publisher ref to the Organization, `potentialAction.SearchAction` if the site has search.
- **`SoftwareApplication`** block for the product (on the homepage or a dedicated `/product` page) — name, application category, operating system, `offers` (free tier if applicable), and links to pricing.

Plus, if the site has a blog: one **`Article`** block for a specific post with `headline`, `datePublished`, `author`, `image`, `mainEntityOfPage`.

Deliver as copy-pasteable `<script type="application/ld+json">...</script>` blocks. Validate each in the [Google Rich Results Test](https://search.google.com/test/rich-results) <!-- needs-research: confirm URL --> and paste the result screenshot.

### Part 4 — `sitemap.xml` and `robots.txt` (~15 min)

- Write or auto-generate `sitemap.xml` listing every public URL on the site. Each entry has `<loc>` and `<lastmod>`; `<changefreq>` / `<priority>` optional.
- Write `robots.txt` — `Allow: /`, `Sitemap:` line pointing at the absolute sitemap URL, specific `Disallow:` rules only for crawler-hostile paths (`/admin`, `/api`, `/preview`).
- Register the site with [Google Search Console](https://search.google.com/search-console) <!-- needs-research: confirm URL -->, submit the sitemap, and screenshot the "success" state.
- Verify neither file accidentally disallows the site (the staging-robots-shipped-to-production failure from [chapter 05](../05-seo-and-og-baseline.md)).

### Part 5 — the pre-flight checklist (~15 min)

Walk the [chapter 05](../05-seo-and-og-baseline.md) pre-flight checklist against every page in your matrix. Produce a filled-in checklist as a table where each row is a page and each column is a checklist item (title, meta description, h1, OG tags, Twitter card, canonical, URL shape, OG image, sitemap, robots, schema.org, alt text, load speed).

- At least one failure caught and fixed; note what it was.
- Fail-states (any ✗) are called out explicitly, not quietly left.

### Part 6 — the monthly re-audit runbook (~10 min)

A short runbook, 150–250 words, that the Founding Designer can run in five minutes once a month. Content:

- Which pages to re-check (the whole site at founding scale; the new-this-month pages at mid-scale).
- The checklist items that most often drift (OG image broken for new pages, missing canonical on a new URL, missing sitemap entry).
- Search Console error triage: what counts as urgent (manual action, mobile-usability on a key page) vs. informational (occasional 404 on a dropped URL).
- The quarterly deeper-audit prompt — Lighthouse scores, crawl budget, canonical consistency — to remind the team there's a deeper layer under the baseline.

## Starter guidance

- **The matrix is the main deliverable.** The design of the OG image, the quality of the schema markup, and the correctness of the robots file all follow from being disciplined about the matrix. Fill it in before starting the designs.
- **Write the titles out loud.** A good title sounds like a sentence a person would say ("Pricing — Groundline"). A bad title reads like a database row ("Groundline — Pricing | SaaS | AI-Powered Agent Harness").
- **Pick the OG image template once, apply it ten times.** Do not design a bespoke image per page unless you have truly nothing else to do. The template's job is to be forgettably consistent.
- **Verify with the debugger tools, not with "it looks right".** Facebook's debugger will tell you if the image is too small, if the URL doesn't resolve for the crawler, if the Open Graph tags have a mismatch. Trust it.
- **`og:url` is the single most-forgotten tag.** If it's wrong, every social preview points at the wrong canonical URL. Verify it per page.
- **Schema.org is easy to over-ship.** Resist adding `AggregateRating`, `BreadcrumbList`, and `FAQPage` unless there's a specific rich-result you're earning. The three load-bearing types are enough.
- **`robots.txt` catastrophes happen on launch day.** Check it twice. Check it once more when the DNS cuts over.

## Acceptance criteria

The exercise is complete when:

- A per-page metadata matrix exists for every week-one page (at least 10 rows), with every required column filled in and no leftover `TODO:` in the shipped baseline.
- An OG image template is designed in light and dark variants at 1200 × 630.
- Three OG images are generated from the template and verified in both the Facebook Sharing Debugger and the X / Twitter Card Validator; screenshots are in the deliverable.
- Three (or four, with `Article`) valid JSON-LD blocks are written and pass the Google Rich Results Test; validation screenshots are in the deliverable.
- `sitemap.xml` and `robots.txt` are produced, submitted to Google Search Console, and the submission's success state is screenshotted.
- The pre-flight checklist is filled in per page, with at least one caught-and-fixed failure noted.
- The monthly re-audit runbook (150–250 words) covers the checklist drift list, Search Console triage rules, and quarterly deeper-audit prompt.
- No page has a shared site-level title (`Home – Framer Starter` or similar); every title is unique and tuned.

## Stretch goals

- **Automate the OG image generation** via [`@vercel/og`](https://vercel.com/docs/functions/og-image-generation) <!-- needs-research: confirm URL --> or an equivalent — a URL like `/og?title=...&kind=...` returns a dynamic 1200 × 630 image. Integrate into the Next.js stack from [chapter 04](../04-stack-decision.md); test from the page metadata.
- **Add a `BreadcrumbList` schema** to the docs pages (`/docs` → `/docs/api` → `/docs/api/completions`) and validate it earns the rich-result in the Google Rich Results Test. Argue whether the result is worth maintaining.
- **Add a `FAQPage` schema** to `/pricing`'s FAQ and validate it renders the rich-result snippet. Measure (with a controlled before/after if possible) whether CTR shifts.
- **Set up a Lighthouse CI check** that runs on every deploy, reporting Performance / Accessibility / Best Practices / SEO scores against baseline thresholds. Shipping lets you catch regression without manual re-audit.
- **Add the `hreflang` baseline** — one `<link rel="alternate" hreflang="x-default">` and one `hreflang="en"` pointing at the current URL, as a scaffold for when localization arrives.
- **Design the OG card for a specific blog or changelog launch post**, tuned by hand, as a candidate for the "big" launch. Compare the hand-designed one against the templated one; note where the extra effort paid off and where it didn't.
