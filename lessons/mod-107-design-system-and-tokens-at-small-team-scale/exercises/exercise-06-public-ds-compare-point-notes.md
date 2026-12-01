# exercise-06: Public Design-System Compare-Point Notes

**Estimated effort:** 1 hour

## Objective

Write a short **compare-point notes** document — roughly one page of markdown — that places your founding-stage design system against the seven public reference systems from chapter 06 (Polaris, Atlassian, Pajamas, Lightning, GOV.UK, Material 3, Apple HIG). For each reference, one short paragraph: what you borrowed, what you left alone, and what you would revisit at Series A. The deliverable is the scope-defence artefact chapter 07 names — the note a Founding Designer keeps in `DESIGN_SYSTEM.md` and refers to every time a founder, investor, or team member suggests the system should be "more like Polaris".

## Prerequisites

- Exercises 01–05 complete (you have a system to argue about).
- Read [chapter 06 — Public Design Systems](../06-public-design-systems-compare-points.md) and [chapter 07 — Depth Cap](../07-depth-cap-and-series-a-handoff.md).
- Thirty minutes of browsing time on the seven reference systems' public documentation (they're all free).

## Problem statement

Pressure to build a bigger design system than founding stage warrants almost always arrives disguised as a specific reference: "Can we have a component page like Polaris?" "Shouldn't our tokens look like Atlassian's?" "Why don't we have a docs site like Material 3?" The founding-stage response has to be specific and honest — what you intentionally took from each reference, what you intentionally did not take, and the trigger that would change the answer. This exercise is that defence, written once, so you can quote from it rather than re-arguing every time.

## Requirements

### Part 1 — browse the references (~20 min)

Spend roughly 3 minutes on each of:

- [Shopify Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm current Polaris URL --> — pick the Button page and the Alert page; read the "when to use / when not to use" sections and the content guidelines.
- [Atlassian Design System](https://atlassian.design/) — browse the [tokens page](https://atlassian.design/tokens/design-tokens) <!-- needs-research: confirm current Atlassian tokens URL -->; note the role-based naming convention.
- [GitLab Pajamas](https://design.gitlab.com/) <!-- needs-research: confirm current Pajamas URL --> — pick a component page; read how deprecation is documented inline.
- [Salesforce Lightning Design System](https://www.lightningdesignsystem.com/) <!-- needs-research: confirm current SLDS URL --> — skim the component catalogue (not individual pages — just the list). Note the breadth.
- [GOV.UK Design System](https://design-system.service.gov.uk/) <!-- needs-research: confirm current GOV.UK Design System URL --> — pick the Input and Error-Message components; read the accessibility and content sections.
- [Material Design 3](https://m3.material.io/) — browse the [tokens overview](https://m3.material.io/foundations/design-tokens/overview) and the [motion overview](https://m3.material.io/styles/motion/overview).
- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) — pick the Buttons page and the Menus page; note how interaction is described separately from visual style.

The point of the browse is not to read every page — it is to re-establish what each reference does well, so the compare-point notes are grounded.

### Part 2 — write the compare-point note (~30 min)

Produce a one-page markdown document in your `DESIGN_SYSTEM.md` (or a separate `compare-points.md` next to it). Structure:

```markdown
# Compare points — public design systems

Our design system is small-on-purpose (see chapter 07 scope defence).
The following reference systems are what we borrow from, and what we
intentionally do not.

## Shopify Polaris
**What we borrowed:** ...
**What we left alone:** ...
**Revisit trigger:** ...

## Atlassian Design System
**What we borrowed:** ...
**What we left alone:** ...
**Revisit trigger:** ...

## GitLab Pajamas
...

## Salesforce Lightning
...

## GOV.UK Design System
...

## Material Design 3
...

## Apple HIG
...

## Summary

At founding stage, we optimise for a system one person can own and the
next hire can inherit. The references above are shape-references, not
scale targets.
```

Each entry is three short paragraphs or three bullets:

- **What we borrowed.** The specific thing you took. "Polaris's when-to-use / when-not-to-use pattern in Figma component descriptions." Not "Polaris generally".
- **What we left alone.** The specific thing you did not. "Polaris's dedicated DS team and versioned package distribution — we have one designer and one repo." Not "all the enterprise stuff".
- **Revisit trigger.** The specific condition under which you would revisit. "When component count exceeds 40 or the system has a second consumer repo." Not "at Series A".

### Part 3 — three concrete decisions reflecting the compare-points (~10 min)

At the bottom of the compare-point note, write three specific decisions from your own system that one of the references directly influenced. Example:

```markdown
## Three decisions the compare-points produced

1. **Role-based token names** (`color.accent.default`, `color.fg.on-accent`)
   — Atlassian's convention. Rejected the verbose form
   (`color.background.accent.blue.subtler`) because of character count.

2. **Per-component one-sentence descriptions** in the Figma library
   describing what the component is for and what copy goes inside —
   Polaris's influence, reduced to one sentence.

3. **`[data-theme="dark"]` CSS variable override pattern** — Material
   Design 3 light/dark system, implemented via Style Dictionary (not
   via M3's dynamic-colour framework).
```

These three decisions are the receipts — they prove the compare-points were studied, not just name-dropped.

## Starter guidance

- **Be specific.** "We borrowed Polaris's documentation style" is not a defensible note; "We borrowed Polaris's when-to-use / when-not-to-use pattern as a one-sentence description in each Figma component" is.
- **Be honest about scale.** The references are maintained by teams of 10–100+ people. Your system is maintained by one. "We intentionally do not have a dedicated DS team" is the correct answer to every "why don't we have X?" question, more often than not.
- **Name the revisit trigger concretely.** "At Series A" is a weak trigger. "When component count exceeds 40, or when we have a second product repo consuming the system, or when we hire a dedicated design-system engineer" is a strong trigger. Specific triggers survive quarterly pressure better than vague ones.
- **If a reference has influenced *nothing* in your system, say so honestly.** It is fine for SLDS to be a "sanity-check only — we checked their inventory, confirmed we don't need Breadcrumbs yet, moved on." The check-list use is a legitimate borrow.
- **Keep it one page.** This document is defensive, not aspirational. Every paragraph a reader has to get through reduces the odds the document is actually quoted when the pressure arrives.

## Acceptance criteria

The deliverable is complete when:

- A one-page markdown document exists (in `DESIGN_SYSTEM.md` or a separate `compare-points.md`).
- Every one of the seven references has an entry with "what we borrowed / what we left alone / revisit trigger".
- Each "what we borrowed" is specific — a named pattern or convention, not a general gesture.
- Each "revisit trigger" is concrete and measurable (count, consumer repo, headcount), not time-based ("at Series A").
- Three explicit decisions reference the compare-points as influences, with the specific trade-off named.
- The whole document is readable in five minutes and quotable in a two-minute founder conversation.

## Stretch goals

- **Read a Pajamas MR / issue thread** on a specific component decision (search the [GitLab Pajamas project](https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com) <!-- needs-research: confirm current GitLab Pajamas project URL --> for an issue on a component you also ship, like Button or Toast). Summarise the thread in one paragraph; note what was decided and the trade-offs. This is the research exercise behind "transparent decision-making".
- **Pick one Polaris component page and reproduce the one-sentence version.** For your Button or Dialog in Figma, write the when-to-use, when-not-to-use, accessibility note, and content guideline in a single description field. See if it fits; adjust for what fits.
- **Produce a shadow component inventory** — the list of components you did *not* build because an SLDS browse confirmed you don't need them yet (Breadcrumbs, Combobox, Rating, StepIndicator, DatePicker). This is the "SLDS as check-list" artefact.
- **Write the two-paragraph email to your founder** titled "Why our design system is smaller than Polaris's", using the compare-point note as evidence. Imagine it is a real conversation; practise the defence.
- **Find a founding-stage public design system** (there are a few — [Vercel's Geist](https://vercel.com/geist/introduction) <!-- needs-research: confirm current Vercel Geist URL -->, [Resend's docs](https://resend.com/docs) <!-- needs-research: confirm current Resend docs URL and that it contains a design-system surface -->, [Linear's design-system-adjacent writing](https://linear.app/method)) and add an eighth compare-point section. The reference closest to your scale is often the most useful reference.
