# Async Design Critique Without Peer Designers

## Why this chapter

Design critique, in a mid-stage org, is run by a design manager with a room full of peer designers. Each designer shows work; the room pushes back with vocabulary the room shares; the designer updates the file and ships. Almost none of that infrastructure exists for a Founding Designer. You are the only designer on the team; the "peer" audience is the CEO, the founding engineer, maybe a GTM hire — none of whom share your vocabulary and all of whom are working on their own thing most of the week. If you wait for the mid-stage critique shape to exist, you ship without critique; if you try to force a standing-room sync, you absorb an hour of the founding team's week for a ritual they will not value.

This chapter lays out a working critique shape for the founding stage: a **self-review discipline** that catches most of what a peer designer would have caught, an **async critique ritual** that gets the founders and engineers to review design without pulling them into a meeting, and the **evidence-grounding discipline** that keeps the critique honest by routing it through user research rather than opinion. The whole system is designed to produce defensible design decisions without the staffing or cadence that larger-org critique assumes.

The primary references for critique as a practice are [Julie Zhuo's writing on design feedback](https://www.juliezhuo.com/) and her [First Round Review archive](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/); [Rikard Shah / Bokardo-era *Discussing Design*](https://www.oreilly.com/library/view/discussing-design/9781491902400/); and [NN/g on heuristic evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/) for the heuristic layer.

## The self-review discipline — six checks before you share

Before a design artifact goes in front of the founders or engineers, run it through six self-checks. Each is a 5-to-15-minute pass. The checks are ordered so that each one builds on the previous.

### Check 1 — the one-sentence bet

Write, in one sentence, the product bet this surface is testing. If you cannot write it cleanly, re-read [chapter 01](01-scope-compression-and-galls-law.md); the surface is almost certainly under-compressed or the bet has not been named. A critique that does not start from the bet is a critique about aesthetics, which is the wrong altitude at this stage.

### Check 2 — the heuristic pass

Walk the surface through Nielsen's ten heuristics (from [chapter 02](02-nielsen-heuristics-regrounded-on-ai-saas.md)), noting violations at the four-level severity scale. This is the single most effective filter for catching obvious issues before you take them to the team. Use the single-evaluator two-pass method from chapter 02; the second pass a day later catches things the first pass misses.

### Check 3 — the signification audit

Run the four audits from [chapter 03](03-affordances-signifiers-and-modern-saas-patterns.md): the 5-second test, the alt-text walk, the keyboard walk, the mobile walk. Each takes five minutes. The audit catches affordance / signifier gaps that are invisible to the designer who drew the surface.

### Check 4 — the state-coverage check

For every screen, confirm all six states ([chapter 05](05-information-architecture-flow-and-state-coverage.md): empty, loading, error, success, permission-denied, degraded) are either designed or explicitly deferred. Missing states are the most common ship-day bug for a founding-stage team; catching them here is cheaper than catching them in review.

### Check 5 — the evidence check

For every major design decision on the surface, what evidence supports it? This is where [`mod-102`](../mod-102-discovery-and-small-n-research/) pays off — if the discovery work was done, the surface should be able to cite discovery evidence for its load-bearing decisions. "Why is the primary action 'jump to source' and not 'export'?" should have an answer that references an interview, a JTBD synthesis, or a usability finding. If the answer is "because I preferred it", the decision is not grounded.

### Check 6 — the fidelity check

Is this artifact at the right fidelity for the conversation it is about to have ([chapter 04](04-the-fidelity-ramp.md))? A hi-fi mockup going into a structural-flow conversation is over-fidelity; a wireframe going into engineering handoff is under-fidelity. Mismatched fidelity is a common source of critique misfire — the team ends up critiquing the wrong thing because the fidelity signalled a different conversation.

Six checks, one hour total, done in your maker block before the artifact is shared. This is the substitute for a peer-designer review.

## The async critique ritual — four moves

Once the self-review has passed, run an async review with the founding team. Four moves, no meeting required.

### Move 1 — write the frame, not just share the file

Post the artifact with a short written frame (four to seven sentences) answering:

- *What is this?* One sentence naming the surface and the bet it is testing.
- *What am I asking you to look at?* Specifically. "This is the first-session flow. I want feedback on the shape of the five screens and the clarity of the primary action. I am not asking about colour yet." Precise framing prevents the drift into pixel-level feedback on a flow-level artifact.
- *What did I decide and why?* Two or three sentences on the major decisions and their evidence (Check 5 above).
- *What is still open?* One or two decisions you have not resolved and want team input on.
- *By when?* A specific deadline for responses. "By end of Thursday" beats "when you have time", which means never.

This frame is the single biggest lever for getting useful async critique. Without it, founders and engineers open the Figma file, look at the hero image, drop a 👍, and move on. With it, they know what to look for.

### Move 2 — route by role

Not every stakeholder is useful on every question. The CEO is useful on the bet, the positioning, and the brand feel. The founding engineer is useful on feasibility, on state-coverage reality, and on component choice relative to the stack. A sales / GTM hire is useful on the conversion story. Tag each of them with the specific question you want their input on, not a generic "feedback welcome". Role-routed questions get specific answers; generic "feedback welcome" gets generic 👍.

### Move 3 — hold the artifact for a bounded window, then decide

The artifact is open for feedback for a bounded window — typically 24 to 48 hours at founding-stage velocity. At the window's end, *you make the call* on each piece of feedback: adopt, defer, or reject with a reason. Post the decision log back in the same thread. This is the critical move; without it, the artifact becomes a long-tail comment thread that never closes and the surface never ships.

Marty Cagan's framing in [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/) and Julie Zhuo's writing on design-review mechanics both make the same point: *the designer is the owner of the design decision; the team is the input*. A critique ritual that lets input become a veto is dysfunctional.

### Move 4 — surface the hard calls

Some pieces of feedback cannot be resolved async — a genuine disagreement about the direction, a founder who wants a feature you believe is out of scope, a brand-feel disagreement. For those, schedule a 30-minute sync with the specific stakeholder(s) and bring: the evidence from check 5, the heuristic violations from check 2 if they apply, and two or three options you have considered. The sync is a decision meeting, not a critique meeting; you are asking the stakeholder to pick between well-specified options, not to brainstorm.

## The evidence-grounding discipline

The critique's honesty comes from grounding every claim — on either side — in evidence or a named principle. Three sources of evidence, in roughly increasing weight:

### 1. The design heuristic or platform HIG reference

"The primary action on this screen is not sufficiently signified; per Nielsen heuristic 6 and the Material Design 3 button guidance, the secondary button should be visually quieter." A reference to a published heuristic or HIG is the cheapest form of evidence and settles most low-stakes critique.

### 2. The discovery synthesis

"The summary action should jump to source, not export, because in the JTBD interviews three of five participants said the verification step was the one they lost time on." A reference to the discovery synthesis from [`mod-102`](../mod-102-discovery-and-small-n-research/) is the most load-bearing evidence at founding stage. Your design-brief trail ([`mod-102`](../mod-102-discovery-and-small-n-research/) chapter 06) is specifically designed to be the citeable artifact for this kind of grounding.

### 3. The usability-test finding

"Four of five users clicked the icon-only button expecting a tooltip; the button itself was invisible to them in the 5-second test." A specific usability finding is the strongest grounding; it ends most disagreements because it names a specific user behaviour on a specific screen.

A critique that is only grounded in "I think" or "it would be better if" is a critique about taste. Taste is legitimate — taste is part of craft — but it is lower-weight evidence than any of the three above. When taste collides with heuristic or evidence, the heuristic or evidence usually wins, and surfacing the conflict is the critique's job.

## Running the single weekly design-critique ritual

Zooming out from per-artifact critique to the team-level ritual: founding-stage teams benefit from a single weekly design-critique slot, typically 30 minutes on the same day each week, immediately before or after the weekly product review. The ritual's shape:

- **Owner**: you (Founding Designer). You run the meeting; nobody else will.
- **Audience**: the founding team. Attendance is encouraged but not required; async catch-up is acceptable.
- **Agenda** (30 min):
  - 5 min: what shipped since last week's critique and the top piece of user feedback / data on it.
  - 10 min: the current week's artifact at its current fidelity. You walk the room through it in 5 minutes; 5 minutes of structured questions.
  - 10 min: the single hard call you want the team on. Two or three options with evidence; the team makes the call.
  - 5 min: what's up next week and the single piece of discovery evidence you are chasing.
- **Artifact**: a one-page written summary, posted in Slack / Linear / Notion, that lives after the meeting. The ritual's survival does not depend on perfect attendance; the written artifact is what the team reads async.

The Linear Method's [ritual framing](https://linear.app/method) is the reference for the ritual-as-cadence shape. The ritual is cheap, bounded, and produces a visible artifact every week. If you run it for three consecutive weeks, the founders will not need to be convinced of its value; they will defend it for you.

## Three critique anti-patterns

### 1. The hallway Slack critique

The founding engineer sees a Figma file, posts "🤔 the button seems off", the designer responds, the founder jumps in, three people have different opinions, nothing is decided, the artifact moves on. The fix is the written-frame discipline (move 1 above): if the designer did not ask for specific feedback, random feedback should not be treated as critique input. Not every thumbs-up is critique; not every hallway Slack message deserves a design response.

### 2. The CEO as single-point design reviewer

Every design decision routes through the CEO. The CEO's taste becomes the product's taste. The CEO is bursty and sometimes wrong. The fix is to establish, in writing, which decisions the CEO owns and which the designer owns, with the evidence-grounding discipline as the arbitration mechanism when the two disagree ([`mod-101`](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) chapter 03 covers the operating-contract version of this).

### 3. The "we'll look at it in critique" indefinite defer

A design decision is open; the designer defers it to the next critique; the critique is skipped because of a shipping sprint; the decision ships un-resolved because engineering guessed. The fix is the bounded-window discipline (move 3 above): if an artifact has been in critique for 48 hours and feedback did not resolve a decision, the designer makes the call and moves on.

## What NOT to carry at this chapter's altitude

- *The design-program leadership scale* — hiring peer designers, designing a review ritual that scales to 4+ designers — is [`mod-112`](../mod-112-design-program-leadership/). This chapter's scope is the founding-stage shape when you are the only designer.
- *User research as a stand-alone practice* — [`mod-102`](../mod-102-discovery-and-small-n-research/). This chapter uses research evidence as grounding; the practice of generating it belongs there.

## Summary

- **Self-review before share**: six checks — one-sentence bet, heuristic pass, signification audit, state-coverage check, evidence check, fidelity check. One hour, done in your maker block.
- **Async critique in four moves**: write the frame, route by role, bounded window with a decision log, surface the hard calls.
- **Evidence grounding**: heuristic / HIG references, discovery synthesis, usability-test findings. Taste is legitimate but lower-weight.
- **Weekly design-critique ritual**: 30 minutes, same slot, agenda = what shipped / this week's artifact / the hard call / what's next. One-page written artifact outlives the meeting.
- **Anti-patterns**: hallway Slack critique, CEO as single-point design reviewer, indefinite "we'll look at it in critique" defer.

[Chapter 07](07-ship-vs-polish-at-founding-stage.md) picks up the hardest critique question: given the self-review has flagged a known rough edge, do you ship anyway and defer it, or do you hold the surface until the edge is fixed?
