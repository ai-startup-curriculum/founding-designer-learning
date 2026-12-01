# Lovable, Framer AI, and Anthropic Artifacts — The Rest of the Portfolio

## Why this chapter

[Chapter 02](02-figma-make-and-vercel-v0.md) handled the two tools that live closest to the design file. This chapter picks up the other three in the five-tool portfolio and the two cases Figma Make and v0 cannot cover.

- **Lovable** — whole-flow prototypes, multiple screens with routing and state, deployed to a URL founders and investors can click through.
- **Framer AI** — whole-site marketing surfaces: hero, feature bands, pricing, docs, blog, live at a real domain.
- **Anthropic Artifacts** — throwaway HTML / React / SVG mockups inside a Claude conversation, lifespan measured in minutes.

Each tool solves a different problem than v0 does. The common failure — "I'll just do all of it in v0" — is addressed by knowing when to pick these three instead.

This chapter covers:

- **Each tool in depth** — what it is, when it shines, when it fails, how to prompt it, the common anti-patterns.
- **The seam between Lovable and the production codebase** — where the Lovable output is a credible starting point and where it is a liability.
- **The Framer-AI-to-Next.js migration question** — the Series A moment when some teams move off Framer and some stay.
- **Artifacts as a conversation tool** — how to use the instant-render feedback loop without accidentally making Artifacts your primary design surface.

## Lovable — prompt-to-full-app

### What it is

[Lovable](https://lovable.dev/) <!-- needs-research: confirm current Lovable URL and that it is still the canonical name post-rebrand from GPT Engineer --> is a prompt-to-full-app platform. Prompt in natural language; out comes:

- **A deployed web app** at a Lovable URL (`your-app.lovable.app` or similar) that you can click immediately.
- **A GitHub repo** of the generated React + TypeScript + Tailwind code (or similar stack; Lovable's stack choices have evolved and may change again).
- **A Supabase integration** for authentication, database, and file storage, wired by default so the generated app can actually sign users in and save data.
- **An in-browser editor** with a chat interface that lets you iterate — "make the primary button green", "add a billing page", "the dashboard should show recent activity".

The distinguishing property versus v0: **Lovable produces multi-screen flows with routing and state**. v0 is a component tool; Lovable is an application tool.

### When it shines

- **End-to-end flow demos for a founder.** "What does the whole signup → onboarding → first-value flow feel like" is a Lovable question. The founder clicks through and reacts; the designer iterates.
- **Investor demos.** A browser URL the investor can click, fill out, and reach a credible-looking dashboard inside of two minutes, is one of the highest-leverage artefacts a founding designer ships. Lovable is the fastest path to that artefact.
- **Research-session prototypes.** For small-N user research ([mod-102](../mod-102-discovery-and-small-n-research/)), a clickable flow that saves state between sessions is dramatically more revealing than a Figma clickable prototype. Lovable's Supabase wiring makes this cheap.
- **Internal-tool spikes.** When the product needs a utility — a dashboard for the team to see customer activity, an internal admin for the Founding Designer themselves — Lovable can ship a credible-looking internal tool in an afternoon.

### When it fails

- **As production code.** Lovable's output is not production-ready. Specific failure modes:
  - **Authentication is a sketch.** The default auth flow is usually Supabase's magic-link; it works for a demo, but has no password reset, no email verification polish, no account-settings UX, no social-login provider setup.
  - **Data validation is weak.** Forms accept almost any input; backend validation is often missing or incorrect.
  - **Error handling is sparse.** The happy path works; the "what if the API returns 500" and "what if the user's internet drops mid-save" cases are not handled.
  - **Accessibility is partial.** Lovable's output is better than it was a year ago but still misses keyboard traps, focus management, and ARIA details that Radix would get right by default.
  - **Multi-user concerns are absent.** The generated backend has no tenancy model, no rate limits, no permissions beyond "logged in or not".
- **For complex design systems.** Lovable's visual language is more constrained than v0's. If your product has a distinctive brand, you will spend most of your editing effort fighting Lovable's defaults. The generated output's visual identity ages fast once you look at it next to the real product.
- **Beyond CRUD.** Any product with meaningful backend complexity — real AI inference, agent orchestration, tool-calling, long-running jobs, webhooks, payments beyond basic Stripe Checkout — is well past what Lovable can scaffold. The generated app will be a CRUD-shaped simulation.

### Prompting Lovable — the six-part prompt

A Lovable prompt that produces a credible first app looks like:

1. **The product in one sentence.** "An AI document-review tool for solo lawyers."
2. **The core data model.** "Users have 'Documents', each with a title, uploaded PDF, extraction status (pending / processing / complete), and extracted-entities list."
3. **The core flows.** "Three flows: (1) sign up and go to an empty-dashboard, (2) upload a document and see it process into the extracted-entities view, (3) manage uploaded documents in a list."
4. **The visual direction.** "Clean, trustworthy, serious. Neutral palette with a single accent colour. Serif display font for headings. Dense tables over airy cards for the document list."
5. **The stack constraints.** "React + TypeScript + Tailwind + Supabase. Use shadcn/ui components. Dark mode."
6. **The scope boundaries.** "Do not implement payments yet. Do not implement team invitations. Keep the processing-extraction step as a mocked 5-second delay that always succeeds; do not call a real AI API."

Example full prompt:

> Build an AI document-review tool prototype called "Brief" for solo lawyers. The product's job is to let a lawyer upload a contract PDF, have the system extract key entities (parties, dates, clauses), and review the extraction in a clean reader-shaped UI.
>
> Data model: `User` (email, name); `Document` belongs to a user (title, uploaded-at, status: pending/processing/complete/failed, pdf-file-url, extracted-entities-json).
>
> Flows: (1) email magic-link signup → empty dashboard with a big "Upload your first contract" CTA; (2) upload-document flow → shows a processing state for 5 seconds (mocked), then the review view; (3) document list, newest first, with status badges and a filter by status; (4) document review view with the PDF on the left, extracted entities as a collapsible list on the right.
>
> Visual: serious and reader-shaped. Serif display font for headings (use Google Fonts Lora). System sans for UI. Slate neutrals, single blue accent (`#2563EB`). Dark mode supported.
>
> Stack: React + TypeScript + Tailwind + Supabase, shadcn/ui components. Deploy to Lovable's hosted URL.
>
> Scope: do not call a real AI API; mock the extraction as a 5-second delay that fills in sample entities. Do not implement payments, teams, or sharing. Single-user only.

The prompt is a page long. It is worth it. A one-sentence Lovable prompt produces an app that is 70% of the way to what you wanted, and the remaining 30% takes six iterations to extract. A one-page prompt lands much closer to the target on the first attempt.

### The seam — Lovable as demo vs. Lovable as starting point

The most useful framing: **treat Lovable as a demo factory, not a codebase.** The deployed URL is the deliverable; the GitHub repo is backup. Three implications.

- **Ship the URL, not the code.** The founder and the investor see the URL. The engineer sees the URL *and* a design spec, not the Lovable code.
- **Do not merge Lovable code into the real repo.** The patterns, naming, auth, and error handling are all wrong for production. Merging Lovable code wholesale is a deep technical debt purchase.
- **Lift one piece if it is exceptional.** Occasionally Lovable generates a specific component, interaction, or layout that is cleaner than what you would hand-author. That piece is worth lifting into the real repo — but you lift it by **rebuilding it from scratch** against the real tokens and primitives, not by copy-pasting.

### The anti-pattern — the "Lovable is our starter repo" trap

A founding team that starts production development from a Lovable-generated repo usually regrets it within a quarter. The pattern of failure:

- Week 1: the Lovable app looks great; the team decides to build on top of it.
- Weeks 2–4: real features are added; the Lovable-shaped primitives start to fight real backend needs.
- Weeks 5–8: the team rewrites authentication, data validation, error handling, and routing. The remaining Lovable code is awkward to rip out because real code now depends on it.
- Week 12: the team has effectively rebuilt the app, more slowly than if they had started from `create-next-app` and used the Lovable artefact purely as a visual reference.

The healthier pattern: **Lovable produces a visual and interaction spec**; engineering starts fresh with the design-system primitives and produces the real code.

## Framer AI — prompt-to-marketing-site

### What it is

[Framer AI](https://www.framer.com/ai) <!-- needs-research: confirm current Framer AI URL and that it is still a distinct feature within Framer rather than a wholly separate product --> is a layer on top of [Framer](https://www.framer.com/) <!-- needs-research: confirm current Framer URL -->, the site-building platform. Prompt in a product idea; out comes a complete Framer project — hero, feature bands, pricing page, blog, docs landing — that lives at a Framer-hosted URL and can be connected to a real domain.

Three properties:

- **A complete site, not a component.** Framer AI generates the whole marketing surface in one prompt.
- **Editable in Framer after generation.** The output lands inside Framer's visual editor; you can keep refining with the usual Framer controls or by re-prompting from within the editor.
- **Production-grade publishing.** Custom domain, SSL, CDN, analytics, form handling, SEO metadata, mobile responsiveness — all handled by Framer the platform. The output is not a demo; it is a site you can run the business on.

### When it shines

- **Shipping the first marketing site.** Day 1 of the Founding Designer: the company needs a `yourstartup.com` landing page with a wait-list signup. Framer AI goes from prompt to deployed URL in an afternoon.
- **Iterating weekly.** Marketing-site changes at founding stage happen weekly — new positioning, new feature band, new pricing page. Framer AI's re-prompt-and-keep-editing loop is faster than coding each change.
- **Publishing blog or docs.** Framer has a CMS; Framer AI generates the CMS-wired blog index and detail template in the same pass as the marketing pages.
- **Running A/B tests on positioning.** Duplicate the hero, change the copy, use Framer's built-in analytics (or wire to GA / Plausible). The feedback loop on headline variants is a day; on a coded site it is a week.

### When it fails

- **Product application surfaces.** Framer is a site platform. Authenticated users, server-side logic, a real database, long-running compute, AI inference — none of this is Framer's job. The failure mode is trying to ship product features on Framer and discovering by week six that the architecture cannot support the next requirement.
- **Complex custom interactions.** Framer handles a lot — motion, scroll effects, page transitions — but a highly custom interaction (a drag-to-reorder editor, a 3D visualisation, a canvas-based diagram) is not Framer's territory. Fall back to a React app embedded in or linked from Framer, or move the whole marketing site off-platform.
- **At enterprise content scale.** A startup with hundreds of blog posts, dozens of pricing SKUs, multiple locales, and a team of content marketers will outgrow Framer's CMS. That is usually a post-Series-B problem; flag it, do not solve it now.

### Prompting Framer AI — the five-part prompt

Same discipline as Figma Make and v0: specific prompts produce specific output.

1. **Product positioning in one line.** "An AI-powered document review tool for solo lawyers."
2. **The target audience.** "Independent lawyers and small two-to-three-person firms, mostly in the US; they currently use Google Docs plus their eyes."
3. **The positioning themes.** "Trustworthiness is the top value. Speed is secondary. Compliance posture is table-stakes."
4. **The site shape.** "Hero with product screenshot; social proof band; three-feature band; pricing page with three tiers; FAQ; call-to-action footer. No blog yet. Single-page for now, grow to multi-page later."
5. **The visual direction.** "Serif display font. Slate / blue palette. Dense editorial layout, not airy SaaS. Lots of real screenshots, few illustrations."

Expect the first output to be 70% right and the Framer editing pass to take an afternoon. The second iteration — refining the hero copy, swapping the stock imagery for real screenshots, adjusting the feature-band icons — is where the site becomes yours. Full module treatment is in [mod-111](../mod-111-marketing-site-and-content-design/).

### The Series A question — stay on Framer or migrate?

The decision usually comes up around the A. The founding-stage marketing site is on Framer; engineering is now scaling up and asks: "should we move marketing to Next.js so everything is in one codebase?"

The honest trade-off:

- **Stay on Framer** if: the marketing site is still mostly the designer's responsibility; iteration velocity is the top priority; the site is content-and-positioning-heavy rather than engineering-heavy.
- **Migrate to Next.js / Astro** if: the marketing site is now a joint design-engineering surface with programmatic-marketing needs (per-customer landing pages, dynamic pricing, A/B tests the eng team runs); SEO and performance are now revenue-material; the team now has an engineer with time to own the site code.

There is no universal right answer. [mod-111](../mod-111-marketing-site-and-content-design/) treats the full trade-off. At module-108 altitude, the practical move is: **ship on Framer at founding stage**, and know that the migration decision will come. Do not pre-emptively migrate because "coded sites are more professional" — a well-built Framer site is a perfectly legitimate production surface in 2026, and shipping it fast is often the right business decision.

## Anthropic Artifacts — throwaway mockups inside a conversation

### What it is

[Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) <!-- needs-research: confirm current Anthropic Artifacts support URL --> is the feature inside [Claude](https://claude.ai/) <!-- needs-research: confirm Claude URL --> that renders model output as an interactive panel next to the chat: HTML pages, React components, SVG graphics, Mermaid diagrams, or Markdown documents.

The properties that matter for prototyping:

- **Rendered in-conversation.** No separate tool, no account, no deployment step. The artefact appears as you talk.
- **Editable by continued conversation.** "Make the primary button bigger", "the second card should be orange", "show me the same thing but as a vertical stack". Each follow-up produces a new revision of the artefact.
- **Throwaway by default.** Artifacts can be downloaded or shared, but the medium is conversational. Most Artifacts are not meant to outlive the conversation that produced them.

### When it shines

- **The sketch inside a conversation.** You are talking to Claude about a design problem and want to see a quick rendering of two options. Artifacts generates both in sixty seconds; you pick one, talk about it, iterate.
- **The explainer visualisation.** A quick Mermaid diagram of a flow, a simple SVG icon exploration, a static HTML page showing "here is what I mean by a calmer layout".
- **The design-math sanity check.** "Render these three colour pairs at 16px and 48px so I can see if the contrast works at both sizes." Faster than opening Figma.
- **The "quick mockup in Slack" moment.** Founder: "I want the button there instead of here." You: open Claude, paste a screenshot, ask for a modified version, paste the Artifact back. A thirty-second reply loop.

### When it fails

- **As a persistent artefact.** Artifacts are not Figma files. They do not live in a durable, versioned, shareable location. Treat them as the chalk-on-whiteboard that supports the conversation, not as the design.
- **For complex interactions.** Artifacts can render a simple clickable form. They are not the right place to build a multi-screen flow — that is Lovable, with persistence, deployment, and iteration tooling.
- **When the audience is anyone other than you.** Artifacts are shareable but awkward to share. If the artefact is going to a founder or an engineer, move it to a real tool after the conversation.

### Prompting Artifacts — conversational, not formal

The prompting style is different from the other tools. Artifacts lives in a conversation, so the prompts are:

- **Short and iterative**, not long and comprehensive. "A card with a title and description, slate colours" is a fine prompt; the next message fixes everything that was wrong.
- **Direct feedback.** "That looks too bright, try again darker" works. Describing the full target state in one prompt is unnecessary.
- **Allowed to reference the conversation.** "Use the type scale we just talked about" works because the model has the earlier conversation in context.

The discipline: let Artifacts be a sketchpad, not a design tool. The sketchpad's job is to produce many small renders fast and let you throw most of them away. The moment you catch yourself wanting to save an Artifact permanently, move it to Figma or v0.

### The anti-pattern — "I live in Artifacts now"

A founding designer who has stopped using Figma and started doing all their design work in Claude Artifacts has lost the persistent artefact layer. Three failures compound:

- **No handoff.** Engineers cannot build from Artifacts; investors cannot click a URL you did not deploy; there is no Figma file to review in a design critique.
- **No history.** Yesterday's design decision is buried in a Claude conversation; next month's designer cannot see it.
- **No reuse.** Every artefact is a one-off. The design-system vocabulary that [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) built up is bypassed; the designer is starting from scratch every time.

The healthy pattern: Artifacts for the sketchpad moment; Figma / v0 / Lovable for anything that outlives the conversation. The sketchpad is a beautiful tool; it is not the whole studio.

## The lifespan test — one more reading

The three tools in this chapter sit at different lifespans and the lifespan is the right way to remember what each is for.

- **Lovable** — **days**. The URL lives for a demo window; after the demo the team moves on. If something sticks, it is the design decision, not the code.
- **Framer AI** — **months to years**. The Framer site is often the real marketing site until Series A or beyond.
- **Artifacts** — **minutes to hours**. The conversation ends; the artefact goes with it.

A founding designer who matches the tool to the lifespan writes less throwaway work; a founding designer who does not ends up with dead Lovable repos cluttering GitHub, half-finished Framer sites that the product team wonders about, and a backlog of "I had a good idea in a Claude conversation yesterday but I can't find it".

## What NOT to carry at this chapter's altitude

- **Figma Make and v0 depth** — chapter 02.
- **Cursor and the design-engineer boundary** — chapter 04.
- **Dev Mode, spec docs, acceptance review** — chapter 05.
- **Plugins, Figma widgets, Vercel AI SDK UI reference** — chapter 06.
- **Mollick co-intelligence, prototype-quality audit, role drift** — chapter 07.
- **Marketing-site content and SEO depth** — [mod-111](../mod-111-marketing-site-and-content-design/).

## Summary

- **Lovable** prototypes whole flows, deployed to a URL, with real auth and a mocked-or-real backend. Right tool for founder/investor/customer-research demos. **Not** a production-code starting point; treat the URL as the deliverable and the repo as backup.
- **Framer AI** generates whole marketing sites, deployed to a real domain with CMS, SEO, analytics. Right tool for shipping the first marketing site in a week and iterating weekly. **Not** a product-app platform; the site runs the marketing, the Next.js app runs the product.
- **Anthropic Artifacts** renders HTML / React / SVG / Mermaid inside a Claude conversation. Right tool for the sketch inside a conversation. **Not** a persistent artefact layer; move anything that survives the conversation into Figma or v0.
- **Match tool to lifespan.** Lovable = days; Framer AI = months to years; Artifacts = minutes to hours. The designer who matches writes less throwaway work.
- **Prompt specifically.** Each tool rewards a detailed, structured prompt. Lovable in particular benefits from a page-long first prompt — scope, data model, flows, visual direction, stack, non-goals.
- **The anti-patterns are specific.** "Lovable is our starter repo" costs a quarter; "Framer for everything" dead-ends the product architecture; "I live in Artifacts now" loses the persistent artefact layer.

Chapter 04 picks up the specific case where prompt-driven prototyping is the wrong move: **Cursor as the design-engineer-hybrid environment**, where the designer opens a real repo and ships a real component directly.
