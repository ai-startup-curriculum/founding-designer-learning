# The AI-Prototype Portfolio — Which Tool, For Which Job, At What Fidelity

## Why this chapter

The Founding Designer in 2026 does not pick a prototyping tool. They run **a portfolio of prototyping tools**, and the portfolio-management skill — knowing which tool to reach for on a given morning — is a bigger daily-leverage decision than any one tool's shortcut keys.

Five tools dominate the current market and show up across founding-designer job postings and published case studies:

- **[Figma Make](https://help.figma.com/hc/en-us/articles/23955406528279-Guide-to-Figma-Make)** <!-- needs-research: confirm current Figma Make guide URL; Figma Make was announced at Config 2024 and GA'd in 2025 --> — generative-UI inside Figma. Prompt into a Figma file and get back component-shaped frames, autolayout, and variables. The AI-native successor to AutoFlow / Magician / Diagram plugins.
- **[Vercel v0](https://v0.dev/)** <!-- needs-research: confirm current v0 URL --> — prompt-to-React-component in a hosted sandbox, output is shadcn/Radix/Tailwind JSX you can paste into a repo.
- **[Lovable](https://lovable.dev/)** <!-- needs-research: confirm current Lovable URL --> (formerly GPT Engineer) — prompt-to-full-app, deploys to Vercel / Netlify, writes database-wired React with Supabase or similar.
- **[Framer AI](https://www.framer.com/ai)** <!-- needs-research: confirm current Framer AI URL --> — prompt-to-marketing-site inside Framer, with CMS, publishing, SEO, and interactions baked in.
- **[Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)** <!-- needs-research: confirm current Anthropic Artifacts support URL --> — the Claude-inside-chat sandbox that renders HTML, React, SVG, and Mermaid instantly. The throwaway-mockup tool with the shortest latency.

Each tool has a sweet spot and a point past which it becomes a liability. The chapter is about the **portfolio map** — the matrix a Founding Designer uses to pick the right tool for the current task, instead of forcing one tool to do everything and shipping something worse than the tools that exist.

This chapter covers four things.

- **Why the portfolio exists at all.** The founding-stage pressures that make a single-tool workflow insufficient.
- **The five-tool matrix.** What each tool does well, what it does badly, what fidelity it hits, who the output is for.
- **The decision rules.** Four questions that pick the right tool in under a minute.
- **The anti-patterns.** Common wrong picks and the cost they impose.

The subsequent chapters (02–03) go deep on each tool's workflow; chapter 04 picks up Cursor for the cases where prompt-driven prototyping is not the right move.

## Why the portfolio exists — the founding-stage pressures

A single prototyping tool was adequate in 2020. A Founding Designer could live inside Figma, produce clickable prototypes with the built-in interactive-component feature, hand off to engineering, and move on. That was a world in which:

- **Fidelity was linear.** Sketch → wireframe → lo-fi → hi-fi → clickable prototype. Each step cost roughly as much time as the one before it.
- **The audience was predictable.** Prototypes were shown to founders, engineers, and occasionally investors. All three accepted "this is a Figma prototype" as a valid artefact.
- **The code boundary was fixed.** Design handed Figma to engineering; engineering wrote the code. Nobody expected a designer to produce running TypeScript.

The 2026 pressures are different. The Founding Designer now operates against:

- **A compressed fidelity ladder.** A founder's daily expectation is that the designer can show a working prototype of a new idea in an afternoon, not a week. Figma's interactive-component mode is not fast enough for that; v0 and Lovable are.
- **Audiences that expect code.** Investors want to see a running demo at a browser URL. Engineers want to see JSX, not Figma. Customers in a research session want to click a real form, not tap a hotspot on a static frame. Each audience has a different fidelity sweet spot.
- **A moving code boundary.** Design-engineer-hybrid roles are proliferating; some founding designers ship components directly to the repo (via Cursor, see chapter 04), others hand off a spec. The boundary is now a business-model-and-skill decision, not a platform default.
- **AI as a productivity multiplier.** A designer not using AI tools is shipping noticeably slower than a designer who is. At founding stage that gap is the difference between surviving the next investor meeting and being replaced by a design-engineer hire ([chapter 07](07-ai-prototype-quality-audit-and-role-drift.md)).

The portfolio is the response: **five tools, each tuned for a different audience and fidelity level, picked deliberately per task.**

## The five-tool matrix

Each tool below is framed against four axes:

- **Audience** — who the output is for (engineer, founder, investor, customer, yourself).
- **Fidelity sweet spot** — the band where the tool produces usably-good artefacts; below or above this band it is the wrong pick.
- **Output type** — what you walk away with (a Figma frame, a React file, a deployed URL, an HTML snippet).
- **Lifespan** — how long the artefact is useful. Throwaway hours-to-days? Persistent as a starting point for production code? Permanent as a published surface?

### Figma Make — generative UI inside Figma

- **Audience:** yourself (early exploration), the founder (reviewing design directions).
- **Fidelity sweet spot:** lo-fi to mid-fi static frames with correct autolayout and variables.
- **Output type:** Figma frames that behave like hand-authored frames — editable, component-swappable, variable-aware.
- **Lifespan:** persistent inside the Figma file. The output is a starting point you edit further, not a disposable.

What it is for: **the first thirty minutes of a new feature**, when the question is "what could this look like" and the answer is best found by generating five different layouts and picking the one that is closest to right, instead of drawing one.

What it is not for: anything the founder will click through end-to-end. Figma Make outputs frames, not flows. If you need the thing to be clickable with real state transitions, reach for a tool that produces React (v0 or Lovable).

### Vercel v0 — prompt-to-React component

- **Audience:** engineers (reviewing the code that lands in the repo), designers themselves (iterating on a component), founders (seeing a tight slice work).
- **Fidelity sweet spot:** mid-fi to hi-fi component-level. A single Dialog, a single form, a single dashboard panel.
- **Output type:** React JSX using shadcn/ui, Radix primitives, Tailwind CSS. Pasteable into a repo configured with the same stack (see [mod-107 chapter 05](../mod-107-design-system-and-tokens-at-small-team-scale/05-shadcn-radix-tailwind-default-stack.md)).
- **Lifespan:** usually **the starting point for a production component**. The v0 output is edited further in Cursor or a code editor, aligned to the real token file, and shipped.

What it is for: **component-scoped prototypes** where the fastest path to a credible artefact is JSX, and the output needs to be shaped like code the engineering team will want to merge.

What it is not for: whole flows, whole apps, state management across screens, backend integration. v0 produces components, not applications. Try to push it past the component boundary and the output becomes a wall of mocked-data JSX that is more effort to clean up than to re-author.

### Lovable — prompt-to-full-app

- **Audience:** founders (reviewing a working slice of the product end-to-end), investors (seeing a demo they can click through at a browser URL), customers in research sessions (clicking a real form that saves real state).
- **Fidelity sweet spot:** mid-fi to hi-fi **flows** — multiple screens, routing, forms-with-state, often a wired-up Supabase backend.
- **Output type:** a deployed app at a Lovable URL, with a GitHub repo of the generated code.
- **Lifespan:** usually **throwaway after the moment it was built for**. The code is credible-looking but rarely production-grade; Lovable's output is best thought of as "a working demo" rather than "a starting point for the codebase".

What it is for: **end-to-end flow demos** when the discussion is about the product experience rather than any individual component. "What does the whole signup → first-value flow feel like" is a Lovable question.

What it is not for: production code. The Lovable output has the wrong defaults on authentication, data validation, error handling, and accessibility to ship at Series A; it will collapse under multi-user traffic and will not pass a security review. Treat it as a demo artefact.

### Framer AI — prompt-to-marketing-site

- **Audience:** founders (reviewing the marketing narrative), users and prospects (landing on the live site).
- **Fidelity sweet spot:** hi-fi marketing-site surfaces — hero, feature bands, pricing page, docs landing, blog index.
- **Output type:** a deployed Framer site at a custom domain, with a CMS, SEO, interactions, and analytics.
- **Lifespan:** persistent. The Framer site is usually **the actual production marketing site** of the founding-stage startup until Series A, at which point some teams move to Next.js or Astro (see [mod-111](../mod-111-marketing-site-and-content-design/)).

What it is for: **shipping the marketing site in a week** when the product is still finding its voice and the Founding Designer is the only one with time to write hero copy, iterate layouts, and publish updates. Framer AI accelerates the "design the first version" phase; Framer the tool handles everything after that.

What it is not for: the product app. Framer is a marketing-site platform; it is not a React app framework. Trying to build authenticated product surfaces on Framer is an architectural dead-end.

### Anthropic Artifacts — throwaway HTML/React mockups

- **Audience:** yourself (sanity-checking an idea in a conversation with Claude), the founder on a Slack thread ("quick mockup of what I mean").
- **Fidelity sweet spot:** lo-fi to mid-fi, single-file, single-screen.
- **Output type:** an HTML, React, SVG, or Mermaid-diagram artefact rendered inside the Claude conversation.
- **Lifespan:** minutes to hours. The artefact exists to communicate a specific point in a specific conversation, and is deleted or forgotten as soon as that conversation moves on.

What it is for: **the throwaway mockup inside a decision conversation**. "Would the primary action work better in the top-right or the bottom-right?" is a question Artifacts can answer in sixty seconds with a side-by-side render. The artefact is the argument's evidence, not a durable deliverable.

What it is not for: anything that leaves the conversation. Artifacts are not meant to be exported, versioned, or shipped. If the sketch becomes the starting point for a real prototype, move it to v0, Lovable, or Figma Make immediately.

### Matrix summary

| Tool | Audience | Fidelity | Output | Lifespan |
| --- | --- | --- | --- | --- |
| **Figma Make** | Self, founder | Lo-fi to mid-fi | Figma frames | Persistent in file |
| **Vercel v0** | Engineers, self, founder | Mid-fi to hi-fi, component-scope | React / shadcn JSX | Starting point for production |
| **Lovable** | Founder, investor, customer | Mid-fi to hi-fi, flow-scope | Deployed app URL + repo | Throwaway after the demo |
| **Framer AI** | Founder, users, prospects | Hi-fi, site-scope | Deployed Framer site | Persistent — often the real marketing site |
| **Anthropic Artifacts** | Self, conversational | Lo-fi to mid-fi, single-screen | Inline HTML / React / SVG | Minutes to hours |

Two tools missing from the table that are worth flagging:

- **[Uizard](https://uizard.io/)** <!-- needs-research: confirm current Uizard URL --> — prompt-to-wireframe. Positioned similarly to Figma Make but outside the Figma file. Usable, but the Figma-native workflow is almost always the better pick for a designer who already lives in Figma.
- **[Galileo AI](https://www.usegalileo.ai/)** <!-- needs-research: confirm current Galileo AI URL and status; the market has consolidated rapidly --> — prompt-to-high-fidelity-screen. A direct competitor to Figma Make with a different fidelity target. Worth monitoring, not necessarily a core portfolio entry.

The market is still consolidating. Expect 2027 to look different; the portfolio idea persists even as individual tools come and go.

## The decision rules — four questions

In practice, picking a tool takes less than a minute if you ask four questions in order.

### Question 1 — who is the audience?

- **Engineers → v0 or Cursor.** The audience expects JSX.
- **Founder → Figma Make, v0, Lovable, or Artifacts** depending on question 2.
- **Investor or external viewer → Lovable (for product), Framer AI (for marketing site).** The audience expects a browser URL they can click.
- **Customer in research → Lovable or Figma clickable prototype.** The audience needs to click through a flow.
- **Yourself → Figma Make (persistent), Artifacts (throwaway).** No external audience; pick on lifespan.

### Question 2 — what is the fidelity target?

- **Lo-fi (sketch-like) → Artifacts or Figma Make.**
- **Mid-fi (realistic but static) → Figma Make or v0.**
- **Hi-fi (feels real, interactive) → v0 (component) or Lovable (flow) or Framer AI (site).**

### Question 3 — what is the scope?

- **Single component → v0.** Everything else is overkill.
- **Single screen → Figma Make or Artifacts.**
- **Multi-screen flow → Lovable.** The only tool with routing and state.
- **Whole marketing site → Framer AI.**

### Question 4 — does the output need to survive?

- **Yes, as production code → v0 or Cursor** (chapter 04). The output is edited into shape.
- **Yes, as a persistent Figma artefact → Figma Make.**
- **Yes, as a live site → Framer AI.**
- **No, throwaway → Artifacts or Lovable** (the Lovable repo is usually thrown away even when the hosted URL sticks around for a week).

### Worked example — the morning of a new feature

Founder, Monday morning: "I want us to add a 'projects workspace' to the product. Can you have something I can look at by end of day?"

Applied questions:

1. **Audience** — the founder, this afternoon. Later today, probably the two engineers.
2. **Fidelity** — mid to hi. The founder wants to react to real-looking content, not a wireframe.
3. **Scope** — a flow (list view → detail view → create flow). Multi-screen.
4. **Survive** — ambiguous. The afternoon demo is throwaway; the handoff to engineering wants real JSX.

The portfolio answer:

- **9:00–10:00** — Artifacts conversation with Claude, exploring four different layouts of the workspace list. Pick the one closest to right.
- **10:00–12:00** — Lovable prompt to produce the full three-screen flow, deployed. Share the URL with the founder.
- **13:00–14:00** — founder reacts, asks for two layout changes. Iterate in Lovable.
- **14:00–16:00** — **Separately**, in v0 (or Cursor), author the two components the engineering team will actually use: `ProjectList.tsx` and `ProjectCard.tsx`. Pull the design decisions from Lovable, re-express them against the real token file and shadcn primitives.
- **16:00–17:00** — share the v0 components with engineering, share the Lovable URL with the founder. Two artefacts, two audiences; neither one is the other's output.

The anti-pattern: trying to ship one artefact to both audiences. The Lovable URL is the wrong thing to show engineers (code quality is wrong); the v0 components are the wrong thing to show the founder (there are no screens, just components).

## Anti-patterns — common wrong picks

Four patterns the founding designer should recognise and avoid.

### "I'll just do the whole thing in v0"

v0 is a component tool. Multi-screen flows in v0 become a tangle of mocked-data arrays and state hooks that are more confusing than a Lovable app or a Figma clickable prototype. If the question is "what does this flow feel like," v0 is the wrong tool.

The specific failure mode: the v0 output has the right component shape per screen but no coherent navigation or state model. Engineers look at it and ask, "why is there a `useState` for login status in every screen's file?"; the founder looks at it and asks, "why does the project-list screen not actually open when I click a card?"

### "The Lovable code is the starting point for production"

Lovable produces running apps with working-looking code. The code is almost never the right shape for a production codebase — the data model is a sketch, the authentication is a sketch, the error handling is a sketch, and the accessibility is weak. **Treat Lovable output as a demo**, not as a starting point.

The exception: when Lovable happens to generate a specific component or layout that is cleaner than what you would write by hand, lift that one piece into the real repo and rebuild it against your tokens and primitives. Do not import the whole Lovable repo.

### "Framer is for everything, we don't need Next.js"

Framer AI is for marketing surfaces. The moment the product needs authenticated users, server-side logic, or anything resembling a real database, Framer is the wrong platform. The founding-stage trap is shipping the marketing site on Framer, then trying to also ship the product on Framer because "we already have one site". Separate the surfaces; use Framer for marketing, use Next.js / your app framework for product.

### "Figma Make is as good as drawing it myself"

Figma Make's lo-fi output is close to what a fast designer would draw in twenty minutes, so it is tempting to use it for everything. The failure mode: the designer stops thinking about layout decisions and starts accepting whatever Figma Make generated as the layout. The output is plausible; it is not necessarily *right*.

The discipline: treat Figma Make as a **first-draft generator**, not a decision-maker. Generate five variants, pick the one closest to right, and then redraw it by hand. The redraw step is where the design decisions are actually made; without it, you have delegated the design to the tool.

### "Artifacts is the main design tool now"

A founding designer who has started doing all their design thinking in Claude conversations, with Artifacts as the rendering surface, has lost the persistent artefact layer. There is no Figma file to hand off, no component library to reuse, no history of what was decided. Artifacts is **conversational**; its outputs are transient by design.

The healthy pattern: use Artifacts for throwaway exploration inside a conversation, then move the surviving idea into Figma or v0 as soon as it survives the conversation.

## The portfolio over time — expect it to change

The five tools named in this chapter will not be the same five tools in 2028. Figma has signalled aggressive AI investment ([Config 2024 and 2025 announcements](https://config.figma.com/)) <!-- needs-research: confirm current Config URL and that Figma Make / AI roadmap coverage is public --> and may absorb much of what Figma Make and Lovable do today. Vercel is pushing [v0](https://v0.dev/) <!-- needs-research: confirm current v0 URL --> deeper into full-app territory. Anthropic has been building more into [Claude Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) <!-- needs-research: confirm current Claude Artifacts support URL --> including code execution. The exact portfolio will shift.

The portfolio *idea* — different audiences, different fidelities, different lifespans; pick the tool per task; do not force one tool to do everything — is the durable skill. Learn the current five tools deeply enough to use them well; be ready to replace one or two per year.

### A once-a-quarter audit

Every ninety days, do a thirty-minute audit:

- **Which tool did I actually use this quarter?** Count prompts or projects. If a tool has had zero use for a quarter, consider dropping it.
- **Which tool keeps producing frustrating output?** A tool that routinely produces output I have to redo is a tool whose role in the portfolio is wrong, or whose quality has slipped.
- **Which tool is on the industry's lips?** Scan [Config](https://config.figma.com/), the Vercel blog, and the one or two founder-designers whose output you track. A new tool that shows up in three sources in a quarter is worth a half-day evaluation.

The audit is not about chasing shiny; it is about keeping the portfolio in alignment with the current month's work. A tool stays in the portfolio only if it earns its place.

## What NOT to carry at this chapter's altitude

- **Figma Make and v0 workflow depth** — chapter 02.
- **Lovable / Framer AI / Artifacts workflow depth** — chapter 03.
- **Cursor and the design-engineer boundary** — chapter 04.
- **Dev Mode, spec docs, acceptance review, the handoff contract** — chapter 05.
- **Plugins, Figma widgets, Vercel AI SDK UI reference** — chapter 06.
- **Mollick co-intelligence, prototype-quality audit, role drift** — chapter 07.

## Summary

- The 2026 Founding Designer runs **a portfolio** of five AI-prototyping tools — Figma Make, Vercel v0, Lovable, Framer AI, Anthropic Artifacts — because no single tool covers the required audience × fidelity × scope × lifespan matrix.
- **Pick the tool per task** using four questions: who is the audience, what fidelity, what scope, does the output need to survive.
- **Each tool has a sweet spot and a liability edge.** v0 is for components, not flows. Lovable is for flow demos, not production code. Framer AI is for marketing sites, not product apps. Figma Make is a first-draft generator, not a decision-maker. Artifacts is conversational, not persistent.
- **Recognise the anti-patterns** — "the whole app in v0", "ship Lovable's code", "everything on Framer", "Figma Make is the design", "Artifacts is the main tool". Each one trades a short-term win for a long-term cost.
- **Audit the portfolio quarterly.** The specific five tools will change; the portfolio skill is durable.

Chapter 02 picks up the first two tools in depth — **Figma Make and Vercel v0** — how to prompt them well, where they fail, how to land their outputs cleanly.
