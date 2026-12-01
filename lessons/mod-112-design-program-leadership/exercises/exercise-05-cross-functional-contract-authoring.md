# exercise-05: Cross-Functional Contract Authoring

**Estimated effort:** 2.5 hours

## Objective

Author the written **cross-functional contract** that defines how the founding designer works with engineering, product, GTM, and the CEO. Grounded in [chapter 05](../05-cross-functional-contract.md), the deliverable is a one-page contract plus a short memo that proposes it to the CEO. The contract names specific decisions, specific owners, specific escalation paths, and specific meeting cadences — not abstractions.

The exercise is heavy on writing and heavy on specificity. The RACI matrix is the heart of it; the founder-mode interruption protocol is the second-most load-bearing piece; the CEO memo is the vehicle that gets the contract adopted. By the end, you have a document you could paste into Notion on day one of a new founding-designer role.

## Prerequisites

- Read [chapter 05 — The Cross-Functional Contract](../05-cross-functional-contract.md) in full.
- Review the operating-cadence framing from [mod-101](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) — weekly, bi-weekly, and monthly rituals at a founding-stage company.
- Review the handoff mechanics from [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/) — what design-to-engineering handoff looks like in practice and where the ownership boundary sits.
- Review the ownership-boundary patterns from [mod-110 chapter 06](../../mod-110-pricing-onboarding-and-activation-design/06-ownership-boundary-with-gtm.md) (design × GTM on pricing surface) and [mod-111 chapter 06](../../mod-111-marketing-site-and-content-design/06-depth-cap-and-handoff.md) (design × next-hire depth-cap on marketing surfaces). Pull the patterns forward explicitly — do not re-derive them.
- A writing surface that can hold a dense one-page table (Notion, Google Doc, a Markdown file with a wide table, or Coda). A real calendar app you can screenshot (Google Calendar, Cron / Notion Calendar <!-- needs-research: confirm URL -->, Fantastical).

## Problem statement

You are two months into a Founding Designer role. The CEO has been pulling you into Slack threads at 11pm, re-litigating decisions you thought were closed, and asking for marketing-site tweaks mid-sprint. Engineering has started shipping UI changes without a design review because "it's small." The incoming marketing hire does not yet know who owns hero copy or pricing-page content. You need a written contract — not a complaint — that fixes this.

**Team shape (default — adapt if you have a real situation).**

- Founding Designer (you), full-time, pre-Series-A.
- CEO (also acting as Product Manager — no separate PM hire).
- 5-person engineering team: one tech lead, three full-stack engineers, one ML engineer.
- One marketing hire starting next month (first GTM employee; reports to CEO).
- No DevRel, no design manager, no second designer.
- ~18 months of runway. Target Series A in ~12 months.
- Product is a developer-facing AI tool with a working beta, a small design system in Figma, and a Next.js marketing site.

Everything the contract proposes must be livable at this team shape. No "VP of Design," no RACI that assumes a PM org, no meeting cadence that eats 15 hours a week.

## Requirements

### Part 1 — RACI matrix (~45 min)

Build a table across five columns — **Design / Engineering / Product / GTM / CEO** — for **12–15 decision types**. Each row names a *specific* decision, not an abstraction. Each cell holds exactly one of **R** (responsible — does the work), **A** (accountable — single owner, signs off), **C** (consulted — input before decision), **I** (informed — told after decision).

**Decision types the matrix must include (all 14):**

1. Hero copy on the marketing landing page.
2. Token-system change (adding or renaming a semantic token).
3. Pricing-page update (tier change, price change, copy change).
4. New-feature go/no-go at end of design sprint.
5. Brand refresh (logo, wordmark, primary palette).
6. Sales-deck design (external investor or customer deck).
7. Onboarding copy (first-session empty states, tooltips, checklist microcopy).
8. Accessibility audit scope and remediation priority.
9. Security-page content (what we claim about SOC 2, data handling, model access).
10. Legal-page design (terms, privacy, DPA layout and IA).
11. Changelog authorship (who writes each entry, who edits, who publishes).
12. Example-gallery curation (which customer builds or template prompts ship on the site).
13. Docs IA change (adding a top-level nav section, renaming a cluster).
14. Marketing campaign landing page (a one-off `product.com/launch-x` page).

You may add one more row for a decision specific to your real team.

**Rules of the matrix:**

- One and only one **A** per row. If you have two, you have no accountability.
- Every row has at least one **R** and one **I**.
- Every column has at least one **A** somewhere (no team is purely consultative on everything).
- Any row where Design is **A** must also show who is **C** — a sign-off without consultation is a dictatorship, and a founding designer who signs off alone on brand does not survive the next hire.

Pull the ownership-boundary pattern from [mod-110 ch06](../../mod-110-pricing-onboarding-and-activation-design/06-ownership-boundary-with-gtm.md) explicitly for rows 1, 3, 6, and 14. Pull the depth-cap pattern from [mod-111 ch06](../../mod-111-marketing-site-and-content-design/06-depth-cap-and-handoff.md) explicitly for rows 11, 12, and 13. Cite the chapter in a footnote under the matrix.

### Part 2 — Sign-off list + escalation ladder (~30 min)

**Sign-off list.** A short explicit list titled "Who signs off on what" — one line per decision area, naming the role (not the current person; the role survives a hire). Cover at minimum:

- Positioning (one-liner, category claim).
- Brand (logo, wordmark, primary palette, type stack).
- Pricing-page copy.
- Hero shape (demo-first vs. docs-first vs. video-first, per [mod-111](../../mod-111-marketing-site-and-content-design/02-landing-page-hero-and-conversion.md)).
- Onboarding flow (first-session IA, empty states).
- Error-copy voice (tone, person, length).
- Token system (adding, renaming, deprecating).
- Accessibility baseline (WCAG target level, scope of audit).
- Legal + security content tone.
- Docs IA and reference structure.

**Escalation ladder.** Three rungs, each with named *roles* for each rung and the triggering condition:

1. **Rung 1 — Direct 1:1.** Owner and consulted party meet. Triggering condition: a disagreement persists after one async round.
2. **Rung 2 — PM mediation.** The CEO-as-PM mediates in a 30-minute scheduled block. Triggering condition: rung 1 did not converge within 48 business hours.
3. **Rung 3 — CEO call.** The CEO decides as CEO, not as PM. Triggering condition: rung 2 did not converge within 48 business hours or the decision has board / fundraising implications.

Name who sits at each rung for each column of the RACI. Call out the one case where the CEO sits at rung 2 *and* rung 3 (because they are acting PM), and say how you will handle the conflict-of-interest — likely by nominating the tech lead or a trusted advisor as the rung-2 mediator for decisions where Design and CEO disagree.

### Part 3 — Recurring meetings + founder-mode protocol (~30 min)

**Recurring meetings table.** Four recurring meetings minimum, each with: name, cadence, duration, attendees (by role), agenda template (3–5 bullets). At minimum:

- Weekly CEO 1:1 (30 min).
- Weekly design × engineering sync (30–45 min).
- Bi-weekly product × design sync (45 min — scoping next sprint).
- Monthly cross-functional review (60 min — all five roles, decisions and metrics).

Agenda templates must be concrete — "walk the open design-review queue, name blockers, confirm next week's ship list" — not abstract like "status updates."

**Founder-mode interruption protocol.** The CEO works late, works weekends, works in bursts, and will Slack you at 11:47pm with "quick thought on the pricing page." This is the single most contentious part of the contract. Write it in a way that is both respectful of real urgency and protective of deep work. It must specify:

- **Acknowledgement SLA.** The maximum time between a CEO Slack message and your acknowledgement, during business hours and outside them. Suggested shape: "4 business hours to acknowledge during Mon–Fri 9am–6pm; next-business-day acknowledgement outside." Do not propose going dark for days — that will not fly at pre-Series-A.
- **Batching rule.** Non-urgent CEO threads collect into a specific slot — e.g., "batched into Thursday 1:1 unless flagged 🔴." Define what counts as 🔴 (production incident, investor-facing, customer-facing-this-week).
- **Deep-block boundaries.** Two or three protected deep-work blocks per week on the calendar, named, defended. Each block has an explicit "will not respond unless 🔴" rule.
- **The off-hours clause.** What you will and will not do between 7pm and 9am and on weekends. Be specific. "I will not design in the evenings. I will acknowledge 🔴 threads within 2 hours." Refuse to let this stay implicit — implicit is how the burnout happens.

Reference the operating-cadence framing from [mod-101](../../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) in one line — the protocol must fit inside the broader cadence, not fight it.

### Part 4 — Office hours + weekly calendar (~20 min)

Design **office hours** — a 2–3 hour per week block, split across async and sync — and place it on a real weekly calendar.

Requirements:

- Total 2–3 hours per week, no more, no less.
- Split: at least one sync block (e.g., 45-minute open call every Tuesday 2:00pm) **and** at least one async channel (e.g., `#design-office-hours` Slack channel with a 24-hour-reply SLA).
- Published on the shared team calendar and pinned in Slack.
- Boundaries named: what office hours is for (quick design reviews, copy gut-checks, "is this a design question or not" triage) and what it is not for (new-feature design work, deep critiques — those get their own scheduled block).

Deliverable: a screenshot of a real weekly calendar (Monday–Friday, 9am–6pm minimum) showing the office-hours block, the deep-work blocks from Part 3, the four recurring meetings from Part 3, and whatever else a realistic founding-designer week contains. Hand-drawn diagrams are acceptable if you label hours precisely.

### Part 5 — CEO memo (~25 min)

Write a **~300-word memo** to the CEO proposing the contract. Attach the one-page contract as an appendix; the memo is what the CEO reads first.

Required shape:

- **Opens with the proposal, not the complaint.** First sentence names what you are asking the CEO to agree to. Do not open with "I have been feeling burned out" or "there is a problem with how we work." Open with "I'd like us to agree on five things about how design, engineering, and GTM share decisions — here is the shape."
- **Frames the gain for the CEO first.** Faster decisions, fewer re-litigated threads, a marketing hire who ramps in a week instead of a month, a Series A diligence story where "how design works here" has a crisp answer.
- **Names the two trade-offs honestly.** The CEO loses the ability to Slack you at 11pm and get an answer by midnight on a non-🔴 thread. Design loses the ability to unilaterally veto a pricing-page change the CEO wants shipped Friday.
- **Ends with a specific ask.** "Can we commit to this for 30 days and review at the end-of-month cross-functional?" — a short, revisitable commitment, not a forever rule.
- **Tone.** Peer-to-peer. You are proposing a working agreement between two senior operators, not asking for permission.

## Starter guidance

- **The RACI is the heart of the contract.** If the matrix is vague, the rest is theatre. Name specific decisions — "pricing-page copy for the Pro tier" beats "pricing." A row like "brand" is useless; "logo, wordmark, primary palette" is the row.
- **One A per row, always.** The most common contract failure is two As on the same row — Design and CEO both "accountable" for hero copy. That is not a contract, that is a future argument. Pick one.
- **The founder-mode protocol has to be both-sided.** It has to respect the CEO's urgency (real urgency is real, and pre-Series-A is a season of real urgency) and protect your deep work. Do not propose going dark for days. Do propose batching and explicit 🔴 criteria.
- **Office hours should be mostly async.** A 45-minute sync block is a forcing function; the real volume moves through a Slack channel with a 24-hour-reply SLA. Making the whole thing synchronous turns office hours into a meeting tax.
- **The CEO memo must be short and framed as proposal.** Founders read fast. Open with what the CEO gains, not what you lose. The appendix is where the dense detail lives. If the memo is longer than one screen, it will not get read.
- **Pull forward the ownership-boundary pattern from mod-110 ch06 and mod-111 ch06 explicitly.** Do not re-derive the pattern — cite the chapter, name the row of the RACI that uses it, and move on. The reader should see the lineage.
- **The contract fits on one page.** Dense but readable. If it does not fit on one page, it does not get printed, does not get pinned in Notion, does not survive. Edit ruthlessly.

## Acceptance criteria

The exercise is complete when:

- The written contract fits on one page (dense but readable — one 8.5×11 page at 10pt is the target).
- The RACI matrix covers at least 12 of the 14 named decision types, with one and only one A per row, at least one R and one I per row, and at least one A per column.
- The sign-off list names a role (not a person) for each of the 10 decision areas in Part 2.
- The escalation ladder names specific roles at each of the three rungs and names the conflict-of-interest handling for CEO-as-PM.
- The recurring-meetings table has at least four meetings, each with name, cadence, duration, attendees by role, and a concrete 3–5-bullet agenda template.
- The founder-mode protocol is specific about timing — e.g., "4 business hours to acknowledge, batched into Thursday 1:1 unless flagged 🔴, 🔴 = production, investor, or customer-facing-this-week."
- An office-hours block exists on a real screenshotted (or diagrammed) weekly calendar, totalling 2–3 hours/week split async + sync.
- The CEO memo is ~300 words (±50), opens with the proposal, names the two trade-offs honestly, and ends with a time-boxed revisitable ask.
- A founder reading the memo in 5 minutes would say "yes, let us do it" — not "let me think about it" and not "this is too much."
- Mod-110 ch06 and mod-111 ch06 are cited explicitly in the RACI footnote.

## Stretch goals

- **Pressure-test the memo with a real founder.** Send the memo to a real founder (yours, an advisor, a founder friend) and ask for 10 minutes of feedback. Iterate once. Attach the before and after to the deliverable, plus a two-sentence note on what changed.
- **Author the design × GTM sub-contract.** A deeper companion doc (~500 words) specifying what marketing can and cannot request without 48 hours of lead time. Covers: landing-page tweaks, pricing-page edits, campaign pages, deck requests, social-asset requests. Grounds the categories in the [mod-110 ch06 ownership-boundary pattern](../../mod-110-pricing-onboarding-and-activation-design/06-ownership-boundary-with-gtm.md).
- **Author the design × engineering sub-contract.** A companion doc (~500 words) specifying handoff and QA rules — when a Figma file is handoff-ready, who runs design QA on a shipped surface, how token changes propagate, who owns pixel diffs. Grounded in [mod-108](../../mod-108-prototyping-with-ai-and-code-handoff/).
- **Build a Slackbot or small automation for the founder-mode protocol.** Something lightweight — a slash command (`/batched`) that silently tags a thread into a Thursday digest, or a scheduled reminder that surfaces un-acknowledged non-🔴 threads at Thursday 1:1 time. [Slack Workflow Builder](https://slack.com/features/workflow-automation) <!-- needs-research: confirm URL --> or [Zapier](https://zapier.com/) <!-- needs-research: confirm URL --> is fine. Ship it.
- **Write the "what we revisit quarterly" review template.** A short doc (~250 words) laying out the quarterly contract-review ritual: what to measure (decisions re-litigated, escalations hit, deep-blocks protected), who attends, what triggers a contract amendment. The contract has to be a living document.
- **Simulate a conflict.** A 500-word fictional-dialogue script showing the escalation ladder in action — a specific disagreement (e.g., CEO wants to change the pricing hero on Friday afternoon; Design says the change breaks a token contract and needs a sprint) that walks from rung 1 to rung 3 and lands. The dialogue stress-tests whether the ladder actually converges. Rewrite any rung that does not hold up.
