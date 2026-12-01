# The Depth Cap and the Handoff — What the Founding Designer Owns, What Belongs to Content Design and DX Engineering

## Why this chapter

Every chapter in this module pointed at a *deeper* version of itself. The hero pattern in [chapter 02](02-landing-page-hero-and-conversion.md) is a bare-minimum version of landing-page conversion design that fills an entire specialist role at Series B. The docs IA in [chapter 03](03-docs-and-dx-surface.md) is a sketch of what a dedicated DX engineer eventually owns. The SEO baseline in [chapter 05](05-seo-and-og-baseline.md) is the floor beneath a full content-and-growth program. The stack picks in [chapter 04](04-stack-decision.md) are temporary — at some scale the team re-platforms.

The Founding Designer's job in this module is not to become a world-class content designer, a world-class DX engineer, or a world-class SEO specialist. The job is to **ship the smallest-correct version of each surface** and leave each surface in a shape that a specialist can inherit without a rewrite. This chapter is the explicit boundary.

The pattern follows the same ownership-boundary shape as [mod-110 chapter 06](../mod-110-pricing-onboarding-and-activation-design/06-ownership-boundary-with-gtm.md) with GTM: three zones of responsibility (owned, shared, deferred), a handoff moment, and a set of artefacts the Founding Designer leaves behind that a specialist can pick up.

This chapter walks four sections.

- **The three responsibility zones.** What the Founding Designer fully owns, what they share, what they defer.
- **The hiring triggers.** When the specialist hire becomes real, and who comes first.
- **The handoff artefacts.** What to leave behind that makes the inheritance cheap.
- **The founding-design-after-the-hire question.** What the Founding Designer's role in the marketing-and-DX surface looks like once a specialist arrives.

## The three responsibility zones

### Owned by the Founding Designer

The Founding Designer owns the **surface shape and the first-shipped version** of every page in this module.

- **The marketing site IA** — the seven week-one URLs from [chapter 01](01-marketing-site-surface.md), their hierarchy, their navigation, their footer.
- **The homepage design** — the hero shape, the headline and subhead, the feature band, the social-proof section, the FAQ, the CTA pair, the footer. See [chapter 02](02-landing-page-hero-and-conversion.md).
- **The docs IA and the first shipped docs pages** — the six surfaces from [chapter 03](03-docs-and-dx-surface.md), the quickstart contract, the reference template, the recipe shape, the gallery curation, the changelog shape.
- **The `/security` or `/trust` page and the three legal pages' shells** — not the legal text (counsel), but the layout and the enterprise-champion-facing framing.
- **The stack decision** — see [chapter 04](04-stack-decision.md). This is one of the load-bearing founding decisions because changing it later is expensive.
- **The SEO baseline** — URL shape, headings, OG and schema markup, sitemap, robots. See [chapter 05](05-seo-and-og-baseline.md).
- **The brand carrier for the marketing-and-docs surface** — tokens, voice, OG image template, type stack. Builds on [mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug --> and [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->.
- **The accessibility floor** — WCAG 2.2 AA from [mod-109](../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug --> applies to every surface in this module.
- **The forwardability discipline** — deep-linking, anchor IDs, OG images per page, so every URL is independently useful.

### Shared with founders / engineering / product

The Founding Designer is not alone on these; the work is a collaboration.

- **Copy on the homepage, pricing, and docs.** The founders have the sharpest take on the product's positioning; the designer sharpens the sentences, the engineer catches the technical inaccuracies, the designer ships the final. If the team has an early marketing or DevRel hire, they are a co-author here.
- **The example gallery curation.** Which examples to build, which to feature, which to retire. The Founding Designer sets the shape ([chapter 03](03-docs-and-dx-surface.md)); engineering authors the examples; the designer edits for consistency.
- **The changelog cadence.** The designer sets the shape and the voice. Engineering writes the entries. A rotation ownership between designer, founder, and a DevRel / DX engineer once that hire exists.
- **The security / trust content.** Designer shapes the page; engineering and legal provide the text; the designer edits for legibility to a non-engineer evaluator.
- **The blog**. If a blog exists at launch, someone owns the cadence — rarely the Founding Designer, usually a founder or an early hire. The designer shapes the blog's template, the post layout, the typography, and the OG template. See [chapter 03](03-docs-and-dx-surface.md) and [exercise 03](exercises/exercise-03-changelog-and-blog-system.md).

### Deferred to specialists (post-founding stage)

The following are explicitly *not* founding-stage work for this role. Flag them, resist them, and hand them off when the specialist hire arrives.

- **The full content-design program** — site-wide voice guide, blog editorial calendar, pillar-and-cluster strategies, content taxonomy, editorial ops. A dedicated content designer or technical-content-lead role.
- **The deep SEO and growth-content program** — keyword strategy, backlink outreach, programmatic content pages, conversion-rate optimization at scale. A growth engineer / SEO specialist / content-marketing lead.
- **The DX engineering surface** — SDK-to-reference auto-generation, OpenAPI spec maintenance, versioned docs, playground / interactive-API-explorer, docs search tuning, i18n pipelines, example-project CI. A dedicated DX engineer.
- **The developer relations motion** — conference talks, external podcast appearances, open-source engagement, community management (Discord, forum, GitHub discussions). DevRel role.
- **Full brand marketing programs** — co-marketing partnerships, sponsorships, event booths, swag ops. A marketing lead.
- **Multi-region localization and `hreflang` chains.** Content-design + engineering.

None of these are *bad* work; they are just not founding-stage-single-designer work. Shipping a half-formed version of any of them is worse than shipping nothing.

## The hiring triggers — who comes first and when

In the common Series-A-and-beyond expansion path for a founding design team, these are the surface-specialist hires in rough order.

### 1. The first marketing / DevRel / content hire (often ~Series A)

Could be any of: a content designer, a DevRel engineer, a marketing generalist, or a technical writer. The first hire in this zone usually lands in the shape of whichever surface has the most unserved question-volume — a docs-heavy product gets a DevRel hire; a non-developer SaaS gets a content / marketing hire.

**Trigger.** The sales inbox is pasting the same FAQ answers twice a week; the changelog is slipping; the quickstart hasn't been tested in a month; the blog is advertising that nobody is writing.

**What they take.** The ongoing content and cadence — writing recipes, writing release notes, authoring the blog, tending the quickstart, maintaining the example gallery.

**What the Founding Designer keeps.** The shape, the tokens, the IA, the design decisions. Writing partnership with the new hire.

### 2. The DX / developer experience engineer (often ~Series A–B)

A engineer embedded in the docs and SDK surface. Owns the reference-generation pipeline, SDK source, docs infrastructure, playground / interactive examples.

**Trigger.** The docs are growing past the point a hand-maintained reference is tenable. The SDK has multiple versions and the docs are drifting. Developers are asking for a playground.

**What they take.** The generator pipeline, the auto-reference, the playground, the example-project CI, versioned docs.

**What the Founding Designer keeps.** The IA, the quickstart contract, the reference template, the visual design.

### 3. The dedicated brand / marketing designer (often ~Series B)

A design hire focused purely on the marketing site, brand campaigns, and growth surfaces.

**Trigger.** The team's marketing site needs a rebuild past the stack from [chapter 04](04-stack-decision.md). There are specific campaigns (launch, product expansion, partner programs) that need dedicated design attention.

**What they take.** The ongoing marketing-site design, campaign pages, brand surfaces, OG-image art direction.

**What the Founding Designer keeps.** The design system, the broader product design, the bridge between marketing design and product design. Often shifts into a design-leadership role at this point. See [mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug -->.

### 4. The SEO / content / growth specialist (often ~Series B)

Post-PMF, when SEO, keyword strategy, and content-as-growth-channel become real investments.

**Trigger.** The team has revenue traction and the next unit of growth is organic / paid acquisition driven.

**What they take.** Everything in the "deferred" zone above.

**What the Founding Designer keeps.** The baseline that makes their work possible — the URL shape, the schema markup, the OG template, the page-speed defaults. See [chapter 05](05-seo-and-og-baseline.md).

## The handoff artefacts

A specialist inheriting any of these surfaces should find a short set of documents that make the inheritance cheap. Build these during the founding-stage work; don't wait until the hire.

### A one-page "marketing-site shape" doc

For the next designer / content lead who will own the marketing site.

- The seven week-one URLs ([chapter 01](01-marketing-site-surface.md)) and why they're the seven.
- The hero shape ([chapter 02](02-landing-page-hero-and-conversion.md)) and the reasoning behind demo / docs / video choice.
- The audience split (developer-first vs. enterprise, [chapter 02](02-landing-page-hero-and-conversion.md)) and the CTA decisions.
- The token set in use (link to the brand-token file).
- The stack ([chapter 04](04-stack-decision.md)) and the migration cost of changing it.
- Known weak spots and month-three plans.

Two to three pages. Written in prose, not a slide deck. The next hire reads it on day one.

### A one-page "docs shape" doc

For the next DX engineer / content designer.

- The six docs surfaces ([chapter 03](03-docs-and-dx-surface.md)) and the IA tree.
- The quickstart contract ([chapter 03](03-docs-and-dx-surface.md)) and the testing cadence.
- The reference template (parameter table shape, error-code format, example shape).
- The recipe template and the harvest process (where support questions get turned into pages).
- The gallery curation rules.
- The changelog shape and voice guide ([chapter 03](03-docs-and-dx-surface.md)).
- The deferred DX-engineering backlog (auto-generation, playground, versioning) with rough priority.

### A one-page "SEO and metadata baseline" doc

For the next SEO / growth hire.

- The baseline from [chapter 05](05-seo-and-og-baseline.md), applied.
- The OG template and generation pipeline.
- The structured-data types shipped and why those three.
- The sitemap generation path, the robots config.
- Search Console access and known crawl health.
- The "what we defer" list — keyword strategy, programmatic pages, backlinks — explicitly, so the new hire doesn't have to re-derive the boundary.

### The archive of design decisions

A `decisions.md` or equivalent, listing the load-bearing choices and the reasoning. Hero shape pick; stack pick; which CTAs; which audiences split; which schema types; which docs tool. Not a long document — ten to fifteen entries, two to four sentences each. Prevents the next hire from re-litigating decisions that have context the design already encoded.

Shape (per [the Lightweight Architecture Decision Record format](https://adr.github.io/) <!-- needs-research: confirm ADR URL --> is a workable template):

```markdown
## Decision: use Framer for marketing, Mintlify for docs

- Date: 2026-07-15
- Context: single Founding Designer, no dedicated frontend engineer. Launch window is three weeks.
- Decision: Framer for marketing, Mintlify for docs, shared OG template + tokens.
- Alternatives considered: Next.js + MDX end-to-end (rejected: no eng slack), v0 + hosted docs (rejected: launch window too short).
- Consequences: faster launch, but marketing migration to Next.js is a 2–4 week rebuild when we grow out of Framer.
```

### The style-guide-in-a-file

A short brand-voice-and-UI-copy guide for the site and docs. Pulls forward from [mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug -->. Example rules:

- Use second person ("you can…") in docs; third person ("Groundline helps teams…") in marketing.
- Capitalize product names and model names (`Claude`, `Groundline`), lowercase our verbs (`ship`, `replay`).
- Error-code names in UPPER_SNAKE_CASE in docs; prose around them in sentence case.
- Changelog entries open with the verb (new / improved / deprecated / removed / fixed / breaking), see [chapter 03](03-docs-and-dx-surface.md).

Three pages. Enough to keep a new writer on-voice without re-interviewing the founders.

## The founding-designer role after the first specialist hire

The Founding Designer's role in the marketing-and-DX surface does not disappear when a specialist joins. It shifts.

### Before the hire — primary author

- Writes the copy.
- Ships the pages.
- Maintains the quickstart.
- Writes the changelog.
- Edits the blog.
- Owns the whole surface.

### After the first content / DX hire — reviewer and system owner

- Reviews copy and PRs on the new hire's work.
- Maintains the token set, the brand, the design-system coherence.
- Keeps the IA stable; approves changes to the IA as the content grows.
- Partners with the hire on launch pages for product milestones.
- Takes on new surfaces (e.g. a `/customers` surface) with the hire, not alone.

### After the design-leadership shift (toward Series B) — program lead

- Hires the next designers (marketing designer, content designer).
- Sets the design-program-level conventions across marketing, product, docs.
- Covered in [mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug -->.

### The two anti-patterns of the transition

- **The Founding Designer who keeps writing the blog.** Once there's a content hire, the Founding Designer hands off the pen. Keeping it signals the new hire isn't trusted and starves the broader design work.
- **The Founding Designer who refuses to let the IA evolve.** The specialist hire will see the shape of the content and know which pages need to move. Resisting the move because "this is the shape we shipped with" is anti-growth.

The clean handoff is: the new hire inherits a legible shape, modifies it as the content demands, and the Founding Designer is a reviewer-and-steward, not a bottleneck.

## Boundary signals — recognizing when you're over the line

Common signals that the Founding Designer has drifted into work that belongs to a specialist.

- **You are spending more than a quarter of your week on marketing-site or docs maintenance.** Signal to push for the hire.
- **You are being asked to do keyword research.** Signal that the business thinks you own SEO strategy; you don't.
- **You are being asked to build the playground / interactive API explorer.** Signal that the business thinks you own DX engineering; you don't.
- **You are being asked to run a content calendar for the blog.** Signal that the business thinks you own content operations; you don't (yet).
- **You are being asked to localize the site into Japanese.** Signal that the business thinks you own the content ops that go with localization; you don't.

The healthy response to each: *the baseline exists; the deeper work needs a specialist hire; here's the brief for who to hire.* Not: *I'll do it, it'll be fine.*

## Summary

- **The Founding Designer owns the surface shape and first-shipped version** of every page in this module — IA, hero, docs quickstart and templates, SEO baseline, brand tokens, accessibility floor.
- **Copy, example curation, changelog cadence, and trust-page content are shared** with founders, engineering, and (once hired) early DevRel / marketing / content hires.
- **Deeper content design, DX engineering, SEO strategy, and DevRel programs are deferred** to post-founding specialist hires.
- **The hiring triggers come in rough order**: content / DevRel hire first, DX engineer next, dedicated marketing designer, then SEO / content specialist.
- **Four handoff artefacts** — marketing-site shape doc, docs shape doc, SEO baseline doc, and a decisions archive — make the inheritance cheap and should be built *during* the founding-stage work, not retrofitted.
- **A short style-guide-in-a-file** keeps new writers on-voice without re-interviewing the founders.
- **After the first specialist hire, the Founding Designer shifts from primary author to reviewer and system owner**, and (toward Series B) into program leadership per [mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug -->.
- **Boundary signals matter** — spending more than a quarter of the week here, being asked for keyword strategy, being asked for a playground — are all cues to push for the hire rather than quietly absorb the work.

With this, the module closes. The marketing-site, content, and DX surfaces exist at the founding-stage shape they need to; the next module ([mod-112](../mod-112-design-program-leadership/) <!-- needs-research: confirm mod-112 slug -->) picks up design-program leadership and the hiring and cross-functional shift that this module's depth-cap anticipates.
