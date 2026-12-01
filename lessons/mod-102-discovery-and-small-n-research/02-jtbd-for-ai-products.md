# Jobs-to-be-Done for AI Products

## Why this chapter

An AI product almost always has a deterministic predecessor. Your AI meeting-notes agent replaces a human-written summary email; your AI design-review tool replaces a Loom and a meeting; your AI research assistant replaces a stack of open browser tabs and some Google Docs. If you design the AI product as a "better version of the thing it replaces" you will reliably miss the job the customer actually hired it to do. The *functional* job may be nearly identical ("produce a meeting summary"), but the *emotional* and *social* jobs usually shift in material ways — "stop being the one who has to nag people to read the summary", "look like a manager who ships cleaner updates than peers", "stop feeling anxious about missing something a customer said".

Jobs-to-be-Done (JTBD) — in the lineage of Clayton Christensen's [*Competing Against Luck*](https://www.christenseninstitute.org/books/competing-against-luck/), the [Jobs-to-be-Done community](https://jobs-to-be-done.com/) writing, and Alan Klement's [*When Coffee and Kale Compete*](https://www.whencoffeeandkalecompete.com/) — gives you a vocabulary to separate the three jobs and a method to find them. This chapter adapts the standard JTBD interview for AI products specifically, where the gap between the deterministic predecessor and the AI replacement is the thing you most need to measure.

## The three jobs — functional, emotional, social

The JTBD framing treats a product as something customers "hire" to make progress. The job they hire for has three layers, which are almost always all three present:

1. **Functional job.** The task-level outcome. "Produce a one-paragraph summary of a 45-minute meeting." "Draft three variants of a cold email." "Find the three most relevant paragraphs in a 400-page contract." Functional jobs are the easiest to describe and the most likely to already be documented in the product brief.
2. **Emotional job.** How the customer wants to feel. "Not feel anxious that I missed something." "Not feel stupid for taking an hour to find what my competitor's VP found in five minutes." "Feel competent in front of my team." Emotional jobs are usually unsaid; the customer does not describe them directly in a sales call or a support ticket, because naming them is uncomfortable.
3. **Social job.** How the customer wants to be seen by others. "Be seen as the one who prepared." "Not be seen as the one who delegates everything to a bot." "Be seen by my boss as an early adopter." Social jobs show up when the output of the product is shared — forwarded, pasted, demoed, cited.

A coffee-shop customer "hiring" an oat latte is hiring it for: *functional* — caffeine, breakfast; *emotional* — a comforting morning ritual, not-crashing-at-2pm; *social* — being seen as the person who orders oat (a signal to the barista and the person in line behind you). Miss any one of those jobs and the design of the oat-latte experience is misaligned.

For a deterministic predecessor and its AI replacement, the three jobs often shift in different directions. The art of founding-stage JTBD interviewing is to measure which jobs stayed the same, which changed, and which got *replaced by new jobs* the AI product makes possible.

## Why AI products especially need the three-layer read

Four AI-specific dynamics make the emotional and social layers unusually important and unusually load-bearing on design decisions.

### 1. Trust and verification cost

An AI output is a *probabilistic artifact* — the customer has to decide whether to trust it before they can act on it. That verification cost is an emotional tax that did not exist with the deterministic predecessor. "I used to just paste the Google Sheets formula; now I paste the AI-generated formula and then I spend two minutes convincing myself it is right." Users who find the verification cost unbearable will stop using the product even when the functional output is objectively better. [Google PAIR](https://pair.withgoogle.com/guidebook) and [NN/g's AI UX research](https://www.nngroup.com/topic/ai-machine-learning/) both document this directly; it is the single most consistent finding across AI UX studies.

Interviewing implication: ask what the user does with the output *after* the product generates it. If they paste it, re-read it twice, and change one word, the emotional job is "feel confident enough to send this." Design implication: that is the surface you have to invest in (confidence cues, source citation, "jump to source" — [`mod-104`](../mod-104-ai-specific-ux-patterns/)).

### 2. The "cheating" / credit dynamic

When an AI produces something that would previously have been produced by a human, there is a social question: whose work is this? For some customers, the social job is "be seen as someone who ships more"; for others, it is "not be seen as someone who outsources their thinking". The same customer can hold both at once in different contexts. Early AI products regularly misread this — they optimise for "AI did it all" when the customer actually wants "I used AI to do it faster but I still own the output."

Interviewing implication: ask who the output gets shared with, and what the customer does to the output before they share it. The edits they make are evidence of the social job.

### 3. New jobs that only the AI version makes possible

The deterministic predecessor was constrained — too expensive, too slow, too manual — and so some jobs were never hired for. When the constraint drops, new jobs open up: "summarise all 200 of my meetings this quarter in one brief"; "re-write this email in the voice of our brand guide"; "generate the first draft of a one-pager that I did not previously write because it would have taken four hours." Those jobs were latent; they only exist because the AI version makes them cheap enough to hire.

Interviewing implication: do not only ask about the predecessor workflow. Ask what the customer *wishes they could do* that they currently cannot. Some of that wish list is the latent jobs.

### 4. The "unpredictability" emotional job

Deterministic tools fail predictably. AI tools fail probabilistically — sometimes brilliant, sometimes wrong, often without obvious reason. That changes the emotional job of "feel in control." Some customers find the unpredictability energising ("I never know what I'll get and that is why I use it"); some find it exhausting ("I just want it to do the same thing every time"). This split is real and it predicts churn.

Interviewing implication: ask about a specific session where the output was unexpectedly good and one where it was unexpectedly bad. Both responses are data.

## The AI JTBD interview — a working structure

The classic JTBD interview (Rewired Group's "switch interview", [Bob Moesta](https://www.rewiredgroup.com/)) reconstructs the moment the customer switched to the new product in forensic detail: the trigger, the alternatives, the hesitation, the switch, the first use. Adapt the structure for AI products as follows. Total interview target: 45–60 minutes.

### Phase 1 — the switch (15 min)

- *Tell me about the first time you used an AI product to [functional job description].*
- *What were you doing before? Walk me through the last time you did it the old way.*
- *What specifically triggered you to try an AI tool?* (a bad experience, a peer's recommendation, a deadline, a feature launch)
- *What other tools or approaches did you consider?* (This is where you find out what "doing nothing" looks like as a competitor. Most AI products compete with "doing nothing" or "a half-written manual process", not with another AI product.)
- *What did you expect to happen the first time you used it?*
- *What actually happened the first time?*

Listen specifically for emotional language. "I was nervous that it would get the client's name wrong" is an emotional job surfacing. Note the exact phrasing and come back to it.

### Phase 2 — the current workflow (20 min)

- *Walk me through the last time you used [the product]. What was the trigger? What did you do just before? Just after?*
- *What did you do to the output before you used it?* (This is the trust-verification step — see dynamic 1 above.)
- *Who else saw the output?* (Social job — see dynamic 2.)
- *When was the last time the output was surprisingly good? Surprisingly bad?*
- *If this tool disappeared tomorrow, what would you do instead?* (Reveals the alternatives the customer actually considers substitutable, not the ones you thought you were competing with.)

### Phase 3 — the latent wish list (10 min)

- *What do you wish this tool could do that it does not?*
- *What do you wish any AI tool could do that none of them do?*
- *Is there something you used to not do at all, that you now do because of this tool?*

Phase 3 is where the latent jobs — dynamic 3 — show up. Do not lead the customer; use silence.

### Phase 4 — the social and emotional frame (10 min)

Explicit, if you have not already heard them:

- *When your [colleague / boss / client] sees the output, what do you want them to think?*
- *When you use the tool, how do you want to feel about having used it?*
- *If you had to describe to a friend what this tool does for you — not what it does, what it does for *you* — how would you say it?*

The last question is usually the one that produces the clearest emotional-job statement.

## Outcome mapping — the jobs-to-outcomes bridge

JTBD alone describes *what the customer is trying to accomplish*; outcome mapping (Tony Ulwick's [Outcome-Driven Innovation / *Jobs to be Done: Theory to Practice*](https://strategyn.com/outcome-driven-innovation-process/)) turns that into *measurable desired outcomes*. For each job, the customer has desired outcomes of the shape:

- Minimise the time to [specific sub-step].
- Minimise the likelihood that [specific undesired consequence].
- Maximise the confidence that [specific condition].

Example, for the "forward an accurate meeting summary" functional job:

- Minimise the time between the end of the meeting and having a shareable summary.
- Minimise the likelihood that a key action item is missing from the summary.
- Minimise the likelihood that a client name is misspelled.
- Maximise the confidence that the summary accurately reflects what was agreed.

Each of those is testable — you can instrument them, you can ask about them, you can design for them. A desired outcome without the *minimise/maximise* framing is usually still a functional job statement, not an outcome.

At founding scale, produce the outcome list after every 2–3 JTBD interviews. Do not wait for a full study; the compounding happens when you fold the outcomes back into the OST (chapter 01) as sharper opportunities.

## Three failure modes

### 1. "User persona" as a substitute for jobs

A persona says *who* the user is; a job says *what they are trying to accomplish and in what context*. Personas break down at founding scale because the handful of early customers rarely cluster into a persona cleanly — but they do cluster into jobs cleanly. If your team talks about "Marketing Mary" more than it talks about "the job of getting a defensible first draft on a short deadline", you are navigating by persona and you will design features for the composite average, not for the job.

### 2. The interview that confirms the roadmap

A JTBD interview that asks "would you use this feature?" is not a JTBD interview; it is a sales pitch. The whole point is that the customer talks about *their* workflow before you say anything about the product. Rob Fitzpatrick's [*The Mom Test*](https://www.momtestbook.com/) — short, useful, read it — is the canonical reference for how to keep an interview honest.

### 3. Collapsing all three jobs into the functional one

You report back to the team "the job is to summarise meetings." That is a functional job statement. You have not done the JTBD work until you have also written the one-sentence emotional job and the one-sentence social job. If the three sentences do not all fit on one slide for the next OST review, you have not finished.

## Summary

- Every AI product does **three jobs at once**: functional, emotional, social. Designing only for the functional job is the most common zero-to-one AI-product mistake.
- AI replacements of deterministic predecessors shift the emotional and social jobs in specific predictable ways: trust and verification cost, the credit / "cheating" dynamic, newly latent jobs, and the unpredictability emotional response.
- Run **AI JTBD interviews** in four phases: the switch, the current workflow, the latent wish list, the explicit social and emotional frame.
- Convert jobs into **desired outcomes** using the minimise/maximise pattern so they can feed the OST and the assumption-test backlog.
- Avoid persona-substitution, pitch-interviews, and functional-job-only summaries.

With a JTBD vocabulary in hand, [chapter 03](03-five-user-usability-tests.md) moves to the task-level research step — the five-user usability test — that tells you whether your current design is doing the three jobs it claims to be doing.
