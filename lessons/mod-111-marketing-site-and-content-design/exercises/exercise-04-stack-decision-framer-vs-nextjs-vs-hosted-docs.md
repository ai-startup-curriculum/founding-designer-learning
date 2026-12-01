# exercise-04: Stack Decision — Framer vs. Next.js vs. Hosted Docs

**Estimated effort:** 2 hours

## Objective

Produce a founding-stage marketing-and-docs **stack decision memo** for a specific team shape, grounded in [chapter 04](../04-stack-decision.md). Pick a marketing-site stack and a docs stack (two separate stacks is the default), defend each against the seven-question decision framework, and spike a working proof-of-concept in the chosen marketing stack that renders the hero from [exercise 01](exercise-01-landing-page-hero-and-conversion-pattern.md).

This exercise is intentionally weighted toward *thinking* and *writing*, with a small hands-on build at the end. The memo is the main deliverable; the spike is the sanity check that the decision survives contact with the tool.

## Prerequisites

- Read [chapter 04 — The Stack Decision](../04-stack-decision.md) in full.
- Have completed (or at minimum sketched) [exercise 01](exercise-01-landing-page-hero-and-conversion-pattern.md) — a hero design to reproduce in the spike.
- Accounts (free tiers are enough) on at least two of: [Framer](https://www.framer.com/) <!-- needs-research: confirm URL -->, [v0](https://v0.dev/) <!-- needs-research: confirm URL -->, [Vercel](https://vercel.com/) <!-- needs-research: confirm URL -->, [Mintlify](https://mintlify.com/) <!-- needs-research: confirm URL -->.
- Local dev environment with Node 18+ and `pnpm` or `npm` for the Next.js / v0 path.

## Problem statement

The founder has asked for a marketing-and-docs ship-plan. The team shape is spelled out below; you must honour it when picking stacks. The deliverable is a decision memo that a co-founder could read in ten minutes and sign off on, plus a working link to the hero rendered in the chosen marketing stack.

**Team shape (default — adapt if you have a real situation).**

- One Founding Designer (you), ~60% of weekly cycles available for site work in launch sprint.
- One backend engineer, ~10% available for site help.
- No dedicated frontend engineer. No marketing hire. No DevRel hire.
- Product is a developer-facing AI SDK with a Python and TypeScript client, OpenAPI spec, one working endpoint.
- Launch deadline: 3 weeks from today.
- Budget: < $200 / month for stack tooling.
- Content editors going forward: founder (occasional copy edits) + designer (page-level changes) + engineers (reference content via PRs).

Pick two stacks (one marketing, one docs) that fit this shape. If you have a real team, use that instead and name the differences at the top of the memo.

## Requirements

### Part 1 — the seven-question analysis (~30 min)

For each of the seven questions from [chapter 04](../04-stack-decision.md), answer in one or two sentences for *this team shape*:

1. Who is the primary builder of the marketing site?
2. What is the hero shape? (from [chapter 02](../02-landing-page-hero-and-conversion.md))
3. What is the product's own stack?
4. Does the docs need API-reference generation?
5. Who edits the content ongoing?
6. Is there an engineering budget to maintain the stack?
7. What is the launch deadline?

At the end of the section, narrow to **two candidate marketing stacks** and **two candidate docs stacks**.

### Part 2 — the decision matrix (~20 min)

A compact matrix (table or grid) comparing the two marketing candidates and the two docs candidates across:

- Time-to-first-page (your estimate in hours or days for this team).
- Ongoing maintenance cost per week.
- Content-editor friction (designer / engineer / non-technical founder).
- Design-system continuity with the product (same tokens? separate?).
- SEO / metadata control (per [chapter 05](../05-seo-and-og-baseline.md)).
- Migration cost away from this stack later.
- Price at founding-stage scale.

Per [chapter 04](../04-stack-decision.md)'s migration table, call out any candidate whose migration cost is a hard-constraint for your team.

### Part 3 — the stack call and rationale (~15 min)

A 300–500 word decision section that:

- Names the two chosen stacks explicitly ("Marketing: Framer. Docs: Mintlify.").
- Walks the 3–5 decisive factors from the matrix.
- Names what you're accepting as a trade-off and what your migration plan is if that trade-off breaks (e.g., *"If Framer's demo-embed constraints push us past code-override for the hero visual, we migrate to Next.js in ~3 weeks before Series A fundraising.").
- Covers the shared-tokens / shared-nav / same-origin discipline from [chapter 04](../04-stack-decision.md) — how will the two stacks remain coherent.

### Part 4 — spike the marketing stack with the hero (~45 min)

A hands-on build. In the chosen marketing stack, produce a deployed working page at a public URL that renders the hero from [exercise 01](exercise-01-landing-page-hero-and-conversion-pattern.md).

- Minimum fidelity: headline, subhead, hero visual (static image is acceptable for demo-first; a real code snippet with syntax highlighting if docs-first; a video placeholder with the real file if video-first), primary CTA, secondary CTA, top nav, footer with four or fewer columns.
- Theme: at least the primary theme (light or dark per your brand). Both themes is a stretch goal.
- Deployed on a public URL (`.framer.website`, `.vercel.app`, `.pages.dev`, or the hosted-docs preview URL). Share the link in the deliverable.
- A screenshot at desktop (1440 px) and mobile (375 px) widths.

### Part 5 — the handoff note (~10 min)

A short (~200 word) note at the end of the memo for the next-hire handoff per [chapter 06](../06-depth-cap-and-handoff.md):

- The stack call and the migration-cost expectations.
- Where the tokens live (Framer design tokens / `tokens.css` file / `@brand/tokens` package).
- Any content-editor access that will need to be provisioned on hire (CMS seats, Framer edit access, Mintlify member seats).
- A note on what pushes the team off this stack (surfaces not supported, tool pricing changes, lock-in concerns).

## Starter guidance

- **The team shape is the pivot.** Resist picking Next.js with MDX because it is the most "serious" stack if the team can't maintain it. Resist Framer because it is the fastest if the hero needs a demo-embed. Each question has a right answer *for your team*; most of the work of the memo is making that argument.
- **Price compares badly between stacks because of seat counts.** Framer's team plan at 3 seats is often cheaper than Vercel + Mintlify at 3 seats combined. Add the numbers honestly.
- **The migration-cost column is often the deciding factor.** A Framer → Next.js migration is 2–4 weeks; if the team is probably migrating in six months, start on v0 / Next.js. Say so.
- **The spike reveals decision drift.** The stack that looked right on paper may fight the hero's shape in practice. Write up any surprises from the spike; they're often the strongest part of the memo.
- **Shared tokens are real work, not a note.** When you pick two stacks, actually sketch the shared-token plan — a CSS variables file copied between the two? A small NPM package? An exported Figma library? Pick one and name it.
- **Same-origin is the detail most teams forget.** `docs.product.com` is simpler to set up but worse for cookies, analytics, and SEO. Use `product.com/docs` via a reverse proxy where possible; call out the setup work in the memo.

## Acceptance criteria

The exercise is complete when:

- The decision memo (800–1,500 words total across sections) covers: seven-question analysis, candidate shortlist, decision matrix, stack call, migration-cost acceptance, two-stack-coherence plan, handoff note.
- Two stacks are named explicitly (marketing + docs), with the specific vendor / framework / version chosen.
- The decision matrix compares two candidates per surface across the seven columns.
- A spike exists at a public URL rendering the hero from exercise 01 in the chosen marketing stack, with desktop and mobile screenshots in the deliverable.
- The spike reveals at least one surprise or confirmation of the decision, noted in the memo.
- The handoff note covers the stack call, token-coherence plan, tooling access to provision on hire, and the migration-off signal.
- A co-founder could sign off on the memo in under ten minutes with the key decision visible in the first 150 words.

## Stretch goals

- **Build the hero in a second stack as well** (whichever runner-up you shortlisted) and A/B the builds. The side-by-side almost always surfaces the strongest evidence for one stack.
- **Set up the shared-tokens package** — a real `tokens.css` or `@<brand>/tokens` NPM module that both stacks import. Deploy it; confirm it round-trips.
- **Set up the same-origin reverse proxy** — `product.com/docs/*` → Mintlify, `product.com/*` → Framer (or whichever two). Vercel rewrites or Cloudflare Workers; confirm cookies survive.
- **Set up the OG image generator** (per [chapter 05](../05-seo-and-og-baseline.md)) — `@vercel/og` in the Next.js path or hand-designed in Framer. Deploy; verify OG renders in the Facebook Debugger and Slack preview.
- **Write a migration-off runbook** — a 500-word document that, if the team needs to migrate from the chosen marketing stack in six months, lists the content to port, the URLs to redirect, the components to rebuild, and the estimated effort. Pulls forward to the handoff work in [chapter 06](../06-depth-cap-and-handoff.md).
- **Price-model-the first 12 months** — a simple spreadsheet comparing the chosen stacks' pricing at 1 seat, 3 seats, 5 seats, with traffic at 1k, 10k, 100k monthly visits. Catches pricing surprises at Series A scale.
