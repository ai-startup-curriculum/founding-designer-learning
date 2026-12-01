# The Landing Page Hero and Conversion Pattern — Demo-First, Docs-First, Video-First, Request-Access vs. Self-Serve

## Why this chapter

The hero is the top 600 vertical pixels of the homepage and it does ninety percent of the conversion work on a cold visit. If the hero fails, the rest of the page is a graveyard — the visitor does not scroll to the FAQ because the first second told them they are on the wrong page. If the hero works, every other section of the homepage is a reassurance step on the way to the CTA, not an argument the visitor needs persuading by.

A founding-stage hero is small: a headline, a subhead, a visual, one primary CTA, usually a secondary CTA. Each of those has a decision behind it, and the decisions are coupled — the shape of the visual pins what the headline can say, and the shape of the CTA pins who the hero is for. Picking the shape first and then composing against it is the founding move; picking each element in isolation is why so many founding-stage sites feel generic.

This chapter walks four sections.

- **The three hero shapes.** Demo-first, docs-first, video-first — what each is good for, what each costs, and how to pick.
- **The CTA pair.** Request-access vs. self-serve, and the secondary CTA that matches.
- **The enterprise-vs-developer audience split in the IA.** Where the two audiences diverge and how to serve both from one homepage.
- **The feature band, social proof, and FAQ.** The three sections below the hero that reassure, not re-pitch.

[Chapter 01](01-marketing-site-surface.md) sets the broader site inventory this hero sits inside. [Chapter 03](03-docs-and-dx-surface.md) picks up where the "docs-first" hero funnels into. [Chapter 04](04-stack-decision.md) is the tooling behind the shape.

## The three hero shapes

Founding-stage AI-product homepages converge on three patterns, each coupled to a product shape. Pick one deliberately; most of the hero-design mistakes come from accidentally landing between two of them.

### Demo-first — the product does the explaining

**Shape.** Headline + subhead + a *live or near-live interactive demo* in the hero visual. The visitor can type into a prompt, scroll a canvas, or run a provided example. The CTA sits beside or below the demo.

**Why it works.** The product is shown, not described. A visitor who can type into the demo and see a plausible output in three seconds has already evaluated more than any set of adjectives could. Demo-first heroes scale best for products where a single interaction produces a visibly surprising outcome (image generation, text-to-speech, text-to-anything, instant analysis).

**When to use.** The product has a **single, legible interaction** that works in isolation. The output is visually or textually recognisable in under five seconds. The demo can run without an account (public endpoint, token-free trial, or a canned backend).

**When not to use.** The product's value depends on *context the visitor cannot bring* — an uploaded codebase, a connected CRM, a multi-step workflow. In those cases a demo-first hero always shows a toy example that undersells the product. Reach for video-first instead.

**Cost.** The highest build cost of the three. A public demo endpoint has a cost-per-request budget, an abuse-mitigation surface (rate-limits per IP, prompt-length caps, Turnstile or hCaptcha, content filter), a latency floor (one second or you lose the visitor), and an evergreen maintenance burden.

**Examples to observe (verify at authoring time).** The in-page prompt-and-output patterns on [OpenAI's homepage](https://openai.com/) <!-- needs-research: confirm OpenAI homepage shape at authoring time -->, [Claude on anthropic.com](https://www.anthropic.com/claude) <!-- needs-research: confirm Anthropic claude page shape -->, [v0.dev](https://v0.dev/) <!-- needs-research: confirm v0.dev hero shape -->, and image-generation sites like [Replicate](https://replicate.com/) <!-- needs-research: confirm Replicate hero shape -->.

### Docs-first — the proof is in the code

**Shape.** Headline + subhead + a *code snippet with a near-zero quickstart* in the hero visual. Usually syntax-highlighted, usually tab-switchable between languages (`curl`, `python`, `node`, `typescript`), usually a single `pip install` or `npm install` plus one function call that produces a result. CTA is "Read the docs" or "Get an API key".

**Why it works.** For developer-facing products the single most-persuasive signal is *the API shape in the visitor's preferred language*. A developer who can read the snippet in two seconds and think *that looks reasonable* has effectively agreed to try it. Docs-first heroes also pre-answer the evaluator's "do you have a real API" question without requiring a scroll.

**When to use.** Developer-first product, API or SDK is the primary interface, the surface being sold is the shape of the integration. If the product is sold to a non-developer and the API is a secondary surface, the snippet on the homepage is noise.

**When not to use.** Non-developer audience. The visitor cannot read the code and the snippet becomes visual clutter.

**Cost.** Moderate. The snippet needs to be authentic (runnable, current with the SDK version, consistent with the quickstart it links to), but it does not have a runtime cost like the demo. Keep the snippet short — six to twelve lines — and link to [the docs quickstart](03-docs-and-dx-surface.md) for the full version.

**Examples to observe.** [Stripe's homepage code snippet](https://stripe.com/) <!-- needs-research: confirm Stripe homepage hero shape -->, [Resend](https://resend.com/) <!-- needs-research: confirm Resend hero shape -->, [Supabase](https://supabase.com/) <!-- needs-research: confirm Supabase hero shape -->, [Anthropic's API page](https://www.anthropic.com/api) <!-- needs-research: confirm Anthropic API page shape -->.

### Video-first — a thirty-second recording of the real product

**Shape.** Headline + subhead + a *short, soundless-safe product recording* in the hero visual, autoplaying on loop or tap-to-play. The visual is the product being used end-to-end with a representative input.

**Why it works.** For products whose value comes from a *flow* (several screens, several interactions, a before-and-after), a video is the only way to show the shape in the hero. The video is not a slideshow and not a voiceover; it is a real recording, lightly edited, often sped up.

**When to use.** Multi-step workflow products, products that depend on connected data, products where the "before" and "after" are both necessary to show, products whose demo surface is too expensive to ship publicly. Also the fallback hero for when a demo-first embed is not feasible but the team has a strong product-recording asset.

**When not to use.** The team does not have a good recording. A slideshow-with-voiceover is worse than no video; it signals the product is not real.

**Cost.** Low-to-moderate for the shipping, but there is an ongoing freshness cost — the recording has to be re-shot every time the UI changes meaningfully, and it rots fast at founding-stage when the UI is changing weekly. Commit to re-shooting on a cadence (monthly at launch, then as the UI stabilizes).

**Examples to observe.** [Linear's homepage product recording](https://linear.app/) <!-- needs-research: confirm Linear homepage hero shape -->, [Arc Browser](https://arc.net/) <!-- needs-research: confirm Arc hero shape -->, [Cursor](https://cursor.com/) <!-- needs-research: confirm Cursor hero shape -->, [Granola](https://www.granola.ai/) <!-- needs-research: confirm Granola hero shape -->.

### Picking between the three

A workable founding-stage decision tree.

- *Does one interaction produce a recognizable output in under five seconds, and can we afford to ship a public demo endpoint?* → **demo-first**.
- *Is the audience primarily developers, with the API as the primary surface?* → **docs-first**.
- *Otherwise, especially for multi-step workflow products:* → **video-first**.

Avoid hybrid heroes (demo-plus-video, docs-plus-demo) at founding-stage. The hero has one job — tell the visitor what the product is in three seconds — and two visuals compete for that three seconds.

## The headline, subhead, and the one-sentence product definition

The hero visual is paired with words. Three slots, in order of weight.

### The headline

One short sentence or fragment. Ten to twelve words max; six is better. Names the **transformation the product delivers**, not the mechanism. Lead with the visitor's verb, not the product's noun.

- Good: *"Ship an AI agent to production in a weekend."*
- Good: *"Stop writing boilerplate SQL."*
- Weak: *"The leading agent orchestration platform."* (jargon, no verb, generic claim)
- Weak: *"AI-powered developer productivity."* (every startup claims this)

A test: can a visitor tell, from the headline alone, *roughly what the product does*? If no — the headline is a slogan; replace it with a definition and move the slogan to the subhead.

### The subhead

One to two sentences, 15 to 30 words total. Expands the headline with specifics — *what* the product does, *for whom*, *how it is different*.

A workable shape: *"<Product> is a <category> for <audience> that <specific capability>. <One-line contrast with the usual way>."* Example: *"Groundline is an agent-evaluation harness for teams shipping LLM features. Score, replay, and regression-test agent runs instead of grepping prod logs."*

Avoid the three common subhead failures.

- **Three adjectives in a row.** *"Fast, reliable, and secure."* Readers skip this.
- **Restating the headline.** If the subhead paraphrases the headline, delete one of them.
- **Hedging with "the easiest way to...".** Pick a sharper claim or pick a different claim.

### The product-category slot

Somewhere above the fold, often in a thin "pre-headline" strip or in the nav, the site names the **category** the product belongs to in words the visitor already knows. *"The agent evaluation platform."* *"A docs-site builder for AI products."* *"Vector database for RAG apps."*

This is the move that saves the visitor from having to infer the category from the hero. If the product is in a new or ambiguous category, naming the category costs a sentence and buys the visitor's orientation. Omitting it is only acceptable when the category is universally recognized (*"email for teams"*) and the headline carries the specificity.

## The CTA pair — request-access vs. self-serve

The primary CTA is the single biggest decision in the hero's conversion surface. Two archetypes, each with a distinct downstream surface.

### Self-serve CTA

*"Start free"*, *"Try it now"*, *"Get an API key"*, *"Sign up"*. Opens into a signup flow that gets the visitor to a usable product in minutes.

**When to use.** Product is ready for public self-serve traffic. The onboarding funnel ([mod-110 chapter 02](../mod-110-pricing-onboarding-and-activation-design/02-activation-funnel-first-session.md)) is built and tested. The team can absorb the support load of unvetted new users. Billing (free tier or payment capture) is wired.

**What it costs.** You will get a long tail of signup noise — bots, scrapers, drive-bys, abandoned accounts. The signal-to-noise on the funnel analytics drops. You need rate-limiting and abuse detection on day one.

**The surrounding surfaces.** Signup, verify-email, onboarding, aha-moment, upgrade — see [mod-110 chapters 02–03](../mod-110-pricing-onboarding-and-activation-design/02-activation-funnel-first-session.md).

### Request-access CTA

*"Request access"*, *"Join the waitlist"*, *"Get an invite"*. Opens into a short form (name, work email, company, "what are you trying to do?") that routes to a human, with an invite sent over the next few days or weeks.

**When to use.** The product is not yet ready for arbitrary traffic — compute is bottlenecked, the onboarding is still fragile, the team wants to triage signups to shape the early user base, or the product is enterprise-only at this stage. Also useful as a *stage-gate* before full self-serve launch: the waitlist is the first signal of real interest, the invites are a controllable throughput valve.

**What it costs.** The visitor who clicks "Request access" is leaving without product-value. The waitlist has to be managed (a dormant waitlist is worse than no waitlist — every un-answered form is a trust leak). Conversion from waitlist to real-user is much lower than from signup to real-user; plan the funnel accordingly.

**The surrounding surfaces.** The access form, the "we got your request" email, the invite email with a deadline, the first-session onboarding once invites are redeemed.

### Picking between the two

- Product is **not safe to open** yet (compute, trust-and-safety, support capacity, pricing not final): **request access**.
- Product is **ready and the funnel works**: **self-serve**.
- Hybrid: **request access for enterprise, self-serve for developer tier** — two CTAs in the hero, visually separated. See the enterprise-vs-developer split below.

The anti-pattern: *"Join the waitlist"* on a product that is already self-serve. Visitors who could have signed up today instead leave their email and wait forever. If the product is live, the primary CTA is signup.

### The secondary CTA

Paired with the primary CTA. Its job is to catch the visitor who is not yet ready to sign up but is willing to explore further.

- **"Read the docs"** — for developer-facing products. Pairs with any primary CTA. Drops the visitor into the quickstart.
- **"Book a demo"** — for enterprise-facing products. Pairs with request-access or with self-serve when there is a sales motion.
- **"See how it works"** — anchor link that scrolls to the feature band. The safest generic secondary.
- **"View on GitHub"** — for open-source products; a surprisingly strong signal of seriousness.
- **"Watch a 2-minute demo"** — scrolls to or opens a video.

Pick exactly one secondary CTA. Two is ambiguous; three turns the hero into a menu.

## The enterprise-vs-developer audience split in the IA

A common AI-startup failure mode: the product sells to both developers (who want to build) and enterprises (who want to buy), and the homepage tries to serve both with the same words. The result is a homepage that is both too technical for the buyer and too corporate for the builder.

The solution is almost always a **split-audience IA** that is legible from the homepage but has different destinations.

### Shape 1 — single homepage, two paths from the hero

Primary CTA for the dominant audience (usually developer: *"Get an API key"*), with a clearly-labelled secondary CTA for the other audience (*"For teams →"*, *"Enterprise →"*). The secondary routes to an enterprise-specific landing page that speaks a different language: no code, security-first, case studies, "contact sales".

The homepage is still developer-leaning; the enterprise page is the forwardable surface for the champion. This is the shape Linear, Vercel, and most developer-tools startups ship. Verify at authoring time: [Linear's enterprise page](https://linear.app/enterprise) <!-- needs-research: confirm Linear enterprise page URL and shape -->, [Vercel's enterprise page](https://vercel.com/enterprise) <!-- needs-research: confirm Vercel enterprise page URL -->.

### Shape 2 — audience-split from the nav

The top nav has two primary links early: *"Developers"* and *"Teams"* (or *"Developers"* and *"Enterprise"*). Each leads to a dedicated landing page. The homepage itself is a lighter overview that does not force the visitor into one language. Common on larger developer-tools sites.

For a founding-stage team, Shape 1 is almost always better — Shape 2 doubles the maintenance burden for marginal clarity.

### Shape 3 — one audience only

The honest founding-stage shape when the product has one *dominant* audience and the other is noise: only serve the dominant audience. A product with ten developer users and zero enterprise conversations should not have an *"Enterprise"* link in the nav. Shipping it signals a desire, not a reality, and wastes a nav slot.

### Where developer-language and enterprise-language diverge

A quick reference on the vocabulary swap, which is useful both for the homepage split and for the enterprise landing page.

| Developer language | Enterprise language |
|---|---|
| "Ship an agent in a weekend" | "Deploy AI capabilities at enterprise scale" |
| "Get an API key" | "Contact sales" |
| "Install the SDK" | "Integrate with your existing stack" |
| "View on GitHub" | "Review our documentation" |
| "Rate limits" | "Capacity planning" |
| "Open source" | "Flexible deployment" |
| "`$ curl ...`" | A security-and-compliance bullet list |
| "Join the Discord" | "Dedicated support channel" |

Neither language is better; they are tuned to different horizons. The IA failure is writing *one* homepage in a hybrid of both languages, which lands with neither audience.

## The three sections below the hero — feature band, social proof, FAQ

Below the hero, the homepage has three jobs: show the top features in a scannable band, prove the product is real, and pre-answer the common questions. In that order.

### Feature band

Three to five features, each with an icon or small illustration, a short heading, and two sentences. Not an exhaustive feature list; the top-of-mind capabilities for the dominant visitor.

- **Three features** when the product does one thing well and the band is an elaboration of that one thing. Best for focused products.
- **Four or five features** when the product's value depends on multiple capabilities working together. Resist going past five; the band becomes a list instead of a scan.
- **Each feature headline is a verb or a user outcome**, not a noun. *"Replay any agent run"* beats *"Replay"*; *"Ship to production with one CLI command"* beats *"Deployment"*.
- **Avoid icon-strip-only layouts** (six icons in a row with one-word labels). Scans fast, teaches nothing.

### Social proof

Three common shapes, often combined.

- **Logo strip.** Three to six customer or investor logos in a horizontal row. Works when the logos are recognizable to the visitor. See [chapter 01](01-marketing-site-surface.md)'s pitfall on unknown-logo strips.
- **One or two short testimonials.** Named user, named company, two-to-three-sentence quote. "Groundline's replay took my debugging loop from an hour to five minutes." — <Name>, <Title at Company>. The *named* part is load-bearing; anonymous quotes read as fake.
- **Metric callout.** "10,000+ agent runs replayed." "Trusted by teams at <three recognizable orgs>." Works if the metric is real and the number is meaningful; feels desperate when the number is small ("Over 50 users!") or vague ("Loved by thousands").

If there is no real social proof yet — no public customers, no recognizable logos, no strong testimonials — **omit the section entirely**. An empty social-proof strip is worse than none. Replace with a one-line "Backed by <known investor>" if that is true, or move straight to the FAQ.

### FAQ

Four to eight questions. Collapsed accordions (Radix `Collapsible` or [APG `Disclosure`](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) <!-- needs-research: confirm W3C APG Disclosure pattern URL -->), deep-linkable, 2–4 sentence answers.

The founding-stage homepage FAQ is a different beast from the pricing-page FAQ ([mod-110 chapter 01](../mod-110-pricing-onboarding-and-activation-design/01-pricing-page-surface.md)). It is weighted toward *do-I-care* questions, not *how-do-I-buy* ones.

- *What is <product>?* (yes, repeat the explanation; different readers scan different things.)
- *Who is it for?*
- *How does it compare to <common adjacent tool>?*
- *Do you store / use my data to train models?* (non-negotiable for any AI product.)
- *Can I self-host / use my own API keys?* (if applicable.)
- *What's the pricing?* (one-liner, link to `/pricing`.)
- *Is there a free tier?*
- *How do I contact you?*

**Each answer is forwardable.** Anchor-link each question (`#training-data`, `#self-host`) so the forwarder (see [chapter 01](01-marketing-site-surface.md)) can send `/#training-data` into a conversation.

## The footer

The founding-stage footer is quietly load-bearing. Four columns, visible from every page.

- **Product.** Pricing, Docs, Changelog, Security.
- **Company.** About (if real), Careers (if real), Contact.
- **Resources.** Blog (if real), Case studies (if real). If neither, omit the column.
- **Legal.** Terms, Privacy, DPA. Small, always present.

Plus the one-line brand mark on the left, the social icons on the right (X/Twitter, GitHub, Discord — only the ones that actually have activity), and the copyright line.

The footer is also where every "do you have a status page" and "where do I find your SOC 2" question terminates. Keep it tight; keep it populated; keep it pointing at surfaces that exist.

## Summary

- **Pick one hero shape** — demo-first, docs-first, or video-first — before writing the headline, and let that pin the rest of the hero.
- **The headline names the transformation**, the subhead names the specifics, the category name orients the visitor in two seconds.
- **Primary CTA is self-serve when the product is ready, request-access when it is not** — not the other way around.
- **The secondary CTA is exactly one**, chosen to catch the visitor who is not-yet-ready-to-sign-up but is willing to explore.
- **The enterprise-vs-developer audience split is handled with Shape 1 by default** at founding-stage — one dominant audience on the homepage, a dedicated enterprise landing page one click away.
- **The feature band, social proof, and FAQ reassure in that order** — they are not a re-pitch of the hero.
- **Omit any homepage section that cannot be filled honestly** — an empty social-proof strip or a fake-metric callout is worse than the section not existing.
- **The footer is the forwarder's map of the site** — four columns, populated only with real surfaces.

[Chapter 03](03-docs-and-dx-surface.md) picks up the `/docs` and DX surface that a docs-first hero funnels straight into and that the self-serve evaluator opens as their next click.
