# Depth Cap — What This Module Defers and How the Series-A Hire Inherits

## Why this chapter

Chapters 01–06 authored a founding-stage design system — one Figma library, one token file, one build, one component inventory, one `DESIGN_SYSTEM.md`, built on shadcn + Radix + Tailwind, informed by the seven public compare-points. A Founding Designer who ships this has delivered the system the first-year product needs.

There is a visible gap between what this track teaches and what a design-system engineer / design-tech-lead / design-ops hire at Series A or B produces. That gap is deliberate, and the Founding Designer needs to be able to articulate it. The alternative is building a Series-B-sized system at seed scale, which produces a predictable set of failures: the system becomes bigger than the product, the one person who maintains it becomes the bottleneck, and the first dedicated design-system hire throws most of it out and starts over anyway.

This chapter is the **scope fence**. It covers three things.

- **Where the Founding Designer stops.** The specific design-system disciplines — multi-platform multi-team architecture, versioned package distribution, governance and contribution models, visual-regression and token-contract CI, cross-brand theming — that belong to later roles.
- **How to defend the scope in a founder conversation.** The usual pressure points and the responses that keep the discipline from eroding.
- **The handoff.** When a design-system hire lands, what does the Founding Designer hand over, and how is that structured so a year of founding-stage work is not thrown out?

The chapter is short on purpose. Most of the discipline is in chapters 01–06; this one is the fence around them.

## Where the Founding Designer stops — by discipline

### Multi-platform, multi-team design-system architecture

A mature system — Polaris, Atlassian, Material 3 — has an architecture that answers questions like: *How does the design system version its primitives separately from its components?* *How is the system consumed by three different product teams in three different repos, each at a slightly different version?* *How is a breaking change coordinated across the Figma library, the React package, the iOS package, the Android package, and the documentation site?* *What is the governance model for a product team that wants to contribute a new component back to the shared system?*

Those questions have real answers; they also require headcount. The architecture is typically a design-system team of 5–20 people: 1–3 designers, 2–10 engineers, 1 writer, 1 PM, sometimes an accessibility specialist and a researcher.

**Why it is out of scope at founding stage.** There is one product, one repo, one platform (or two), one team. Multi-team architecture solves a problem a founding-stage team does not have. Attempting it produces machinery (versioned packages, cross-repo migration tooling, governance meetings) with no payload — no one is on the other side of the governance.

**Belongs to:** the first dedicated design-system hire (typically at Series B — somewhere between 10 and 30 people total across design + engineering, or when the product surface has split into two or more clearly distinct applications).

### Versioned package distribution

A founding-stage system lives in one repo. The design-system code is in `components/ui/` inside the product. There is no `@yourco/ui` npm package.

A mature system is distributed as a package: `@shopify/polaris`, `@atlaskit/button`, `@gitlab/ui`. Consumers (other product teams, open-source users) depend on it like any other library. The package has its own semver, its own release notes, its own breaking-change policy, its own test suite, its own CI pipeline.

**Why it is out of scope at founding stage.** A package exists to be consumed by something that is not the package's own repo. Until there is a second repo consuming your design system, the package layer is pure overhead: an extra build step, an extra `npm publish` dance, a version coordination problem between the package and the consumer that cost real time. Chapter 01 covered this directly — *one product, one repo, one components folder*.

The founding-stage shortcut if a second consumer appears (e.g., a marketing site that wants the product's Button component): copy the Button file into the marketing site's repo, and let the two drift until the drift matters. "Drift matters" is the trigger for extracting the package, not a predicted future.

**Belongs to:** the first dedicated design-system hire, when there is a real second consumer.

### Governance and contribution model

Polaris has [a contribution process](https://github.com/Shopify/polaris) <!-- needs-research: confirm Polaris GitHub repo URL and current contribution-guide location -->. Atlassian has a public governance model. Pajamas has an issue-and-MR workflow for external contributions. Governance is a Series B+ concern because it exists to distribute decision-making across a team; at founding stage the team is one or two people and the decision-making is already distributed (between the designer's brain and the engineer's).

**Why it is out of scope at founding stage.** Governance infrastructure without governance load is pure ceremony. A founding-stage system has no ceremony: the designer makes a decision, the engineer implements it or pushes back, one of them wins, the result is in the codebase by end-of-week. A formal RFC process for a component shape is almost always slower than just building the component and letting the result argue for itself.

**Belongs to:** the design-system hire, particularly when the system starts having two or more consumer teams that disagree about a component shape.

### Visual regression and token-contract CI

Mature systems ship visual-regression tests (Chromatic, Percy, Loki, reg-viz) that catch unintended visual drift. They ship token-contract tests that catch primitive renames breaking consumers. They ship accessibility-regression tests (axe, pa11y) that gate PRs on contrast and ARIA compliance.

**Why most of this is out of scope at founding stage.** Visual-regression testing produces hundreds of baselines a founding-stage team does not have the attention to triage. A single designer reviewing the Storybook once a week catches 90% of what Chromatic would catch, for 10% of the maintenance cost.

**Narrow exception:** running [axe-core](https://github.com/dequelabs/axe-core) <!-- needs-research: confirm current axe-core GitHub URL --> in a handful of unit tests on the most-used components is cheap, high-signal, and catches accessibility regressions that are otherwise invisible. Enable it; defer the full visual-regression suite to the first time an uncaught regression shipped.

**Belongs to:** the design-system hire, typically early in their tenure.

### Cross-brand theming and multi-tenant customisation

Some mature systems support multiple brands on the same codebase (M3's dynamic colour; Carbon / Fluent's tenant customisation; Chakra's prop-level theme overrides). This is rarely a founding-stage need.

**Why it is out of scope at founding stage.** A founding-stage product has one brand. Designing multi-tenant brand overrides before you have a second tenant is designing for a future you don't yet have, and the design will almost certainly be wrong for that future's actual shape.

**Belongs to:** the design-system hire, triggered by a specific enterprise-customer or white-label request that justifies the multi-brand architecture.

### DS-platform products (Supernova, Zeroheight, Specify)

[Supernova](https://supernova.io/), [Zeroheight](https://zeroheight.com/) <!-- needs-research: confirm current Zeroheight URL -->, [Specify](https://specifyapp.com/) <!-- needs-research: confirm current Specify URL --> and similar vendors offer design-system-as-a-platform products: hosted documentation sites, token-sync infrastructure, Figma-to-code pipelines. All are credible tools; all are also substantial commitments that lock a team into a vendor's data model.

**Why most of this is out of scope at founding stage.** The pipeline from chapter 04 (tokens in repo, Tokens Studio + Style Dictionary) is sufficient for 90% of founding-stage needs and uses only open-source + Figma. Adopting a DS-platform at founding stage ties the system to a vendor roadmap that does not need to be tied; the cost is paid now, the benefit is compounded later.

**Belongs to:** Series B+ where the ROI on a dedicated platform (hosted docs, non-engineer-friendly token editing, enterprise sync) justifies the subscription.

### Custom-illustration and design-system-as-brand systems

Polaris has illustrated empty states, Atlassian has illustration guidelines, Pajamas has an iconography system beyond simple glyph icons. These are brand surfaces as much as system surfaces, and they are expensive to maintain at scale.

**Why it is out of scope at founding stage.** Covered in mod-106 chapter 06; the founding-stage default is **no custom illustration beyond functional icons**. The design system inherits that scope decision.

**Belongs to:** the first brand / illustrator hire at Series B+ — see mod-106 chapter 06.

## How to defend the scope — the conversation

The pressure to build a bigger design system than the founding stage warrants comes from predictable directions. The responses:

- **"Our competitor has a public design system."** Response: "Our competitor is at [Series X]. Their design system is maintained by a team of [N] people. Ours is maintained by one, which is the right scale for the product size. Here is what we have (the five artefacts from chapter 01); here is what we deliberately do not have (package distribution, governance, visual-regression suite) and when each would turn on."
- **"We should open-source our design system."** Response: "Open-sourcing is a Series B+ decision. It costs headcount to maintain external contributors, answer issues, do coordinated releases. At our stage, the cost outweighs the benefit (which is almost never a seed-stage recruitment lever, despite how it feels in the moment). We can open-source at the point where it is a hiring differentiator — not before."
- **"We need Storybook / Chromatic / a docs site."** Response: "Storybook is a yes once we hit around 20 components (which we are). Chromatic is deferred until the first time a visual regression actually ships. A docs site beyond `DESIGN_SYSTEM.md` is Series B+ — before then, the Figma library and the markdown file are enough."
- **"The design system is unfinished."** Response: "The design system is small-on-purpose. It is the version one person can own. Here is the one-page scope defence [the exercise-06 deliverable]. We will revisit the scope at the first design-system hire, at the first multi-product expansion, or when a specific product need exceeds what the current system can do. None of those are true today."
- **"Shouldn't we match Polaris / Atlassian / Material?"** Response: "Those are the reference shapes we borrow from (chapter 06), not the targets we build to. They are maintained by teams 10–100× our size. Borrowing the component shape, the naming convention, and the documentation style is appropriate. Borrowing the scale is not."

The one-page **`DESIGN_SYSTEM.md` scope statement** from chapter 01 is the artefact that resolves most of these conversations. Write it once, refer to it every time, update it quarterly.

## The handoff — designing for the Series A hire

The second-most-common failure mode for a founding-stage system (after over-building) is **inheritance failure**: the first design-system hire opens the Figma library and the repo, cannot understand the decisions, and throws it out. A year of founding-stage work goes in the bin, and the new system is three quarters behind where it could have been.

The handoff is engineered. Four artefacts, each produced during the twelve months of the founding-stage engagement, together making the system inheritable:

### 1. `DESIGN_SYSTEM.md` — the brief + changelog + scope

Covered in chapter 01. The one file that answers:

- What is in the system (inventory).
- How is it named and structured (naming conventions).
- What changed and when (changelog).
- What is deliberately not here (scope defence).
- Who owns it.

A design-system hire's first day is reading this file. If it answers their first thirty questions, the handoff is well underway.

### 2. The token file and the Tokens Studio / Style Dictionary pipeline

Covered in chapters 03 and 04. The handover is the three files in `tokens/`, the Style Dictionary config, and a Tokens Studio setup the new designer can log into. The round trip in chapter 04 is the proof: the new designer should be able to make a token change and see it in both Figma and the compiled CSS within an hour of starting.

### 3. The Figma library with cover page, descriptions, doc links

Covered in chapter 02. The library opens with a cover page naming the version, the owner, the scope statement, and the `DESIGN_SYSTEM.md` location. Each component has a description and a doc link to the engineering repo. The second designer can navigate the library without asking.

### 4. The decisions log — six to ten "why this?" entries

The under-documented part of most founding-stage systems is the *reasoning* behind non-obvious decisions. A new designer looks at the Button's `destructive` variant being `#B91C1C` instead of the brand's danger primitive `#EF4444` and wonders if it was a mistake or a deliberate choice. The decision log is the answer:

```markdown
## Decisions log

### 2026-02-15 — destructive buttons use danger-700, not danger-500
We shipped destructive buttons on `danger-500` (#EF4444) originally. In
user-testing the shade read as "warning" / "hot", not "irreversible".
Shifted to `danger-700` (#B91C1C) which reads more serious. Confirmed
with the accessibility audit (chapter-04 contrast table); still passes
AA with `fg-on-accent`.

### 2026-01-20 — no Toast, use Alert inline instead
Toasts kept being missed by users (confirmed with session replay).
Replaced toast-based error notifications with inline Alert components
anchored to the action that failed. The Toast component was
removed in v0.5.0; migration docs in the v0.5.0 changelog entry.

### 2025-12-10 — chose shadcn over MUI
Evaluated MUI, Chakra, Headless UI + Tailwind, shadcn + Radix. Picked
shadcn because code ownership trumps dependency ergonomics at founding
stage. Expect to revisit at Series A if the component count exceeds ~40.
```

Six to ten entries, written at the time of the decision, is the right amount. They are the artefact a design-system hire can read in twenty minutes to understand *why* the system looks the way it does — which is the question that otherwise takes three weeks of archaeology to answer.

### The first conversation with the hire

Plan for the hire's first day to include:

- Thirty minutes reading `DESIGN_SYSTEM.md`.
- Thirty minutes opening the Figma library and the repo side-by-side.
- Thirty minutes walking through the decisions log with the Founding Designer.
- The rest of day one is the hire poking at things and writing down questions.

By day two or three, the hire should be making token changes and shipping components with the Founding Designer reviewing. By week two, the hire owns the system. The Founding Designer transitions back to product design or moves on to the next role.

The handoff is *explicit* — there is a day where ownership transfers, with a check-in cadence (weekly for a month, then as needed). An implicit handoff where the hire "picks it up over time" almost always produces a drift in who-owns-what and creates the throw-it-out-and-rebuild outcome.

## The case for small, on purpose — one more time

A consequence of chapters 01–07 taken as a whole: **the founding-stage design system is small, on purpose, and the smallness is a feature not a bug**. Three reasons:

- **Smallness makes it maintainable by one person.** A system that requires a team to maintain cannot survive founding stage.
- **Smallness makes it inheritable.** A system a new hire can read in a day is a system they can take over without starting over.
- **Smallness is cheaper to pivot.** If the product's direction changes at month nine, a small system is cheap to adapt. A large system is a sunk cost that argues for keeping the direction.

The design systems in the public references (Polaris, Atlassian, Material 3) are the shapes of mature products that have passed through many founding-stage systems to get to where they are now. Each of them had a founding version that was much smaller than what exists today. The lesson is not "they are big, so you should be big"; the lesson is "they got big by surviving founding stage first".

## What NOT to carry at this chapter's altitude

- **The craft of the chapters above** — this is the fence, not a redoing.
- **Design-ops** — the broader design-operations discipline (research ops, hiring, budgets, vendor management) belongs to [`mod-112`](../mod-112-design-program-leadership/).
- **Accessibility programme** — the bigger-than-tokens accessibility story is [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- **Marketing-site design** — one-off, brand-forward, often a separate build. [`mod-111`](../mod-111-marketing-site-and-content-design/).

## Summary

- The founding-stage design system is **deliberately small**: five artefacts, one Figma library, under 2000 lines of component code. Smallness is the feature.
- **What is out of scope**: multi-team architecture, versioned package distribution, formal governance, full visual-regression CI, cross-brand theming, DS platforms (Supernova / Zeroheight / Specify), custom-illustration systems. All belong to the first dedicated design-system hire at Series B+.
- **How to defend the scope**: the one-page scope statement in `DESIGN_SYSTEM.md`, the specific responses to the common pressure points (competitor envy, open-source temptation, docs-site requests, "unfinished" concerns).
- **The handoff** is four artefacts: `DESIGN_SYSTEM.md`, the token file + pipeline, the Figma library with documentation, a short decisions log. Explicit handoff with a defined cadence; the hire owns the system by week two.
- **Smallness enables three things**: maintainability by one person, inheritability by the next hire, and cheap pivots when the product changes direction.

This module ships the design system the first year needs, authored so the second designer can inherit it cleanly. The next module ([`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/)) picks up the adjacent discipline — prototyping and code handoff — that the design system's primitives are consumed through.
