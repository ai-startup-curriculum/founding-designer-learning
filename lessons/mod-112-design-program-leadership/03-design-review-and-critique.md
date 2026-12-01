# Design Review and Critique at Founding Stage — The Rituals That Build a Craft Bar

## Why this chapter

The craft bar of a founding-stage product does not decay in a single catastrophic moment. It decays one PR at a time. A chip of contrast lost in a dark-mode toggle that nobody reviewed because it was *just a theme fix*; a loading state inherited from a template because the designer was in a meeting that morning; a confirmation dialog copied from the checkout flow because *copy from there, we can polish later*; a typography scale broken in one modal because the component was new and the tokens hadn't been agreed on yet. None of these moments are visible in isolation. Six months of them, compounded across every surface the product touches, is the difference between a product that reads as crafted and a product that reads as *written by people who had a lot of other things to do*.

The only long-term defence against this slow decay is **ritual**. Not a one-time design standard, not a Figma library, not a Notion page titled *Design Principles*. Ritual: the recurring, low-friction, honest moments when the team looks at the work together and asks *is this the strongest version we can ship*. Rituals produce two things a founding-stage team cannot buy any other way — a shared vocabulary for what *good* looks like at this company, and a track record of saying *no, let's try again* that becomes the oral history of the craft bar for the next hire to inherit.

Founding-stage review, though, cannot be the big-team formal critique the Founding Designer may have grown up with at Airbnb, Figma, or Stripe. A five-person team cannot spend ninety minutes in a critique room three times a week; the arithmetic alone kills shipping velocity. What the founding stage needs instead is a *lighter, more frequent, more honest* set of rituals — shorter sessions, written-first where possible, with clear lanes between the kinds of question being asked. The ritual that works at ten designers kills the team at two. The ritual that works at two has to be designed on purpose.

This chapter walks seven sections.

- **The three kinds of design review.** Direction, craft, ship — and why collapsing them into one meeting loses on all three.
- **Written vs. verbal critique.** The pattern worth stealing from Amazon memos and the Basecamp / Linear writing-first culture.
- **The craft bar in the open.** The running document of *good examples we point at* and *anti-patterns we have rejected*.
- **Calibration against a reference.** The monthly or quarterly ritual that keeps the team's eye tuned to craft outside the company bubble.
- **Running critique without being brutal and without being nice.** The language patterns the designer-lead has to model.
- **The async critique channel.** The Slack / Discord / Linear-comment convention that keeps critique flowing across time zones.
- **Critique with non-designers.** How to invite engineers, PMs, and founders in without devolving into *make the button blue*.

This chapter sits between [chapter 02](02-designer-interview-loop.md), which covered how the second and third hires arrive, and [chapter 04](04-design-ops-minimum-viable-workflow.md), which picks up the operational cadence — the week, the week-over-week, the quarter — that the rituals in this chapter plug into. The hiring plan in [chapter 01](01-design-function-hiring-plan.md) is the scaffolding for *who is in the room*; the critique rituals here are *what happens when they are*.

## The three kinds of design review

Most founding teams, when they start running design review at all, collapse three distinct questions into one meeting. The result is a sixty-minute block where the product manager wants to know *should we build this*, the designer wants to know *is this the strongest version*, and the engineer wants to know *when can I start*. Nobody's question gets fully answered, the designer leaves feeling vaguely defensive, and the ritual slowly dies because nobody can remember what it was for.

The fix is to name the three kinds of review explicitly, run them separately, and keep each one short enough that it fits inside a founding-stage week.

### Direction review — *is this the right thing to build*

The direction review happens **before design starts**. The attendees are the Founding Designer, the founder (or whoever carries product vision at this stage), and the PM if there is one. The question on the table is *what problem are we solving, for whom, and what does the smallest-correct version look like*. The output is a go / no-go call and a scope — three bullets on what is in, three bullets on what is explicitly deferred.

This review is short. Twenty to thirty minutes. The artefact going in is a one-page brief — problem statement, who hurts, hypothesis, scope boundary. The artefact coming out is either *yes, design starts this week, with this scope* or *no, we need another conversation with two customers first*.

Collapsing direction review into craft review is the most common founding-stage failure mode. When a half-designed Figma file shows up in a critique and the founder's first reaction is *wait, I'm not sure we should be building this at all*, the designer has already spent three days on the wrong thing. The direction review is cheap; the craft that follows is expensive. Get the direction call before the craft investment.

### Craft review — *is this the strongest version*

The craft review — or critique, in the traditional sense — happens **mid-design, on work in progress**. The attendees are the design team (at founding stage: the Founding Designer alone or with one or two other designers; sometimes a founder who has strong craft instincts gets invited, but it is a design-team meeting, not a product meeting). The question on the table is *given the scope the direction review set, is this the strongest version of the work*. The output is craft notes — what is working, what is not, which alternates were tried and why they were rejected.

This is the review that most closely resembles the critique traditions documented in Julie Zhuo's writing on critique <!-- needs-research: confirm URL --> and in Adam Connor and Aaron Irizarry's *Discussing Design* <!-- needs-research: confirm URL -->. The point is not to converge on a single answer; it is to pressure-test the design, surface the questions the designer is still sitting with, and sharpen the next iteration.

At founding stage this is a forty-five minute block, run at most twice a week. The designer brings two or three frames and the explicit question they are stuck on; the group responds. Everyone leaves with a shorter list of open questions than they came in with.

### Ship review — *is this ready to ship*

The ship review happens **after engineering integration**. The attendees are the designer, the engineer who built it, and whichever founder or PM has ship sign-off. The question on the table is *does this match the design, does it handle the edge states, is the copy right, are the empty / error / loading states correct, can we turn it on for real users*. The output is ship or block.

Ship review is often ten to fifteen minutes and happens in the staging environment, not in Figma. It is the final gate before a feature flag flips. At founding stage it sometimes collapses into a Loom walkthrough with written comments instead of a synchronous call — perfectly fine, as long as the gate exists.

The worst version of founding-stage review is one meeting where direction, craft, and ship all collide. The designer is defending the direction to the founder, defending the craft to themselves, and defending the ship-readiness to the engineer, all in the same thirty-minute block. Separate the three and each one gets ten times sharper.

## Written vs. verbal critique

The pattern worth stealing from the writing-first cultures at Amazon <!-- needs-research: confirm six-page memo canonical source URL -->, Basecamp <!-- needs-research: confirm Jason Fried / Basecamp written-first URL -->, and Linear <!-- needs-research: confirm Linear Method URL --> is the discipline of *write first, discuss second*. The Amazon six-page memo is read in silence for the first fifteen minutes of every meeting; the Basecamp pitch is written and circulated before any synchronous conversation happens; the Linear Method's written-first bias is a core part of how the company operates. The pattern applies directly to founding-stage design critique and solves the two most common failure modes at once — performative critique and the loudest-voice-wins dynamic.

The craft-review shape that works at founding stage:

- The Founding Designer writes a short memo — roughly 400 words — titled *what I am trying to do and what I am unsure about*. It is pinned to a Figma file (or links to one) with three frames: the current version, the alternate direction they tried, and the specific state or interaction they are stuck on.
- The team reads in silence for ten minutes. During the read, participants write comments directly into the document — questions, reactions, suggested alternates, references to similar patterns they've seen elsewhere.
- The remaining twenty minutes discuss only the **unresolved threads** — comments that got replies, comments that disagreed, comments that opened a new question. Threads where the written response already resolved the point get skipped.

Why this works at founding stage:

- **It filters out performative talk.** The team member who loves the sound of their own voice has to type instead of orate; the team member who is quiet but perceptive has equal real estate on the page.
- **It surfaces the actual design question.** Writing the 400-word memo forces the designer to name what they are unsure about, which is the actual question critique is for. Without the memo, the critique often spends the first fifteen minutes trying to figure out what the designer was trying to do.
- **The written artefact becomes an archive.** Six months in, the second designer joining the team can read a year's worth of critique memos and absorb the craft reasoning without having been in the room. The archive is the oral history, made durable.

The memo template:

```markdown
# Critique: <project name> — <date>

## What I'm trying to do
<2–3 sentences: the user problem, the scope the direction review set,
and the version I'm currently on.>

## What's in the frames
- Frame 1: <the current primary direction>
- Frame 2: <the alternate I tried and why I moved away from it>
- Frame 3: <the specific state / edge case I'm stuck on>

## What I'm confident in
<2–3 bullets: the parts of the design I'm not asking critique on.>

## What I'm unsure about
<3–5 bullets: the specific open questions. Each one should be
answerable, not "is this good".>

## References I'm pulling from
<1–3 links or screenshots of patterns I'm drawing on, if any.>

## What would be most useful from this critique
<1 sentence: "help me decide between X and Y" or "help me stress-test
the error flow" or similar.>
```

The 400-word ceiling matters. A memo that runs to twelve hundred words signals that the designer has not yet figured out what they are asking for and needs another day of thinking before bringing the work to the room. The constraint is forcing clarity, not just saving reading time.

## The craft bar in the open

The second ritual worth building from day one is a **running document of the craft bar**. Not a static style guide, not a design-principles poster — a living artefact that collects, in the open:

- *Good examples we point at* — specific interactions, screens, flows, animations, copy, loading states that the team considers exemplars. Both from inside the product and from products the team admires.
- *Anti-patterns we have rejected* — specific moments where the team has consciously decided *we do not do this*, with the reason recorded.

The document lives in Notion, Figma, or a pinned channel post — whatever the team's writing surface is. Growing it is a weekly act; the Founding Designer adds one or two entries per week, drawn from whatever shipped and whatever got rejected in critique that week.

Externalized craft calibration is not a new pattern. Stripe Press <!-- needs-research: confirm URL --> is in part a published statement of what Stripe's craft bar looks like; the Linear Method <!-- needs-research: confirm URL --> is Linear's craft bar in prose form; Rauno Freiberg's writing and video sketches <!-- needs-research: confirm URL --> publish micro-interaction craft at a level most product teams would benefit from internalizing; Pentagram case studies <!-- needs-research: confirm URL --> are craft calibration published as marketing. A founding-stage team cannot afford to publish any of this externally, but the internal version — scrappy, Notion-page scrappy — is the same move.

Example entries:

```markdown
## 2026-10-14 — GOOD: Linear's issue-create keyboard flow
Opening the issue-creator (C), typing the title, hitting Cmd+Enter
to submit, all without touching the mouse. The whole flow takes
~3 seconds. We want our quick-add to feel this fast — currently
it's ~7 seconds because we're waiting on an animation.

## 2026-10-21 — ANTI-PATTERN: the "are you sure" modal on destructive action
Rejected in the delete-workspace design review. If we have to
ask "are you sure", the action is too destructive to be one click
away. Fix the entry, don't add a confirmation. Exception: hard
delete of billing-relevant data.

## 2026-11-03 — GOOD: Arc Browser's tab-archive animation
<!-- needs-research: confirm Arc Browser URL -->
Tabs don't vanish — they fold into the sidebar with a 200ms
easing that makes it feel like the tab went somewhere, not died.
Our "task completed" state should borrow this: things complete,
they don't disappear.

## 2026-11-09 — ANTI-PATTERN: feature-named dropdown labels
Rejected in the settings-page redesign. "Workspace Studio
Settings" is three internal words stacked. Label the thing by
what the user came to do, not what we call it internally.

## 2026-11-20 — GOOD: our own error-recovery copy in the import flow
When an import fails, we show the row that failed, the reason in
plain English, and a one-click "retry just this row". This is
the level of recovery we want every error state to reach.
```

Two rules keep the document alive. First, **every entry is dated and attributed**, so a new hire can trace who flagged what and when. Second, **entries get retired** — if an anti-pattern has been impossible to avoid for three months, either the team re-litigates the rule or the rule was wrong. A craft bar that only grows is a craft bar that accumulates contradictions.

The document is also the single artefact that most helps the designer-lead calibrate the second and third hires in critique. When a new designer brings work to critique and the response is *this feels off*, the lead can point at three entries in the craft-bar doc that make the *off* specific. Without that document, *off* is a founder opinion; with it, *off* is a company-level decision with a paper trail.

## Calibration against a reference

Critique inside the company is necessary but insufficient. A team that only ever looks at its own work slowly drifts — the bar becomes *better than last week's version of ourselves*, which is not the same as *the best version of this interaction a person building in 2026 could ship*. The second-order problem is that the team loses the ability to *see* excellent craft outside the company, because the eye has retrained itself on the company's own house style.

The fix is a monthly or quarterly ritual that is sometimes called a *craft-walkthrough*, sometimes a *reference study*. It is thirty to forty-five minutes, run once a month at founding stage and maybe quarterly as the team grows.

The agenda shape:

- **Pick one product you admire.** Linear, Arc Browser <!-- needs-research: confirm Arc Browser URL -->, Things <!-- needs-research: confirm URL -->, Framer <!-- needs-research: confirm URL -->, Stripe Dashboard, whatever the team is currently calibrating against. Rotate across sessions so the team does not collapse to a single reference.
- **One team member screenshares and walks through five to seven specific interactions in the product.** Not the whole product — specific moments. The sign-in flow. The empty state of the main screen. The keyboard-driven command palette. The hover state of the primary card. The error state when the user is offline.
- **For each interaction, the group names three things.** What the product does. What the product explicitly does *not* do (restraints are often the craft move). What they would borrow or learn from.
- **The session ends with two or three entries added to the craft-bar doc** — things the team is going to steal, things the team is going to explicitly avoid.

The ritual's purpose is not to copy a competitor; it is to keep the team's eye calibrated to craft that lives outside the company bubble. A team that has not done a reference study in six months is a team whose critique vocabulary has narrowed to the company's own patterns, and whose craft bar is slowly drifting toward *whatever we shipped last*.

Keep the reference pool wide. A Linear walkthrough this month, a Pentagram case-study walkthrough next month, a Rauno Freiberg micro-interaction compilation the month after. The reference is not always *another product like us*; sometimes it is *a brand system*, sometimes *an editorial site*, sometimes *a hardware product's packaging*. The transferability of the craft lesson is the point.

## Running critique without being brutal and without being nice

The single hardest craft of the designer-lead at founding stage is not Figma; it is the voice critique gets delivered in. There are two failure modes, and both are everywhere.

- **Brutal-honest.** The critique is accurate, direct, and withering. It is also demoralizing, defensive-making, and over time corrosive to trust. The designer stops bringing work in progress to the room because the price of exposure is too high. The craft bar stays high for a while, then collapses when people start shipping without showing.
- **Too-nice.** The critique is generous, warm, and encouraging. It is also non-specific, non-actionable, and over time corrosive to craft. Nothing improves because nothing is clearly named as not-yet-strong. The team feels great after critique and the product ships at a lower bar every quarter.

The designer-lead's job is to model and enforce a middle voice — specific, direct, and *about the work, not the person* — and to insist that the team's critique language converges on it. The most reliable tool is a short set of language patterns the lead uses visibly and that the team starts to mimic:

```markdown
# Language patterns for founding-stage critique

## Instead of "this is wrong" — say "I am confused about X"
Locates the issue in the critic's reading, not the designer's
competence. Opens a diagnostic conversation, not a defence.

## Instead of "do Y" — say "what if you tried Y"
Keeps the design decision with the designer. Offers an alternate
to pressure-test, not an instruction to execute.

## Instead of "you forgot Z" — say "I notice Z; what is the thinking"
Assumes the designer has reasoning the critic hasn't heard yet.
Often the designer *did* think about Z and made a trade-off; the
question surfaces the reasoning instead of overriding it.

## Instead of "I don't like this" — say "I'm bouncing off <specific thing>"
Localizes the reaction to a specific element. "Don't like" is
unfalsifiable; "bouncing off the heading weight" is actionable.

## Instead of "nice work" — say "<specific moment> is doing a lot
of work for the design"
Praise that lands is praise that names a specific move. Generic
praise is background noise.
```

These patterns are not a politeness protocol. They are a precision protocol. *I am confused about X* is more useful critique than *this is wrong* because it tells the designer exactly where the design is failing to communicate, and leaves them free to fix the communication rather than defend the design. The founder or engineer who has not been trained in critique language will often default to *this is wrong* or *I don't like this* out of good-faith directness; the designer-lead's job is to model the sharper version until the team adopts it.

A useful enforcement move: the lead, in their own written critique comments, visibly uses the patterns. After a few weeks the rest of the team's comments start to shift. Culture, in a five-person team, is built by whoever models it most visibly most frequently.

## The async critique channel

Founding-stage teams span time zones, deep-work blocks, and asymmetric schedules. Critique that only happens in scheduled synchronous meetings leaves half the week's work un-reviewed. The async critique channel — a Slack or Discord channel, or a convention in Linear comments — is how critique keeps flowing.

Posting rules keep the channel useful:

- **Attach the frame.** Every post includes a screenshot or a Figma frame link. Critique without a specific artefact becomes philosophical, which is the opposite of what critique is for.
- **State the question.** *Should this be a modal or a panel*, or *the error state on line 2 feels cramped — what would you do*, or *I'm about to ship this; last chance to flag anything*. A question tells the reader how to help.
- **Tag who you want eyes from.** `@sam` if you specifically want Sam's eye, `@design` if anyone on the design team is welcome. Open posts without a tag often get no response; the designer feels unheard; the channel's trust erodes.

Response norms are equally important:

- **A single emoji reaction (eyes, thumbs-up) = seen.** This tells the author their post isn't invisible. Zero signal is the worst signal.
- **A written comment = engaging.** Follows the language patterns above. Specific, about the work, with a suggestion or question attached.
- **The author resolves.** Once the author has taken the critique on board and iterated (or consciously chosen not to), they drop a short *updated — see new frame* or *decided to keep it because X, thanks for the eye* comment and the thread closes.

Why this works at founding stage:

- Critique keeps flowing across the time zones the team actually works in. The designer in London posts at 6pm; the designer in SF reads at 10am the next day; the loop closes without a meeting.
- The channel becomes a searchable archive. *Did we decide anything about modal-vs-panel in the past month* — searchable. Synchronous critique disappears into memory; async critique leaves a trail.
- The threshold for bringing work to critique drops. A designer who is embarrassed to schedule a meeting to show a loading state is perfectly willing to drop a screenshot into a channel. More critique happens because more surfaces have a cheap venue.

One anti-pattern worth naming: the channel that is *announcements-dressed-as-critique*. Someone posts a final design with *thoughts?* and no real question; the reactions roll in; the designer ships it unchanged. That is not critique; that is applause. The posting rules above — the question, the tag, the frame — are the structural defence against it.

## Critique with non-designers

The hardest critique conversation at founding stage is the one with non-designers. The founder opens the Figma file, sees the dashboard the designer has spent three days on, and says *I think the button should be blue*. The engineer in the ship review says *I would move this element up*. The PM says *I don't like this*. Each of these is a well-meaning attempt to help; each of them, if accepted at face value, degrades the craft bar one small decision at a time.

The move is not to shut non-designers out of critique. In a five-person team the founder, the engineers, and the PM *should* be reviewing work — their reading of the product is often sharper than the designer's because they have fewer craft reflexes to protect. The move is to **invite them into critique at the altitude where their reading is strongest**, and to politely wall off the altitudes where it is not.

The framing that works, when sharing work with a non-designer:

- **"Here is the design question I am sitting with, not the choice I am defending."** Signals that critique is welcome and locates the critic in the diagnostic mode rather than the override mode. Pairs well with the written-first memo pattern above — the memo *is* the question.
- **Prompts that invite reading, not voting.** *When you first open this screen, what do you think it is for?* elicits a first-impression comprehension check that a designer cannot give themselves. *Do you like it?* elicits a preference, which is the weakest signal in design feedback. Prompts that ask *what do you see / what do you think this does / what feels off* are usable; prompts that ask *is this good* are not.
- **Thank the specific observation, not the opinion.** *That's really useful — I hadn't noticed the hierarchy was reading past the primary action* lands differently from *great point, thanks*. The former teaches the critic what a useful comment looks like; the latter teaches them to say anything and be thanked.

The implicit-expertise rule — the move the designer-lead has to teach the room, gently, until it becomes default — is that **non-designers critique at the altitude of their expertise, not everyone's expertise at once**.

- **Engineers critique handoff and feasibility.** *The way this is specified is going to be a two-day build; is it worth it?* *The animation you're drawing is possible but it will have jank on low-end devices; here's the alternate.* *The spec doesn't say what happens when the API returns 429.* These are first-rate critique inputs from engineers. Engineers reading a design and saying *I think the spacing is off* is at the wrong altitude.
- **PMs critique framing.** *The user problem you are solving is sharper than the headline on this screen suggests.* *This design assumes the user has already set up X; our data says 40% haven't.* *The success state doesn't tell the user what to do next, and this feature is supposed to drive upgrade.* First-rate PM critique.
- **Founders critique positioning and taste.** *This doesn't feel like us; we are supposed to feel calm, this feels frantic.* *A customer would open this and think we are more enterprise than we are.* *This is the moment in the product where the magic happens and the design is not carrying that weight.* First-rate founder critique.
- **Strangers in the office critique first-impression comprehension.** *What is this?* *What am I supposed to do?* *Why is that button disabled?* These are the cheapest and most valuable five-second tests a founding-stage designer can run. A new hire in their first week, a friend who stopped by, the engineer on another team — any fresh eye works.

The implicit counter-list, which the designer-lead should be ready to redirect, gently, when it comes up:

- **Non-designers should not be asked to critique colour palette.** This is a craft-team call rooted in the brand tokens from [mod-106](../mod-106-founding-stage-brand-identity/) and [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/). The founder who says *I think this should be blue* is often really saying *this doesn't feel like us* — reframe to that question.
- **Non-designers should not be asked to critique the type scale.** Same reason. *The headline feels loud* is fair; *use a 24px font instead* is not.
- **Non-designers should not be asked to critique exact component spacing.** The eight-point grid, the component margins, the icon sizes — these are craft-team only. A founder saying *this feels tight* is a useful observation; a founder saying *move that element up 4 pixels* is below their altitude.

The redirect move: *that's a signal I want to understand — what is it about the current version that is reading wrong to you?* Converts the low-altitude prescription back into the high-altitude observation, which is the actual expertise the non-designer brought to the room.

A final word on founders specifically. The founder's taste is often, at founding stage, the sharpest craft input the team has — the founder has been thinking about the product for longer than anyone, and the product's character is partly *their* character. The designer-lead's job is not to dismiss the founder's design instincts; it is to channel them into the altitudes where they are strongest (positioning, voice, taste, feel) and gently out of the altitudes where they are weakest (specific pixel decisions, component APIs, type scales). A founding-stage design-leadership relationship that gets this balance right is one of the most productive partnerships in any startup; one that gets it wrong is one of the most draining.

## Summary

- **The craft bar decays one PR at a time**, and the only durable defence is recurring ritual — shorter, more frequent, and more honest than the big-team critique the Founding Designer may have grown up with.
- **Separate direction, craft, and ship review** into three distinct meetings with three distinct attendee lists and three distinct outputs. Collapsing them into one meeting loses on all three questions at once.
- **Write first, discuss second.** The 400-word memo + ten minutes of silent reading + twenty minutes on unresolved threads filters performative talk, surfaces the actual design question, and leaves an archive that trains the next hire.
- **Maintain a running craft-bar document** of good examples and rejected anti-patterns. Grow it weekly, date and attribute every entry, retire rules that have become impossible to follow.
- **Run a monthly reference-study** against a product the team admires. Keeps the team's eye calibrated to craft outside the company bubble and widens the critique vocabulary.
- **Model the middle voice** between brutal-honest and too-nice. Specific language patterns — *I am confused about X*, *what if you tried Y*, *I notice Z; what is the thinking* — turn critique into precision instead of politeness.
- **Build an async critique channel** with posting rules (frame, question, tag) and response norms (reaction = seen, comment = engaging, author resolves). Keeps critique flowing across time zones and lowers the threshold to bring work to the room.
- **Invite non-designers to critique at the altitude of their expertise** — engineers on feasibility, PMs on framing, founders on positioning and taste, strangers on first-impression comprehension — and politely wall off the craft-team-only altitudes (colour, type scale, exact spacing).
- **The designer-lead is the person who models all of the above**, visibly, repeatedly, until the team adopts it. Culture in a five-person team is built by whoever models it most visibly most frequently.

The rituals in this chapter are only as reliable as the operational cadence they live inside. A written-first critique assumes someone has blocked the time on the calendar; a reference-study assumes someone is on the hook to pick the product and schedule the session; an async critique channel assumes the team has agreed where the channel lives. [Chapter 04](04-design-ops-minimum-viable-workflow.md) picks up the design-ops minimum-viable workflow — the week, the week-over-week, the quarter — that these rituals plug into, and the small set of tools and conventions that keep the whole thing running without a dedicated design-ops hire.
