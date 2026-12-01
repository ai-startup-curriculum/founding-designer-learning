# SEO, OpenGraph, and Schema Markup — The Founding-Stage Baseline (Without Over-Indexing on SEO)

## Why this chapter

A founding-stage team cannot win on SEO. Google weights domain authority, backlinks, and age; a six-month-old site has none of them. Pouring the team's time into keyword research, pillar-and-cluster strategies, and programmatic SEO pages before product-market fit is a well-documented way to arrive at Series A with a graveyard of mediocre blog posts and still no customers.

**But the baseline matters.** A site that gets the URL shape, the heading hierarchy, and the OpenGraph / schema markup wrong loses conversions it could easily keep — a Slack preview that renders with no image, a Twitter card with the wrong headline, a URL that looks spam-adjacent, a `<title>` tag that reads "Home – Framer Starter". These are not SEO wins; they are **conversion-and-trust floors**, and they happen to be prerequisites to any future SEO work the team does.

This chapter walks four sections.

- **What the founding-stage team owes SEO, and what it doesn't.** The two hours of work that always pays, versus the sixty hours that doesn't pay yet.
- **URL shape and heading hierarchy.** The structural baseline, applied once.
- **OpenGraph, Twitter, and schema markup.** The social-and-search metadata baseline, applied per page.
- **Sitemaps, robots, and crawl discipline.** The small-but-load-bearing operational layer.

Reference points: [Google Search Central](https://developers.google.com/search) <!-- needs-research: confirm Google Search Central URL -->, [Google's SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) <!-- needs-research: confirm URL -->, [Schema.org](https://schema.org/) <!-- needs-research: confirm URL -->, [The Open Graph protocol](https://ogp.me/) <!-- needs-research: confirm ogp.me URL -->, [Twitter Cards documentation](https://developer.x.com/en/docs/x-for-websites/cards/overview/abouts-cards) <!-- needs-research: confirm X / Twitter cards docs URL given Twitter → X rebrand -->, [Mozilla's HTML head reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head) <!-- needs-research: confirm MDN URL -->, [WebAIM on heading structure](https://webaim.org/techniques/semanticstructure/) <!-- needs-research: confirm URL -->.

## What the founding-stage team owes SEO, and what it doesn't

Separating the baseline work from the future work is the first decision.

### The baseline (two to four hours total, applied once)

Every founding-stage site, regardless of category, owes:

- **One `<title>` and one `<meta name="description">` per page**, tuned to the page's content.
- **One `<h1>` per page**, matching the visible headline.
- **Clean, human-readable URLs** — `/pricing`, `/docs/quickstart`, `/blog/<slug>`, not `?p=123`.
- **OG + Twitter metadata** — title, description, image, type — on every page.
- **A `/sitemap.xml` and a `/robots.txt`.**
- **A canonical URL** on every page.
- **Correct `og:image` and OG URLs resolve under a crawler agent** — tested.

That is the full baseline. Two hours of work on launch day, re-audited every two to four weeks as new pages ship.

### What is premature at pre-PMF

- **Keyword research and SEO content strategy.** Not because it's wrong; because the signal is too noisy at pre-product-market-fit volume to justify the time investment.
- **Programmatic SEO pages.** The "/<competitor>-alternative" / "/<use-case>-for-<industry>" / "/<integration>-for-<other-integration>" matrix. Powerful at Series B; wasted effort at seed. These pages need backlink gravity to rank, and you do not have it yet.
- **Backlink outreach and PR campaigns.** Pays off eventually; the Founding Designer does not own this work — it sits with marketing / founders / a growth hire.
- **AMP, international hreflang chains, structured-data theatre.** Over-engineering for the traffic you have.
- **Schema.org markup beyond the three load-bearing types.** The marginal types (`AggregateRating`, `BreadcrumbList`, `FAQPage` across every surface) are tweakable; the three load-bearing types (`Organization`, `WebSite`, `SoftwareApplication` or `Article` for blog posts) are the baseline.
- **Full-site technical SEO audits.** The team doesn't have the pages to need this.

### What is *eventually* important but not at launch

- **Blog post SEO** — keyword in the title, descriptive URL, schema markup — becomes load-bearing once the team is publishing consistently (month three or six).
- **Internal linking discipline** — relevant anchor text, link to sibling pages, link to pricing from docs — matters once the site has ~20 pages.
- **Localized / translated pages with `hreflang`** — relevant when the business has a non-English audience worth serving.
- **Page-speed optimization beyond what the stack gives you by default** — once Vercel or Framer defaults stop being enough.

**The depth-cap.** The deep SEO craft — technical SEO, programmatic content, backlink strategy, content-design at scale — belongs to a content designer, an SEO specialist, or a growth engineer hired post-founding. The Founding Designer owns the baseline that makes future SEO work possible. See [chapter 06](06-depth-cap-and-handoff.md).

## URL shape and heading hierarchy

### URL shape

The URL is the most-visible content primitive the site has. Three rules.

- **Short, descriptive, lowercase, hyphenated.** `/pricing`, `/docs/quickstart`, `/blog/how-we-ship-ai-features`. Not `/Pricing/`, not `/docs/QuickStart`, not `/blog/123-how-we-ship`.
- **Hierarchy matches the IA.** `/docs/api/completions` reads as "the completions page inside the API section inside docs". Readers infer navigation from URLs. Flat URLs (`/completions`, `/api-completions`) lose this.
- **Stable.** Once shipped, a URL does not move without a redirect. Changing `/docs/quick-start` to `/docs/quickstart` is fine; shipping both and letting the old one 404 is not.

Additional rules that pay back later.

- **No trailing slash drift.** Pick one (with or without trailing slash) and apply it everywhere. Most frameworks default to no trailing slash; stick with the default.
- **No query strings for content.** `?post=hello` is a legacy-CMS shape; use `/blog/hello`.
- **No stop-word stuffing.** `/blog/the-best-ways-to-use-ai-agents-for-your-product-development-workflow` is too long. Six to eight words max; cut the articles and prepositions.
- **Deep links inside long pages use hash fragments**, not path segments: `/changelog#2026-11-24`, not `/changelog/2026/11/24` (unless each entry is actually its own page, which is a defensible choice).

### Heading hierarchy

The heading hierarchy is the **document outline a screen-reader user hears and a search-engine crawler reads**. It is also part of the accessibility baseline from [mod-109](../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->.

Four rules.

- **One `<h1>` per page.** Matches the visible top-of-page headline. The hero headline from [chapter 02](02-landing-page-hero-and-conversion.md) is the `<h1>`. Do not use the logo or the nav as the `<h1>`.
- **No skipping levels.** `<h1>` → `<h2>` → `<h3>` → `<h4>`. Not `<h1>` → `<h3>` → `<h5>`. Jumping levels breaks the outline.
- **Heading text is *human*, not a keyword stuffed phrase.** "Design the pricing page" beats "pricing page design for SaaS startups in 2026".
- **Visible font size is independent of heading level.** A section that *reads* like an `<h3>` in the design can still be an `<h2>` in the outline. Styling is CSS; outline is semantics.

A quick audit tool: in Chrome DevTools open the accessibility tree, or use the `Webhint` / `Lighthouse` audits, or use [the W3C HTML Validator](https://validator.w3.org/) <!-- needs-research: confirm URL --> with document-outline checking. The outline should read like a table of contents.

### Title and meta description

Two tags per page, shaped as follows.

- **`<title>`** — 50–60 characters. **Primary name + short descriptor + brand**. Example: `Pricing — Groundline` or `Replay any agent run — Groundline`. The brand is usually at the end; search results display the title in that order.
- **`<meta name="description">`** — 140–160 characters. Natural prose, ends in a period. Rewrites the headline + subhead in a shape a search snippet can render. Not stuffed with keywords.

Every page has its own title and description. The two most-common anti-patterns.

- **Every page shares a site-level title** (`Home – Framer Starter` on fifteen pages). Breaks search results. Set per-page.
- **The description is a repeat of the headline, word-for-word.** Wastes the search snippet. Use the description to say the *next sentence* a reader would want.

## OpenGraph, Twitter, and schema markup

### OpenGraph — the social preview surface

Open Graph is the protocol every social platform and Slack-style product uses to render URL previews. The [OpenGraph protocol spec](https://ogp.me/) <!-- needs-research: confirm URL --> defines the tags; four are load-bearing.

- `og:title` — the social preview title. Usually matches `<title>` minus the brand suffix.
- `og:description` — the social preview description. Usually matches the `<meta>` description, or is one sentence shorter.
- `og:image` — the single most impactful tag. 1200 × 630 px, PNG or JPEG under 1 MB. Absolute URL. If you ship nothing else, ship a good `og:image`.
- `og:url` — the canonical URL of the page.

Optional but useful.

- `og:type` — `website` for the homepage, `article` for blog posts.
- `og:site_name` — the brand.
- `og:locale` — `en_US` or similar.

### The founding-stage OG image template

Design an **OG image template** once and apply it per-page. Shape:

- **1200 × 630 pixels**, PNG or JPEG. (Facebook / LinkedIn / Slack render at this ratio; smaller images render blurry or fall back.)
- **A legible headline** (36–60 pt), centered or left-aligned.
- **Small logomark / wordmark** in a consistent corner.
- **Brand color block or background texture**, consistent across pages.
- **Optional: a per-page accent** (icon, subhead, small screenshot) when the page warrants it.

Two approaches to generate.

- **Hand-designed PNGs per important page** (homepage, pricing, launch post). Highest-quality output. Only works for a small site.
- **Dynamic OG image generation.** [Vercel's `@vercel/og`](https://vercel.com/docs/functions/og-image-generation) <!-- needs-research: confirm Vercel OG docs URL --> renders OG images from React components at the edge. Pair with a template component (title + description + brand mark) and every page ships a tailored OG image automatically. This is the founding-stage default for Next.js stacks.

Verify the OG image renders correctly with the three testing tools: [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) <!-- needs-research: confirm Facebook Sharing Debugger URL -->, [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) <!-- needs-research: confirm URL -->, [Twitter / X Card Validator](https://cards-dev.twitter.com/validator) <!-- needs-research: confirm Twitter Card Validator URL given X rebrand -->, and open Slack / iMessage against the URL to test the render.

### Twitter / X cards

Twitter extends OG with its own prefix.

- `twitter:card` — `summary_large_image` for the preview-with-image shape most sites want. `summary` for the small-thumbnail shape.
- `twitter:title`, `twitter:description`, `twitter:image` — fall back to OG equivalents, but setting them explicitly avoids ambiguity.
- `twitter:site` — the brand's Twitter / X handle.
- `twitter:creator` — the author's handle (for blog posts).

For most founding-stage sites, setting `twitter:card: summary_large_image` and letting the rest fall back to OG is enough.

### Schema.org — the structured-data baseline

Schema.org vocabulary is consumed by Google (rich results), Bing, and the open-web data layer. The founding-stage team owes **three types**, at most.

- **`Organization`** — one entry, on the homepage. Name, URL, logo, `sameAs` (array of social URLs). This is the "who is the company" primitive.
- **`WebSite`** — one entry, on the homepage. Includes `potentialAction.SearchAction` if the site has a search surface; `name` and `url` otherwise.
- **`SoftwareApplication`** (for the product) **or** `Article` (for each blog post). `SoftwareApplication` for the product homepage / pricing page; `Article` for blog posts with headline, date, author.

Embed as JSON-LD inside a `<script type="application/ld+json">` in the `<head>`. Prefer JSON-LD over inline microdata; Google's docs lean this way.

A minimal `Organization` + `WebSite` block for the homepage:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://product.com/#organization",
      "name": "Groundline",
      "url": "https://product.com/",
      "logo": "https://product.com/logo.png",
      "sameAs": [
        "https://x.com/groundline",
        "https://github.com/groundline"
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://product.com/#website",
      "url": "https://product.com/",
      "name": "Groundline",
      "publisher": { "@id": "https://product.com/#organization" }
    }
  ]
}
</script>
```

For a blog post, add an `Article` entry with `headline`, `datePublished`, `author`, `image`, and `mainEntityOfPage` pointing at the canonical URL.

**What not to over-ship.** `AggregateRating` (unless the team has real ratings to show), `Product` structured data on marketing pages (reserve for ecommerce), `Review` markup you cannot substantiate, `FAQPage` on every page (reserve for the real FAQ surfaces). Overclaimed structured data risks a Google manual-action penalty; underclaiming is the safe founding-stage move.

### Testing the structured data

- [Google Rich Results Test](https://search.google.com/test/rich-results) <!-- needs-research: confirm URL --> — the authoritative tool.
- [Schema.org Validator](https://validator.schema.org/) <!-- needs-research: confirm URL -->.
- Run against the homepage, pricing, docs root, and one blog post — the four surfaces the markup is on.

## Sitemaps, robots, and crawl discipline

Three small files that pay back out of proportion to the time they take.

### `/sitemap.xml`

A list of every canonical URL on the site. Submitted to [Google Search Console](https://search.google.com/search-console) <!-- needs-research: confirm Google Search Console URL -->.

Most stacks generate this automatically. In Next.js, [the sitemap route convention](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) <!-- needs-research: confirm Next.js sitemap docs URL --> produces `/sitemap.xml` from a single config file. In Framer, sitemap generation is automatic once pages are published. In hosted docs tools (Mintlify, Fern), the tool generates and serves the sitemap.

Minimum content per URL:

- `<loc>` — the absolute URL.
- `<lastmod>` — ISO date. Useful; not required.
- `<changefreq>` and `<priority>` — largely ignored by Google in recent years; include at a low effort level or omit.

Keep the sitemap current. Pages added without sitemap entries ship but take longer to crawl; the fix is a two-line change in the generator.

### `/robots.txt`

Controls crawler access. Minimum content:

```
User-agent: *
Allow: /

Sitemap: https://product.com/sitemap.xml
```

Add specific disallows only if there are genuinely crawler-hostile paths (`/api/*` endpoints that should not be crawled, admin pages, staging previews).

**The common failure.** A `robots.txt` left as `Disallow: /` from a staging environment, shipped to production. Google obeys it and never crawls the site. Check this on launch day and re-check it after any `robots.txt` change.

### Canonical URLs

Every page has a `<link rel="canonical" href="https://product.com/this-page">` in the `<head>`. Absolute URL, points to the preferred version of the page.

Canonical tags matter when the same content is reachable at multiple URLs (query-string variants, UTM parameters, trailing-slash variants). Shipping the canonical on every page is cheap insurance against future SEO weirdness.

### Google Search Console (and Bing Webmaster Tools)

Register the site with [Google Search Console](https://search.google.com/search-console) <!-- needs-research: confirm URL --> on launch day. Benefits:

- Sitemap submission.
- Crawl error reporting.
- Mobile usability flags.
- A view of which queries are driving clicks.

Zero direct cost, ten minutes of setup. [Bing Webmaster Tools](https://www.bing.com/webmasters/) <!-- needs-research: confirm Bing Webmaster URL --> is the Bing equivalent; smaller volume but worth setting up once.

### Verification files

Google, Bing, and various third-party tools (HubSpot, Ahrefs, Semrush) verify site ownership by asking you to host a file at a specific path or set a DNS TXT record. Pick DNS-based verification where possible; it survives stack migrations better than hosted files.

## The pre-flight checklist

Before the site launches, walk this checklist once per page. Twenty minutes total for a seven-page site.

- `<title>` and `<meta name="description">` set, per page, unique.
- One `<h1>`, matching the visible headline.
- OG tags present and tested with the social debuggers.
- Twitter card tag present (even if just `summary_large_image`).
- Canonical URL set.
- URL shape is clean (lowercase, hyphenated, no query strings).
- OG image renders at 1200 × 630 with the brand mark and the headline.
- Sitemap includes this URL.
- `robots.txt` does not accidentally disallow this URL.
- Schema.org JSON-LD present on the homepage and (for blog posts) per post.
- Images have `alt` text per [mod-109](../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->.
- Page loads under 2 seconds on a throttled 3G connection (Lighthouse audit passes the default metrics).

Ship.

## Ongoing — the monthly five-minute review

Every month the Founding Designer runs the same checklist against any new page shipped that month. Five minutes. Keeps the baseline from drifting.

If a Search Console notification fires (crawl error, manual action, mobile-usability warning), triage within a week. The Founding Designer is the first responder; escalate to an SEO specialist only once the issues outgrow the baseline work.

## Summary

- **The founding-stage SEO baseline is two to four hours of work**, applied once, re-audited monthly — and nothing more until the product has traction.
- **URL shape matters**: short, lowercase, hyphenated, hierarchy-matching, stable, no query-strings-for-content.
- **One `<h1>` per page**, no level-skipping, headings as a readable outline — same hierarchy screen readers and crawlers consume.
- **`<title>` and `<meta>` description are per page**, 50–60 and 140–160 characters, tuned to the content, not stuffed.
- **OpenGraph with a strong `og:image` is the single highest-leverage metadata work** — a 1200 × 630 template, applied per page, dynamic generation via `@vercel/og` for Next.js stacks.
- **Twitter cards** — `summary_large_image`, falling back to OG — cover X / Twitter previews.
- **Three schema.org types are the baseline**: `Organization`, `WebSite`, `SoftwareApplication` or `Article`. Nothing more until there's a specific rich-result to earn.
- **`/sitemap.xml`, `/robots.txt`, canonicals, and Search Console registration** are the operational layer; ship on day one and re-audit after any stack migration.
- **Pre-flight checklist runs in twenty minutes**; monthly review runs in five. The baseline holds without over-indexing on SEO.
- **The deeper SEO craft** — keyword strategy, programmatic pages, backlink work — is content-design and growth-engineering territory, deferred to post-founding specialists per [chapter 06](06-depth-cap-and-handoff.md).

[Chapter 06](06-depth-cap-and-handoff.md) draws the depth-cap line explicitly — what the Founding Designer owns in this module vs. what gets handed off when a content designer or DX engineer eventually joins.
