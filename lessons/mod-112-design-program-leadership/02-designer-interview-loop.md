# The Designer Interview Loop — JD, Portfolio Screen, Exercise or Trial, Panel, References

## Why this chapter

The hiring plan in [chapter 01](01-design-function-hiring-plan.md) establishes *who* the next designer is, *when* they land, and *why* the role exists in the shape it does. Once that plan is approved — a req is open, comp bands are set, the founders have aligned on sequencing — the Founding Designer's next unit of work is the **interview loop itself**. The loop is the mechanism that converts the headcount approval into a hire. Done well, it produces a designer who makes the design function stronger six weeks after their start date; done poorly, it produces a hire that costs the team six to nine months of regression while the mismatch surfaces, is rationalized away, and eventually ends in a managed-out exit or a quiet departure that leaves the design surface worse than before the hire.

The interview loop is also the most leveraged work the Founding Designer does once the req is open, because every decision inside the loop compounds. The JD filters the top of the funnel; the portfolio screen filters a candidate pool from twenty to five; the exercise or trial surfaces decision-making under constraint; the panel distributes signal across cross-functional lenses; references catch the non-obvious. Each stage, poorly designed, lets a mediocre candidate through with high confidence — and the loop downstream treats the previous stage's signal as fact, so bad early signal propagates. A mediocre loop produces mediocre hires with the same confidence that a well-designed loop produces strong ones; the loop is the system, not the interviewers' instincts.

This chapter walks six sections.

- **The JD as the first filter.** The four-block structure that filters candidates before they ever reach a human reviewer.
- **The portfolio screen.** Async review plus live walkthrough, and how to read a portfolio against the role shape.
- **Design exercise vs. paid trial.** The central methodological choice, and when to pick which.
- **The cross-functional panel.** Who interviews beyond the Founding Designer, and the rubric that holds them together.
- **References.** The step most teams skip, and the questions that actually produce signal.
- **The decision and the offer.** Same-day calibration, close rate mechanics, and compensation discipline.

A final section enumerates the common anti-patterns that show up in founding-stage loops — the seven-round loop, the unbriefed senior panelist, the "culture fit" vibe check, the twenty-hour take-home — and names them so they can be resisted by name. Downstream, [chapter 03](03-design-review-and-critique.md) picks up the design-review and critique practice that holds the craft bar you just hired for; [chapter 04](04-design-ops-minimum-viable-workflow.md) covers the operating cadence the new hire lands into; [chapter 05](05-cross-functional-contract.md) handles the engineer-and-PM contract they will be asked to execute inside of.

## The JD as the first filter

The job description is doing more filtering work than any other artefact in the loop. Every candidate who applies read it, and every candidate who did not apply made that call based on it. A loose JD collects a pile of mis-shaped applicants and burns hours of portfolio-screen time rejecting them; a tight JD collects fewer applicants, most of whom are already well-shaped for the role. The Founding Designer's job is to write the version of the JD that over-filters the top of the funnel in exchange for a cleaner middle.

### The four-block structure

A founding-stage designer JD has four blocks, in this order.

**The role.** One paragraph. What this person does, day to day, at the stage of the company they are joining. Not a title taxonomy, not a laundry list of "you will…" bullets — a paragraph that a candidate's friend could paraphrase after reading once. If the role is Designer #2, the paragraph says so: *you are the second designer at a seven-person company; you will own the end-to-end design of the agent-review surface and partner with the Founding Designer on the broader product'*. If the role is a marketing-and-brand designer joining an existing product-design pair, the paragraph says that. The paragraph is honest about stage, scope, and the shape of the partnership with the people already on the team.

**What you will own in the first 90 days.** Concrete deliverables, with named surfaces. *In your first 90 days you will ship the redesign of the onboarding flow, author the first version of the design-token file, and run the weekly design review.* This block is the **named-outcomes list**, not a responsibility list. The difference matters. A responsibility list ("you will contribute to design across the product, collaborate with engineering, and help evolve our design system") is unfalsifiable; two candidates who read it will picture two completely different jobs. A named-outcomes list is falsifiable — the candidate can look at it and know whether they want to spend their first 90 days doing exactly those things, and the hiring manager can look back at it in month four and know whether the hire landed.

**What we are not.** Honest exclusions. This block does more filtering than any other. *This is not a design-manager role; you will not be hiring or managing designers in year one. This is not a brand-only role; you will spend most of your time inside the product. We are not a design-led company in the agency sense; design decisions are made in the product and defended against engineering and PM lenses.* Every exclusion closes a door that would otherwise waste half an hour of portfolio-screen time. Candidates who need the thing you excluded self-select out, and candidates who are reassured by the exclusion apply with higher intent.

**How we hire.** The loop in the open, with timelines. *Our process is a 15-minute portfolio async review, a 30-minute portfolio walkthrough, a two-day paid trial at [day-rate], a four-person panel, and a reference call — about three weeks end to end. We make a decision within 48 hours of the panel.* Publishing the loop up front is a culture signal before interview #1: it says the team has thought about hiring, respects the candidate's time, and will not surprise them with a seventh round. It also sharply reduces the candidate drop-off between the portfolio walkthrough and the exercise, because candidates already know the exercise is coming and have budgeted the week.

### Named outcomes beat responsibility lists

The failure mode of most founding-stage designer JDs is the responsibility-bullet list copied from a Series-D company's job req. *You will design end-to-end experiences across the product. You will partner closely with engineering and product. You will contribute to our design system. You will champion user-centric design.* Nothing in those four bullets is wrong; nothing in them is specific enough to filter. A candidate who has only worked on brand and a candidate who has only worked on infrastructure tooling can both read that list and feel addressed. The portfolio screen then has to do the filtering the JD failed to do, and it does it worse because the candidate's expectations are already mis-set.

The named-outcomes replacement — *you will ship the redesign of the onboarding flow, author the design-token file, run weekly design review* — filters out the first candidate in the first paragraph. They either see work they want or they don't. The founding-stage JD is not a recruiting brochure; it is a mutual-fit filter.

### Comp-range transparency

Name the compensation range. Not because US state laws require it in some jurisdictions (they do, in New York, Colorado, California, Washington, and a growing set), but because naming the range filters out the mis-fit at the top of the funnel and anchors the negotiation at the end. A candidate who needs $240k base will not apply to a $160k–$190k role; a candidate who would have taken $170k and been resentful at $160k gets the right anchor before the first conversation.

Equity is harder. For founding-stage companies the equity grant is often the larger expected-value piece of the offer, and the grant's value is a function of valuation, strike price, vesting, and the odds of a liquidity event none of which are knowable at hire time. The honest founding-stage move is to name the equity grant in **percentage of fully diluted shares** or a share count with current valuation context, note the last-round valuation, and say *we expect this grant to represent roughly X% of your total comp depending on outcome*. Opaque equity is a trust failure; precise-but-uncertain equity is the honest shape.

The transparent JD model from the [GitLab handbook](https://handbook.gitlab.com/) <!-- needs-research: confirm handbook URL --> is the public reference most founding-stage teams point at; it over-indexes on process documentation for a thirty-person company, but the shape — public comp framework, public role expectations, public interview process — is the shape worth stealing.

### JD tone as culture signal

The JD is a voice-of-the-company artefact. The candidate reads it and makes a culture inference before interview #1. A JD written in third-person corporate voice ("the ideal candidate will…") reads as a company that wrote it by committee and will interview by committee. A JD written in direct second person ("you will own the onboarding redesign; you will push back on the PM when framing is wrong") reads as a company that has opinions. The JD tone is not neutral — it is the first signal of what working there is like. Write it in the voice the team actually talks in, and read it aloud before publishing.

## The portfolio screen

Once the JD has filtered the top of the funnel, the portfolio screen filters the five-to-fifteen candidates whose applications looked promising down to the two-to-four who will enter the exercise or trial. The founding-stage pattern that produces the most signal per minute is a **15-minute async portfolio review** followed by a **30-minute live walkthrough** for the candidates who pass the async step.

### The async review

The async review is the Founding Designer alone, with the portfolio URL open, for fifteen minutes. The output is a yes / no / maybe decision and two sentences of reasoning. The question being asked is not *is this portfolio pretty* — it is *does the evidence here suggest the candidate can do the work named in the JD's 90-day block*. A portfolio with beautiful dribbble-shots of a crypto-startup dashboard is not evidence for a role that needs an agent-review surface shipped end-to-end; a portfolio with one case study that walks from *we had a support-ticket problem* through *here is the framing, here are the three approaches, here is why we picked the second, here is what shipped, here is what broke, here is what we learned* is strong evidence even if the visual craft is middling.

What to look for.

- **Craft bar.** Does the visual execution clear the bar the product needs? The bar is role-dependent — a brand designer needs a higher visual-execution bar than a product designer whose work ships into an existing design system.
- **Decision reasoning.** Can the candidate explain *why* the design is the way it is, against alternatives they considered and rejected? Portfolios that show one artefact per project are weaker signal than portfolios that show two or three candidate directions, the chosen one, and the reasoning.
- **Honesty about constraints.** Did they ship against a real deadline, a real engineering constraint, a real research signal? Portfolios that read as unconstrained art-direction projects — "I redesigned Spotify" — are weak signal for the realities of founding-stage work.

Red flags in the async step.

- **Dribbble-only portfolios.** A grid of shots with no case studies underneath signals a candidate who thinks in isolated visuals rather than in product surfaces. Not disqualifying, but the live walkthrough needs to interrogate it.
- **No process artefacts.** No sketches, no wireframes, no alternatives, no post-ship learnings. Everything looks finished and optimized. This usually means the candidate is showing agency-polished case studies rather than the messy middle of real product work.
- **No mention of trade-offs.** The case study reads as *I identified the problem, I designed the solution, the team shipped it, users loved it*. Real product work has trade-offs, cuts, things that broke in production, metrics that went the wrong way. A portfolio with no cuts is a portfolio that has been laundered.
- **Everything is a redesign of a public product.** Occasional exploration pieces are fine; a portfolio composed entirely of "I redesigned Instagram / Airbnb / Figma" case studies with no shipped-at-a-real-company work is a signal to probe hard in the walkthrough.

### The live walkthrough

The 30-minute live portfolio walkthrough is the single highest-signal half-hour in the loop. The candidate drives — they pick two case studies, screen-share their portfolio, and walk through the work. The Founding Designer listens, asks process questions, and probes.

The questions that produce signal.

- *What was the framing when you joined this project? Who gave you the framing, and did you push back on it?*
- *Walk me through the alternatives you considered. Why did you reject the second-best one?*
- *What did engineering push back on? What did you change because of them? What did you hold the line on?*
- *What shipped, and what broke after it shipped? What would you do differently?*

Candidates who **narrate their failures** are usually stronger than candidates who narrate their successes. "This is the project where I learned that I had framed the problem wrong — the research signal was clearer in hindsight than when I was reading it the first time" is a stronger signal than "this is the project where the team shipped and the metric moved". The first candidate has a reflective loop and will course-correct inside the team; the second may have had one lucky project.

### The NDA-locked candidate

A material fraction of strong founding-stage candidates come from companies where the work cannot be shown publicly — Apple, Stripe pre-IPO, defense, healthcare, financial services. A portfolio screen that rejects every candidate without a public case study screens out some of the best available talent. The equity-aware alternative is to invite the candidate to a **verbal walkthrough plus sketches**: come to the live session with hand-drawn or whiteboarded reconstructions of two projects you cannot share, and walk through the problem framing, the alternatives, the trade-offs, and the outcome *in your own words*. This produces equivalent signal on decision reasoning and framing, and often stronger signal on how the candidate thinks when they cannot hide behind polished artefacts.

### Reading the portfolio against the role shape

The portfolio screen is not evaluated against a universal designer-bar; it is evaluated against the **role shape from chapter 01's hiring plan**. A portfolio that is a perfect fit for a brand-and-marketing hire is not a signal for a product-engineering embedded hire, and vice versa. The async-review notes should refer back to the named 90-day outcomes in the JD — *does this candidate's prior work give evidence they can ship the onboarding redesign in their first 60 days* — and reject or advance on that specific question, not on a generic quality judgment.

## Design exercise vs. paid trial

Between the portfolio walkthrough and the panel sits the most methodologically contested stage in the loop: the exercise or the trial. This is the single largest decision in loop design, and getting it wrong wastes either the candidate's time or the team's signal budget.

### The design exercise

A **design exercise** is a 2–4 hour take-home brief or a 60-minute live whiteboard session. The candidate is given a bounded problem, works it on their own time (or in a time-boxed live session), and presents the output to a small group. Advantages: fast, low-barrier, fits inside a candidate's evening, cheap for the team to administer. Disadvantages: surfaces only surface-level thinking — the candidate's taste on a four-hour slice is not the same as their behaviour inside a real two-day problem, and the exercise rewards candidates who are experienced at *performing* design interviews more than candidates who are strong at the actual work.

### The paid trial

A **paid trial** is a 1–3 day engagement, paid at the candidate's day-rate (typical founding-stage range: $800–$2,000 per day for senior designers), on a real but bounded problem from the team's actual backlog. The candidate works alongside the team — in-person if possible, over a shared Slack and a video check-in cadence if remote — treats the project the way they would treat their first week on the job, and presents the output in a formal debrief at the end. Advantages: dramatically higher signal than any exercise can produce — the team sees how the candidate frames, how they ask questions, how they handle ambiguity, how they respond to feedback, how they manage their own time, how they talk to engineers, how they ship. Disadvantages: expensive (both in cash and in team hours), high barrier (many strong candidates cannot take 1–3 days off their current job on short notice), and it has to be designed carefully to avoid exploitation signalling.

### When to pick which

A useful rule.

- **Designer #2 at a founding-stage company: paid trial, almost always.** This is the highest-leverage hire the design function will make for the first two years; the team cannot afford to be wrong. A paid trial at $1,500/day over two days — $3,000 cash plus maybe twenty hours of team time — is cheap insurance against a mis-hire that costs six to nine months of design regression.
- **Designer #3 or #4: exercise is defensible, trial still preferred for senior hires.** Once the design function has two designers in it, the on-ramp risk of a mis-hire is lower (the existing two can absorb the disruption), and an exercise plus a thorough panel produces enough signal for mid-level hires. Senior and staff hires at this stage still warrant the trial, because their failure mode is hiring on taste and finding out six weeks in that the person does not build design-systems, does not partner with engineering, or does not drive critique.
- **Specialist hires (brand, marketing, content): exercise more often.** The surface the specialist will own is narrower, the portfolio produces stronger evidence directly, and the trial format fits poorly when the candidate's work is campaign-shaped rather than product-shaped.

### Designing the brief

Whichever format, the brief itself is load-bearing. Rules.

- **Real but bounded.** Pick a problem from the actual backlog. If the team is redesigning the onboarding flow next quarter, a brief that asks the candidate to sketch the first three screens of onboarding is real, bounded, and directly evaluates skill against the role shape. Hypothetical briefs ("design a mobile app for dog walkers") produce theatre.
- **Scoped tight.** The brief should take the time named on the tin. A 4-hour take-home brief that actually takes a strong candidate 14 hours is a scope failure and an exploitation signal. Write the brief, do it yourself end-to-end in the named time, and cut scope until it fits.
- **Name the frame.** Tell the candidate what they will be evaluated on — *we care about framing, trade-offs, and the reasoning. We do not expect pixel-perfect visual execution.* This filters candidates who would have spent their time polishing and starves them of the ambiguity they would otherwise use as a trap.
- **State explicitly that the work will not ship as-is.** A paid trial on a real problem has to answer the exploitation-signalling question directly. Say, in writing: *this is a real problem but the output of your trial will not ship directly. We may take inspiration from the direction you propose, but the work that ships will be authored by the person we hire against the ongoing team context.* Then honour that commitment.
- **Pay for the real work.** Day-rate, invoiced, paid within two weeks, no games about scope creep. A team that haggles over trial compensation is signalling how it will haggle over scope creep after the hire.

### The debrief

The output of any exercise or trial is presented in a 60–90 minute debrief. Structure.

- **The candidate presents the work.** 20–25 minutes, uninterrupted. They walk through framing, alternatives, chosen direction, and open questions. The team listens.
- **The team asks process questions.** 20–30 minutes. Not *why didn't you handle this edge case* — *walk me through the moment you realized the first framing was wrong; what did you change and what made you confident the new framing was right*. The question is how the candidate thinks, not whether they thought of every edge case in a bounded brief.
- **The team calibrates afterward in writing.** Each interviewer writes their notes — strengths, concerns, hire/no-hire lean — before anyone speaks. The calibration meeting (below) reads the written notes first, then discusses. This blocks the anchoring effect of the loudest voice in the room setting the tone.

### What not to do

- **20-hour unpaid take-homes.** A brief that takes a strong candidate more than four to six hours and is not compensated is an exploitation signal, and strong candidates with jobs will decline the loop at this step.
- **"Design our whole marketing site" or "redesign our product."** A brief that asks for an entire surface is unbounded, extractive, and selects for candidates who have time to burn — which is usually not senior, in-demand candidates.
- **Unscoped "surprise us."** Open briefs with no evaluation criteria rely on the candidate guessing what the team values. The guessing does not produce signal; it produces candidates who game the brief.
- **A brief that is also a live production pitch.** If the team is pitching to real users or stakeholders alongside the candidate's work, the candidate is being asked to do live production under load without onboarding context. Nothing good comes of this.

## The cross-functional panel

The panel is not a sequence of one-on-ones that happen to be scheduled on the same day. It is a **distributed-lens evaluation**, where each panelist is responsible for a specific lens, the lenses are chosen to not overlap, and the written rubric lets the team combine signal into a hire/no-hire decision that is more than the average of gut-feel reads.

### Who should be on the panel

At founding stage, the panel is small — four interviewers is usually right, five is defensible for senior hires.

- **The Founding Designer.** Lens: craft bar and decision reasoning. This is the person who worked through the portfolio and the trial and has the deepest read on the candidate's design shape. The Founding Designer's interview focuses on process, taste, and the questions the trial surfaced.
- **The CEO (or the founder the designer will report to, if different).** Lens: taste alignment and company-fit. Not *do I like this person*, but *do their design instincts align with where I'm trying to take the product, and can they hold their own in the conversations where the founders and the designer will disagree*.
- **One engineer.** Lens: handoff viability and accessibility fluency. The engineer's interview asks: *when this designer gives me a spec, will I be able to build it without a dozen clarifying questions? Do they understand what is cheap and what is expensive to build? Do they think about accessibility as a shipped-code concern, not a Figma annotation?*
- **One PM, if one exists.** Lens: collaboration shape and framing precision. The PM asks: *can this designer frame a problem precisely enough that the roadmap discussion is tractable? Do they push back on framing when the PM gets it wrong? Can they partner on prioritization?*

If the team does not have a PM, the fourth lens falls to a second engineer or a technical founder. If the team is pre-engineering (rare at founding-designer-hire time, but possible for brand-leaning companies), the fourth lens falls to a second founder.

### The written rubric

Each panelist interviews against a shared rubric, scored **1–4 per dimension**, with observable-behaviour language per level. The levels.

- **1 — Concerning.** Behaviour or responses suggest the candidate will struggle in this dimension even with support.
- **2 — Not yet.** Candidate is below the bar in this dimension but with support could grow into it in 6–12 months.
- **3 — Meets bar.** Candidate clears the bar; expected level of performance.
- **4 — Strong.** Candidate exceeds bar; this dimension is a reason to hire.

The rubric is short — four to six dimensions, one page total. Each dimension has a one-sentence anchor for what a 3 looks like, so interviewers are not inventing their own anchors mid-loop. Google's structured-interviewing research — the public body of work from the [re:Work project](https://rework.withgoogle.com/) <!-- needs-research: confirm re:Work URL --> — is the canonical argument for this approach, and the version of it worth stealing is: structured rubric, independent written scoring, calibration discussion after, consensus hire/no-hire.

### The calibration meeting

Thirty minutes, scheduled the same day as the last panel interview if at all possible. Each panelist shares their written scores and reasoning, in rotation, before any discussion happens. The Founding Designer facilitates: they read the room, draw out concerns from quieter panelists, and name the dimensions where the panel disagrees. The goal is **consensus** — a hire/no-hire that every panelist can sign. If consensus does not land naturally, the Founding Designer has an explicit **veto**, used sparingly: the Founding Designer can block a hire the rest of the panel wants, but cannot push through a hire the rest of the panel opposes. The veto exists because the Founding Designer is the person who will have to work with this hire every day for the next two years, and the panel's lenses, while valuable, are not that intimate.

The calibration meeting also produces a short written decision memo — two paragraphs — that lives in the ATS and is reviewable in six months if the hire turns out to be wrong. The memo is honest: here is what we loved, here is what we worried about, here is why we hired anyway. In six months, if things are going well, the memo validates the loop; if things are not, the memo makes the next loop better.

## References — the step most teams skip

References are the step most teams skip, and skipping them is the largest preventable source of mis-hires. A strong candidate who interviewed well can have a pattern — bulldozing collaborators, missing deadlines, unclear communication, discomfort with feedback — that the loop cannot easily surface but that a thirty-minute call with their last manager will surface in the first five minutes. Three references minimum; call them; do not email.

### The right references

Ask the candidate for three references: their most recent manager, a peer or cross-functional partner (ideally a PM or engineer they worked with closely), and one direct report if the candidate has had one. Skipping the manager is a red flag that needs to be probed directly in the loop. Skipping the peer in favour of three managers suggests the candidate wants only upward references, which is itself signal.

### The call, not the email

Call. Thirty minutes, phone or video. Email references are theatre — the recipient writes something anodyne that neither helps nor hurts, and the loop gets no signal. On a call, the pauses are the information. A reference who pauses before answering *would you hire them again* is telling you something that the words after the pause may try to soften.

### The questions

The three questions worth asking, in rough order:

- **What did they make better?** Open invitation to praise, which the reference will usually take. Listen for specificity — *they shipped the onboarding redesign and conversion went from 12% to 18%* is strong; *they were a great team player* is weak. The level of concreteness in the praise is itself the signal.
- **What would stretch them? What is still growing?** This is the honest-weakness question in a form that respects the reference's loyalty to the candidate. A reference who cannot name anything is either being guarded or has not worked closely enough with the candidate to be useful; probe. A reference who names something specific and non-superficial — *they struggled when the framing shifted mid-project*; *they needed support on partnering with engineering* — is giving you a real risk to probe in the final decision.
- **Would you hire them again? Why or why not?** The most load-bearing question in the call. Listen for hesitation and for the qualifiers. *Yes, absolutely, in a heartbeat* is a strong signal. *Yes, I would, I think they would be a great fit for the right role* is lukewarm and is a signal to probe what *the right role* means. *I'd have to think about it* is a near-disqualifying answer and should trigger a second call with another reference before the offer is sent.

### Back-channels

Beyond the three candidate-provided references, the Founding Designer's mutual network often surfaces a fourth or fifth read on the candidate — someone who worked with them two companies ago, a shared former manager, a peer at a previous role. These **back-channel references** can be the richest signal in the loop, because they are not curated by the candidate.

Handle with care. The rules.

- **Disclose to the candidate before you call.** *Our loop includes back-channel conversations with mutual network; here are the people we may reach out to; is anyone off-limits?* The candidate can ask you not to contact their current colleagues (common, legitimate) and can flag past-company politics you would not know about. Not disclosing is a trust failure the candidate will hear about from the back-channel the next day anyway.
- **Respect the candidate's privacy.** Do not contact anyone at the candidate's current employer without explicit permission. Do not share the candidate's name with the back-channel until you have confirmed the back-channel is willing to talk and will keep the conversation confidential.
- **Weigh the signal appropriately.** Back-channel references can carry old grudges, outdated impressions from a different stage of the candidate's career, or company-politics residue. One strongly negative back-channel against four strongly positive formal references is a reason to probe, not a reason to reject.

### The deal-breaker reference

Occasionally — once in every ten or fifteen loops — a reference call produces a **deal-breaker signal**: a specific, concrete, non-obvious issue that the rest of the loop could not have surfaced. A pattern of missed deadlines on a specific kind of project. A pattern of disrespectful treatment of junior collaborators. A documented performance-management history. A departure that was not voluntary and was not disclosed in the loop.

The deal-breaker reference is the case for doing references at all. It is rare, but when it appears, it saves the team from a hire that would have failed in month three for reasons the panel could not have seen. The right response to a deal-breaker reference is: a second call to another reference to confirm the pattern, an honest conversation with the candidate about the specific concern, and then a decision — not a panic-driven rejection, and not a rationalization-driven over-ride. The weight the signal deserves depends on how many sources corroborate it.

### Lukewarm language is red flag

The single most common reference-call signal is not the overt negative — most references will not say anything overtly negative about a candidate they know is being evaluated. The signal is **lukewarm language**. *They were solid.* *They did their job.* *I'd be happy to work with them again.* In a context where references are almost universally positive, "solid" is a negative. Train the panel to hear it. A candidate whose three references all describe them as "solid" and "a good collaborator" with no superlatives is a candidate the loop should slow down on, not accelerate through.

## The decision and the offer

The calibration meeting ended with a hire/no-hire consensus; the reference calls either confirmed the hire or raised flags that needed another round. Assuming the references held, the next move is the **offer** — and the mechanics of the offer are not a formality. The close rate at founding stage depends more on the first 48 hours after the offer is extended than on any single stage of the loop.

### Same-day decision

The calibration meeting happens the same day as the last panel interview. The decision happens in that meeting. Do not let the loop drift for a week while the panel "thinks about it" — drift signals ambivalence, and the candidate reads ambivalence correctly. If the panel cannot decide same-day, the honest answer is that the loop did not produce enough signal; schedule the thing (a second trial day, a third reference, a founder dinner) that will produce the missing signal, and decide after it.

### The offer letter

The offer letter is short — one page, prose — and names six things: **comp (base + equity + bonus if any), start date, title, team, reporting line, and the person-specific reason for the offer.** The last item is the one most offer letters skip, and it is the one that moves the close rate. A paragraph that says *we are offering you this role because of what you showed us in the trial — specifically the way you reframed the onboarding problem and shipped the direction we had been circling for weeks* is the single most load-bearing sentence in the letter. The candidate reads it and knows this is not a template.

### The 48-hour close window

The 48 hours after the offer is extended are the close window. During those 48 hours:

- **Founder-to-candidate 1:1.** The CEO (or senior founder) calls the candidate within 24 hours of the offer. Not a formal conversation — a check-in. *How are you feeling? What questions came up overnight? Who else are you talking to?*
- **Team dinner or lunch.** If geography allows, the candidate meets the team in a social setting. If remote, a small-group video call where they talk to two or three of their future colleagues without a formal agenda.
- **Product demo or roadmap walk.** The founders show the candidate something they would not have seen in the loop — the upcoming roadmap, the next quarter's direction, the current product state in detail. Signalling trust.
- **Written answer to "why you specifically."** The Founding Designer sends a paragraph — not a form, not a template — naming the specific reasons this candidate was the hire. The candidate reads it, forwards it to their spouse, and the spouse becomes an ally in the close.

A team that extends an offer and then goes silent for a week has a close-rate problem; the strong candidate is being pursued by other teams and will take whichever offer came with the warmest 48 hours.

### The counter-offer

A strong candidate will often have a counter-offer, either from their current employer trying to retain them or from another company in their loop. Do not take it personally; it is the shape of the market. The founding-stage response has three options.

- **Match the comp if the candidate is a strong hire and the gap is modest.** If the candidate is a confident yes and the counter is 10–15% above the extended offer, matching is usually correct. Compensation discipline is real, but losing a strong hire over a 10% gap is a false economy.
- **Hold if the counter is extractive.** If the candidate is leveraging the counter to extract significant comp beyond the band — 30%, 40%, 50% — hold. A candidate who starts the relationship with a hard negotiation that pushes well above band starts their first year with a comp ratio that is ahead of their peers; the resentment that produces, in the other hires, is worse than the loss of this candidate.
- **Hold if the counter is from their current employer and the candidate is wavering.** Current-employer counters have a well-documented pattern of leading to churn within twelve months anyway; the candidate who takes the counter is often the candidate who leaves a year later. Name this gently to the candidate and let them decide.

### The honest "take a week"

Occasionally a candidate asks for more time than the 48 hours. The founding-stage move is to grant it — honestly, without penalty, with the specific date the response is needed. *Take the week; we need to know by Friday so we can plan the next move either way.* Pressuring a candidate into a yes produces a hire who starts their new job already partially committed to leaving; the honest extension produces either a confident yes or a graceful no that leaves the door open for the next hire.

### Compensation ladder discipline

The single largest offer-stage mistake founding-stage teams make is **inflating title to close**. The candidate wanted Staff Designer, the team's ladder has them at Senior, the team inflates to Staff to get the close. This looks like a tactical win and is a strategic loss. Six months in, the next designer joins, and the title inflation is now a comp-ladder inconsistency the team has to explain to every future hire and every existing hire. Once the next designer arrives at the "correct" Senior title doing the same work, the inflated hire is either over-paid relative to their work or demoralized when the ladder correction happens. Hold the ladder; if a title is the deal-breaker, pass on the candidate and find the next one.

## Common loop anti-patterns

A short enumeration of the failure modes that show up in founding-stage loops frequently enough to name.

- **The seven-round loop.** Portfolio, phone screen, two technical interviews, an exercise, a panel, a founder meeting, a culture-fit, a bar-raiser. Each round added by a well-meaning panelist who wanted more signal; the candidate drops in round four and joins a team with a four-round loop. Keep the loop to four or five stages total.
- **The senior panelist who was not briefed.** A late-added senior interviewer walks into their slot without having read the portfolio, without the rubric, without the role-shape doc. They improvise, extract low-quality signal, and introduce bias. Every panelist, including the CEO, reads the portfolio and the rubric before their slot or they do not take the slot.
- **The "culture fit" vibe check.** A slot with no rubric, no structure, and an interviewer whose only job is to assess whether they "could get a beer" with the candidate. This is where bias lives. Replace with a **values-alignment** slot with a written rubric and specific behavioural questions tied to the company's stated values. If the company does not have stated values, this slot should not exist.
- **The JD that is a laundry list.** Fourteen bullets of "you will…" and "you must have…" with no filter. Rewrite to the four-block structure above.
- **The 20-hour exercise.** Covered above. Cut scope until the brief fits in the named time, or convert to a paid trial.
- **The single-interviewer loop.** One person makes the decision; no distributed lens; no written rubric; no calibration. Produces hires in the interviewer's exact mirror image, which starves the team of diversity in approach. Even at the earliest founding stage, two interviewers minimum, three preferred.
- **The "take it or leave it" offer.** A hard deadline that the candidate cannot meet, no counter-negotiation window, no 48-hour close effort. Signals a team that will treat the hire as transactional after they join.
- **The silent loop.** Days or weeks between stages with no update to the candidate. Candidates read silence as rejection and move on. A one-line email at every stage boundary is not optional.
- **The over-rotated loop based on last bad hire.** The previous hire failed on partnering with engineering, so the new loop has three engineer slots and no PM slot. This over-corrects away from the dimension that actually predicts success. Design the loop against the role shape, not against the last failure.

## Summary

- **The interview loop is the highest-leverage work the Founding Designer does once headcount is approved** — a bad hire sets back the design function six to nine months, and a mediocre loop produces mediocre hires with the same confidence a good loop produces strong ones.
- **The JD is the first filter.** The four-block structure — the role paragraph, the named 90-day outcomes, the honest "what we are not" exclusions, and the open loop description — filters more candidates than any other artefact in the loop, and the JD's tone is a culture signal before interview #1.
- **The portfolio screen is a 15-minute async review plus a 30-minute live walkthrough**, evaluated against the role shape rather than a universal designer bar, with specific room for NDA-locked candidates via verbal walkthrough and sketches.
- **The design-exercise-vs-paid-trial decision is methodological**: paid trial is almost always right for Designer #2, exercise is defensible for Designer #4 and specialist hires, and every brief must be a real-but-bounded problem from the actual backlog, scoped tight, paid for, and explicit that the work will not ship as-is.
- **The cross-functional panel distributes lenses**: Founding Designer on craft and decision reasoning, CEO on taste and company-fit, engineer on handoff viability and accessibility, PM on collaboration shape and framing — held together by a written 1–4 rubric with observable-behaviour anchors and a same-day calibration meeting.
- **References are the step most teams skip and should not be skipped.** Three minimum, called not emailed, with three load-bearing questions and a readiness to hear lukewarm language as a red flag.
- **The decision is same-day, and the offer's close window is 48 hours** — founder-to-candidate 1:1, team dinner, product demo, and a written "why you specifically" paragraph are the mechanics that move the close rate, not the comp alone.
- **Compensation discipline holds**: match reasonable counters, hold against extractive ones, grant honest extensions, and never inflate title to close — the comp ladder outlasts every individual hire.
- **The common anti-patterns are nameable and avoidable** — the seven-round loop, the unbriefed panelist, the culture-fit vibe check, the laundry-list JD, the 20-hour exercise, the single-interviewer loop, the take-it-or-leave-it offer, the silent loop — and naming them is most of the defence.

With a hire now landed, [chapter 03](03-design-review-and-critique.md) picks up the **design-review and critique practice** that holds the craft bar the loop just hired for. A strong hire without a critique practice regresses to the team's existing craft-floor inside of a quarter; the review cadence is the mechanism by which the design function compounds rather than averages. Lara Hogan's writing on feedback — notably *Resilient Management* <!-- needs-research: confirm Hogan book reference --> — and Julie Zhuo's *The Making of a Manager* <!-- needs-research: confirm Zhuo book reference --> are the two external references chapter 03 builds against; First Round Review's [design-leadership archive](https://review.firstround.com/) <!-- needs-research: confirm First Round URL --> is the running-library the hire will benefit from being pointed at in their first week.
