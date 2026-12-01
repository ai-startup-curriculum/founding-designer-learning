# exercise-03: Changelog And Blog System

**Estimated effort:** 2 hours

## Objective

Design the founding-stage `/changelog` and `/blog` surfaces for an AI-SDK-flavoured product — the changelog as a developer-facing trust surface, and the blog as an editorial surface *only if* someone can commit to cadence — grounded in [chapter 03](../03-docs-and-dx-surface.md) and [chapter 01](../01-marketing-site-surface.md)'s discipline on pre-PMF blog decisions. Produce a Figma file (or equivalent) with the index pages, one entry / post page, an RSS feed shape, and a short operating-rules document.

Scope note: this exercise includes an explicit **go / no-go call on whether `/blog` ships at all**. A no-go is a valid output and often the correct founding-stage answer.

## Prerequisites

- Read [chapter 01 — The Marketing Site as a Founding-Stage Surface](../01-marketing-site-surface.md) (ghost-city blog pitfall, month-three expansion) and [chapter 03 — The Documentation and DX Surface](../03-docs-and-dx-surface.md) (changelog section).
- Pick one of: (a) your actual product, (b) a chosen reference product, or (c) **Groundline** from [exercise 01](exercise-01-landing-page-hero-and-conversion-pattern.md).
- Reference changelogs: [Stripe](https://stripe.com/docs/changelog) <!-- needs-research: confirm URL -->, [Linear](https://linear.app/changelog) <!-- needs-research: confirm URL -->, [Vercel](https://vercel.com/changelog) <!-- needs-research: confirm URL -->, [Resend](https://resend.com/changelog) <!-- needs-research: confirm Resend changelog URL -->, [Anthropic API changelog](https://docs.anthropic.com/en/release-notes/api) <!-- needs-research: confirm URL -->.
- Reference blogs: [Linear blog](https://linear.app/blog) <!-- needs-research: confirm URL -->, [Stripe blog](https://stripe.com/blog) <!-- needs-research: confirm URL -->, [Vercel blog](https://vercel.com/blog) <!-- needs-research: confirm URL -->, [Anthropic newsroom / research pages](https://www.anthropic.com/news) <!-- needs-research: confirm URL -->.

## Problem statement

The marketing site ships next week. The founder wants "a blog and a changelog" on launch. The team is five people. Nobody is yet committed to writing on a cadence. The product moves weekly.

The specific question: **does each of `/changelog` and `/blog` earn its place in the week-one site inventory, and if so, what shape ships and who maintains it?**

## Requirements

### Part 1 — the go / no-go call (~15 min)

A short written decision document (150–300 words) covering both surfaces:

- **Changelog.** Does it ship in week one? The default answer is *yes* per [chapter 03](../03-docs-and-dx-surface.md); argue against only if the team genuinely has no releases to describe. Name the owner of the first three entries and the cadence (weekly / bi-weekly / per-release).
- **Blog.** Does it ship in week one? Apply [chapter 01](../01-marketing-site-surface.md)'s test: is there someone named who will commit to one post every two to three weeks? If yes, blog ships. If no, blog is month-three-or-later. The default founding-stage answer is often *no* with a single launch post; argue your choice.

A no-go on the blog is a valid deliverable; proceed with only the changelog in Parts 2–4 and skip blog-specific requirements in Parts 5–6.

### Part 2 — design the changelog index page (~20 min)

`/changelog` at desktop (1440 px) and mobile (375 px) widths, both themes.

- Page header: title, one-line description ("Everything new in Groundline, in reverse chronological order."), RSS subscribe link, filter chips (`new`, `improved`, `deprecated`, `removed`, `fixed`, `breaking`) that filter the entry list.
- At least four changelog entries rendered. Each entry has: date, short title (`## 2026-11-24 — Streaming improvements and new file formats`), 3–5 bullet points with the change-kind label before each. Deep-linkable per entry.
- Each entry is a hash-anchor link; sidebar (desktop) lists recent entries by date.
- Shared top nav and footer from [chapter 01](../01-marketing-site-surface.md) / [chapter 02](../02-landing-page-hero-and-conversion.md).

### Part 3 — design one detail / expanded entry view (~15 min)

Either a modal, a detail page, or an expanded card for a single changelog entry that includes a **breaking change** with a migration note. The expanded view adds:

- A longer one-paragraph explanation.
- A migration code block (before / after) if the entry is a breaking change.
- Links out to related reference pages or recipes.
- An author or contributor credit (optional).

### Part 4 — spec the changelog operating rules (~15 min)

A short operations document, 200–300 words, that an engineer and a designer can follow. Content:

- Who writes the entry (the engineer landing the PR, the designer, a shared rotation).
- Who reviews the entry (default: the person who didn't write it).
- The voice guide: flat, factual, past-tense, verb-forward. Examples of good and bad entries.
- The six change-kind labels and when to use each.
- The dated cadence (weekly? per-release?) and how to handle a week with no changes (skip; do not pad).
- The RSS feed path (`/changelog.xml`), the subscription announcement in the launch, and the SEO shape per [chapter 05](../05-seo-and-og-baseline.md) (one `<h2>` per entry, `Article` schema per entry optional).

### Part 5 — if blog ships: design the blog index and one post page (~30 min)

Only required if the Part 1 go/no-go on blog was *yes*. Otherwise skip to Part 7.

- `/blog` index with 3–5 post cards. Each card: cover image or category chip, title (verb-forward or claim-forward), one-line description, author name + avatar, date, read time, tags.
- One post detail page (`/blog/<slug>`) — hero image (optional), title, author/date/read-time metadata, body with a mix of heading levels, one code block, one callout, one inline image, a table of contents (desktop), a "next post" link at the bottom, author bio card at the bottom, related posts section.
- Shared navigation, consistent with marketing site.

### Part 6 — if blog ships: spec the blog editorial rules (~15 min)

Only required if Part 5 ran. A 200–300 word document covering:

- Who owns cadence and how often a post ships.
- The three post types (launch / release post, technical deep-dive, founder essay / company update) and how each is shaped.
- The voice guide: second-person for technical posts, third-person or first-person-plural for company posts.
- The editorial review checklist: fact-check, link-check, OG image, SEO metadata, deep-links to related docs, tags.
- The retire-or-rewrite policy: posts older than one year get revisited; posts promising a feature that didn't ship get un-published.

### Part 7 — RSS feed sketch (~10 min)

An XML snippet or Figma spec of the `/changelog.xml` output (and `/blog.xml` if blog ships). Include: `<channel>` metadata (title, description, link), 2–3 `<item>` entries with pubDate, link, title, description, GUID.

## Starter guidance

- **Be honest about the blog go/no-go.** The chapter's ghost-city pitfall is a real failure mode. If no one is committing to cadence, *do not ship `/blog`*. A launch post lives at `/launch` or `/posts/<name>` without implying a blog exists.
- **Design the changelog entry's voice first.** Write five real-looking entries from your product's imagination (feature add, deprecation, breaking change, fix, improvement) *before* designing the layout. The design will come out tighter.
- **The `breaking` label is the single most-important changelog affordance.** Design the visual weight so it cannot be missed on a scan.
- **RSS is not optional.** Developers subscribe to changelogs; a changelog without RSS is a half-finished tool.
- **Verify the filter chips in both themes.** The "pill is active" state is a common dark-mode contrast failure.
- **Blog post templates stretch to accommodate different post lengths.** A 300-word launch announcement and a 3,000-word deep-dive share the template; design for both.
- **Author bio cards are load-bearing for trust.** A post without a named author looks AI-generated.

## Acceptance criteria

The exercise is complete when:

- A go/no-go decision document (150–300 words) argues both the changelog and the blog ship decisions explicitly.
- Changelog index has at least four real-looking entries, filter chips, RSS subscribe, deep-linked per entry.
- One expanded changelog entry (breaking change with migration note) is designed in full.
- Changelog operating-rules document (200–300 words) covers authorship, review, voice, labels, cadence, RSS shape.
- **If blog ships**: `/blog` index with 3–5 post cards, one full post detail page in both themes and widths, editorial-rules document (200–300 words) covering cadence, post types, voice, review checklist, retire-or-rewrite policy.
- **If blog does not ship**: a one-paragraph note in the decision doc explains what replaces the launch post (a `/launch` page, a one-time blog post without an index, or nothing).
- RSS feed XML snippet for `/changelog.xml` (and `/blog.xml` if applicable) is included.
- All text / non-text pairings in both themes meet WCAG 2.2 AA contrast.
- Shared nav + footer are consistent with the marketing site.

## Stretch goals

- **Draft the launch changelog entry** for the product's own launch — the "v1.0 — public launch" entry. Write it in the voice from the operating rules.
- **Design a `/changelog/subscribe` page** — email subscription form (Customer.io / Resend / Loops), RSS, X / LinkedIn follow links. A dedicated page that the changelog links to.
- **Design an in-product changelog notification** — a small badge or dropdown in the product dashboard that surfaces unread changelog entries. Pulls forward to [mod-110](../../mod-110-pricing-onboarding-and-activation-design/) <!-- needs-research: confirm mod-110 slug --> on in-product surfaces.
- **Design an OG image per changelog entry** — using a dynamic generator (per [chapter 05](../05-seo-and-og-baseline.md)) that takes the entry title and renders a 1200 × 630 card.
- **A tag taxonomy** for the blog's categories (if blog ships) — 4–6 tags that span the realistic post types, with design for the tag archive pages.
- **A migration guide template** — the `breaking` changelog entry links out to a longer `/docs/migrations/<slug>` page; design the template for those pages.
