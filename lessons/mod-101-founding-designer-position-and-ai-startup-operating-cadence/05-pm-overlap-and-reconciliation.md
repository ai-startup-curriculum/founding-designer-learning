# Reconciling PM-Shaped Work Before a PM Is Hired

## Why this chapter

Most AI startups do not hire a dedicated product manager until well into seed, often not until after Series A, and sometimes never. That work does not disappear — it lands on whoever is closest. At founding stage the two people closest are the CEO and the Founding Designer. The CEO carries the external-facing PM work (positioning, pricing, customer development on the business side, GTM strategy). The Founding Designer, by the shape of the work they already do (discovery, flows, roadmap bets, prioritisation per release, instrumentation), ends up carrying most of the *product-development-facing* PM work.

This chapter does three things:

1. Audits the overlap with [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) — the level-25 AI Workforce peer — so you know exactly which PM practices are in play.
2. Names which PM-shaped work you should **carry** pre-PM-hire, which you should **route to the CEO**, and which you should **leave open and flag** rather than quietly adopting.
3. Names the **transfer artifact** a Founding Designer leaves behind for a PM when one is finally hired — so the work you carried becomes a clean handoff, not a re-litigation of the past year.

## The AI-Augmented PM peer: what they cover

`ai-augmented-product-manager-learning` is a level-25 AI Workforce peer. Level 25 sits one step below level 30, which matters: it is a *specialist IC role*, hired at a scale of company where the product function has already been separated out from the founding team. At the founding stage, that role does not exist yet — but the practices the curriculum teaches are what the Founding Designer is about to step into. The headline surfaces the AI PM track covers are:

- **Product discovery** at founding-to-growth stage — much of the same Torres-style continuous discovery / JTBD / 5-user usability you already own in `mod-102` of this track.
- **Roadmap and prioritisation** — explicit frameworks (RICE, ICE, Now / Next / Later, opportunity-solution trees) for ranking what the team ships next.
- **Writing PRDs and product briefs** — the short, structured documents engineering ships against.
- **AI-specific product management** — picking the model, scoping eval sets, scoping evaluation of hallucination / refusal / failure modes from a *product owner* angle.
- **Metrics and instrumentation ownership** — not the dashboards (that is often data), but the question "which metric is this feature trying to move, and at what magnitude."
- **Stakeholder communication** — external customer calls, board updates on product, "PM for sales," "PM for support."

Each of these overlaps with Founding Designer work in a way the next sections tease apart.

## The overlap, surface by surface

The following table is the honest audit. For each PM practice, name whether it overlaps with the Founding Designer at all, what the pre-PM-hire default is, and when it should transfer out.

| PM practice (from `ai-augmented-product-manager-learning`) | Overlap with Founding Designer | Pre-PM-hire default | When it transfers |
|---|---|---|---|
| Continuous discovery (interviews, 5-user usability, JTBD) | High — essentially the same discipline Founding Designer learns in `mod-102` | **Founding Designer carries it.** You are the one running sessions and synthesising evidence. | Shared with PM after hire; PM owns the discovery cadence long-term. |
| Opportunity-solution trees | High — a design-visualisation of PM reasoning | **Founding Designer carries it.** Often the clearest-headed person in the room about what the solution options actually are. | Shared artifact; PM owns the tree after hire. |
| Written PRDs | Medium — overlaps with the design brief Founding Designer already writes | **Founding Designer writes a short design brief that covers the PRD slot** (1–2 pages: problem, user, non-goals, rough shape). Do not inflate to a full "PRD process." | PM takes over the PRD once hired; your design brief continues as a sibling artifact. |
| Prioritisation (RICE / ICE / Now-Next-Later) | Medium — you need this to answer "what ships this week" in the cadence of chapter 02 | **Founding Designer + CEO carry it jointly.** You bring the design-cost estimate; CEO brings the business-value lens. | PM owns prioritisation after hire; Founding Designer contributes design-cost estimate. |
| Model selection, eval-set scoping | Low for design — but at founding stage, the design-of-one is in the room when the model gets picked | **CEO + CTO own it; Founding Designer is consulted.** Your contribution is the UX constraints the chosen model has to live inside (latency, confidence surfacing, token budget for streaming). | PM owns it after hire; you remain consulted. |
| Metrics / activation-funnel instrumentation | High — because the PostHog / Amplitude / Mixpanel funnel is wired into the UI you ship | **Founding Designer carries the wire.** Chapter 110 of this curriculum teaches it. | Shared with PM; PM owns metric targets, Founding Designer owns the instrumentation surface. |
| Board / investor product updates | Low — this is CEO work | **CEO owns.** Founding Designer provides the shipped screenshots and the design appendix for the board deck. | CEO continues to own; PM may contribute content after hire. |
| Customer-facing roadmap communication | Medium — heavily coupled to the marketing site changelog you own | **Founding Designer + CEO share.** Design owns the shipped-feature changelog shape; CEO owns the "where we are going" narrative. | PM shares after hire. |
| Sales / support enablement (PM-for-sales) | Low — not Founding Designer scope | **CEO (or the sales lead when hired) owns.** Founding Designer provides screenshots and any demo assets. | PM owns after hire. |
| Pricing / packaging strategy | Low — out of Founding Designer scope | **CEO + GTM peer (`startup-product-gtm-curriculum`) own.** Founding Designer ships the pricing-page surface (chapter 110). | Stays with GTM / CEO after PM hire. |

Two patterns run through the table:

1. **Founding Designer carries the discovery and the surface-and-instrumentation of product development** — the things that look like PM work but are *closest to what a designer already does*.
2. **CEO carries the strategic PM work** — pricing, positioning, model selection, roadmap communication to investors — until hiring a GTM peer or a PM lets those transfer.

If your reality does not look like this table, name the drift explicitly in the operating contract (chapter 03) rather than letting it sit as an ambiguous "we figure it out."

## Three failure modes to avoid

### Failure mode 1: silently swallowing the PM job

This is the most common failure. Nobody says "you are the PM now"; it just becomes true in practice over a quarter. By month six you are writing six-page PRDs, running roadmap reviews, writing board updates, and the Figma files are being handed off to a design-engineer-hybrid because you no longer have time for them. You have been promoted into a role that does not exist and lost the one you were hired for.

The counter is simple: when a PM-shaped piece of work lands in your lap, name it as a PM-shaped piece of work in writing, in the decision rights matrix. If the matrix row says "Founding Designer + CEO," you are carrying it with eyes open. If it does not exist on the matrix, do not quietly adopt it — add the row, and have the conversation.

### Failure mode 2: refusing all PM-shaped work on principle

The opposite failure: a Founding Designer who refuses to touch discovery, prioritisation, or instrumentation because "that is PM work." At founding stage, there is no PM. The work does not get done, and you become the person who protected their Figma files while the product failed. The counter: accept that *pre-PM-hire you are carrying some PM-shaped work*, and prefer the parts where your design discipline is genuinely additive (discovery, opportunity mapping, instrumentation surface). Route the parts where your design discipline is not additive (pricing strategy, board communication) back to the CEO, who was going to do them anyway.

### Failure mode 3: PM-hire-as-demotion

When a PM is finally hired, the Founding Designer sometimes experiences it as a demotion — they lose the discovery seat and the roadmap seat and get pushed back into "just design." This is usually a legibility failure in the transfer. The counter: produce a transfer artifact (next section) that names what you were carrying, what you are now contributing to, and what you are handing over. If the transfer is well-run, the Founding Designer does not get demoted; they get *un-overloaded*.

## The transfer artifact

When a PM joins the company — whether that is at seed, between seed and Series A, or at Series A — produce a 1–3 page **PM transfer artifact**. It is the designer's gift to the incoming PM and the clearest way to make the handoff additive rather than an argument.

A working template:

```markdown
# PM Transfer Artifact — [Startup Name]

## 1. What I have been carrying
- Continuous discovery cadence: [rhythm, tooling, where the evidence lives]
- Opportunity-solution tree: [link]
- Design briefs (functioning as PRDs): [where they live, template used]
- Prioritisation inputs from design: [design-cost estimate practice]
- Activation-funnel instrumentation: [where the events are, where the dashboards live]
- Shipped-feature changelog: [link]

## 2. What the CEO has been carrying
- Pricing, packaging, positioning
- Model selection (with CTO)
- Investor / board product updates
- Customer-facing "where we are going" narrative

## 3. What was left open and needs you
- [Specific items that have been understaffed — usually: roadmap-as-artifact, deep metric instrumentation, PM-for-sales]

## 4. Interface going forward
- You own: [the list the new PM should expect to own]
- I own: [design surfaces per chapter 01 and chapter 04]
- We share: [discovery, opportunity-mapping, prioritisation, changelog]
- CEO still owns: [what they continue to own even after your hire]

## 5. Working rhythm
- Weekly design-cycle memo: [link]
- Design decision records: [link]
- Discovery evidence library: [link]
- The operating contract: [link]
```

The transfer artifact has three effects:

- **It makes the overlap legible.** The new PM sees what is already in motion and does not accidentally duplicate it.
- **It prevents demotion framing.** Both of you see exactly what you are handing over and what you are keeping.
- **It protects the craft bar.** By writing down *what you built the craft bar around*, you give the new PM a reason to protect it instead of relitigating it.

Produce the artifact *before* the PM's first week, not after. If the PM is being interviewed, you can even show it as part of the interview — it is strong signal of operating maturity.

## Summary

- `ai-augmented-product-manager-learning` is the level-25 AI Workforce peer whose practices the Founding Designer **partially** steps into pre-PM-hire.
- The split of pre-PM-hire PM-shaped work is clean: Founding Designer carries **discovery, opportunity mapping, design briefs functioning as PRDs, prioritisation inputs, and funnel instrumentation**; CEO carries **pricing / positioning / model-selection / investor communication**; the rest stays explicitly open.
- Three failure modes to avoid: **silently swallowing the PM job, refusing all PM-shaped work on principle, and treating PM hire as demotion.**
- When a PM is hired, produce a **1–3 page PM transfer artifact** that makes the overlap legible, prevents demotion framing, and protects the craft bar.

With chapter 05 closed out, you have the full module: the role (chapter 01), the cadence (chapter 02), the operating contract (chapter 03), the stage-sequenced mandate (chapter 04), and the PM-overlap reconciliation (chapter 05). The exercises in this module ask you to assemble these into artifacts you can apply to your actual role — real or hypothetical.
