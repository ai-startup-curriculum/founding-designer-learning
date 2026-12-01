# The Documentation and DX Surface — Quickstart, API Reference, Recipes, Gallery, Changelog

## Why this chapter

For an AI-SDK-flavoured product the documentation site is not an auxiliary surface — it is a primary product surface. A developer who reads the docs for five minutes and then gets an SDK running for themselves has converted; a developer who cannot find the quickstart in thirty seconds leaves. The docs are what the self-serve evaluator opens from the pricing page, what the forwarder sends into Slack with `/docs/quickstart`, and what the enterprise champion opens as the technical evidence that the product is buildable-against.

A founding-stage team cannot ship the encyclopedic docs site of Stripe or AWS. What it can ship — and must ship by week one — is a **small, honest, authoritative** docs surface that answers the three documentation jobs for the smallest useful set of readers. The art is in drawing the line between what belongs in docs on launch day and what is month-three or hire-a-DX-engineer work.

This chapter walks five sections.

- **The docs jobs.** Three distinct reader modes and what each one needs the surface to be.
- **The founding-stage docs IA.** The six surfaces every AI-SDK-product docs site ships and the order of priority.
- **The quickstart contract.** The one page that converts the developer, and what the contract is.
- **Reference, recipes, and the example gallery.** The three content types that sit under the quickstart and how each is shaped.
- **The changelog as a developer-facing trust surface.** Why it is a DX surface, not a marketing one, and how to build it to last.

Reference points: [Stripe's developer docs](https://docs.stripe.com/) <!-- needs-research: confirm Stripe docs URL -->, [Linear's developer docs](https://linear.app/developers) <!-- needs-research: confirm Linear developer docs URL -->, [Vercel's docs](https://vercel.com/docs) <!-- needs-research: confirm Vercel docs URL -->, [Anthropic's API docs](https://docs.anthropic.com/) <!-- needs-research: confirm Anthropic docs URL -->, [OpenAI's API reference](https://platform.openai.com/docs) <!-- needs-research: confirm URL -->, and the [Diátaxis framework](https://diataxis.fr/) <!-- needs-research: confirm Diátaxis URL --> that formalises most of the IA shape used below.

## The three docs jobs

The docs surface, like the marketing site ([chapter 01](01-marketing-site-surface.md)), serves three visitor modes. The Diátaxis framework is the clearest articulation of this and is worth internalizing; the four content types it names map almost cleanly to what a founding-stage AI-SDK docs site needs.

- **Learning.** A developer who has just arrived and wants to go from zero to a working integration in minutes. Diátaxis calls this *tutorial*. The surface shape is a **quickstart** plus a small set of guided walkthroughs.
- **Doing a specific task.** A developer who already knows the product and is stuck on one specific thing — streaming output, uploading a file, retry semantics, auth for OAuth-scoped users. Diátaxis calls this *how-to*. The surface shape is **recipes**, each 200–600 words and self-contained.
- **Understanding and looking something up.** A developer in the middle of writing code who needs the exact function signature, enum values, or rate-limit numbers. Diátaxis calls this *reference*. The surface shape is the **API reference** — exhaustive, consistent, generated where possible.
- **(Diátaxis' fourth type, *explanation*, is a long-form background piece.** At founding stage this usually lives on the blog or as a `/docs/concepts/<topic>` page with a handful of entries. It is not load-bearing on launch and often not ready to write until the team has lived with the shape of the product for a while.)

**The IA must make each mode findable in two clicks from `/docs`.** A docs site that mixes recipes into the reference, or buries the quickstart two levels deep, loses the learning reader in the first minute.

## The founding-stage docs IA

Six surfaces, in rough order of launch priority.

### 1. The quickstart — `/docs/quickstart`

A single page that takes the reader from "I have an account" to "I have a working piece of code running the product's core capability" in **under five minutes**. The whole chapter's north star. Covered in detail in the section below.

### 2. The API reference — `/docs/api/...`

The authoritative description of every endpoint, SDK method, enum, and parameter. Shape:

- Grouped by resource (`/docs/api/completions`, `/docs/api/files`, `/docs/api/agents`).
- Each endpoint page has, in order: name + verb + URL, parameters table, request example in three-to-five languages (`curl`, `python`, `node`, `typescript`, and optionally `go`), response example, error codes.
- Every parameter has a type, a required/optional flag, a default (if any), a one-sentence description, and a link to deeper explanation when the parameter is complex (streaming, tool use, pagination).
- Enum values are enumerated, not described as "see docs for list".
- Rate limits and quotas are linked from every page they apply to.

For AI-SDK products the reference is often **partially generated from an OpenAPI spec** or SDK source. Generated reference is cheaper to keep in sync but has a worse default readability; hand-tune the generation templates or write the top-of-page prose manually.

### 3. Recipes — `/docs/recipes/<task>` or `/docs/guides/<task>`

Short, task-oriented walkthroughs. Each one 200–600 words, self-contained, one clear outcome. A workable launch set for an AI-SDK product:

- Streaming output to a client.
- Handling rate limits and retry-with-backoff.
- Multi-turn conversation state.
- Tool calling / function calling basics.
- File upload and multimodal inputs.
- Webhook delivery and signature verification.
- Server-sent events in a browser client.
- Logging and observability — what to log, where.

Four to eight recipes at launch is enough. Add one per week as support tickets reveal the next task that deserves a page.

### 4. Example gallery — `/docs/examples` or a separate `/examples` surface

Full, runnable example projects — a repo, a CodeSandbox, a Vercel template, a Replit. Each with: a two-line description, the stack (framework, language), a prominent "Try it" or "Clone" button, a screenshot or recording, and a link to the GitHub source.

Three to six examples at launch. Pick them to span the common integration shapes (one Python backend, one Next.js app, one agent-with-tools, one evaluation harness). Examples are the single highest-leverage DX surface *after* the quickstart — a developer who can clone a working repo and inspect it saves hours over reading reference alone. Reference: [Vercel's template gallery](https://vercel.com/templates) <!-- needs-research: confirm Vercel templates URL -->, [the OpenAI Cookbook](https://cookbook.openai.com/) <!-- needs-research: confirm cookbook URL -->, [Anthropic's examples directory](https://github.com/anthropics/anthropic-cookbook) <!-- needs-research: confirm Anthropic cookbook repo URL -->.

### 5. Changelog — `/changelog`

Developer-facing release notes. Covered in its own section below.

### 6. Concepts / explanation — `/docs/concepts/<topic>`

Longer-form background. Rate limits, pricing mechanics, data retention, model-selection guidance, agent-loop architecture, security model. One to three pages at launch, growing as the product's conceptual surface grows. Links out to the blog ([chapter 01](01-marketing-site-surface.md)) for anything that is more essay than reference.

### Surfaces to defer

- **A full SDK-per-language reference** when there are five supported languages at launch. Start with two (Python and TypeScript, usually) and link to the auto-generated reference for the rest.
- **A full `/sdk/<language>/<version>/<class>/<method>` tree.** The auto-generated version from the SDK source is enough until the team has a DX engineer.
- **A video tutorial series.** One short recording in the quickstart is useful; a seven-part video course is month-six.
- **A playground / sandbox page that is a separate product.** Playgrounds are great; they are also a product in their own right. Defer unless there is specifically-hired engineering for it.
- **A community forum, a Discourse instance, a user-submitted-recipes feature.** All become unmaintained graveyards at pre-PMF.

## The quickstart contract

The quickstart is the **single highest-leverage page on the docs site**. It converts the self-serve evaluator who already read the pricing page and the homepage and is now one click away from either trying the product or leaving. The contract has six clauses.

### 1. Five-minute budget

The quickstart promises *this works in five minutes or your money back.* Every step on the page must fit inside that budget. If the quickstart takes fifteen minutes, say so, but then it is not a quickstart. For an SDK-shaped product the ideal shape is: install (30s), auth (30s), run first example (30s), see output (5s). Four minutes of working, one minute of reading.

### 2. Copy-pasteable, correct, current code

Every code block runs if copied verbatim. The code is in a code block with a copy-button affordance. The code is in the reader's preferred language (tabbable between languages). The code is **tested against the current SDK version**; a quickstart that uses a two-versions-ago method signature is worse than no quickstart.

### 3. Single success criterion

The page ends at **one specific observable output** — a printed string, a JSON response, a screen. The reader knows they succeeded because they see the thing. Not "and you're good to go"; the exact output in the docs matches the exact output they see on their screen.

### 4. No environment assumptions beyond stated

If the quickstart requires Node 18+, Python 3.10+, or a specific OS, say so at the top. Do not assume the reader has `pnpm`, a specific shell, or a GPU. For cloud-dependency steps (billing enabled, a specific permission set, a region toggle), either call them out explicitly or route around them for the quickstart's duration.

### 5. One next step at the bottom

After the success state, exactly one next-step CTA. "Now build with streaming →" or "Deploy your first agent →" linking to the first recipe that extends the quickstart's result. Do not list eight next steps — the reader is being handed off to one thing.

### 6. Quickstart tested on a cadence

The founding-stage team runs the quickstart from scratch — fresh account, fresh machine, no cached state — at least every two weeks. More often if the SDK is moving fast. The test is: can a new hire follow the published steps and get the stated output? Any drift means ship a fix before the next docs release.

### The quickstart shape (an example)

```markdown
# Quickstart

Get a working completion in under five minutes.

## 1. Install the SDK

<python>
pip install groundline
</python>

<typescript>
npm install @groundline/sdk
</typescript>

## 2. Get an API key

[Create an API key](https://app.product.com/keys) in the dashboard.

Set it as an environment variable:

    export GROUNDLINE_API_KEY=sk_live_...

## 3. Run your first completion

<python>
from groundline import Client

client = Client()
response = client.complete("Summarise the following transcript: ...")
print(response.text)
</python>

## 4. You should see

A one-paragraph summary printed to your terminal.

→ Next: [streaming output](/docs/recipes/streaming)
```

Four numbered steps. One success criterion. One next step. Fits on one screen.

## Reference, recipes, and the example gallery — shape and anti-patterns

### API reference

- **Grouped by resource**, not by HTTP verb. A reader looking for "how do I upload a file" wants `/docs/api/files`, not `/docs/api/post`.
- **Request examples in three-to-five languages**, defaulted to the reader's last-selected language via a persistent tab control. The reader should not have to click five times per page.
- **Every parameter has a type, a required/optional flag, a default, a sentence of prose, and (for complex ones) a link out.** Flat tables without prose are the single most-common reference anti-pattern.
- **Response examples are real-shape JSON**, not `{...}` or `{"success": true}`. Readers copy these as fixtures; false shapes become real bugs.
- **Error codes are enumerated**, each with: code number or symbol, human-readable name, the failure condition, and the recommended handling. "500 Internal Server Error — retry with exponential backoff" is useful; "500 — something went wrong" is not.
- **Rate limits are stated**, even if provisional, with the units and the window. "60 requests per minute per API key" is a load-bearing sentence.

Reference anti-patterns to avoid.

- **"See the OpenAPI spec" as the entire reference page.** The spec is a source of truth, not a reference surface; render it.
- **Reference pages that do not include at least one request/response pair.** Readers do not learn from the parameter table alone.
- **Inconsistent parameter capitalization or naming.** If the SDK uses `max_tokens` and the API uses `maxTokens`, the reference must call out the delta; readers will assume one of the two is wrong.
- **Deprecated parameters hidden mid-table.** Mark them with a visible flag and the removal date.

### Recipes

- **One task per recipe.** "Streaming" is a recipe. "Streaming, retries, and tool use" is three recipes.
- **Opens with the outcome, not the mechanism.** First sentence: *"This recipe shows how to stream completions to a browser client using server-sent events."* Not: *"SSE is a protocol for..."*.
- **Code block is complete.** Reader can copy it into a fresh file and run it. Two-code-block recipes are fine; "snippet-and-gesture-at-the-rest" recipes are not.
- **Named caveats.** If the recipe only works with a specific SDK version, model, or region — say so.
- **End with a link to the next recipe or the related reference.** No recipe is an island; the reader is somewhere in a sequence.

### Example gallery

- **Each example is a real, runnable, maintained project.** A broken example signals the team is not maintaining the gallery.
- **Each example has a screenshot or a thirty-second recording.** Readers scan.
- **Clone-to-run in one or two commands.** `vercel deploy`, `pnpm dev`, `python main.py`. If it takes six commands, the example is too complex.
- **Prefer small, legible examples over impressive-but-opaque ones.** A 100-line example a reader can read in five minutes beats a 2,000-line example they bounce from.
- **Mark the "start here" example** — the one the quickstart links to. Visitors need an entry point.

## The changelog as a developer-facing trust surface

The changelog is not a marketing surface. It is a **developer-facing trust surface** and should live on the docs site (or at least share its design language with it).

### What belongs in the changelog

- **SDK and API changes.** New endpoints, new parameters, new return fields, new models supported, new regions.
- **Deprecations and removals** with dates. A deprecation entry three months before a removal is the contract with the reader that upgrades are predictable.
- **Breaking changes**, flagged visibly, with a migration note or link.
- **Notable bug fixes** — ones that changed behaviour, not every patch.
- **New examples, new recipes, new docs pages** — not every edit, but any meaningful addition.

### What does not belong

- **Blog-style announcements** ("We raised our Series A"). Those are blog posts.
- **Every internal PR.** The changelog is edited; the Git history is raw.
- **Marketing superlatives.** "Introducing the most powerful agent framework" is an anti-trust entry. Changelog voice is flat, factual, dated.

### Changelog shape

Each entry has: a **date** (ISO or `MMMM D, YYYY`), a **short title**, three-to-five bullet points of changes, and the shape of the change marked (`new`, `improved`, `deprecated`, `removed`, `fixed`, `breaking`). Entries are reverse-chronological. Deep-linkable per entry.

```markdown
## 2026-11-24 — Streaming improvements and new file formats

- **new** — `response.stream()` method on the Python SDK (v0.14.0) and TypeScript SDK (v0.7.0).
- **new** — Support for `.pdf` and `.docx` in `files.upload()`. See [files reference](/docs/api/files).
- **improved** — `completions.create()` now returns `usage.cache_read_input_tokens` on prompt-cached responses.
- **deprecated** — `client.ask()`; will be removed on 2027-02-01. Use `client.complete()`.
- **breaking** — `agent.run()` now throws on invalid tool definitions instead of returning `null`. See [the migration note](/docs/concepts/tool-schema-migration).
```

### Operational rules

- **Edited, not auto-generated.** A per-PR dump is noise; a hand-edited weekly entry is signal. A weekly release cadence usually works at founding-stage.
- **Each release has a named owner.** Someone writes the entry, someone reviews it, someone ships it.
- **RSS feed at `/changelog.xml`** or equivalent. Developers subscribe to changelogs; make subscription free. Reference: [Stripe's changelog RSS](https://stripe.com/docs/changelog) <!-- needs-research: confirm Stripe changelog RSS URL -->.
- **Tagged entries.** Separate the API changelog from the dashboard / product changelog if both move on different cadences. Developers subscribed to the API feed do not want dashboard-copy updates.

Reference: [Linear's changelog](https://linear.app/changelog) <!-- needs-research: confirm Linear changelog URL and shape -->, [Vercel's changelog](https://vercel.com/changelog) <!-- needs-research: confirm Vercel changelog URL -->, [Stripe's API changelog](https://stripe.com/docs/upgrades) <!-- needs-research: confirm Stripe changelog URL -->.

## The docs IA in practice

A concrete week-one docs tree for an AI-SDK product.

```
/docs
├── /quickstart                      → the five-minute contract
├── /concepts
│   ├── /authentication              → API keys, orgs, scopes
│   ├── /rate-limits                 → limits, quotas, retry guidance
│   └── /data-retention              → training-use policy, retention, deletion
├── /recipes
│   ├── /streaming
│   ├── /retries-and-backoff
│   ├── /multi-turn-conversations
│   ├── /tool-calling
│   ├── /file-uploads
│   └── /webhooks
├── /api
│   ├── /completions
│   ├── /messages
│   ├── /files
│   ├── /agents
│   └── /errors
├── /examples                        → links out to repos / templates
│   ├── python-cli
│   ├── nextjs-chat
│   ├── agent-with-tools
│   └── eval-harness
└── /sdk                             → auto-generated per language
    ├── /python
    └── /typescript

/changelog                           → reverse-chron, hand-edited
```

Fourteen pages plus the auto-generated SDK tree. Buildable in week one by one engineer and one designer, with the content harvested from existing READMEs and the founders' heads. The month-three expansion adds recipes as support tickets reveal them and concepts as the conceptual surface grows.

## Depth cap — what belongs to DX engineering, not design

The Founding Designer *shapes* the docs surface — the IA, the quickstart contract, the reference and recipe templates, the changelog shape, the design language. What the Founding Designer **does not own long-term** is the content pipeline, the deeper DX tooling, and the developer-relations work. Those are the specialist DX engineer's and content designer's territory, and they are a hire past founding stage. See [chapter 06](06-depth-cap-and-handoff.md) on the explicit handoff.

Specifically:

- **Writing every reference page** is a specialist job; the Founding Designer sets the template and writes two or three, then the engineer-authors (and later the DX engineer) fill in the rest against the template.
- **The SDK-source-to-reference generator**, the OpenAPI pipeline, the playground infrastructure, the versioned-docs system — these are DX-engineering projects. At founding stage, use a hosted docs tool ([chapter 04](04-stack-decision.md)) or Next.js-with-MDX and defer the generator work.
- **The developer-relations motion** — conference talks, open-source engagement, external examples — is not design work.

The Founding Designer's role is to *ship the surface shape and defend it from drift*.

## Summary

- **The docs surface serves three reader modes** — learning, doing, looking up — and the IA must make each findable in two clicks from `/docs`.
- **The founding-stage docs IA is six surfaces**: quickstart, API reference, recipes, example gallery, changelog, concepts.
- **The quickstart is a six-clause contract** — five-minute budget, correct code, single success criterion, no hidden assumptions, one next step, tested on a cadence.
- **API reference is grouped by resource, has multi-language examples, enumerates every parameter** and every error code.
- **Recipes are one-task, 200–600 words, complete-code**; the gallery is small-and-maintained examples with real clone-to-run commands.
- **The changelog is a developer-facing trust surface**, hand-edited, flat voice, dated, RSS-subscribed, and deep-linkable.
- **The founding-stage docs tree is fourteen pages plus the auto-generated SDK tree** — small, honest, authoritative, grown one page at a time against real reader demand.
- **Defer the deeper DX-engineering and content-design craft** — generators, playgrounds, versioned systems, DevRel — to the specialists who arrive post-founding.

[Chapter 04](04-stack-decision.md) picks up the tooling question — Framer, v0, Next.js-with-MDX, or a hosted docs tool — and how to pick for founding-stage velocity.
