# exercise-02: Docs And Quickstart IA

**Estimated effort:** 3 hours

## Objective

Design the founding-stage `/docs` surface for an AI-SDK-flavoured product end-to-end — the IA tree, the quickstart contract page, one API-reference page, one recipe, and the example-gallery index — grounded in [chapter 03](../03-docs-and-dx-surface.md). Produce a Figma file (or equivalent) with the quickstart in two code-tab languages, and a one-page quickstart-contract spec a DX engineer could inherit.

The exercise focuses on *shape*, not full content coverage. You will not write forty reference pages; you will write the *template* a specialist can replicate against ([chapter 06](../06-depth-cap-and-handoff.md)).

## Prerequisites

- Read [chapter 03 — The Documentation and DX Surface](../03-docs-and-dx-surface.md).
- Pick one of: (a) your actual founding-stage product with a working SDK, (b) a chosen reference AI product (e.g. a vector DB, an inference API, an eval harness), or (c) the fictional product **Groundline** from [exercise 01](exercise-01-landing-page-hero-and-conversion-pattern.md) — an agent-evaluation harness with Python and TypeScript SDKs, one endpoint that scores an agent run, one that replays a run, one that returns a trace.
- Access to reference docs sites: [Stripe docs](https://docs.stripe.com/) <!-- needs-research: confirm URL -->, [Linear API docs](https://linear.app/developers) <!-- needs-research: confirm URL -->, [Anthropic docs](https://docs.anthropic.com/) <!-- needs-research: confirm URL -->, [Vercel docs](https://vercel.com/docs) <!-- needs-research: confirm URL -->, [Resend docs](https://resend.com/docs/introduction) <!-- needs-research: confirm Resend docs URL -->, [the OpenAI Cookbook](https://cookbook.openai.com/) <!-- needs-research: confirm URL -->.
- Familiarity with the [Diátaxis documentation framework](https://diataxis.fr/) <!-- needs-research: confirm Diátaxis URL -->.

## Problem statement

The product ships in two weeks. The team has a working SDK in two languages and three API endpoints. Support questions are currently answered in a shared Slack channel; the founder keeps writing the same quickstart code block from scratch. The sales inbox is receiving a steady "do you have a quickstart" email.

The specific question: **does the shipped `/docs` surface answer the three docs-reader modes (learning, doing, looking up) and does the quickstart honour the five-minute contract from chapter 03?**

## Requirements

### Part 1 — design the docs IA tree (~30 min)

Write the full `/docs/<path>` tree the site will ship in week one, marked up as a bulleted hierarchy with one-sentence descriptions per page.

- Minimum surface coverage: quickstart, 2–3 concepts pages, 4–6 recipes, 3–4 reference pages (one per endpoint), example-gallery index, changelog placeholder.
- Explicitly mark any pages that will link out to auto-generated SDK reference vs. be hand-authored.
- Each page title should scan — verb-forward for recipes, noun-forward for reference and concepts.
- Note next to each page: *week one* or *month three*. Resist shipping every page on day one; argue the cut per [chapter 03](../03-docs-and-dx-surface.md).

### Part 2 — design the quickstart page end to end (~45 min)

Design `/docs/quickstart` at desktop (1440 px) and mobile (375 px) widths, in both light and dark themes. Deliverable is a fully-rendered page with real code.

- Opens with a one-line promise ("Get a working completion in under five minutes.").
- Four or five numbered steps, each with a prose line and a code block.
- Code blocks are **tabbable between Python and TypeScript**, both working, both tested mentally against a real SDK shape (you can invent the SDK shape if your product doesn't have one — be consistent).
- Each code block has a copy-button affordance and syntax highlighting.
- The final step is a success-criterion statement (*"You should see a one-paragraph summary printed to your terminal."*) with a plausible example output.
- One next-step CTA at the bottom, linking to the first recipe (e.g. `/docs/recipes/streaming`).
- Side navigation (left rail): the IA tree from Part 1, with the current page highlighted.
- Table-of-contents (right rail, if used): the four or five step headings deep-linkable.
- Top navigation (shared with marketing site per chapter 01): logo, main nav, search field, "sign in" or "dashboard" based on auth state.

### Part 3 — design one API reference page (~30 min)

Design `/docs/api/<one-endpoint>` for a single endpoint of your product.

- Endpoint header: name + HTTP method + URL + one-sentence description.
- **Parameters table** with columns: name, type, required/optional, default (if any), description.
  - At minimum 6 parameters, mixing required and optional, including at least one enum (list the enum values inline), one nested object (one example of nesting is enough), and one with a default.
- **Request example** in at least three languages (`curl`, Python, TypeScript). Tabbable.
- **Response example** as real-shape JSON (no `{...}` or `{"success": true}` placeholders).
- **Error-code table** with at minimum four codes, each with: code, name, failure condition, recommended handling.
- A side-bar "rate limits" callout linking to the rate-limits concept page.

### Part 4 — design one recipe page (~20 min)

Design `/docs/recipes/<one-task>` for one concrete task relevant to your product (streaming, retries, multi-turn, tool use, file upload, webhooks).

- One-line opening statement — the outcome, not the mechanism.
- Two or three numbered sections, each with prose and one or two complete code blocks.
- At least one "note" callout flagging a caveat (SDK version, model variant, region).
- One link to the related API reference page and one link to the next recipe.
- Same navigation chrome as the quickstart.

### Part 5 — design the example-gallery index (~15 min)

Design `/docs/examples` (or `/examples` as a separate route, per chapter 03).

- A grid of 3–6 example projects. Each card: screenshot or recording thumbnail, title, two-line description, stack (framework + language chips), "Try it" / "Clone on GitHub" buttons, "Start here" badge on exactly one card.
- A short intro above the grid explaining what the gallery is for and how to pick an example.
- No empty-state placeholder examples; cards only exist for real-or-planned examples.

### Part 6 — write the quickstart-contract spec (~15 min)

A one-page spec, 200–400 words, that a DX engineer could inherit. Structure:

- The five-minute budget and what it means for each step.
- The code-is-copy-pasteable contract (tested on a fresh account, fresh machine, fresh shell).
- The single-success-criterion contract.
- The cadence of quickstart re-testing (every two weeks, more often during SDK churn) and who runs it.
- Known weak spots and the next version's plan.
- A short test script: *clone a fresh test account, follow the published steps verbatim, record the output, flag any drift from the stated success state*.

## Starter guidance

- **Design the IA tree first, on paper.** Argue each page's inclusion against the three reader modes before committing to any layout.
- **Pull three reference docs sites open side by side.** Notice the nav patterns: left rail, right rail, breadcrumb, language tabs. Pick a shape you can defend and apply it consistently.
- **The quickstart code must be plausible.** Even if the SDK doesn't exist yet, the code should look like code a developer could reasonably write with a real version of the product. Invented SDK methods should sound like real SDK methods (`client.complete(prompt=...)`, not `client.doTheThing()`).
- **Test the parameter table in mobile.** This is the single most-common docs-mobile failure. Horizontal scroll with a frozen first column is the usual answer.
- **Verify code-block contrast in dark mode.** Syntax-highlighting themes often ship with near-contrast-failing palettes. Walk the colors through a WCAG 2.2 AA checker ([mod-109](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->).
- **Pick one next-step from the quickstart's bottom.** Not three. The reader is being handed off, not shown a menu.
- **The "Start here" badge is non-negotiable in the gallery.** Readers need an entry point; a flat grid without an anchor costs the first-minute click.

## Acceptance criteria

The exercise is complete when:

- A Figma file (or equivalent) contains: the IA tree (as a hierarchy artifact), the quickstart page in both themes and both widths, one full API reference page, one full recipe page, the example-gallery index.
- IA tree has 12–20 pages, each annotated *week one* or *month three*, with the week-one set sized for a reasonable first-sprint build.
- Quickstart has four or five numbered steps, two language tabs with real-shape code in both, a success criterion matching plausible output, one next-step CTA.
- API reference page has endpoint header, parameter table with 6+ parameters covering required/optional/enum/nested/default, three-language request examples, real-shape response JSON, 4+ error codes with handling guidance.
- Recipe page has a one-line opening, 2–3 numbered sections, complete code blocks, one caveat callout, one next link.
- Example gallery has 3–6 cards with real-looking entries, a "Start here" badge on one, no empty placeholders.
- Quickstart-contract spec (200–400 words) covers the six contract clauses from [chapter 03](../03-docs-and-dx-surface.md) and names the testing cadence and owner.
- All text / non-text pairings in both themes meet WCAG 2.2 AA contrast; code blocks' syntax-highlighting palette passes the audit.

## Stretch goals

- **Design the auto-generated SDK reference pages' template.** The Python and TypeScript method signatures as they'd look if rendered from source (TypeDoc, pdoc, Docusaurus's API generator). Argue where hand-authored content ends and auto-generated begins.
- **Design a search-results overlay** for the docs site. Top 8 results, grouped by surface (Reference, Recipes, Concepts). Keyboard navigation per [mod-109 chapter 03](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 chapter slug -->.
- **Design the feedback widget per page** — "Was this page helpful?" thumbs up/down with a short optional comment. Where it lives, how it's styled, where the data goes.
- **Design a `/docs/concepts/<topic>` page** for one of: rate limits, data retention and training policy, model-selection guidance.
- **Design the docs footer** that is shared with the marketing site per [chapter 01](../01-marketing-site-surface.md).
- **Prototype the quickstart in code.** Build the MDX quickstart + language-tabbed code blocks as a real `/docs/quickstart` page on [one of the stacks from chapter 04](../04-stack-decision.md). Reveal any design assumptions that don't survive the code pass.
