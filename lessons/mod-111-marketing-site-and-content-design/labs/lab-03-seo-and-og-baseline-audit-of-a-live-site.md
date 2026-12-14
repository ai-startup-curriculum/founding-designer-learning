# lab-03: SEO and OG Baseline Audit — Running the Chapter 05 Pre-Flight Checklist Against a Live Site

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual. Requires a browser, the browser's DevTools, and access to free online validators (Facebook Sharing Debugger, LinkedIn Post Inspector, Google Rich Results Test). No code to write, no accounts to create beyond the validators' free tiers; the deliverable is a filled-in audit sheet, not a shipped change.

## Objective

Run the [chapter 05](../05-seo-and-og-baseline.md) pre-flight checklist against **a specific live site** — your real founding-stage marketing site, the exercise-04 spike, or a chosen reference AI-startup site — and produce one `seo-og-baseline-audit.md` with: the per-page metadata matrix for every week-one URL, three OG-preview screenshots from the validators, the three load-bearing schema.org types' JSON-LD (or a `<!-- missing -->` note for any absent), a pass/fail grid against the twelve-item pre-flight checklist, and a short list of concrete fixes ranked by cost-to-conversion ratio.

This lab is the **SEO-and-OG-reading muscle** for [chapter 05](../05-seo-and-og-baseline.md). Where [exercise 05](../exercises/exercise-05-seo-and-og-markup-baseline.md) **applies the chapter 05 baseline to a site end-to-end** (matrix, OG template, three generated images, three schema blocks, sitemap, robots, pre-flight checklist filled in, monthly runbook), this lab **audits an existing live site** against the baseline — writing nothing, shipping nothing, but producing an auditable account of what the site passes, what it partially passes, and what it fails. The exercise is the design-and-ship deliverable; the lab is the three-validator audit that makes the subsequent work faster and lands against observed drift.

Doing this lab before exercise 05 means the exercise's "apply the baseline to a site" step is grounded in observed failure modes (where sites skip a canonical, where `og:image` falls back to a default, where `robots.txt` is a staging artefact). Doing it after reinforces the monthly re-audit discipline so the baseline does not drift on your own site after launch.

## Prerequisites

- Read [chapter 05 — SEO, OpenGraph, and Schema Markup](../05-seo-and-og-baseline.md) in full.
- A Chromium or Firefox browser with DevTools.
- A plaintext editor.
- Access to the three load-bearing validator tools:
  - [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) <!-- needs-research: confirm Facebook Sharing Debugger URL at lab date --> — renders the OG preview Facebook / LinkedIn / Slack would render; flags missing or too-small `og:image`, mismatched `og:url`.
  - [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) <!-- needs-research: confirm LinkedIn Post Inspector URL --> — the LinkedIn-specific OG preview; useful because LinkedIn caches aggressively.
  - [Google Rich Results Test](https://search.google.com/test/rich-results) <!-- needs-research: confirm Google Rich Results Test URL --> — validates JSON-LD schema.org blocks; tells you which rich results Google thinks the page is eligible for. The chapter notes that X / Twitter retired its dedicated card validator in 2022; preview X cards by pasting into the post composer.
- **A target site** to audit. Pick one:
  - (a) Your real founding-stage marketing site.
  - (b) The spike you built in [exercise 04](../exercises/exercise-04-stack-decision-framer-vs-nextjs-vs-hosted-docs.md).
  - (c) A reference AI-startup site you want to use as a tear-down — `v0.app`, `resend.com`, `linear.app`, `cursor.com`, etc. Note that auditing a site you do not own means you cannot *fix* the fails — the deliverable is still valuable as a literacy exercise, but the "proposed fix" column becomes "what the fix would be if I owned this".
- About 60 KB of disk for the deliverable. Validator-tool screenshots live inside the file (paste as images or link to captured screenshots on disk).

## What you will produce

One file: `seo-og-baseline-audit.md`, roughly 3–4 pages plus screenshots, with:

- **Per-page metadata matrix** — one row per URL on the target site, columns per chapter-05 field (title, meta description, h1, `og:title`, `og:description`, `og:image` URL, `og:type`, canonical, notes). Flag any row with a `TODO:` for the owner.
- **Three OG-preview screenshots** — the homepage, one secondary page (pricing / docs root / changelog), and one blog or changelog entry if the site carries one — each pasted or linked from the Facebook Sharing Debugger and the LinkedIn Post Inspector; note any mismatch between the two.
- **Schema.org inventory** — the JSON-LD on each page the site carries it on, grouped by type (`Organization`, `WebSite`, `SoftwareApplication` or `Article`, plus any over-shipped extras), each validated against the Google Rich Results Test; any absent-but-expected type flagged with `<!-- missing -->`.
- **Pre-flight checklist grid** — one row per page, twelve columns (one per chapter-05 checklist item), each cell pass / partial / fail with a one-line note.
- **Fix list** — a short ranked list (3–6 items) of concrete, scoped fixes — the single `robots.txt` line, the single missing canonical tag, the single site-level shared title — ranked by cost-to-conversion ratio (one-line fix with Slack-preview-rendering-at-all > a redesigned OG template with a slightly better headline).

Optional stretch: an OG-image-template audit against the chapter-05 1200 × 630 brief, a Lighthouse score pass on three pages, a `sitemap.xml` audit (does it list every URL on the matrix? are there URLs on the matrix that are not in the sitemap?), or a staging-to-production `robots.txt` cutover check.

---

## Steps

### Step 1 — Scaffold the file and pick the target site (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-111-labs/lab-03 && cd ~/mod-111-labs/lab-03
touch seo-og-baseline-audit.md
mkdir screenshots
```

Paste the scaffold:

```markdown
# SEO and OG Baseline Audit — <target site> on <date>

Chapter reference: `05-seo-and-og-baseline.md`.
Target site: <URL>.
Owner (if yours): <name> | Not owned by auditor (reference audit).
Audit date: <YYYY-MM-DD>.

## Per-page metadata matrix

| URL | `<title>` | `<meta>` desc | `<h1>` | `og:title` | `og:description` | `og:image` URL | `og:type` | Canonical | Notes |
|-----|-----------|----------------|--------|------------|-------------------|-----------------|-----------|-----------|-------|
| / | | | | | | | | | |
| /pricing | | | | | | | | | |
| /docs | | | | | | | | | |
| /docs/quickstart | | | | | | | | | |
| /changelog | | | | | | | | | |
| /security | | | | | | | | | |
| /contact | | | | | | | | | |
| /terms | | | | | | | | | |
| /privacy | | | | | | | | | |
| /dpa | | | | | | | | | |
| (any extras) | | | | | | | | | |

## OG previews (three pages, two validators each)

### Homepage
- Facebook Sharing Debugger:  ![fb-home](screenshots/fb-home.png)
- LinkedIn Post Inspector:  ![li-home](screenshots/li-home.png)
- Notes:

### <secondary page>
- Facebook: ![fb-sec](screenshots/fb-sec.png)
- LinkedIn: ![li-sec](screenshots/li-sec.png)
- Notes:

### <blog or changelog entry if site has one>
- Facebook: ![fb-ent](screenshots/fb-ent.png)
- LinkedIn: ![li-ent](screenshots/li-ent.png)
- Notes:

## Schema.org inventory
- `Organization`: present / `<!-- missing -->` — JSON-LD excerpt:
- `WebSite`: present / `<!-- missing -->` — JSON-LD excerpt:
- `SoftwareApplication` or `Article`: present / `<!-- missing -->` — JSON-LD excerpt:
- Over-shipped extras (`AggregateRating`, `BreadcrumbList`, `FAQPage` on every page,
  `Review` without basis): list any; flag.
- Google Rich Results Test outcome per page audited: ![rrt-home](screenshots/rrt-home.png)

## Pre-flight checklist grid

| URL | title | desc | h1 | OG tags | Twitter card | canonical | URL shape | OG image | sitemap | robots.txt | schema.org | alt text | load < 2s |
|-----|-------|------|----|---------|---------------|-----------|-----------|----------|---------|-------------|-------------|----------|-----------|
| / | | | | | | | | | | | | | |
| /pricing | | | | | | | | | | | | | |
| /docs | | | | | | | | | | | | | |
| ... | | | | | | | | | | | | | |

## Fix list (ranked by cost-to-conversion ratio)
1.
2.
3.
4.
5.
```

**Expected output:** `seo-og-baseline-audit.md` scaffolded; `screenshots/` directory created; target site chosen and named in the first header.

### Step 2 — Fill the per-page metadata matrix (~20 min)

For each URL on the target site (up to ~10 rows; the chapter-01 week-one inventory is a safe scope), open the page and extract the eight metadata fields.

The fastest way is:

1. Load the page in the browser.
2. **View source** (right-click → View Page Source or `Ctrl+U` / `Cmd+Opt+U`). Fast for static sites.
3. **For SPA / hydrated sites**, View Source may show the pre-hydration stub; use DevTools → **Elements** → expand `<head>` and copy the tags from there instead.
4. Extract: `<title>`, `<meta name="description">`, the first `<h1>` in the body, `<meta property="og:title">`, `<meta property="og:description">`, `<meta property="og:image">`, `<meta property="og:type">`, `<link rel="canonical">`.

Fill in each row. Flag anomalies in the Notes column:

- Title is the site-level shared default (`Home – Framer Starter`) across multiple pages → **fail** (chapter 05's single most-common anti-pattern).
- Title is > 60 characters or < 20 characters → **partial**.
- Description is a repeat of the headline word-for-word → **partial**.
- Description is > 160 characters → **partial** (search snippet will truncate).
- Multiple `<h1>` tags on one page → **fail** (chapter 05's "one `<h1>` per page" rule).
- The `<h1>` is the logo or the nav, not the visible headline → **fail**.
- `og:image` is absent → **fail** (single highest-leverage metadata tag).
- `og:image` is a relative URL (`/og.png`) instead of an absolute URL → **partial** (crawlers resolve this, but inconsistently).
- Canonical is missing → **partial** (cheap insurance you did not buy).
- Canonical points to a different URL than the one you are on without good reason → **fail** (common footgun).

Reference anchors from [chapter 05](../05-seo-and-og-baseline.md):

- `<title>`: **50–60 characters**, `<Page name> — <Brand>` shape, brand at the end.
- `<meta name="description">`: **140–160 characters**, natural prose ending in a period.
- `<h1>`: exactly one per page, matches the visible top-of-page headline, is **not** the logo or the nav.
- `og:image`: **1200 × 630 px, PNG or JPEG under 1 MB, absolute URL**.
- `og:url`: **the single most-forgotten tag**; must match the canonical.
- Canonical: **absolute URL**, points to the preferred version of the page.

**Expected output:** Matrix populated for every URL on the target site. No blank cells. Every row scored via the Notes column.

### Step 3 — Capture three OG previews from the validators (~15 min)

Pick three pages from the matrix: the homepage, one secondary page (pricing / docs root / changelog), and one blog or changelog entry (if the site has one). For each:

1. Paste the URL into [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) <!-- needs-research: confirm URL -->. Click "Debug". The debugger renders the OG preview and flags issues (`og:image` below 200 × 200, `og:url` mismatch, `og:type` missing, etc.). Screenshot the preview card and the issues list.
2. Paste the URL into [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) <!-- needs-research: confirm URL -->. Screenshot the rendered preview.
3. Save the screenshots to `screenshots/fb-<page>.png` and `screenshots/li-<page>.png`.
4. In the deliverable, paste or link the screenshots and add a one-line note per page naming any divergence between the two validators (LinkedIn caches aggressively — the two can disagree when the page was recently updated).

Common failures to expect:

- **`og:image` missing or wrong size**. The debugger returns a blank preview card or an error. The fix: add a 1200 × 630 PNG at an absolute URL.
- **`og:url` mismatches canonical**. The debugger shows the OG preview linking to a different URL than the one in the browser bar. The fix: set `og:url` to match the canonical.
- **Open Graph tags missing**. Most common on dynamically-rendered pages where the pre-hydration HTML is served without meta tags; search engines and Slack see the empty head. The fix: server-render the meta tags.
- **Title / description inherited from the site-level default**. The preview card shows the same title across every page audited. The fix: per-page metadata — chapter 05's single most-common anti-pattern.
- **The image is slow to load for the debugger**. If the debugger times out or shows "image not fetched", the fix is a faster CDN or a lower-resolution fallback.

**Expected output:** Three OG preview screenshots from Facebook, three from LinkedIn, pasted or linked in the deliverable, with one-line observation per page naming any divergence or any flagged issue.

### Step 4 — Inventory schema.org JSON-LD and run Rich Results (~10 min)

For the homepage and one secondary page:

1. In DevTools → **Elements** → search for `application/ld+json` to find any JSON-LD blocks.
2. Copy the content of each `<script type="application/ld+json">` block.
3. Paste each URL into [Google Rich Results Test](https://search.google.com/test/rich-results) <!-- needs-research: confirm URL -->. Screenshot the result.
4. In the deliverable, catalogue what is present:
   - `Organization` — is it on the homepage? Does it have `name`, `url`, `logo`, `sameAs`?
   - `WebSite` — is it on the homepage? Does it have `url`, `name`, `publisher` ref?
   - `SoftwareApplication` (for the product) or `Article` (for blog posts) — is the relevant one present?
   - Any over-shipped extras: `AggregateRating` (unless the team has real ratings), `Product` on marketing pages (reserve for ecommerce), `FAQPage` on every page (reserve for real FAQ surfaces), `BreadcrumbList` beyond `/docs` deep pages.

Reference anchors from [chapter 05](../05-seo-and-og-baseline.md):

- **The founding-stage team owes three schema types, at most**: `Organization`, `WebSite`, `SoftwareApplication` or `Article`.
- **Overclaimed structured data risks a Google manual-action penalty**; underclaiming is the safe founding-stage move.
- **Embed as JSON-LD** inside `<script type="application/ld+json">` in the `<head>`; prefer JSON-LD over inline microdata.

For any type that is absent-but-expected on a founding-stage site (e.g., no `Organization` on the homepage of a real product's marketing site), flag with `<!-- missing: expected Organization on homepage per chapter 05 -->`.

**Expected output:** Schema.org inventory section filled in with JSON-LD excerpts for each present type (or `<!-- missing -->` for each expected-but-absent), plus Rich Results Test screenshots for at least the homepage. Any over-shipped extras called out explicitly.

### Step 5 — Fill the pre-flight checklist grid (~10 min)

For every URL on the matrix, score each of the twelve checklist items from [chapter 05](../05-seo-and-og-baseline.md). Each cell is **pass**, **partial**, or **fail** with a one-line note.

The twelve checklist items:

1. `<title>` set, per page, unique.
2. `<meta name="description">` set, per page, unique, 140–160 characters.
3. One `<h1>`, matching the visible headline.
4. OG tags present and tested with the social debuggers.
5. Twitter card tag present (`summary_large_image` is enough).
6. Canonical URL set.
7. URL shape is clean (lowercase, hyphenated, no query strings).
8. OG image renders at 1200 × 630 with the brand mark and the headline.
9. Sitemap includes this URL.
10. `robots.txt` does not accidentally disallow this URL.
11. Schema.org JSON-LD present on the homepage and (for blog posts) per post.
12. Page loads under 2 seconds on a throttled 3G connection (Lighthouse audit).

Fast ways to score items 9–12 without doing all twelve from scratch per page:

- **Sitemap (9)**: open `https://<site>/sitemap.xml` in the browser; search for each URL from the matrix.
- **Robots (10)**: open `https://<site>/robots.txt`; look for any `Disallow:` pattern that catches a URL from the matrix. Flag the staging `Disallow: /` catastrophe loudly if seen.
- **Load speed (12)**: run Lighthouse against the homepage and one secondary page via DevTools → **Lighthouse** → Mobile → Performance. Record the overall Performance score. Running Lighthouse per page is slow; one or two pages is enough at founding-stage.

**Expected output:** Grid filled in. Every cell has a pass/partial/fail. At least one fail or partial somewhere — the lab is the audit, not a rubber-stamp; a site with a perfect green grid is usually a sign the audit was rushed.

### Step 6 — Fix list ranked by cost-to-conversion (~10 min)

Compile a short ranked list (3–6 items) of concrete, scoped fixes. Rank by cost-to-conversion ratio, not by alphabet.

The chapter's high-leverage fixes to look for (in rough order of ratio):

1. **`robots.txt` reads `Disallow: /`** (left over from staging) — **ten-second fix, catastrophic cost** (Google never crawls the site). If this fires, it is always number one.
2. **`og:image` missing on the homepage** — **ten-minute fix, large cost** (every Slack / Twitter / LinkedIn share loses the preview card).
3. **Site-level shared `<title>` across every page** — **thirty-minute fix, meaningful cost** (search results across the site look spammy and generic; conversion from search drops).
4. **`og:url` mismatches canonical on key pages** — **ten-minute fix, moderate cost** (shared links point at the wrong canonical URL; social preview signal fragments).
5. **Canonical URL missing on every page** — **one-hour fix, low-to-moderate cost** (cheap insurance against future SEO weirdness; not a conversion emergency but a baseline failure).
6. **`<h1>` is the logo across every page** — **one-hour fix, low-to-moderate cost** (document outline is broken for screen-reader users and crawlers; accessibility floor failure per [mod-109](../../mod-109-accessibility-and-inclusive-design/)).
7. **No sitemap or sitemap is stale** — **thirty-minute fix, low cost** (new pages take longer to crawl; not a conversion emergency but drifts over time).
8. **Over-shipped `AggregateRating` without real ratings** — **five-minute fix, variable cost** (Google manual-action risk; remove it).

Write 3–6 fixes in the shape:

```markdown
## Fix list (ranked by cost-to-conversion ratio)

1. **`og:image` missing on homepage and `/pricing`.** Ten-minute fix (upload a 1200 × 630
   PNG to the CDN; add `<meta property="og:image" content="https://product.com/og/home.png">`
   on each page). Slack / LinkedIn / Twitter previews currently render blank; any shared
   link loses its highest-leverage conversion signal.

2. **Every page shares `<title>Home – Vercel Starter</title>`.** Thirty-minute fix (per-page
   title in the Next.js metadata config). Search results across the whole site are currently
   indistinguishable; conversion from branded search drops.

3. ...
```

**Expected output:** Fix list of 3–6 items, each ranked, each with the specific scope-of-fix and the specific cost-of-not-fixing named.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] The matrix has every week-one URL as a row with every field populated or flagged `TODO:`.
- [ ] Three OG-preview pages have screenshots (or links to screenshot files) from both Facebook and LinkedIn validators, with a one-line note per page.
- [ ] The schema.org inventory names present types and `<!-- missing -->` flags expected-but-absent types; any over-shipped extras are called out.
- [ ] The pre-flight grid is filled in with pass/partial/fail per cell; at least one fail or partial is on the grid.
- [ ] The fix list is 3–6 items, ranked by cost-to-conversion, each with scope-of-fix and cost-of-not-fixing.
- [ ] The whole file is under 4 pages of Markdown plus screenshots and reads in ~5 minutes.
- [ ] If the target site is not yours, every "fix" is phrased as "what the fix would be if I owned this" rather than as a recommendation you intend to ship.
- [ ] No private URLs, cookies, or auth tokens from your browser session are visible in the pasted DevTools excerpts. Scrub before saving.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **OG image template audit.** Pull the three `og:image` URLs from the matrix into a design file side-by-side. Are they rendered from a single template (same type scale, same background, same corner mark)? Or are they one-offs that drifted? Compare against the chapter-05 template brief (1200 × 630, legible 36–60 pt headline, consistent logomark, brand colour block). Note any template-drift as a candidate for the OG-image-generator work in [exercise 05](../exercises/exercise-05-seo-and-og-markup-baseline.md).
- **Lighthouse full pass on three pages.** Run Lighthouse on the homepage, `/pricing`, and one docs page. Record Performance / Accessibility / Best Practices / SEO scores per page. Lighthouse's SEO score is a weak signal (it catches very basic failures), but its Accessibility and Performance scores flag real work — add any items that fall below the chapter-05 "load under 2 seconds on throttled 3G" bar to the fix list.
- **`sitemap.xml` vs. matrix cross-check.** Open the sitemap and compare its `<loc>` list to the URL column in your matrix. Any URL in the sitemap not in the matrix (stale entries)? Any URL in the matrix not in the sitemap (crawl drag)? Add the gap to the fix list.
- **Staging-to-production `robots.txt` cutover check.** If you own the site, open the staging environment's `robots.txt` and compare it to production. Are they identical? If staging is `Disallow: /` and the launch pipeline promotes the staging file, the chapter-05 catastrophe is one deploy away. Flag the cutover step in the fix list.
- **Monthly re-audit runbook.** Drop a 150–250 word runbook at the bottom of the deliverable: which pages to re-check every month (new-this-month pages at mid-scale; the whole site at founding scale), which checklist items most often drift (OG image broken for new pages, missing canonical on a new URL, missing sitemap entry), the Search Console error triage rules (manual action = urgent; occasional 404 = informational), and the quarterly deeper-audit prompt (Lighthouse, crawl budget, canonical consistency). Pulls forward to the exercise-05 runbook deliverable.
- **Pair cross-check.** If you can pair with another learner, each audit the same target site independently. Where you disagree on a pass/partial/fail is the lesson — one of you likely read an ambiguous Twitter-card status differently, or one of you counted a minimal `Organization` block as a pass when the other counted it as a partial (missing `logo`, missing `sameAs`).

## What this lab is not

- **It is not [exercise 05](../exercises/exercise-05-seo-and-og-markup-baseline.md).** Exercise 05 **applies the chapter-05 baseline end-to-end to a site** — matrix, OG template, three generated images, three schema blocks, sitemap, robots, pre-flight checklist filled in, monthly runbook — and ships the fixes. This lab **audits an existing live site** against the baseline and names what passes, what partial-passes, and what fails — writing nothing on the audited site, shipping nothing, but producing an auditable account. Doing both produces the audit (this lab) and the applied baseline (the exercise) that reinforce each other.
- **It is not an SEO strategy session.** The lab does not critique keyword choice, content strategy, backlink profile, or domain authority — those are deferred to post-founding specialists per [chapter 06](../06-depth-cap-and-handoff.md). The lab critiques the **baseline surface**: metadata, headings, OG, schema, sitemap, robots, canonicals.
- **It is not a content audit.** The lab does not critique copy, voice, or editorial calendar — those are [mod-106](../../mod-106-founding-stage-brand-identity/) brand territory and [exercise 03](../exercises/exercise-03-changelog-and-blog-system.md) changelog / blog territory.
- **It is not a security audit.** The lab does not look at HTTPS configuration, CSP headers, cookie flags, or vulnerability scans — those are a separate discipline. The lab is scoped to the chapter-05 baseline only.
- **It is not a competitive analysis.** If you are auditing a reference site you do not own, the deliverable is a design-literacy artefact about the baseline surface, not a sales-enablement deck about where the reference site is weak.
- **It is not a vendor-tool recommendation.** The lab uses the Facebook, LinkedIn, and Google validators because they are free, authoritative, and sufficient; it is not recommending any of them over, say, Ahrefs or Semrush, which solve different problems that are post-founding deferred per chapter 06.
