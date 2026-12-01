# Scope Compression and Gall's-Law Simple-System-First

## Why this chapter

The single most common zero-to-one failure for a Founding Designer is not *bad* design; it is *too much* design. The team ships a first surface that tries to prove four product bets at once: the discovery UX, the value loop, the pricing moment, and the brand voice — none of them at a fidelity a user can read against. Users see a landing page, poke at two tiles, and leave. The design is "not wrong" in any specific place, but it did not force the team to pick which bet it was actually testing.

The antidote is **scope compression** — deliberately shrinking the surface until the one thing the MVP must prove is unambiguous. Compression at this stage is not a cost-saving reflex. It is the mechanism by which the product becomes *readable* to its first users and to its own founding team. This chapter grounds that discipline in three primary references: John Gall's observation about simple vs. complex systems, Eric Ries's working definition of an MVP, and the founder-stage framing of the "core bet" from Paul Graham and Marty Cagan. It then applies that to the concrete artifact a Founding Designer ships: the one-page MVP.

## Gall's Law and why zero-to-one systems have to start simple

John Gall, in *Systemantics* / *The Systems Bible* ([overview](https://en.wikipedia.org/wiki/John_Gall_(author))), stated what has become a widely cited empirical observation about complex systems:

> *A complex system that works is invariably found to have evolved from a simple system that worked. A complex system designed from scratch never works and cannot be patched up to make it work. You have to start over with a working simple system.*

Gall was writing about organisational and technical systems in general; the observation reads just as cleanly against a zero-to-one product surface. A complex product surface cannot be *reasoned into existence*. It has to be *grown* from a simpler surface that already demonstrably does one thing the user values. Founders who try to leap over that step — "we will design the full suite and then compress it later" — regularly ship complexity that is never patched into something users accept.

The practical consequence is a rule the Founding Designer should treat as near-absolute at pre-product-market-fit stage: **start with the smallest surface that could plausibly do the one job the user hired the product for, and hold that surface stable long enough to see whether the job gets done.** Everything else — settings, team features, admin panels, usage dashboards, onboarding fanciness — is a candidate for the backlog, not the MVP.

This is not a counsel to ship something ugly or careless; a simple system is not a lazy system. A simple surface still has to meet Nielsen's heuristics (covered in [chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md)), still has to afford its action clearly (covered in [chapter 03](03-affordances-signifiers-and-modern-saas-patterns.md)), and still has to cover its states (covered in [chapter 05](05-information-architecture-flow-and-state-coverage.md)). Gall's Law is about *scope*, not *quality*.

## The MVP as Ries defined it

[Eric Ries's working definition of MVP](http://theleanstartup.com/) is unambiguous and worth re-reading before every scoping conversation:

> *A minimum viable product is that version of a new product which allows a team to collect the maximum amount of validated learning about customers with the least effort.*

Three load-bearing words in that sentence are routinely dropped in practice:

- **Validated** — learning the team has evidence for, not learning the team feels confident about. The MVP exists to *test a hypothesis*, not to *demonstrate a product*.
- **Learning** — the output is a learning, not a user. Whether the surface acquired a customer is one kind of outcome; whether the surface answered "do customers in segment X verify the AI output before they share it?" is another. The MVP has to be designed to produce the second kind of answer.
- **Least effort** — the measure of a good MVP is not how much of the product it ships, but how little it ships *while still producing the learning*. This is the operational bite of Gall's Law.

A common dysfunction is to extend "MVP" to mean "the first version we are willing to show." That is a *launch*, not an MVP in Ries's sense; it may happen to also be an MVP but only by accident. The discipline is to be able to name the single learning the surface is supposed to produce and to show how every element on the surface contributes to that learning or deserves to be cut.

## The "core bet" — the hypothesis the MVP exists to test

Both Paul Graham ([How to Start a Startup](https://paulgraham.com/start.html)) and Marty Cagan ([*Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) / [SVPG articles](https://www.svpg.com/articles/)) converge on the idea that a pre-PMF product has exactly one *core bet* at any given moment — the one hypothesis that, if invalidated, would change the entire company's direction. For an AI startup the core bet is usually one of:

- **A capability bet.** *The model is now good enough at X that the product can reliably do Y.* Example: "GPT-grade models are now good enough at reading long contracts that a small team can trust them to find the three risk clauses." The MVP tests whether the capability is real-world reliable at a bar a specific buyer will pay for.
- **A workflow bet.** *A specific workflow gets 10× cheaper or faster if the AI holds this step.* Example: "SDR follow-up emails are 10× faster to draft when the AI reads the thread and proposes three variants." The MVP tests whether the workflow re-shape is actually adopted, not just functional.
- **A trust bet.** *A buyer segment that would not previously trust AI for task X will trust it when the product shows source citation and provenance in a specific way.* Example: "Compliance teams will trust AI summaries of regulations when every claim is cited back to the regulatory paragraph." The MVP tests the trust architecture, not the summary.
- **A distribution bet.** *A specific go-to-market motion reaches a specific buyer before incumbents do.* Example: "Prosumer designers who already use Figma will adopt a Figma plugin AI feature before Figma itself ships the equivalent." The MVP tests whether the distribution channel converts.

An MVP that tries to prove all four is not an MVP; it is a product strategy slide wearing an MVP as a disguise. Your job as Founding Designer is to be able to say which one the surface in your Figma file is testing. If the CEO cannot name the core bet without hedging, the surface has probably not been compressed enough. Asking "what is the core bet?" in the Monday kickoff ([mod-101 chapter 02](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md)) is a legitimate design-defense move.

## What "one-page MVP" means in practice

A **one-page MVP** is the shape the compressed surface usually takes at founding stage. "One page" is literal in the first instance — a single scrollable web view, often with a single primary action — and figurative in the second — a surface that, however many routes it eventually spans, holds one bet and one job per route. A one-page MVP has these properties:

- **One primary action per screen.** The primary action is the button the user would hit if they wanted to make progress on the job they hired the product for. Secondary actions are allowed but visually quieter. If you cannot name the primary action without reading the design file, the compression failed.
- **No settings UI unless a setting is load-bearing on the core bet.** Settings surfaces are a chronic over-ship. Almost every pre-PMF product has them; almost none need them in the first MVP. The exception is a setting whose value is the thing being tested (e.g., a "model selector" if the core bet is that letting users choose the model changes adoption).
- **One onboarding path, not three.** No "sign up with company email, or Google, or GitHub, or SSO." Pick the one that reaches the intended first buyer and ship it. Alternative auth paths are a Day-2 concern.
- **One empty state that teaches the job.** Covered in detail in [chapter 05](05-information-architecture-flow-and-state-coverage.md); mentioned here because the empty state does more work in a compressed MVP than any other screen.
- **One monetisation surface, if any.** Either the product is free during the MVP and monetisation defers to [`mod-110`](../mod-110-pricing-onboarding-and-activation-design/), or there is one simple pricing surface. "Free, pay-as-you-go, team, enterprise" is not a pricing surface for an MVP; it is a mature product's.

The visible restraint is counter-intuitive. A designer whose instincts were trained on mid-stage SaaS will keep wanting to add the navigation sidebar, the settings menu, the second CTA. Each addition is individually sensible; collectively they produce the "too much design" failure mode above.

## The compression method — three passes

A reliable method for producing the one-page MVP from a messier starting point is three passes over the current surface spec, each with a single question.

### Pass 1 — "what is the one job this page exists to do?"

For every screen or route in the proposed MVP, write — in one sentence — the job the user hired the product for *on this screen*. If you cannot write the sentence, the screen is either (a) a dependency of another screen (fold it in) or (b) scope that does not belong in the MVP (cut it). Target: shrink the route list by at least 40% in pass 1.

Worked example. Suppose the starting surface for an AI legal-summary tool is:

1. Landing page
2. Signup / login
3. Document upload
4. Processing / progress screen
5. Summary view
6. History
7. Settings
8. Billing
9. Help

After pass 1 you should be left with roughly: landing, signup, upload, summary. Processing folds into upload (as a loading state). History, settings, billing, help defer to Day 2 unless one of them is load-bearing on the core bet (billing might be, if the bet is pricing-based). Nine routes down to four is typical.

### Pass 2 — "what is the primary action on this page?"

For each surviving route, identify the single primary action. The primary action is not what *you* think is most important; it is what the user is trying to do. On the summary view in the example above, the primary action is probably *jump to source paragraph* (if the core bet is a trust bet) or *export summary* (if the bet is a workflow bet) — which one depends on which bet. Choosing differently here is not a style decision; it is a product-direction decision.

Secondary actions are allowed on the page but must be visually quieter — typically a subdued button or icon-only affordance. More than two secondary actions per screen is a signal you have not actually compressed.

### Pass 3 — "what would break if we cut this?"

Walk every remaining visual element and ask: if we removed this today, what specifically would fail? If the answer is "it would look a bit empty," cut. If the answer is "users would not know what to do next," keep. If the answer is "the CEO wanted it there," surface the conversation — not to be adversarial, but to get the CEO to re-defend the element against the core bet. Chesky's [Founder Mode](https://paulgraham.com/foundermode.html) reality is that the CEO *will* reach into the design file; the Founding Designer's move is to make the cut-vs-keep conversation easy for them to have, not to pre-emptively agree with their last comment.

Pass 3 is the hardest. Most designers trained in mid-stage orgs have internalised "complete" as the default; compression asks you to internalise "necessary" instead. Expect to go through pass 3 twice before the surface is actually one-page.

## Three compression anti-patterns

### 1. "We'll just put it behind a feature flag"

The team agrees the second feature is out of scope for the MVP but commits to shipping it behind a flag "so we have it when we need it." The flag is turned on for a specific demo three weeks later, which starts a new conversation, which adds a second primary action to the surface, which absorbs a sprint. The flag erased the compression. If a feature is not in the MVP, do not build it until the MVP learning is in; feature flags are a tool for *gradual rollout of already-built features*, not for *having features ready to roll out when someone changes their mind*.

### 2. "The admin surface is separate so it doesn't count"

A fully-featured admin / team-management / settings surface does count toward the complexity of the MVP, because it absorbs engineering time that could be spent sharpening the primary surface and because it signals to users a level of product maturity that the primary surface will then fail to live up to. If the admin surface is separate and the core bet is unrelated to admin, defer it.

### 3. "We need the full brand system up front"

The team rebrands at launch; the brand work absorbs three weeks; the launched surface is beautifully branded and does not test its core bet. [`mod-106`](../mod-106-founding-stage-brand-identity/) covers founding-stage brand work; the overall sequencing is that the brand system supports the product surface, not the other way around. For the MVP, ship with a *working* visual system (often shadcn + a defensible colour palette — see [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/)) and let the full identity land after there is a core-bet learning to decorate.

## What NOT to carry at this chapter's altitude

Two things to defer:

- **How the heuristics apply in detail** — that is [chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md).
- **How to handle AI-specific UX surfaces** (confidence, citation, streaming, refusal) — those are [`mod-104`](../mod-104-ai-specific-ux-patterns/) and [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/). This chapter's scope is the *shape* of the MVP, not the AI-UX detail on individual components.

## Summary

- **Gall's Law:** a complex system that works evolved from a simple system that worked. Start with the simplest surface that could plausibly do the job.
- **Ries's MVP:** maximum validated learning for the least effort. The output is a learning, not a product.
- **The core bet:** at any given moment, one hypothesis — capability, workflow, trust, or distribution — the MVP exists to test. Name it before you design the surface.
- **One-page MVP properties:** one primary action per screen, no settings unless load-bearing, one onboarding path, one empty state that teaches the job, one monetisation surface.
- **Compression in three passes:** per-route job statement → primary-action naming → cut-vs-keep interrogation.
- **Anti-patterns:** flag-for-later features, large admin surfaces, premature brand systems.

[Chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md) picks up from the compressed surface and asks: now that the scope is small enough to be readable, how do Nielsen's ten usability heuristics ground the design decisions on the remaining surface — and where do they need to be re-grounded for AI products specifically?
