# Continuous Discovery at Founding-Team Scale

## Why this chapter

As a Founding Designer you *are* the research function. There is no UX researcher, no insights manager, and — until a PM is hired — no product manager running a separate discovery stream. If discovery does not happen inside your week, it does not happen at all. The usual failure mode is that a founding team either runs *episodic* research (one chunky "discovery sprint" between milestones, soon abandoned under schedule pressure) or runs *no* structured research (the founders talk to customers constantly but the learning never leaves their heads). Both produce the same symptom in month four: a roadmap of features nobody on the team can defend to the next investor because nobody wrote the evidence down.

Teresa Torres's *continuous discovery* practice — documented in her book [*Continuous Discovery Habits*](https://www.producttalk.org/continuous-discovery-habits/) and in the ongoing [Product Talk blog](https://www.producttalk.org/blog/) — is the operating rhythm that solves this at founding-team scale. It is specifically designed for a product trio talking to customers *every week*, not a dedicated research org. This chapter adapts it for the case where the "trio" is one designer plus one or two founders and nobody else.

## What continuous discovery actually is

Torres defines continuous discovery with three structural commitments. Any variant that keeps all three is honest; drop one and you are back to episodic research in disguise.

1. **Weekly touchpoints with customers.** Not quarterly, not "when we have time", not only in interview waves. A product trio talks to at least one customer per week, every week, in a format that lets them ask open questions. Torres treats *weekly* as the minimum cadence below which the practice stops working, because learning compounds — monthly cadence resets context each time.
2. **An opportunity solution tree (OST) as the living artifact.** A visual tree with the desired outcome at the root, discovered customer opportunities (needs, pains, desires) on the next level, candidate solutions branched off each opportunity, and assumption tests under each solution. The OST is updated every week; it is the public picture of what the team is learning and betting on.
3. **Assumption testing before build.** Each candidate solution is decomposed into its load-bearing assumptions (desirability, viability, feasibility, usability, ethics) and the riskiest assumption is tested with the cheapest-credible method before engineering builds the solution.

The OST, the cadence, and the assumption-testing habit are the three legs. You will see teams claim "continuous discovery" with one or two of them — that is marketing, not practice.

## The shape at founding-team scale

Torres's canonical shape is a *product trio* — product manager, designer, engineer — sharing discovery work. At founding stage, substitute:

- **The CEO** for the product-manager role, with the caveat that the CEO's attention is bursty and interrupt-driven (per [chapter 02 of mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md)). You cannot assume they will attend every touchpoint; you *can* require that they attend the weekly OST review.
- **The founding engineer / CTO** for the engineering role, with the same caveat. In practice they will attend the touchpoints where feasibility is the open question and skip the ones where desirability is.
- **You** for the designer role — and, because you are the only one whose job this fully is, for most of the operational load: scheduling the touchpoints, running the OST, writing the artifacts, filing the evidence.

That workload imbalance is real and it is the reason founding-designer discovery usually dies first. The compressions below are specifically designed to keep the practice alive with a single operator.

### Compression 1 — fold recruitment into the business

Dedicated recruitment is expensive at founding stage. Three legitimate substitutes:

- **Your existing waitlist / design-partner list.** If the CEO has been doing [Things That Don't Scale](https://paulgraham.com/ds.html), there is already a short list of 20–50 engaged users. Those are your pool. Reserve [User Interviews](https://www.userinterviews.com/) (covered in [chapter 05](05-research-tool-stack.md)) for the weeks where you specifically need people the CEO has *not* already talked to — to break confirmation bias.
- **Support / sales conversations.** The CEO's customer calls are already touchpoints; the discipline is to capture them in the research repository (Dovetail or equivalent — [chapter 05](05-research-tool-stack.md)) as evidence, not let them live only in the CEO's Slack DMs.
- **Analytics-sampled users.** Pull a sampled slice from product analytics (PostHog / Amplitude / Mixpanel — [chapter 04](04-small-n-analytics-and-session-replay.md)) of users who did or did not take a specific action, and reach out via the in-product email you already have.

### Compression 2 — the 60-minute weekly interview slot

Torres's recommended cadence is one interview per week. Put it on the calendar as a recurring 60-minute slot with a 30-minute post-interview synthesis block immediately after. The user in that slot rotates; the slot does not. If the slot falls through (recruited participant no-shows), the fallback is to watch one FullStory session replay from the preceding 7 days in that slot and treat it as a silent touchpoint. The point is that the *time* is reserved, so the practice survives weeks where you cannot find someone to talk to.

### Compression 3 — one OST, one bet

Torres demonstrates a tree with multiple parallel opportunities and multiple candidate solutions per opportunity. At founding stage, aggressively prune: **one desired outcome, three to five opportunities, one candidate solution under test per opportunity at any time.** The reason is attentional, not methodological — a founding team cannot run more than one or two parallel assumption tests per week without something being neglected. The OST remains a tree, but a pruned one.

### Compression 4 — the "founding trio" weekly OST review

Thirty minutes, same slot every week (Linear Method recommends the ritual be stable even if attendance fluctuates). Standing agenda:

1. What did we hear this week (5 min) — one or two most-surprising quotes or behaviours from the week's touchpoint.
2. What changed on the OST (10 min) — new opportunities added, pruned, re-ranked. Which solution hypothesis strengthened or weakened.
3. Which assumption are we testing next (10 min) — the single assumption the next week will attempt to invalidate.
4. What's the test (5 min) — the cheapest credible method (prototype, interview question, fake door, benchmark run).

The output of that 30 minutes is one Linear / Notion update of the OST and one Linear ticket for the week's assumption test. If the CEO cannot attend, the ticket still ships and they read async — the ritual's survival does not depend on perfect attendance.

## The opportunity solution tree in practice

An OST has four levels. Below is a concrete sketch for a hypothetical AI startup building an "AI meeting-notes agent for customer-success teams"; this is illustrative only — not a real product.

- **Desired outcome (root):** *Weekly active users convert from free trial to paid.*
- **Opportunities (customer needs / pains, discovered through touchpoints):**
  - "I don't trust the summaries enough to forward them to my director."
  - "Setup takes long enough that the first meeting of the day is already over."
  - "I can't tell what my team members have seen vs. not seen."
  - "The summary is good but the action items are generic."
- **Solutions (candidate bets):**
  - Under the trust opportunity: a per-sentence confidence + "jump to source" surface (ties into [`mod-104`](../mod-104-ai-specific-ux-patterns/) AI-specific UX patterns).
  - Under the setup opportunity: a 30-second calendar-import onboarding.
  - Under the action-item opportunity: role-specific templates learned from the first three meetings.
- **Assumption tests (under each solution):**
  - For the confidence surface: do CS managers actually click through to source when a sentence is low-confidence, or do they just delete low-confidence sentences? Testable with a Maze unmoderated prototype (see [chapter 05](05-research-tool-stack.md)) and a PostHog click-funnel.

The OST is not a plan; it is a *map*. Opportunities can be pruned when evidence shows they do not actually block the outcome. Solutions can be killed when their load-bearing assumption fails. The root outcome itself can change — but rarely, and only with the whole founding team in agreement, because changing the root outcome is a strategy change.

## Assumption testing — the five categories

Torres and Marty Cagan ([Inspired](https://www.svpg.com/inspired-how-to-create-products-customers-love/), [SVPG articles](https://www.svpg.com/articles/)) agree on roughly the same five assumption categories. For a founding-team AI product they map to:

1. **Desirability** — do users actually want this? Tested with interviews, concept tests, fake-door landing pages.
2. **Viability** — does this work for the business? (Pricing, legal, unit economics.) At founding stage, usually the CEO's decision, not yours; your interface is to surface the question.
3. **Feasibility** — can we build it, including the AI parts? For AI products this specifically means "does the model actually hit the required quality bar" — tested with an eval harness that the CTO owns, not a design prototype.
4. **Usability** — can users operate the surface? Tested with five-user usability tests ([chapter 03](03-five-user-usability-tests.md)).
5. **Ethics / safety.** For AI products, this is non-optional: refusal behaviour, hallucination risk, consent handling. Defers partly to [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) and [`ai-privacy-engineer-learning`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning); your interface is the UX surface and the public evidence trail ([chapter 06](06-evidence-to-decision-handoff.md)).

The rule Torres emphasises — and that is especially important at founding scale — is **test the riskiest assumption first**, where "riskiest" means "the one whose failure most invalidates the solution". Prototype-fidelity usability tests are relatively cheap and relatively low-risk; they are usually *not* the right first test for a new AI feature, because the real risk is desirability or AI-feasibility. Running the easy test first is a common failure mode.

## What NOT to carry at this level

Two bodies of research work defer sideways to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum):

- **Growth-loop research** — channel-fit experiments, viral coefficient measurement, referral loop design.
- **Lifecycle research** — churn-driver analysis, re-engagement campaign design, retention cohort modelling.

You will *see* evidence that touches these areas during your touchpoints — a user mentions how they heard about the product, or why they stopped using it. The discipline is to log that evidence in the shared repository (Dovetail) tagged for the GTM peer, not to try to own the growth or lifecycle response yourself. Your scope is the *design-ready evidence* — the evidence that lets you build a better surface. The *strategy* for growth and lifecycle is the GTM peer's.

## Three anti-patterns at founding scale

### 1. "Discovery sprint" between milestones

Two weeks of concentrated interviews before each big ship, nothing in between. This produces a mountain of unread transcripts and zero compounding learning — by the time you finish synthesising the previous sprint, the new sprint has started. The whole point of weekly cadence is that synthesis happens in small, continuous increments.

### 2. The OST that lives in one head

The OST is on a Miro / FigJam / Figma board that only you open. The founders have not seen it in three weeks. When the CEO asks "what are we learning?", you describe the tree instead of pointing at it. At founding scale the OST has to be in a link the whole team has in their sidebar, and the weekly update has to be announced in Slack / the shared channel — the artifact is public or it does not count. This is a special case of the *writing-forward operations* force from [mod-101 chapter 02](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md).

### 3. Confusing customer calls with discovery

The CEO is on five customer calls a week. That is not discovery; that is *sales*, which is a different conversation shape. Discovery interviews are structurally neutral — the interviewer is not trying to close, they are trying to understand. The compression is to *co-run* some of those sales calls (the CEO leads; you take discovery notes with explicit tags) and log the discovery-flavoured material in the repository. The rest of the sales calls stay in the CRM, not the research repo.

## Summary

- Continuous discovery, at founding scale, is **weekly touchpoints + an opportunity-solution tree + assumption testing before build.** All three legs or you are running episodic research.
- Compress Torres's trio shape for a single operator: fold recruitment into existing channels, reserve a weekly 60-minute slot even if the participant falls through, prune the OST aggressively, keep a 30-minute founding-trio weekly OST review ritual.
- Test the riskiest assumption first across the five categories — desirability, viability, feasibility, usability, ethics — not the easiest one.
- Growth-loop and lifecycle research defer to [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum). Your scope is design-ready evidence.

With the discovery cadence established, [chapter 02](02-jtbd-for-ai-products.md) picks up a specific lens for interpreting what you hear: Jobs-to-be-Done applied to AI products, where the AI version of a tool does different functional, emotional, and social jobs from its deterministic predecessor.
