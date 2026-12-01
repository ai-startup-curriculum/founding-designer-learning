# The Design-of-One Operating Contract

## Why this chapter

You have scope (chapter 01) and you have a cadence to live inside (chapter 02). The remaining question is the one most Founding Designers fail quietly on: *how do you actually operate as a design-of-one with the founding team?*

Specifically:

- Who decides on a design question, and how fast?
- Where is the decision written down?
- When something is async-reviewable and when it is not?
- How do you run design critique when there are no peer designers?
- How do you protect craft quality without turning into a bottleneck?

These are solvable, but only if you name them explicitly. Quietly carrying answers in your head produces disagreement that only surfaces at ship-time, which is expensive in a weekly-release cadence. This chapter walks through the five parts of what we call the **design-of-one operating contract** — the explicit, written agreement between you and the founding team about how design work gets made, reviewed, and shipped.

## Part 1 — the decision rights matrix

The most important artifact for the first 90 days is a one-page **decision rights matrix**. It names, per design-work class, who the Decider is, who is Consulted, who is Informed, and what escalation looks like. This is RACI framed for a founding team of 3–8 people, sized so you can hold the whole thing in your head.

A worked example — not a template to copy, but a shape to reason from:

| Design work class | Decider | Consulted | Informed | Escalation if stuck |
|---|---|---|---|---|
| Visual detail on a shipped surface (spacing, type, colour within the system) | Founding Designer | — | Engineers via Linear | — |
| Full-screen interaction on a feature inside the current bet | Founding Designer | CEO + feature engineer async | Full team at weekly review | CEO sync if blocked > 24 h |
| New feature not inside the current bet | CEO + Founding Designer jointly | Engineering lead | Full team | — |
| Pricing-page content and tier labels | CEO | Founding Designer, GTM peer | Engineering lead | Board review for any price change |
| Brand identity milestones (logo direction, type system) | Founding Designer with CEO sign-off | Founding team | Investors / advisors | CEO sync; external brand advisor if available |
| Marketing-site copy direction | CEO | Founding Designer | Full team | — |
| Component in design system (new or breaking change) | Founding Designer | Engineering lead | Engineers | — |
| Consent / privacy flow wording | `ai-privacy-engineer-learning` peer + legal | Founding Designer | CEO, engineering | Legal counsel if contested |
| Refusal / safety wording on dangerous actions | `ai-risk-engineer-learning` peer | Founding Designer | CEO, engineering | CEO + risk-eng sync |
| Accessibility baseline (WCAG 2.2 AA) interpretations | Founding Designer | Engineering lead | Full team | External audit if contested |

Two features of this matrix that matter more than the specific rows:

1. **Most rows have the Founding Designer as Decider.** This is the point of a design-of-one contract. If the CEO is the Decider on the shipped product surface in any detail, you are a pixel-pusher, not a Founding Designer.
2. **Each row has an explicit escalation path.** "Ask the CEO" is not an escalation — it is a hallway interruption. Escalation is a specific sync, scheduled.

Write this matrix *in the open* — Notion, GitHub, or a pinned Linear doc, not in a Figma file — and update it when a dispute surfaces a row you missed.

## Part 2 — the async / sync balance

Design review and design decisions live along a spectrum from fully async (Loom, written memo, Figma comment thread with decision tags) to fully sync (pairing on a screen, standing meeting). A design-of-one at a weekly-release cadence has to default toward async with deliberate sync exceptions, because sync does not scale and you are typically the limiting resource on it.

A working default:

- **Default async.** Every design decision begins its life as a short written artifact — a 1-page memo with Figma frames inlined, or a 3-5 minute Loom walkthrough with a single written decision prompt. This is readable in 10 minutes and reviewable at the reader's convenience.
- **Decision tags.** In the written artifact, each question that needs a decision is tagged in a consistent syntax that is searchable later. E.g. `DECIDE(@cofounder-name, by Thu AM): should pricing tiers be 3 or 4?`. The tag makes "what is open on this" machine-readable without rereading the whole memo.
- **Sync exceptions.** Three classes of design work merit synchronous handling:
  1. **Brand direction.** Taste-forward, non-verbal, needs physically-same-room feedback. Hard to critique over Loom because people cannot point at the thing.
  2. **Pricing-page architecture.** Business-sensitive enough that the CEO and (if present) a GTM peer want to be in the room to react.
  3. **A design that is about to ship and the Founding Designer is genuinely stuck.** Being stuck is a valid reason to break async; pretending you are stuck to get attention is not.
- **Never-sync.** Pure visual-detail review (padding, type sizing, colour steps) is never-sync. If it is generating meetings, the review is being used as proxy for a decision rights problem; fix the matrix instead.

Write the default in the operating contract, so a cofounder reaching for sync has to actively break the default and know they are doing it.

## Part 3 — design critique without peer designers

Design critique is the single hardest-to-replace practice when there are no peer designers. If you were trained in a design org, critique was the weekly ritual that held your work to a craft bar. In a design-of-one, the two defaults people try usually fail:

- **"I will critique myself."** You cannot. Your eyes adapted to the file hours ago. By critique time, you are missing what you would catch from a fresh perspective.
- **"The CEO will critique me."** The CEO will critique the *product* — which is useful, but not the same as critiquing the *craft*. A founder review will miss the type pair that is off, the spacing rhythm that broke, the state coverage you forgot.

Three practical substitutes, used in combination:

### 3a. Scheduled peer critique outside the company

Line up two or three peer Founding Designers, from other startups, who meet on a standing 45-minute call. Everyone brings one piece of in-progress work. The rules of the critique are explicit: **craft-first**, no strategy debates ("could the company instead…"), no re-prosecution of decisions already made. Tools like [Friends of Figma](https://friends.figma.com/) local chapters, Design Buddies, and Figma Config alumni networks are the fastest way to find the pool. First Round Review has written about similar founder-peer circles for CEOs.

### 3b. Delayed self-critique with a forcing function

The minimum viable solo-critique practice is: ship a screenshot (or Figma link) into a private notebook on day N, with a short note about what you think is right and wrong. On day N+3, re-open it and critique it as if someone else made it. This works *because* of the delay — your visual memory has reset. Make it a Thursday ritual, since Thursday is already the review slot in the weekly cadence.

### 3c. Component-level peer review from the frontend engineer

The frontend engineer who implements your design is *not* a craft peer, but they are a reviewer. They have opinions about affordance, state coverage, and what the UI feels like at interaction speed that you will not get from any other channel. Design the handoff so their feedback is a first-class input (chapter 108 of this curriculum goes deeper on this, through Figma Dev Mode and acceptance review).

None of these substitute for the kind of in-house design critique you get in a 20-designer org. They are *the design-of-one substitutes* and they are better than nothing — which, be honest, is the default a founding designer slides into without a contract.

## Part 4 — the craft-bar protection clause

The founder operating cadence (chapter 02) is high-interruption, weekly-release, writing-forward. Craft quality is routinely the first thing sacrificed to velocity. You need an explicit **craft-bar protection clause** in the operating contract — a small set of non-negotiable floors below which you will not ship, written up front rather than argued at release time.

A worked example:

- **Accessibility floor.** All shipped components meet WCAG 2.2 AA keyboard and contrast baselines. (You can waive on hidden internal-tool surfaces; you cannot waive on the marketing site or on paid-tier UI.)
- **State coverage floor.** Empty, loading, error, success, and permission-denied states are designed before the feature is "done." (You can defer low-probability degraded states.)
- **AI-specific baseline.** Every AI output surface has a confidence or uncertainty cue, a provenance / citation affordance where sources exist, and a cancel / stop-generation affordance on streaming (chapter 104 of this curriculum). No "demo-grade" exceptions on shipped surfaces.
- **Brand floor.** No ship uses off-system colour, type, or component variants that were not formally added to the design system that week.

Three things that make the clause actually hold:

- It is written *before* a specific ship is in question, so it is not a negotiation in the moment.
- It is short — four or five bullets. If it reads like a 20-item checklist, nobody reads it under pressure.
- It is treated by the Founding Designer the same way an engineer treats a test suite: broken state means stop and fix, not stop and argue.

## Part 5 — the legibility practice

The last part of the contract is less a rule and more a habit: every design decision you take generates a tiny public artifact. This is Stripe Press's *writing-forward operations* (chapter 02) applied to the design function.

Operationally this means:

- Every weekly cycle produces one **design cycle memo** — ≤ 1 page, posted in Linear or Notion, following the same shape every time: *What shipped. What was learned. What is proposed for next week. What is on hold.*
- Every structurally load-bearing decision (brand direction, pricing-page architecture, design system component promotion) produces a **design decision record** — ≤ 2 pages, posted in the same place, following a short template: *Context. Options considered. Decision. Trade-offs. Review date.*
- Every critique round produces a **critique note** — a short written summary of what was reviewed and what was concluded. Even if critique happened in a verbal 45-minute call, the output is written.

The reason this habit is non-optional is that it is what makes the Founder-Mode interruption *productive* instead of disruptive (chapter 02). When the CEO context-switches into your work at 10pm, the memo is the artifact that lets them get up to speed in 10 minutes rather than needing a sync tomorrow.

## Writing the contract

Combine the five parts into a single document at the start of the role (first two weeks). Put it in the same place your weekly design-cycle memo lives. The document template:

```markdown
# Design Operating Contract — [Startup Name]

## 1. Decision Rights Matrix
[The table from part 1, with your actual rows and names]

## 2. Async / Sync Defaults
- Default: async. Decision tags: `DECIDE(@name, by [date]): [question]`
- Sync exceptions: brand direction, pricing-page architecture, Founding Designer genuinely stuck
- Never-sync: pure visual-detail review

## 3. Critique Practice
- External peer circle: [names, cadence]
- Delayed self-critique: Thursday ritual
- Engineer-as-reviewer: handoff contract via Dev Mode

## 4. Craft-Bar Protection
- [Your 4–5 bullets]

## 5. Legibility
- Weekly design cycle memo: [link / location]
- Design decision records: [link / location]
- Critique notes: [link / location]

## Review
This contract is re-read on [date, ~60 days out] and updated.
```

The contract is not forever — it should be re-read every 60–90 days, because the company and the design surface are both changing fast. It *is* the single most useful artifact you produce in your first month.

## Summary

- The design-of-one operating contract has five parts: **decision rights matrix, async/sync defaults, critique practice, craft-bar protection, legibility.**
- The decision rights matrix defends your scope without requiring a confrontation per decision.
- Default async for review; break to sync only for brand direction, pricing architecture, or when genuinely stuck.
- Critique without peer designers runs on an **external peer circle + delayed self-critique + engineer-as-reviewer**, not any one of them alone.
- The craft-bar protection clause is short, pre-agreed, and treated like a test suite.
- Legibility (weekly memo, decision records, critique notes) is what makes Founder-Mode interruptions productive instead of disruptive.

Chapter 04 moves from *how you work* to *what you are working on* — the AI-startup design mandate across six surfaces, sequenced against pre-seed, seed, and Series A.
