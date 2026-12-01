# The Cross-Functional Contract — Design × Engineering, Product, GTM, and the CEO

## Why this chapter

For the first year of a founding-stage company, the lines between design, product, engineering, GTM, and the CEO are deliberately blurry. The CEO writes a landing-page draft on a Sunday night; the Founding Designer sketches a pricing experiment that the sales lead wanted; an engineer files a UX bug and then opens a PR that fixes it two hours later; the DevRel hire writes the changelog voice because the designer hasn't. That shape works. At six or eight people, overlapping hats are cheaper than coordination overhead; everyone can hold the whole product in their head and the handoff is a Slack message.

That same shape — around month twelve to fifteen, roughly the Series-A traction window — stops working. Two engineers now disagree on whether a design refinement blocks the Friday ship. The CEO is dropping four "quick thought" Slacks per day on the designer's deep-work mornings. Marketing is asking for "a thing for the booth tomorrow" twice a week. The PM hire landed six weeks ago and no one — including the PM — has agreed on who signs off on copy. The organization is leaking responsibility: nothing is formally broken, but everything is a negotiation, and the negotiation runs through the Founding Designer because they are the person whose work touches every surface.

The **cross-functional contract** is the explicit shape of the second year. Who signs off on what. How conflicts escalate. How the Founding Designer protects deep-work time without going dark on the company. It is a one-page artefact, not a deck, and it is **co-signed by the CEO** so that the designer can point to it when the next "quick thought" arrives at 9:14 a.m. on a Thursday thinking block. Marty Cagan's framing in *Empowered* — that the product team is a durable, cross-functional unit with explicit responsibilities, not a shifting cloud of favour-trading — is the shape underneath this chapter, though the founding-stage version is thinner and more negotiable than the Series-B version he describes.

This chapter walks eight sections.

- **Design × Engineering.** The contract on top of the mod-108 handoff — components, a11y, micro-interactions, craft-vs-build, the weekly sync, escalation.
- **Design × Product.** With and without a PM; the small RACI; the collapse pattern when the CEO is the PM.
- **Design × GTM.** Picking up mod-110 and mod-111 — site, copy, decks, docs; the clarifying-question rule.
- **Design × the CEO.** The most load-bearing relationship; sign-off list; the Founder-Mode interruption protocol.
- **Protecting design time** without going dark — office hours, thinking blocks, a sample calendar.
- **The conflict-escalation ladder** — two parties, PM, CEO, archive.
- **The contract as a written artefact** — one page, versioned, quarterly revisit.
- **Summary** and the handoff to [chapter 06](06-next-career-step.md).

Earlier chapters supply the building blocks: [chapter 01](01-design-function-hiring-plan.md) on the hiring plan that this contract eventually answers *to*, [chapter 02](02-designer-interview-loop.md) on the interview loop a candidate reads this contract in, [chapter 03](03-design-review-and-critique.md) on the review ritual whose archive lives in the same place as this contract, and [chapter 04](04-design-ops-minimum-viable-workflow.md) on the ops system that runs underneath it. Related building blocks: the operating cadence from [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/), the handoff spec from [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/), and the GTM ownership boundaries from [mod-110 chapter 06](../mod-110-pricing-onboarding-and-activation-design/) and [mod-111 chapter 06](../mod-111-marketing-site-and-content-design/06-depth-cap-and-handoff.md).

## Design × Engineering

The engineering relationship is the one the Founding Designer spends the most pixels and the most calendar on. It is also the one where the contract's floor is already written: the handoff spec from [mod-108](../mod-108-prototyping-with-ai-and-code-handoff/) covers naming conventions, token source of truth, PR etiquette, and the shape of a design PR the engineer can act on in a morning. This chapter is the layer above that floor.

### What design-engineering shares

A handful of surfaces live in the middle. Owning them "together" is cheaper than fighting about them each time.

- **Design-system components in production.** The designer defines the shape; the engineer implements the component; both review changes. New component types are a design call; implementation details (which primitives, which animation library, which test harness) are an engineering call. A component whose Figma and whose code have drifted for more than two weeks is a shared bug, not a design bug.
- **The accessibility audit.** Shared, with design driving per [mod-109](../mod-109-accessibility-and-inclusive-design/). The designer runs the WCAG 2.2 AA pass; the engineer owns the implementation of the fixes; both sign off before the quarterly accessibility note goes to the CEO.
- **Micro-interactions.** The engineer drives if the problem is performance-bound (does this 60fps on a mid-range Android? does this cost paint budget in a scrollable list?); the designer drives if the problem is choreography-bound (does the sequence read right? does the ease curve land?). The common failure is a designer specifying a 400ms transition that costs 80ms of main-thread work on every keystroke; the common counter-failure is an engineer stripping choreography "for performance" when the actual cost is six milliseconds.

The healthy pattern is for one person to be the editor of the final shipped interaction and for the other to be a named reviewer. Linear's engineering writing <!-- needs-research: confirm Linear writing URL --> is a reasonable public reference for the shape of this collaboration — engineers writing design-literate PR descriptions, designers writing engineering-literate specs.

### The "good enough to ship" call

The most frequent and most emotionally costly disagreement. The split is:

- **The designer calls craft-level.** Spacing is off by 4px. The error state uses the wrong token. The empty state is unreadable to someone who's never seen the product. These are design bugs; the designer says ship or don't ship.
- **The engineer calls build-level.** The query is N+1. The component rerenders four times. The test suite flakes. These are implementation bugs; the engineer says ship or don't ship.
- **Disagreement escalates.** If the designer wants to hold ship for a craft refinement the engineer thinks is premature, or the engineer wants to ship a build the designer thinks is under-cooked, the call goes to PM; if no PM exists, to CEO.

The contract should name this split in one sentence: *the person closer to the problem makes the ship call for that problem, and the other reviews rather than overrides*.

### The weekly design-engineering sync

Thirty minutes, one engineer and the designer, same day of the week, standing agenda:

- What's in flight this week (both sides).
- What's blocked and on whom.
- Any component or token proposals.
- Any accessibility, performance, or craft debt worth naming.
- One "zoom-out" topic per month — the quarterly a11y note, the component-library audit, the handoff-spec revision.

The sync is the backbone. When it slips for three weeks in a row, the contract is already breaking; the quiet drift is the signal.

### Escalation shape — the Friday-ship fight

The canonical conflict: design wants a two-week refinement on a flow; engineering wants to ship Friday to catch the week's release train. Both positions are reasonable. The ladder:

1. Designer and engineer talk — voice, not Slack. Fifteen minutes.
2. If unresolved, PM mediates. The PM's job is not to pick a side; it is to name the trade-off and the business cost of each path.
3. If still unresolved, CEO. The CEO's job, per [the design-review chapter](03-design-review-and-critique.md), is also not to pick a side; it is to make the trade-off visible to the team and, if necessary, call it based on business context the designer and engineer don't carry.

The GitLab Handbook <!-- needs-research: confirm GitLab Handbook URL --> has a public version of this shape under its "disagree and commit" conventions; it is worth reading as a founding-stage reference for how to name conflict without making it personal.

## Design × Product

Product is the relationship that most often has a shape problem at founding stage: there usually is not a dedicated PM. The CEO covers the role, or a technical cofounder does, or a senior engineer informally does, or the Founding Designer themselves covers the PM-ish parts of the work. The contract has to name the shape it's actually in, not the shape a Series-B team would be in.

### When a PM exists

Once a PM is hired — usually some point in the first eighteen months — the responsibilities split cleanly.

- **The PRD is the PM's.** Problem framing, user story, success criteria, rollout plan. The PM writes the one-page spec; the designer and engineer read it and push back.
- **The design brief is the designer's.** The visual direction, the interaction shape, the critique-ready artefact that passes through the review ritual from [chapter 03](03-design-review-and-critique.md). The PM reads it and pushes back.
- **User-facing copy is shared, with the designer leading voice.** The PM has the sharpest take on what the user needs to be told; the designer has the sharpest take on how to tell it. In practice the designer writes the final string and the PM is a named reviewer.

### A small RACI

The founding-stage RACI is tiny on purpose — ten to fifteen rows, not sixty.

| Stage | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Discovery / small-n research | PM | PM | Designer, eng | CEO |
| Problem framing | PM | PM | Designer, eng | CEO |
| Design brief + prototypes | Designer | Designer | PM, eng | CEO |
| Engineering spec | Eng lead | Eng lead | PM, designer | CEO |
| QA on shipped flow | Eng + designer | PM | — | CEO |

Teresa Torres' *Continuous Discovery Habits* is the reference underneath the Discovery row; the designer joins the weekly customer interviews rather than reading a quarterly summary.

### The weekly product-design 1:1

Thirty to forty-five minutes. Agenda in a shared doc, top item always "what's in flight and where I need your sign-off". The 1:1 is also where the designer flags discovery topics they want to drive, and where the PM flags upcoming strategy shifts the designer should hear before they're in a spec.

Marty Cagan's *Inspired* is the reference for the product-manager side of this relationship. The founding-stage version is thinner — the PM is also running three other things — but the one-page structure Cagan describes (opportunity → problem → solution → KPIs) is the right shape for the PRD the designer reads before each cycle.

### What happens when the CEO is the PM

Most founding-stage teams. The CEO is the PM; the Founding Designer is partially also the PM because there is no one else to write the problem frame. This is a load-bearing failure mode to watch:

- The designer ends up writing the PRD *and* the brief *and* the copy *and* the spec.
- The CEO reviews everything by deadline and signs off on everything, which looks like partnership but is actually bottlenecking.
- When the first real PM lands, the designer has to *give back* the PRD writing — and will often resist, because they've built a working system and the new PM is slower for the first ninety days.

The contract should name this honestly: *for now the CEO is the PM; the designer covers the problem-framing when the CEO is pulled into fundraising; the first PM hire inherits the problem-framing without re-negotiation.* Guard against the collapse by keeping a visible "who wrote the frame" field on each shipped feature — if it's the designer four times in a row, that's a staffing signal, not a design signal.

## Design × GTM (marketing, sales, customer success)

Picks up and extends the ownership patterns from [mod-110 chapter 06](../mod-110-pricing-onboarding-and-activation-design/) and [mod-111 chapter 06](../mod-111-marketing-site-and-content-design/06-depth-cap-and-handoff.md). The GTM surface area at founding-stage is wider than it looks — the marketing site, the sales deck, the customer-success onboarding emails, the trade-show booth, the pricing-page pivot, the launch blog post — and most of it is in-flight with no owner other than "whoever is free".

### The ownership split

- **The marketing site.** Design owns the shape and the first-shipped version per [mod-111 chapter 01](../mod-111-marketing-site-and-content-design/01-marketing-site-surface.md). GTM provides positioning and copy input; design makes the final call on IA and layout until a marketing designer joins.
- **Marketing-site copy.** Shared. Marketing leads voice once a hire exists; before that, the CEO leads voice and the designer edits for legibility. The designer is the final editor on strings that live on the site because the site is a design surface, not a marketing surface.
- **Sales decks.** Shared, usually marketing-owned at founding stage (meaning: the CEO owns them, in practice). The designer sets the template and the brand floor; whoever is in front of the customer writes the slides. The designer does not re-design the deck every two weeks; the template should hold.
- **Customer-facing docs** (help centre, in-app tooltips, release notes, DX docs). Shared, with design shaping and DevRel or technical-content writing per [mod-111 chapter 03](../mod-111-marketing-site-and-content-design/). Pricing-page copy is the designer's by default per [mod-110](../mod-110-pricing-onboarding-and-activation-design/pricing-onboarding-and-activation-design/) <!-- needs-research: confirm mod-110 pricing-page chapter URL -->.
- **Change-of-visual-identity work** (new brand run, rebrand, launch moments). Design owns, with the CEO as sign-off. Marketing is a named reviewer, not an editor.

### The "thing for the booth tomorrow" pattern

The most common GTM conflict at founding stage, and the one that most reliably blows up a deep-work block. The shape:

- A GTM teammate (CEO, sales lead, marketing hire) drops a Slack at 4:00 p.m. Wednesday: "Can you design something for the trade-show booth tomorrow?"
- The designer, trying to be a team player, says yes.
- Thursday morning disappears. The thing is designed. It is fine. The actual roadmap slips a day.
- The booth usage of the thing is: three people glance at it on Friday.

The contract names a protocol:

- **GTM asks route through a single intake channel** (a Slack channel, a form, a ticket queue — whatever fits [the ops chapter](04-design-ops-minimum-viable-workflow.md)'s shape).
- **The designer responds within four business hours** with one of three answers: (a) "yes, by X time, with Y scope"; (b) "yes, but it will push Z; which do you want"; (c) "no, this doesn't clear the bar for a same-week ask — let's schedule it for next cycle".
- **Scope-creep is named explicitly.** "You asked for one banner; this is now four variants, three for digital and one for print" — the designer calls it out, time-boxes, and ships the smallest-correct version.

### The clarifying-question rule

One of the most useful skills in the Founding Designer's second year. The rule: **ninety per cent of urgent GTM design requests become zero per cent urgent once you ask one clarifying question.**

- "Is this for the Thursday booth or for the website?" The requester realizes it's for a one-day booth. It doesn't need to match the brand system; a Google Slide screenshot is fine.
- "Who's the audience for this deck slide?" The requester realizes the audience is one specific investor who already saw a different version two weeks ago. Reuse the old version.
- "What does success look like for this piece?" The requester cannot answer. The request de-prioritizes itself.

Shreyas Doshi's writing on the LNO framework (leverage, neutral, overhead) <!-- needs-research: confirm Shreyas Doshi LNO URL --> is the clearest public reference for this instinct. Most GTM requests at founding-stage are N or O tasks that the requester has mislabelled as L; the clarifying question re-sorts them without having to say no.

## Design × the CEO

The most load-bearing relationship for the Founding Designer. The CEO is the primary audience for design decisions (because the CEO is the person who has the clearest view of the company's positioning), the final sign-off on brand and positioning, and the person most likely to interrupt a deep-work block with a "quick thought I had in the shower". Every other relationship in this chapter is managed through a process; this one is managed through trust and a small set of named conventions.

### The weekly 1:1

Thirty to forty-five minutes, same day each week, same shared doc. The standing agenda:

- **Designs in flight and where I need your eye.** The designer leads with two to four artefacts, with explicit asks: sign-off, direction, gut-check, FYI.
- **The company-shape update from the CEO.** What's changing in fundraising, hiring, strategy, that the designer should hear before it becomes a spec.
- **One person-and-team topic.** Hiring, team shape, the design program, the next quarter.
- **Items from the week's deep-work.** What the designer worked on uninterrupted, and what came out of it.

Written in the doc by Monday EOD so the CEO walks in prepared. The doc is also the archive — three months of 1:1 notes is the most concentrated view of the design program's trajectory anyone has.

### The Founder-Mode interruption protocol

The pattern: the CEO has a thought. They drop a Slack tagging the designer. The thought is sometimes a half-baked product idea, sometimes a strong opinion about a button, sometimes a competitive link ("look at how they did their pricing"), sometimes a specific ask with a deadline. The designer is on a thinking block. The naive responses are both bad:

- **Respond immediately and context-switch.** Breaks the block, costs the morning's work, trains the CEO to expect instant response, compounds into a day of interruptions.
- **Go silent for the whole block.** CEO feels ignored, re-pings in two hours, by lunchtime the thing is a Slack-thread war.

The contract names a protocol:

- The designer responds within **four business hours** — not four minutes, not four days.
- The response is one of two shapes: *"Will address in the next twenty-four hours, thanks for flagging"* or *"Will batch for our 1:1 Thursday; here's the doc link where I've captured it"*.
- Only the smallest set of triggers break the block for a same-hour response: a production outage with a design dimension, a customer escalation above a named threshold, a press / investor moment with a hard clock.

The protocol is the contract's load-bearing idea. It lets the CEO feel heard (because the designer *did* respond, within a defined window) without blowing up the deep-work blocks the designer needs to do the actual work. Paul Graham's *Maker's Schedule, Manager's Schedule* ([paulgraham.com/makersschedule.html](https://paulgraham.com/makersschedule.html) <!-- needs-research: confirm URL -->) is the canonical argument for why the protocol is necessary; the Founding Designer should re-read it quarterly and, if possible, share it with the CEO before writing this section of the contract.

### What the CEO signs off on

Written explicitly, in the contract, so the designer knows what to bring and the CEO knows what to look at.

- **Positioning.** The homepage headline, the subhead, the "what it is" paragraph.
- **Brand identity.** Logo changes, major colour-system shifts, type-stack changes. Not every token change — only shifts large enough that a visitor would notice.
- **Pricing-page copy.** The tier names, the plan descriptors, the enterprise-pivot language. Per [mod-110 chapter 06](../mod-110-pricing-onboarding-and-activation-design/).
- **Hero shape and primary CTAs.** Any change to the primary site conversion path.
- **Launch surfaces.** Launch-blog post, launch-video copy, major-moment marketing pages.
- **The design-program hiring plan.** The roles, the sequence, the budget. Per [chapter 01](01-design-function-hiring-plan.md).

### What the CEO does NOT sign off on

Also written explicitly, so the designer can say *this is a team call, not a CEO call* when the CEO starts opining.

- **Every button colour.** Token values are design's call.
- **Every component variant.** Component API is design's call, with engineering consultation.
- **Every piece of in-app microcopy.** The designer and PM write the strings; the CEO sees samples quarterly.
- **Spacing, density, visual-hierarchy decisions below the hero level.** Design program's call.
- **The design-review archive.** Reviewers' and designer's call per [chapter 03](03-design-review-and-critique.md).

This list is the protection. Once the CEO has signed the contract, the designer can reasonably decline the "I think this button should be blue" Slack with "we'll look at it in the next tokens pass, but it's below the sign-off line".

## Protecting design time from Founder-Mode without going dark

The Founding Designer needs deep-work time — four-to-six-hour stretches of uninterrupted making — to produce the artefacts the rest of this contract talks about. Without it, the designer becomes a ticket-service, which is what the entire module is written against. But the counter-failure — going dark for days, refusing meetings, not responding on Slack — breaks the CEO's confidence in the role and signals disengagement. The patterns below thread the needle.

### Design office hours

Two to three hours per week, posted on the shared calendar, open to anyone on the team. Half of the block is a synchronous "walk-up" room (video call or in-person) where anyone can drop a question. The other half is an async channel where the designer promises same-day response during the block. The office hours are the pressure-relief valve for the "I have a quick design thought" Slacks — they stop being urgent when there is a dedicated Thursday afternoon where they *can* be answered.

### Thinking blocks

Half-days, calendar-blocked, with the status set to a visible emoji or label the team has agreed means "deep block, please batch". Phone on do-not-disturb. The designer turns on Slack's scheduled-send feature so queued responses go out at the block's end. Two blocks per week is the floor; three is the healthy shape.

The blocks are the designer's single most important infrastructure. The contract names them as sacrosanct — only the same small set of triggers (prod outage with a design dimension, customer or press escalation on a hard clock) breaks a block. Everything else waits for the four-business-hour window.

### The "catching up now" response

The honest default reply to a Slack thread the designer missed during a block: *"I was in a deep block this morning, catching up now."* It is a complete sentence, it names the reason, and it signals the designer is re-engaging on their own clock. The CEO reads it and knows the block is real and respected; the designer reads it and feels permission to not apologize for the block.

The anti-pattern is the opposite: cryptic silence followed by a surprise ship. The CEO reads the silence as disengagement, and no amount of after-the-fact "I was heads-down" will undo the trust loss. The point of the protocol is to be *predictably unavailable*, not *mysteriously unavailable*.

### A sample weekly calendar skeleton

Illustrative only; every team will shape it differently. The skeleton below is the shape after the contract is written, assuming a small cross-functional team.

```
Monday
  09:00 – 12:00  Thinking block (deep work, no meetings)
  13:00 – 13:30  Product–design 1:1
  13:30 – 15:00  Design-review prep + team standup
  15:00 – 17:00  Flex / async catch-up / small-n research notes

Tuesday
  09:00 – 12:30  Thinking block
  13:30 – 14:00  Design-engineering sync
  14:00 – 15:00  Design review (per chapter 03)
  15:00 – 17:00  Critique archive + spec writing

Wednesday
  09:00 – 10:00  CEO 1:1
  10:00 – 12:00  Flex / stakeholder async / GTM batched requests
  13:00 – 17:00  Thinking block (half-day)

Thursday
  09:00 – 12:00  Thinking block
  13:00 – 15:00  Design office hours (sync + async)
  15:00 – 17:00  Hiring loop / interviews / portfolio reviews

Friday
  09:00 – 12:00  Thinking block OR ship-day prep
  13:00 – 14:00  Weekly ship review + archive
  14:00 – 16:00  Flex / planning next week
  16:00 – 17:00  Office hours overflow + end-of-week note
```

Three thinking blocks (Mon, Tue, Fri), one half-day block (Wed), named 1:1s with the CEO and PM, a review and a sync, and office hours on Thursday. Pulls forward from [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/)'s operating-cadence chapter; the same scaffolding applies at the Founding Designer's second-year scale.

## The conflict-escalation ladder

Every founding-stage team has disagreements. Most of them resolve in fifteen minutes between two people. A small fraction don't, and those are the ones the contract has to name a path for.

### The ladder

1. **The two parties talk** — voice or in-person, not Slack. Fifteen minutes, timeboxed. The question on the table is named out loud: *we disagree on whether this flow ships Friday*. The ground rule is that both parties leave with either a decision or an agreement to escalate — not with an unresolved thread.
2. **PM mediation.** If no decision, the PM joins. The PM's job is not to pick; the PM's job is to **name the trade-off and the business cost of each path**. "Ship Friday means we catch the release train and the churn-risk account stays on contract; wait two weeks means we ship the refinement but we miss the demo window." The PM writes the trade-off down.
3. **CEO escalation.** If the trade-off is unresolvable at PM level — or the stakes are high enough that a call is needed — the CEO decides. The CEO's job, again, is not to win the design fight; it is to make the trade-off visible to the team and, when necessary, call it based on business context the two parties don't carry.

### Move to voice fast

The failure mode is the Slack-thread war — twenty messages, each shorter and more clipped than the last, read by six people including the CEO, generating a political residue that outlasts the decision. The rule: **when a disagreement has produced more than four Slack messages on either side, somebody books a fifteen-minute call.** The contract names this threshold.

### Named example sketches

Illustrative only; teams and names invented.

- **Rhea (designer) vs. Marco (eng lead).** Rhea wants two weeks to refine the onboarding flow; Marco wants to ship Friday. They talk Wednesday afternoon for fifteen minutes — Rhea surfaces that the refinement removes two of the three top support questions; Marco surfaces that the Friday ship unblocks a demo on Monday. They agree to ship Friday with a two-week refinement sprint scheduled against the next cycle. No PM involvement needed.
- **Jun (DevRel) vs. the designer.** Jun wants to rename the top-nav's "Docs" to "Developers" to match a competitor; the designer thinks the rename obscures the quickstart. They talk, don't agree. The PM joins — frames it as a positioning trade-off, not a design trade-off, and sends it to the CEO. CEO calls: keep "Docs" for now, revisit in Q2 with data. Decision archived.
- **GTM lead vs. the designer.** GTM wants a redesign of the pricing page in three days for a conference. Designer refuses the timeline. They talk; GTM has misread the deadline — the real need is a one-page handout, not a pricing-page rewrite. Resolved before PM involvement; the clarifying-question rule did the work.

### The post-decision archive

Every escalated decision ends with a short written note — two to four sentences, in the same place as the craft-bar doc from [chapter 03](03-design-review-and-critique.md). Fields: *date, decision, who called it, trade-off, revisit-by*. The archive is light on prose and heavy on recall value. Six months in, when the "why did we call 'Docs' and not 'Developers'" question comes back, the archive answers in thirty seconds instead of a re-litigation.

The archive is also the most honest artefact the design program produces. It is how the next designer, the first PM, and the first design manager understand the team's actual decision-making DNA.

## The contract as a written artefact

Everything above collapses into a single one-page document. The document is the deliverable of this chapter.

### What the document contains

- **A responsibility matrix.** The ten to fifteen most common decision types, each with a Responsible / Accountable / Consulted / Informed cell.
- **The sign-off list.** What the CEO signs off on, what the CEO does not sign off on. Explicit.
- **The escalation ladder.** Two parties → PM → CEO, with the voice-fast and Slack-threshold rules.
- **The recurring meetings.** Design-eng sync, product-design 1:1, CEO 1:1, design review, office hours. Day, time, participants, agenda-link.
- **Office hours.** When, how, async channel.
- **The Founder-Mode interruption protocol.** Four-business-hour window, two response shapes, the small named set of break-the-block triggers.
- **Owners of each artefact** from the other chapters: hiring plan ([chapter 01](01-design-function-hiring-plan.md)), interview loop ([chapter 02](02-designer-interview-loop.md)), craft-bar doc ([chapter 03](03-design-review-and-critique.md)), ops system ([chapter 04](04-design-ops-minimum-viable-workflow.md)).

### Signed by the CEO

The contract is not a Notion page the designer wrote on a Saturday and quietly linked in #design. It is **co-signed by the CEO**, meaning: the CEO read it, agreed to it, and the designer can point to it when the next "quick thought" arrives mid-block. The co-signature is what gives the contract its teeth. Without it, the document is a wish list; with it, it is a shared convention.

### Versioned, revisited quarterly

The contract is not permanent. Every quarter — tied to the quarterly planning cycle — the designer and CEO re-read it, name what's stale, and ship a v2. New hires (first PM, first marketing designer, first DevRel) are triggers for a revision outside the quarterly rhythm. The design-review archive from [chapter 03](03-design-review-and-critique.md) is where the version history lives.

### A shape sketch

Illustrative; the actual doc should be in the team's writing voice and no longer than one page.

```markdown
# Design Cross-Functional Contract — v3 (2027-01)
Signed by: Designer <name>, CEO <name>. Revisit: 2027-04.

## Responsibilities
| Decision | R | A | C | I |
|---|---|---|---|---|
| Product discovery frame | PM | PM | Design, Eng | CEO |
| Design brief + prototypes | Design | Design | PM, Eng | CEO |
| Component API | Design | Design | Eng | — |
| Micro-interaction choreography | Design | Design | Eng | — |
| Micro-interaction performance | Eng | Eng | Design | — |
| Marketing-site shape | Design | Design | CEO, Marketing | — |
| Marketing-site copy voice | Marketing | CEO | Design | — |
| Pricing-page copy | Design | CEO | PM, Marketing | — |
| Hero + primary CTA | Design | CEO | Marketing | — |
| Brand identity shift | Design | CEO | — | All |
| A11y audit | Design | Design | Eng | CEO |
| Changelog cadence | DevRel | DevRel | Design | — |
| Design hiring plan | Design | CEO | — | All |

## Sign-off (CEO)
- Positioning (headline, subhead, "what it is")
- Brand identity shifts
- Pricing-page copy
- Hero shape and primary CTAs
- Launch surfaces
- Design hiring plan

## Not CEO sign-off
- Token values, component variants, in-app microcopy
- Spacing, density, visual-hierarchy below hero
- Design-review archive

## Escalation ladder
1. Two parties, 15 min, voice.
2. PM mediates, names trade-off.
3. CEO decides, trade-off visible to team.
Threshold: 4 Slack messages on either side → book a call.

## Recurring
- Mon 13:00 Product–design 1:1
- Tue 13:30 Design-eng sync
- Tue 14:00 Design review
- Wed 09:00 CEO 1:1
- Thu 13:00–15:00 Design office hours
- Fri 13:00 Weekly ship review

## Founder-Mode interruption protocol
- Respond within 4 business hours.
- Response shapes: "will address in 24h" OR "will batch for 1:1".
- Break-block triggers: prod outage w/ design dimension; customer/press
  escalation on hard clock. Nothing else.

## Artefacts
- Hiring plan: /docs/design/hiring-plan.md
- Interview loop: /docs/design/interview-loop.md
- Craft-bar doc: /docs/design/craft-bar.md
- Ops system: /docs/design/ops.md
- Decision archive: /docs/design/decisions/
```

One page, printable, memorable. The designer sends it to every new hire on day one and re-sends it to the CEO on each quarterly revision.

## Summary

- **The cross-functional contract is the explicit shape of the second year** — who signs off on what, how conflicts escalate, how deep-work time is protected without going dark.
- **Design × engineering lives on top of the mod-108 handoff**, with shared ownership of system components, a11y, and micro-interactions, and a weekly sync as the backbone.
- **Design × product splits cleanly when a PM exists** — PRD is PM, brief is designer, copy is shared with the designer leading voice; when the CEO is the PM, guard against the collapse by naming it in the contract.
- **Design × GTM runs on a clarifying-question discipline** — most urgent requests are not urgent, and a single-intake channel plus a four-business-hour response window keeps the trade-show-tomorrow pattern contained.
- **Design × CEO is the most load-bearing relationship**; the Founder-Mode interruption protocol, the weekly 1:1, and the explicit sign-off / not-sign-off lists are what let the designer protect deep work without reading as disengaged.
- **Protecting design time means office hours, thinking blocks, and the honest "catching up now" response** — predictably unavailable rather than mysteriously unavailable.
- **The escalation ladder is two parties → PM → CEO**, with the voice-fast rule, the Slack-threshold trigger, and a short written archive of each escalated decision.
- **The contract itself is a one-page, CEO-co-signed, quarterly-versioned artefact** that collapses the responsibility matrix, sign-off list, escalation ladder, recurring meetings, and interruption protocol into a shape the whole team can hold in their head.

The contract, the ops system from [chapter 04](04-design-ops-minimum-viable-workflow.md), the review ritual from [chapter 03](03-design-review-and-critique.md), the hiring plan from [chapter 01](01-design-function-hiring-plan.md), and the interview loop from [chapter 02](02-designer-interview-loop.md) together define the Founding Designer's operating envelope. The envelope is coherent; it is small enough to hold; it is written down. [Chapter 06](06-next-career-step.md) picks up the honest next-career-step question the designer who built this envelope is now sitting inside — stay and run the design program, step across into product leadership, take the title and leave, or shape a different next move.
