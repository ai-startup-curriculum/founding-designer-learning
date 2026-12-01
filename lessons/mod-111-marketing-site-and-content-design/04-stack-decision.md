# The Stack Decision — Framer vs. v0 vs. Next.js-with-MDX vs. Hosted Docs

## Why this chapter

The marketing site is a stack decision, and the stack decision is a *velocity* decision. A founding-stage team has one designer, maybe one engineer who can help part-time with the site, and a product to ship in the other eighty percent of the week. The question is not "what is the best marketing-site stack"; it is "what stack puts the most shipping into the fewest hours at the least long-term tax". Picking the wrong one costs the team weeks of yak-shaving and still ends with a site that is worse than the simpler alternative.

Four archetypal stacks show up at founding stage, and each is the right answer under different constraints:

- **Framer** (or Webflow, Wix Studio, Readymag) — visual, design-tool-shaped, hosted.
- **v0** (or Lovable, Bolt, Replit Agent) — LLM-first codegen into a React app, usually hosted on Vercel.
- **Next.js with MDX** — a custom codebase, fully owned, usually hosted on Vercel or Cloudflare.
- **A hosted docs tool** (Mintlify, Fern, ReadMe, Docusaurus-on-Vercel, GitBook) — purpose-built for `/docs` specifically.

Most founding-stage AI startups end up with **two stacks, not one**: one for the marketing site, another for the docs. Picking which combination is the real decision.

This chapter walks four sections.

- **Four stacks, honestly compared.** What each is, what each costs, when each is the right call.
- **The split-stack pattern.** Why marketing-vs-docs is almost always separate stacks, and how to keep them coherent.
- **The founding-call decision framework.** A seven-question decision tree and the common outcomes.
- **Migration — the cost of changing later.** When you can walk away cheap, when you cannot.

Reference points: [Framer](https://www.framer.com/) <!-- needs-research: confirm Framer URL -->, [Webflow](https://webflow.com/) <!-- needs-research: confirm URL -->, [v0](https://v0.dev/) <!-- needs-research: confirm URL -->, [Lovable](https://lovable.dev/) <!-- needs-research: confirm URL -->, [Next.js](https://nextjs.org/) <!-- needs-research: confirm URL -->, [MDX](https://mdxjs.com/) <!-- needs-research: confirm URL -->, [Contentlayer](https://www.contentlayer.dev/) <!-- needs-research: confirm Contentlayer URL and whether it is actively maintained -->, [Mintlify](https://mintlify.com/) <!-- needs-research: confirm URL -->, [Fern](https://buildwithfern.com/) <!-- needs-research: confirm URL -->, [ReadMe](https://readme.com/) <!-- needs-research: confirm URL -->, [Docusaurus](https://docusaurus.io/) <!-- needs-research: confirm URL -->, [GitBook](https://www.gitbook.com/) <!-- needs-research: confirm URL -->, [Astro](https://astro.build/) <!-- needs-research: confirm URL and whether to mention as an alternative to Next.js at this stage -->.

## Four stacks, honestly compared

### Framer (and the visual-tool family)

**Shape.** A browser-based design canvas that publishes a hosted website. Visual-first; no code required for 80% of the surface; code-override possible for interactive components. Templates and a component library ship with the tool.

**Strengths.**

- **Design-tool-native workflow.** A designer can ship the whole site without an engineer. The authoring model is close enough to Figma that the design-to-shipped-site tax is low.
- **Fastest on the clock for the homepage.** A one-day-build of the hero + feature band + FAQ + footer is realistic.
- **CMS and SEO primitives included.** `title`, `description`, `og:image`, sitemap, canonical tags — all configurable without touching code. Covered in [chapter 05](05-seo-and-og-baseline.md).
- **Deployment is one button.** No pipeline, no preview branches, no deploy failures at 2 AM.
- **A/B testing and analytics built in** (Framer has native variants; Webflow integrates via one of several analytics overlays).

**Weaknesses.**

- **Not the right tool for `/docs`.** Rendering 40+ pages of reference and recipe content from Markdown is not what Framer is for. Pair with a hosted docs tool.
- **Interactive demos are hard.** A demo-first hero ([chapter 02](02-landing-page-hero-and-conversion.md)) with a live product demo pushes against the tool's model. Workable via code-component or embed, but friction-heavy.
- **Vendor lock-in.** The site cannot be easily exported to a code-owned stack. Migrating is a rebuild, not a port.
- **Developer-looking content can feel off.** Code snippets, syntax highlighting, and docs-style IA are second-class citizens.
- **Pricing scales with traffic and seats.** Not expensive at founding-stage but is a line item.

**Pick Framer when.** The team has strong design taste and weak-or-reserved web engineering. The marketing site is mostly non-developer-shaped content. Docs live elsewhere.

### v0 (and the LLM-codegen family)

**Shape.** An LLM-driven codegen tool that produces a React / Next.js codebase from prompts and reference designs. You end with a real codebase you can run locally and deploy to Vercel. The initial build is prompt-driven; iteration is a mix of continued prompting and hand-editing.

**Strengths.**

- **Blazing fast initial build.** A rough homepage in thirty minutes is plausible. Good for the "put something up in a day" launch window.
- **You own the code afterwards.** No vendor lock-in once the codebase is generated — it is just Next.js + Tailwind.
- **Low learning curve for designers comfortable with LLM tools.** The model does the React boilerplate the designer would otherwise have to ask an engineer for.
- **Pairs well with [shadcn/ui](https://ui.shadcn.com/) <!-- needs-research: confirm shadcn/ui URL --> and [Tailwind](https://tailwindcss.com/) <!-- needs-research: confirm Tailwind URL -->** which the generated code tends to use natively.

**Weaknesses.**

- **The initial generated code is rough.** Accessibility, semantic HTML, token discipline, and state handling are inconsistent. A polished site almost always requires a careful hand-refactor pass.
- **Harder for non-engineer designers to maintain alone.** Once the LLM has handed off the codebase, iterating via prompts gets harder and you are back to writing React.
- **SEO and metadata primitives are available but manual.** You write the `<head>` and the OG tags yourself; the tool does not have a Framer-style GUI for this.
- **Design-system consistency is fragile.** Prompts generate one-off patterns; keeping the site on a single set of tokens requires explicit discipline.
- **Docs is not what the tool is for.** As with Framer, pair with a hosted docs tool.

**Pick v0 when.** The team has at least one person who is comfortable in a Next.js codebase. The product itself is React-flavoured and the marketing-site code can share tokens with the product. The team wants ownership of the code without paying the full custom-build cost.

### Next.js with MDX (the fully-owned custom stack)

**Shape.** A Next.js (or Astro) codebase in the team's own repository, with MDX for content pages, Tailwind or CSS-in-JS for styling, and Vercel (or Cloudflare Pages) for hosting. Marketing pages and docs often live in the same repo or in adjacent repos.

**Strengths.**

- **Full ownership and extensibility.** Every component, every page, every token is in the team's code. Design-system continuity with the product is trivial — the same `Button` component can be used on marketing and in app.
- **Interactive demos are first-class.** Embedding a live demo of the product in the hero is the same shape as any other React component.
- **MDX is excellent for docs and blog.** Markdown with embedded React components. Code blocks, interactive callouts, embedded diagrams, inline interactive examples. See [chapter 03](03-docs-and-dx-surface.md) and [exercise 03](exercises/exercise-03-changelog-and-blog-system.md).
- **SEO is as deep as you want it to be.** See [chapter 05](05-seo-and-og-baseline.md).
- **No vendor lock-in, no per-seat pricing.** Hosting on Vercel's hobby/pro tiers or Cloudflare Pages is cheap.
- **Pairs natively with every analytics and feature-flag tool.** No "integration" step — just drop in the SDK.

**Weaknesses.**

- **Builder tax.** Every page is engineering work. The homepage build is days, not hours. Every content update is a PR.
- **Design iteration is slower.** Changing a hero's layout means editing JSX, not dragging a canvas.
- **Non-engineer content editors need a CMS layer.** Marketing / founders cannot update copy without opening a PR unless you ship a headless CMS (Sanity, Contentful, Hygraph), which is another dependency.
- **Deployment and preview discipline matters.** You own the pipeline. Vercel makes it easy but it is one more thing to maintain.
- **Over-engineering risk.** A custom stack invites custom components, a design system, a token pipeline — all of which are good eventually and all of which the founding-stage team does not need on day one.

**Pick Next.js with MDX when.** The product is React-shaped, there is engineering capacity willing to own the stack, and the team wants a single codebase to carry marketing, docs, blog, and changelog with full design-system control.

**Alternative: Astro.** Similar strengths, lighter weight, better out-of-the-box for content-heavy sites with little interactivity. Reasonable pick for a marketing-site-only stack (defer the docs to a hosted tool). Mentioned here as the common runner-up to Next.js.

### Hosted docs tool (Mintlify, Fern, ReadMe, Docusaurus, GitBook)

**Shape.** A purpose-built docs product. Author in Markdown or MDX in the team's Git repo; the tool renders the site, hosts it on a subdomain (or custom domain), and provides the docs-specific primitives — API reference generation from OpenAPI, versioning, search, feedback, language tabs, syntax highlighting.

**Strengths.**

- **Docs-shaped out of the box.** Navigation tree, sidebar collapsing, language-tabbed code blocks, syntax highlighting, search, versioning — all free.
- **API-reference generators** are built in for most of these tools. Feed in the OpenAPI spec; get a generated reference. See [chapter 03](03-docs-and-dx-surface.md).
- **Author in Git.** The team's content stays in version control. Review through PRs.
- **Cheap at founding-stage.** Most have generous free or startup tiers.
- **Search, analytics, and feedback widgets built in.** Not perfect, but enough.

**Weaknesses.**

- **Design customization is capped.** You get the tool's design language with a theme layer. Deep brand alignment is possible but expensive.
- **Not a marketing site.** These tools are built for docs; using one for the whole site is awkward.
- **Vendor lock-in for the rendering layer.** Content is in Git (portable); rendering, URL structure, and theme are not.
- **Pricing often scales with team seats** once past the free tier. Keep an eye on the plan when the team grows.

**Pick a hosted docs tool when.** The team wants a polished docs site without owning the rendering stack. There is an OpenAPI spec (or will be one) that a generator can consume. The marketing site lives on a separate stack.

**The tool landscape at authoring time (verify).**

- [Mintlify](https://mintlify.com/) <!-- needs-research: confirm URL -->: strong default design, OpenAPI auto-generation, popular with AI startups.
- [Fern](https://buildwithfern.com/) <!-- needs-research: confirm URL -->: SDK-generation + docs-generation from a single spec.
- [ReadMe](https://readme.com/) <!-- needs-research: confirm URL -->: enterprise-flavoured docs product, rich interactivity.
- [Docusaurus](https://docusaurus.io/) <!-- needs-research: confirm URL -->: Meta-maintained open source; self-host or deploy to Vercel. Closer to a framework than a hosted product but included here because many founding-stage teams reach for it.
- [GitBook](https://www.gitbook.com/) <!-- needs-research: confirm URL -->: WYSIWYG author, strong for non-engineer-authored docs.
- [Nextra](https://nextra.site/) <!-- needs-research: confirm Nextra URL -->: Next.js-based docs framework; a lighter alternative to the full custom MDX build.

## The split-stack pattern

At founding stage the default move is **two stacks, not one**: one tool for the marketing site, another for the docs, each chosen for the shape of its surface.

The split is because the two surfaces have opposing requirements.

- **The marketing site** is design-heavy, low-page-count, needs a hero that looks like the brand, changes copy often, has to carry OG images and SEO metadata. It is a job for a design-tool-shaped stack (Framer, v0, Next.js-with-MDX if the team wants ownership).
- **The docs site** is content-heavy, high-page-count, needs language-tabbed code blocks and API-reference generation and search, changes code examples often against the SDK, has to support `/docs/<tree>/<of>/<pages>`. It is a job for a docs-tool-shaped stack (hosted docs product or Next.js with MDX if the team already owns the custom stack).

The common combinations at founding stage.

| Marketing site | Docs | When it fits |
|---|---|---|
| Framer | Mintlify / Fern | Design-first team, no engineering slack. Fastest to launch. |
| v0 → Next.js | Mintlify / Fern | Engineering slack is partial; owns the marketing code but defers docs rendering. |
| Next.js + MDX | Same Next.js repo | Engineering-heavy team, wants one codebase for everything. Highest ownership. |
| Framer | Next.js + MDX (`/docs`) | The team already has a docs-engine for the product and doesn't want a hosted tool. |

**Pick the two stacks explicitly, not accidentally.** The failure mode is: the team ships the marketing site in Framer, then three months later the docs grow and everyone defaults to "we'll build docs in Framer too" and ends with a janky docs surface that nobody maintains.

### Keeping the two stacks coherent

The two-stack pattern needs a small discipline layer so the site does not read as two sites.

- **Shared brand tokens.** The marketing stack and the docs stack both ship the same color palette, type scale, and spacing scale from [mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug --> and [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->. In practice this is a `tokens.css` or `tokens.json` file copied between both projects, or a small `@brand/tokens` NPM package the team maintains.
- **Shared nav and footer.** The top nav on `/docs` matches the top nav on `/`. Same links, same style, same auth state (if any). Docs-tool themes usually have a slot for custom nav — use it.
- **Consistent URLs.** `product.com/docs/...` and `product.com/pricing`, not `docs.product.com` and `pricing.product.com`. Cookie-handling, analytics, and SEO all prefer the same origin. Modern hosted-docs tools support subpath routing via a reverse proxy (`/docs/*` → docs tool; everything else → marketing site); [Vercel's docs rewrites](https://vercel.com/docs/edge-network/rewrites) <!-- needs-research: confirm Vercel rewrites URL --> are the common tool.
- **Shared OG image template.** [Chapter 05](05-seo-and-og-baseline.md) covers the OG template; apply the same template to both stacks. Different OG images per surface is fine; different styles is not.

## The founding-call decision framework

Seven questions, in order. Each answer narrows the candidate stack.

### 1. Who is the primary builder of the marketing site?

- **Designer, no code.** Framer leads.
- **Designer + LLM tools.** v0 leads.
- **Designer + engineer.** Next.js with MDX, or v0 → Next.js.
- **Engineer-only (designer is reviewer).** Next.js with MDX.

### 2. What is the hero shape?

(From [chapter 02](02-landing-page-hero-and-conversion.md).)

- **Demo-first with a live product embed.** Next.js with MDX is the easiest; v0 works; Framer requires a code-embed component and is friction-heavy.
- **Docs-first with a code snippet.** Any stack handles this.
- **Video-first.** Any stack handles this.

### 3. What is the product's own stack?

- **React / Next.js.** Lean toward Next.js with MDX for the marketing site and a hosted docs tool — then any shared components (buttons, hero, nav) can be published as a small internal package and used on both the marketing site and the product.
- **Non-React.** Any marketing stack; don't force a React dependency on a Go-or-Rails backend team.

### 4. Does the docs need API-reference generation?

- **Yes, from OpenAPI.** A hosted docs tool is the fastest route. Mintlify, Fern, and ReadMe all have generators.
- **No, hand-authored only.** Next.js with MDX or Docusaurus works and gives more design control.

### 5. Who edits the content ongoing?

- **Engineers (via PRs).** Any stack; the Git-based tools (Next.js, hosted docs, Docusaurus) are a native fit.
- **Non-engineers (marketing, founders, DevRel).** Framer or a WYSIWYG hosted docs tool (GitBook) is easier; Next.js with MDX requires either PR training or a headless CMS.

### 6. Is there an engineering budget to maintain the stack?

- **Essentially zero.** Framer + a hosted docs tool.
- **Some, part-time.** v0 → Next.js + hosted docs.
- **Yes, dedicated.** Next.js with MDX end-to-end.

### 7. What is the launch deadline?

- **This week.** Framer or v0 + hosted docs.
- **This month.** Any stack is in play; Next.js with MDX is viable if an engineer is dedicated.
- **Not yet set.** Optimize for ownership; Next.js with MDX leads.

### Common founding-stage outcomes

Walking the tree from the common founding-stage shape — one designer, one part-time engineer, small AI-SDK product:

- **Launch in a week:** Framer for marketing + Mintlify for docs. The team ships. The marketing site is on vendor-rendering but the docs content is in Git. Migrate marketing to Next.js when the team has engineering slack and the brand needs deeper customization.
- **Launch in two to four weeks with engineering slack:** v0 to generate a Next.js codebase for marketing, then hand-polish + Mintlify (or Nextra) for docs. The team owns the marketing code but still defers docs rendering.
- **Launch in a month with a dedicated eng-plus-design pair:** Next.js with MDX end-to-end, single repo. Highest long-term ownership; highest short-term build cost.

None of these are wrong. The failure mode is picking Next.js with MDX end-to-end without the engineering slack to maintain it, or picking Framer end-to-end then trying to ship a forty-page docs tree inside it.

## Migration — the cost of changing later

A founding-stage stack choice is not permanent. Knowing how expensive each migration is helps pick with clear eyes.

| From → To | Approximate cost | Notes |
|---|---|---|
| Framer → Next.js | ~2–4 weeks of eng-design pair | Full rebuild. Copy content, redesign in code, redirect every URL. |
| Framer → v0 | ~1–2 weeks | Similar to above but the LLM carries the component rebuild. |
| v0 → Next.js | Zero | v0 output *is* Next.js; just keep working in it. |
| Next.js + MDX → Next.js + MDX + CMS | ~1 week | Bolt on Sanity / Contentful; migrate content pages. |
| Hosted docs → Next.js + MDX | ~2–3 weeks | Content is Markdown and portable; rendering, nav, search, and generated reference are rebuilds. |
| Next.js + MDX → hosted docs | ~1 week | Content ports; theme and custom components are lost. |
| Framer → hosted docs | ~1 week | Rare and usually deliberate (realizing docs don't belong in Framer). |

The two migrations that are cheapest-to-expect are **v0 → Next.js** (zero — it is the same stack) and **hosted docs → Next.js + MDX later** (bearable — content is portable). These are the two stacks to reach for when the team wants to stay flexible.

The migration that is most expensive is **Framer → Next.js**, because it is a full rebuild. Pick Framer with eyes-open about this; if the team is confident the site will outgrow Framer in six months, start in a code-owned stack.

## Summary

- **Four stacks dominate at founding stage** — Framer (visual), v0 (LLM-codegen into Next.js), Next.js with MDX (custom), and hosted docs tools (Mintlify / Fern / ReadMe / Docusaurus / GitBook).
- **The default founding-stage pattern is two stacks**, one for marketing and one for docs, chosen for the shape of each surface.
- **Pick the stack from the team shape, not the shape the team wishes it had** — designer-only lands on Framer, designer-plus-engineer lands on v0 or Next.js.
- **Keep the two stacks coherent** with shared tokens, shared nav and footer, consistent URLs on the same origin, and a shared OG template.
- **The seven-question decision framework** — primary builder, hero shape, product stack, API-reference needs, content editors, engineering budget, launch deadline — narrows the pick in a few minutes.
- **Migration costs are asymmetric.** v0 → Next.js is free; Framer → Next.js is a full rebuild. Pick with migration cost in mind if the stack is likely to be temporary.
- **No stack is wrong**; the failure mode is picking a stack the team cannot maintain or picking two stacks that cannot be kept coherent.

[Chapter 05](05-seo-and-og-baseline.md) picks up the SEO, OpenGraph, and schema-markup baseline that every one of these stacks has to carry.
