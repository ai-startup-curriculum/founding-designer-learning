# mod-111: Marketing Site, Content, and DX Design

**Estimated effort:** 12 hours

The marketing-site, content, and DX-surface practice a Founding Designer runs at a seed-stage AI startup — the seven week-one URLs that honestly answer the three visitor jobs (curious reader, evaluator, forwarder), the hero and conversion pattern (demo-first vs. docs-first vs. video-first; self-serve vs. request-access; developer-and-enterprise audience split), the documentation and DX surface shaped around the Diátaxis framework and the five-minute-quickstart contract, the founding-call stack decision between Framer, v0, Next.js-with-MDX, and hosted docs tools, the SEO / OpenGraph / schema-markup baseline that stays shippable in two hours without over-indexing on SEO pre-PMF, and the depth cap that hands content-design and DX-engineering craft off to the specialists hired post-founding. Grounded in the [Diátaxis framework](https://diataxis.fr/) <!-- needs-research: confirm Diátaxis URL --> for docs IA, [Google Search Central](https://developers.google.com/search) <!-- needs-research: confirm URL --> for the SEO baseline, the [Open Graph protocol](https://ogp.me/) <!-- needs-research: confirm URL --> and [Schema.org](https://schema.org/) <!-- needs-research: confirm URL --> for metadata, and publicly-observable surfaces at Linear, Vercel, Stripe, Anthropic, Resend, and other developer-tool and AI-startup sites as living references. Follows [mod-109](../mod-109-accessibility-and-inclusive-design/)'s WCAG 2.2 AA floor that every surface inherits, [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/)'s token system shared across product and marketing, and [mod-110](../mod-110-pricing-onboarding-and-activation-design/)'s pricing / onboarding surfaces this module drives traffic into; precedes [mod-112](../mod-112-design-program-leadership/) where the design-program-leadership shift the depth cap in chapter 06 anticipates lands end-to-end.

## Learning objectives

- Design the marketing site at founding-stage scale — hero, feature band, social proof, FAQ, pricing, docs, changelog, blog — and decide what to ship in week one vs. month three.
- Apply landing-page conversion patterns to AI-startup use cases — demo-first vs. docs-first vs. video-first hero, 'request access' vs. 'self-serve' CTA, enterprise-vs-developer audience split in the IA.
- Design the documentation and DX (developer experience) surface for AI-SDK-flavoured products — API reference, quickstart, recipes, example gallery, changelog — borrowing from Stripe, Linear, and Vercel as working references.
- Choose between Framer, v0, Next.js-with-MDX, or a hosted docs tool for the stack — defend the trade-off against founding-stage velocity.
- Author SEO-aware content structure — URL shape, heading hierarchy, OpenGraph / schema markup — without over-indexing on SEO at pre-PMF.
- Depth-cap: the deeper content-design and DX-platform craft belongs to later content-design and DX-engineering roles.

## Chapters

1. [Chapter 01 — The Marketing Site as a Founding-Stage Surface](01-marketing-site-surface.md). Three visitor jobs (curious reader, evaluator, forwarder); the seven week-one URLs and what each one carries; the month-three expansion ordering; the site-IA pitfalls at pre-PMF (ghost-city blog, logo-strip-of-unknowns, demo-slideshow, nav-mirrors-eng-repo).
2. [Chapter 02 — Landing Page Hero and Conversion Pattern](02-landing-page-hero-and-conversion.md). The three hero shapes (demo-first, docs-first, video-first) and when to pick each; headline-subhead-category slot; the CTA pair (self-serve vs. request-access, secondary CTA options); the enterprise-vs-developer audience split; feature band, social proof, and FAQ below the hero; the founding-stage footer shape.
3. [Chapter 03 — The Documentation and DX Surface](03-docs-and-dx-surface.md). The three docs-reader modes (learning, doing, looking up) mapped to Diátaxis; the six founding-stage docs surfaces; the six-clause quickstart contract; API-reference, recipe, and example-gallery shapes; the changelog as a developer-facing trust surface.
4. [Chapter 04 — The Stack Decision](04-stack-decision.md). Framer vs. v0 vs. Next.js-with-MDX vs. hosted docs tools — strengths, weaknesses, and when each is the right call; the split-stack pattern (two stacks, kept coherent); the seven-question decision framework; migration costs when the stack changes later.
5. [Chapter 05 — SEO, OpenGraph, and Schema Markup](05-seo-and-og-baseline.md). The founding-stage baseline (two to four hours, applied once); URL shape and heading hierarchy; OpenGraph tags and the OG image template; the three load-bearing Schema.org types; `sitemap.xml`, `robots.txt`, canonicals; the pre-flight checklist and monthly re-audit.
6. [Chapter 06 — The Depth Cap and the Handoff](06-depth-cap-and-handoff.md). The three responsibility zones (owned, shared, deferred); the hiring triggers (content / DevRel, DX engineer, dedicated marketing designer, SEO specialist); the four handoff artefacts; the Founding Designer's role after the first specialist hire; boundary signals that the work has drifted past founding-stage scope.

## Exercises

1. [Exercise 01 — Landing Page Hero and Conversion Pattern](exercises/exercise-01-landing-page-hero-and-conversion-pattern.md). Design a full founding-stage homepage with chosen hero shape, CTA pair, and audience split; defend the picks against the three visitor jobs in a 400–600 word memo. ~2 hours.
2. [Exercise 02 — Docs and Quickstart IA](exercises/exercise-02-docs-and-quickstart-ia.md). Design the `/docs` IA tree, the quickstart page in two languages, one API-reference page, one recipe, the example-gallery index, and a quickstart-contract spec. ~3 hours.
3. [Exercise 03 — Changelog and Blog System](exercises/exercise-03-changelog-and-blog-system.md). Make an explicit go/no-go call on both surfaces; design the changelog index + entry + operating rules + RSS; if blog ships, design the index + one post + editorial rules. ~2 hours.
4. [Exercise 04 — Stack Decision: Framer vs. Next.js vs. Hosted Docs](exercises/exercise-04-stack-decision-framer-vs-nextjs-vs-hosted-docs.md). Produce a decision memo for a specific team shape, with a seven-question analysis, a decision matrix, a stack call, and a working deployed spike of the hero. ~2 hours.
5. [Exercise 05 — SEO and OG Markup Baseline](exercises/exercise-05-seo-and-og-markup-baseline.md). Apply the chapter 05 baseline to a site — per-page metadata matrix, OG image template + three generated images, three Schema.org JSON-LD blocks, `sitemap.xml` and `robots.txt`, filled-in pre-flight checklist, monthly re-audit runbook. ~2 hours.

## Resources

- [`resources.md`](resources.md) — primary and authoritative references grouped by chapter, with `needs-research` markers on items to verify before citing in production work.
- [`labs/`](labs/) — long-form labs (currently none for this module).
- [`quizzes/`](quizzes/) — knowledge checks (currently none for this module).

## Prerequisites

See the track-level [PREREQUISITES.md](../../PREREQUISITES.md). This module assumes completion of [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) through [mod-110](../mod-110-pricing-onboarding-and-activation-design/), or equivalent working familiarity. In particular, [mod-106](../mod-106-founding-stage-brand-identity/) (brand voice and type) sits inside every copy and typography decision here; [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) (design system and tokens) is the stack the marketing and docs surfaces render from; [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/) (handoff contract) is how designs reach engineering; [mod-109](../mod-109-accessibility-and-inclusive-design/) (accessibility floor) is the WCAG 2.2 AA baseline every surface inherits; [mod-110](../mod-110-pricing-onboarding-and-activation-design/) (pricing + onboarding surfaces) is the destination most of this module's conversions flow into.

## Next module

After mod-111, proceed to [`mod-112`](../mod-112-design-program-leadership/) — design program leadership at founding stage, where the hiring and cross-functional shift the depth cap in [chapter 06](06-depth-cap-and-handoff.md) anticipates lands end-to-end, including the Founding Designer's transition from primary author to reviewer-and-system-owner once the first content, DevRel, or marketing hire arrives.
