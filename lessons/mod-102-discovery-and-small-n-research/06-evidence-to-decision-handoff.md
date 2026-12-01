# From Evidence to Decision — Design Brief, Roadmap Bet, Kill

## Why this chapter

Research that does not change a decision is theatre. At founding stage, every hour of research time is an hour not spent shipping; the only defense of the research function against legitimate pressure to cut it is a *visible, repeated causal chain* from evidence to a decision the company would not otherwise have made. If you cannot point at (a) the evidence, (b) the artifact the evidence produced, and (c) the engineering ticket or the roadmap row the artifact changed, the research will die the first time the engineering team runs behind.

Three artifacts carry the weight of that chain at founding stage:

1. **The next-sprint design brief** — the one-page document that turns last week's evidence into this week's design work.
2. **The roadmap bet** — the paragraph that turns an opportunity on the OST into a company-level commitment ("we are betting the next six weeks on X, because evidence Y").
3. **The kill-the-feature decision** — the written note that retires a candidate solution because its load-bearing assumption failed.

All three are public, team-visible, and short enough that the CEO can audit them in a single sitting. This chapter describes the shape of each, the evidence trail each needs, and the cadence on which each is updated.

## The through-line — the opportunity-solution-evidence trail

Before the artifacts, the trail. Every decision at founding scale should be reachable from one of three starting points in a single hop:

- From the **OST opportunity** → the evidence that supports or refutes it (in Dovetail), the candidate solutions attached, the current assumption under test.
- From a **shipped feature** → the design brief that scoped it, the evidence cited in the brief, the measurement after shipping.
- From a **killed feature** → the assumption that failed, the evidence of the failure, the resources now reallocated.

The CEO's auditing question — the one you must survive — is almost always some form of "why are we doing this and not that?" The three artifacts below are designed so the answer is one link away.

## Artifact 1 — the next-sprint design brief

### What it is

A one-page Markdown or Notion document that turns a selected opportunity-plus-solution into this sprint's design work. The "sprint" at founding stage is the weekly cycle from [mod-101 chapter 02](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md), not a two-week scrum sprint. The brief is written *by you* (the Founding Designer) and read by the CEO and the engineer(s) who will build the thing.

The brief replaces the PRD / Product Requirements Document at this stage. Chapter 05 of [mod-101](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/05-pm-overlap-and-reconciliation.md) argues that pre-PM-hire the Founding Designer carries the PRD-shaped work; this is that work.

### The seven sections

1. **Opportunity (1 sentence).** The OST opportunity the sprint addresses, verbatim from the tree. Link to the OST node.
2. **Evidence (3–5 bullets, each with a Dovetail link).** The specific pieces of evidence — interview quotes, usability findings, analytics signals — that establish the opportunity exists and matters. Each bullet is one sentence, one link. If you cannot list three pieces of evidence, you are not yet ready to brief; go back to discovery.
3. **Success criteria (1–3 measurable statements).** What specifically will be different after we ship this? Phrased as desired outcomes using the minimise/maximise pattern from [chapter 02](02-jtbd-for-ai-products.md). "Reduce time-to-first-shareable-summary below 120 seconds for 4 of 5 new users" is a success criterion; "make summaries faster" is not.
4. **Load-bearing assumptions (list).** The assumptions this brief is resting on, with the riskiest first ([chapter 01](01-continuous-discovery-at-founding-scale.md)'s five categories). For each, say whether it has been tested and link to the result. An untested load-bearing assumption at the top of the list is a flag that the brief may be premature.
5. **Design direction (short — the surface).** What the surface actually is: wireframes or Figma frames linked, the specific states covered (empty, loading, success, error, refusal — see [`mod-104`](../mod-104-ai-specific-ux-patterns/)), the AI-specific behaviours. **Not a spec.** A paragraph plus one or two embedded images is enough.
6. **Out of scope (list).** What you are explicitly *not* doing in this sprint, so the engineers do not quietly ship it anyway and the CEO does not quietly expect it. This section is where a lot of the week's defensibility lives.
7. **Measurement plan (short).** The events to instrument (events from [chapter 04](04-small-n-analytics-and-session-replay.md)), the session-replay triggers to add, the usability follow-up study (if any) scheduled for the week after ship.

A good brief fits on one page. A brief that spills to two pages is usually hiding scope creep in sections 5 or 7.

### Cadence

A new design brief every weekly cycle. Posted in the shared `#product` or `#design` channel Monday morning, attached to the Linear project for the week. The brief is the primary artifact the CEO will read in the Founder-Mode interruption scenario (per [mod-101 chapter 02](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/02-ai-startup-operating-cadence.md)); it is what makes you legible.

### Anti-patterns

- **The brief with no evidence section.** It becomes a spec disguised as a brief; nobody can tell what question it is answering.
- **The brief with ten success criteria.** You are optimising for everything, which means nothing. Prune to 1–3.
- **The brief with "assumptions: none".** Every design decision rests on assumptions. Writing "none" means you have not identified them.

## Artifact 2 — the roadmap bet

### What it is

A short — three to five sentences — written commitment that the company will spend the next 4–8 weeks pursuing a specific opportunity, with named candidate solutions and named kill criteria. The roadmap bet is at the level above the weekly brief: it is *why we are running this stream of design briefs*, not *what to design this week*.

At founding stage the roadmap is not a quarterly plan or an annual OKR tree; it is a short list of concurrent bets ([Marty Cagan's framing in *Inspired*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and *Empowered*), typically 1–3 live at any time. You, as the Founding Designer pre-PM-hire, do not *own* the roadmap — the CEO does. You *propose* bets with evidence, and you *produce* the written bet when one is accepted.

### The six sections

1. **The bet (1 sentence).** "We are betting the next six weeks that [doing X] will improve [measurable outcome] for [specific customer segment doing specific job]."
2. **Why now (2–3 sentences).** The evidence that this is the right bet and this is the right time. Cite the opportunity, cite three or more Dovetail-linked pieces of evidence, cite the quantitative signal from [chapter 04](04-small-n-analytics-and-session-replay.md) if relevant.
3. **What we will have shipped at the end (bulleted).** The 4–8 week target state. Not features — *capabilities*. "A user can [verb] in under [time]" beats "we will have built the X page."
4. **Kill criteria (bulleted).** The specific results that would end the bet before it completes. "If after 4 weeks fewer than 2 of 5 users can [X], we stop and reassess." Kill criteria written in advance are the single highest-leverage habit against sunk-cost-driven roadmap drag.
5. **What we are not betting on (bulleted).** The opportunities the OST shows that are *not* in this bet. This section is the public commitment to deprioritise — the thing the CEO can point at next week when a shiny new customer request arrives.
6. **Review date.** A specific calendar date for the mid-point review and the end-of-bet review. These are on the team calendar before the bet starts.

### Cadence

Bets are written when the OST shows a converged candidate solution with evidence sufficient to justify the commitment. There is no fixed schedule — a bet is written when the evidence is ready, not on a timetable. At founding stage, roughly one bet every 4–8 weeks with 1–2 concurrent bets live. More than two live bets means the team is almost certainly thrashing.

### What distinguishes a bet from a brief

A brief scopes a week of design work. A bet scopes a quarter of company effort. The brief is yours to write; the bet is the CEO's to accept, and yours to draft and propose. When the brief and the bet disagree — the week's brief is drifting from the bet's scope — the brief is wrong, not the bet. (Unless evidence has changed enough to update the bet; in which case, update the bet in writing, do not drift-edit via briefs.)

## Artifact 3 — the kill-the-feature decision

### What it is

A one-paragraph written note that retires a candidate solution, a shipped feature, or an entire roadmap bet because the evidence no longer supports it. The kill is the *inverse* artifact of the roadmap bet and the design brief, and it is the most emotionally difficult of the three to produce — which is why it matters most that it be written down.

The founding-stage pathology without a kill artifact is that features limp on forever. Nobody ever formally kills them; they just stop getting attention; they remain in the sidebar as "we support this" until a customer complains two years later and you discover you have been paying maintenance on something nobody uses. Teresa Torres, Marty Cagan, and Shreyas Doshi all independently argue that the *written kill* is the single most underpracticed habit on under-performing product teams.

### The five sections

1. **What is being killed (1 sentence).** The specific feature, solution hypothesis, or roadmap bet, with a link to the original brief or bet.
2. **Why (3–5 bullets, evidence-linked).** The specific evidence that the load-bearing assumption failed. Cite JTBD interviews, usability findings, analytics, replay clips — whatever established the failure. The *evidence quality* of a kill is as important as the evidence quality of a ship.
3. **What we learned.** Not "we failed"; what we now know about the opportunity or the users that we did not know before. This is the part that makes the kill compounding — the next OST is better because of it.
4. **What we are redirecting to.** If you kill without saying what the resources now do, you are only half-killing. Point at the next opportunity on the OST or the next roadmap bet.
5. **The state of the surface.** Did we rip it out, hide it, feature-flag it off, leave it live? Users of the killed surface are owed either a migration path or a clear sunset communication; that work is also yours to coordinate.

### Cadence

Kill notes are written at the end of a bet (whether the bet shipped and succeeded, shipped and underperformed, or was stopped mid-bet via kill criteria). Also written at any point when an assumption test produces a clear invalidating result. There is no schedule for kills; there is a trigger ("this assumption failed" or "this bet reached its review date without hitting criteria").

### What makes kills emotionally sustainable

The honest answer is that kills are easier to write when they are expected in advance (section 4 of the bet — kill criteria). A kill written against pre-stated criteria is a *decision honouring an earlier decision*, not a reversal. Teams that write kill criteria in advance kill more cleanly than teams that do not; teams that do not write them learn to kill much later, more emotionally, and at higher cost.

## The audit — how the CEO reads your trail

At any moment the CEO can open the shared Linear / Notion workspace and see:

- The current OST (one link).
- The live roadmap bets (two or three documents, each < 500 words).
- The current week's design brief (one document, one page).
- The Dovetail research repository (one link, with recent insights pinned).
- The last three kill notes (one short document each).

If each of those exists and is up to date, the CEO can reconstruct — in 15 minutes — why the team is doing what it is doing. That reconstructability *is* the research function's defensibility. The research is not justified by how much research you did; it is justified by whether the decisions downstream of it are reachable from it.

Checklist for the audit:

- Every roadmap bet links to 3+ Dovetail-tagged evidence highlights.
- Every design brief links to its parent bet (or explicitly flags "no bet — tactical fix").
- Every shipped feature in the last 90 days has either a measurement result or a kill note.
- Every open opportunity on the OST has a last-updated date within 30 days (older than that = stale, prune or re-touch).

## Handing off to a PM when one is hired

[mod-101 chapter 05](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/05-pm-overlap-and-reconciliation.md) covers the PM-overlap reconciliation. The research trail is the *transfer artifact* — a PM arriving at month six with access to the OST, the briefs, the bets, the kills, and the Dovetail repository can rebuild your mental model in a few days. A PM arriving to find a Google Doc called "research notes" with 40 pages of interview transcripts and no tagging cannot. Writing the artifacts as if a PM were arriving *next month* produces better artifacts even if they never do.

## Three anti-patterns

### 1. "The insight is in the Figma file"

The design brief exists but the evidence section points at a Figma frame with a screenshot of a quote. Figma is not a research repository; it is a design tool. The evidence lives in Dovetail; the Figma frame can embed the clip, but the canonical home is Dovetail. Otherwise the evidence rots — screenshots do not update when the quote's context does.

### 2. The brief without a measurement plan

You write a strong brief, you ship, you move on. Two sprints later you cannot say whether the thing worked. The measurement plan section (section 7) is not optional; without it, you are relying on vibes to decide the next brief.

### 3. The kill that is a pivot in disguise

"We are killing X and instead building Y, which is basically a reworked X." No. If Y is a candidate solution for the same opportunity, that is an iteration, not a kill. If it is a different opportunity, write the kill and the new bet separately — they are different decisions, and conflating them hides which evidence you are responding to.

## Summary

- Research only earns its seat at founding stage when it visibly changes decisions. Three artifacts carry that chain: **the next-sprint design brief, the roadmap bet, and the kill-the-feature decision**.
- The **design brief** is the one-page weekly handoff from evidence to engineering. Seven sections, each short, always with linked evidence.
- The **roadmap bet** is the 4–8 week company commitment with pre-stated **kill criteria**. 1–2 bets live at once; no more.
- The **kill note** retires a solution or a bet in writing, with linked evidence and a redirected resource plan. Teams that write kill criteria in advance kill more cleanly.
- The CEO should be able to reconstruct the whole research-to-decision trail in **15 minutes** from the shared workspace. That reconstructability is the research function's defensibility.
- When a PM is hired, these artifacts are the **transfer**; write them as if a PM were arriving next month, even before one is.

That closes mod-102. [mod-103](../mod-103-zero-to-one-product-design/) picks up the product-surface work that these briefs scope — zero-to-one AI MVP design — and [mod-104](../mod-104-ai-specific-ux-patterns/) deepens the AI-specific UX surfaces the briefs will keep returning to.
