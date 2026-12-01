# The Fidelity Ramp — Sketch, Wireframe, Lo-Fi, Hi-Fi, Prototype

## Why this chapter

A Founding Designer who ships every artifact at hi-fi looks productive but is not. The hi-fi mockup is slow to produce, slow to change, and — because it looks finished — invites the wrong conversation: critiquing visual detail when the real question is "is this the right flow?" A designer who ships every artifact at low fidelity looks fast but under-communicates: the engineers build the wrong thing because the sketch did not pin down the specific component, the CEO cannot show a sketch to an investor, the pricing page needs at least hi-fi to be credible.

The **fidelity ramp** is the explicit choice, per artifact, of which rung of fidelity to stop at. The five standard rungs — sketch, wireframe, lo-fi mockup, hi-fi mockup, clickable prototype — each belong in a specific kind of conversation. Knowing which rung to stop at is a founding-stage superpower because it saves real time; walking the ramp sequentially on every project is the default failure mode for designers trained in mid-stage orgs where "first wireframe, then mockup, then prototype" was standard process.

This chapter defines the five rungs, maps each to the conversation it belongs in, and gives a concrete founding-stage decision matrix for choosing which rung to stop at.

## The five rungs

### 1. Sketch

**What it is**: pen or pencil on paper (or Freeform / Figma with the pen tool at speed). No precise alignment, no final copy, no typography — just boxes, arrows, labels. A sketch takes 5–15 minutes per screen.

**What it answers**: *what are the parts of this surface, and how are they laid out roughly?* A sketch commits to the structure of a screen without committing to the visual language or the specific copy.

**When to stop here**: for the earliest-stage conversations with the founding team — "what are we even putting on the screen?" Sketches on a Miro board or a shared physical whiteboard are the right artifact for a Monday kickoff where the question is which bet, not which layout.

**Primary reference**: [Dan Roam — *The Back of the Napkin*](https://www.danroam.com/the-back-of-the-napkin/) for the structural case for sketching as a serious design artifact; [Bill Buxton — *Sketching User Experiences*](https://billbuxton.com/#SUEBook) for the long-form treatment.

### 2. Wireframe

**What it is**: a monochrome or near-monochrome rectangle-and-line drawing of the surface, with placeholder copy (real or lorem), correct spacing, and components that match the design system's structure but not its visual language. A wireframe is Figma-drawn; you can share it with engineers and they will understand the rough component choice.

**What it answers**: *what is the information architecture of this screen, which components are used where, and how does the flow move between screens?* A wireframe commits to structure and component selection without committing to the final look.

**When to stop here**: for the conversation where the founding team wants to see the shape of the whole flow but is not ready to critique colour / typography / icon choice. Wireframes are the right level of fidelity for **flow reviews** — walking through five screens in sequence to pressure-test the shape of the user journey.

**Primary reference**: [Figma Best Practices — Wireframing](https://help.figma.com/hc/en-us/articles/360040449633-Wireframe-with-FigJam) and the [Figma Community wireframe kits](https://www.figma.com/community).

### 3. Lo-fi mockup

**What it is**: a wireframe with one layer of visual commitment — correct typography scale, a defensible colour palette, the real logo if it exists, placeholder-but-realistic copy, real images or realistic placeholders. Still lacks interaction, still lacks the full component states (hover, pressed, disabled, selected).

**What it answers**: *does this surface feel like something?* A lo-fi mockup tests the first reading of brand and visual language without committing to the full component anatomy.

**When to stop here**: for the conversation where you are checking the surface's *tone* — does it feel like a trustworthy enterprise tool, does it feel like a playful consumer app, does the feel match the positioning? Lo-fi is the right level for a quick brand / feel review and for the first-draft investor deck screenshot. Lo-fi is *not* the right level for engineering handoff — the engineers will have to re-infer component state, which invites bugs.

**Primary reference**: [Figma Variables guide](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) — variables let you keep lo-fi mockups cheap to produce by sharing a token layer.

### 4. Hi-fi mockup

**What it is**: a pixel-correct static rendering of the surface, with every component state visible (or in a dedicated state-coverage board — see [chapter 05](05-information-architecture-flow-and-state-coverage.md)), real copy, real data where possible, final typography, final colour, final iconography. Includes mobile breakpoints if relevant. Ready to hand off to engineering in [Figma Dev Mode](https://help.figma.com/hc/en-us/sections/19725196028951-Dev-Mode).

**What it answers**: *this is exactly what is going to be built.* A hi-fi mockup commits to every visual decision. Changes after this point cost real time.

**When to stop here**: for the conversation with engineering ("build this"), the final investor-deck screenshot, the marketing-site hero, the pricing page. Any surface going into production should pass through hi-fi before being built, even if the next step is a clickable prototype — building a clickable prototype from a lo-fi mockup produces a lo-fi prototype that misleads users.

**Primary reference**: [Figma Dev Mode docs](https://help.figma.com/hc/en-us/sections/19725196028951-Dev-Mode), [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/) for the component-state references.

### 5. Clickable prototype

**What it is**: a hi-fi mockup with real interactions — click targets go to next screens, hover states fire, a chat composer accepts typed input (even if the response is faked). Built in [Figma prototype mode](https://help.figma.com/hc/en-us/articles/360040328193-Prototype-with-advanced-interactions), or (increasingly, at founding stage) directly in code via [v0](https://v0.dev/), [Lovable](https://lovable.dev/), [Figma Make](https://www.figma.com/make/), or [Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) — covered in [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/).

**What it answers**: *what does this feel like to use?* A clickable prototype is the first rung at which a surface can be subjected to a real usability test (see [`mod-102`](../mod-102-discovery-and-small-n-research/) chapter 03).

**When to stop here**: for usability testing, for a live demo to a potential customer, for the first user-research session on a new flow, for a founder who needs to pitch an investor by *using* the product on screen. A clickable prototype produces qualitatively different evidence from a static mockup.

**Primary reference**: [Figma prototyping docs](https://help.figma.com/hc/en-us/articles/360040328193-Prototype-with-advanced-interactions), [Maze's prototype-testing docs](https://help.maze.co/hc/en-us/categories/360003138232-Prototype-tests), [Lookback's moderated-prototype docs](https://support.lookback.com/).

## Which rung in which conversation

The ramp rungs match conversations roughly like this:

| Conversation | Right fidelity | Wrong fidelity (and why) |
|---|---|---|
| Monday "what are we betting on this week?" | Sketch | Hi-fi — pulls debate into visual detail when the question is which bet |
| Flow review with founders + engineers | Wireframe | Hi-fi — invites colour / icon critique; blocks structural rethink |
| Brand / feel check with CEO | Lo-fi mockup | Wireframe — insufficient visual commitment to evaluate feel |
| Investor-deck hero screenshot | Hi-fi mockup | Lo-fi — insufficient polish for an external audience |
| Engineering handoff | Hi-fi mockup (Dev Mode) | Lo-fi — forces engineers to guess component states, invites bugs |
| Usability test (`mod-102` chapter 03) | Clickable prototype | Hi-fi static — users can't take real actions, feedback is shallow |
| Live customer demo | Clickable prototype or real product | Hi-fi static — disrespects the demo's premise |
| Early idea exploration | Sketch | Hi-fi — slow to iterate, premature commitment |

The disciplinary reading: *the right fidelity is the one that just barely answers the question the conversation is about to have.* Over-fidelity is an attention tax (the conversation gets pulled to lower-order detail); under-fidelity is a comprehension tax (the conversation cannot actually happen because the surface doesn't carry enough information). Both are common; over-fidelity is the more common at founding stage because designers reach for the hi-fi tool by muscle memory.

## When to walk the ramp fully and when to jump

The default founding-stage advice is **jump straight to the highest rung that will answer the current conversation**. If engineering is going to build next week, skip wireframe and lo-fi and go straight to hi-fi; walking the ramp sequentially is slower and the wireframe pass is not informing a decision that is still open. If you are exploring whether to even make the thing, skip hi-fi and start with sketches; the hi-fi mockup is premature.

The exception is when **the surface is structurally novel** — a flow or pattern you have not shipped before. In that case, walking the ramp sequentially pays off because each rung forces a specific decision:

- Sketching forces the information-architecture decision (what are the parts?).
- Wireframing forces the component-selection decision (which pattern?).
- Lo-fi mockup forces the brand / feel decision (how does it read?).
- Hi-fi mockup forces the state-coverage decision (empty, loading, error — see [chapter 05](05-information-architecture-flow-and-state-coverage.md)).
- Clickable prototype forces the interaction-model decision (how does it feel?).

Each decision locks before the next; if you jumped straight to hi-fi, you may have locked a state-coverage pattern into an information-architecture decision that is still wrong. For a genuinely new surface that is worth the full walk.

The judgement: *is this surface structurally novel to this team, or is it a variant of something already shipped?* Variants skip the ramp. Novelties walk it.

## How this intersects with AI prototyping tools

The 2023–2026 arrival of AI prototyping tools — [Figma Make](https://www.figma.com/make/), [Vercel v0](https://v0.dev/), [Lovable](https://lovable.dev/), [Framer AI](https://www.framer.com/ai), [Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them), [Cursor](https://cursor.com/) — has compressed the cost of the top two rungs considerably. In particular, going from a hi-fi mockup to a clickable prototype that runs in code is now often faster than the old pattern of building a complex Figma prototype with layered interactions. [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/) covers the specific tools and the handoff contract.

Two implications for the fidelity ramp:

1. **The prototype rung is more accessible than it used to be.** Flows that previously would have stopped at hi-fi static (because the prototype cost was too high) can now reasonably be pushed to clickable. This is especially useful for AI-UX surfaces (chat, streaming, tool calls) where the static mockup underfits the thing you are designing — you cannot evaluate streaming motion in a static frame.
2. **The hi-fi → prototype loop is now a tight iteration cycle, not a handoff.** You draw a frame, prompt v0 to build it, test it, change the frame, re-prompt, test again. The ramp is not a linear walk but a cycle for AI-mediated interactive surfaces.

Neither implication removes the choice of which rung to stop at; both make the higher rungs cheaper to reach. The discipline of choosing correctly still matters; the cost of a wrong choice is lower than it was.

## Three fidelity-ramp anti-patterns

### 1. Hi-fi by default

The designer produces every artifact at hi-fi because "that's what a serious designer does." Weekly design throughput drops; Monday kickoff debates get pulled into pixel detail; engineers wait on the designer to finish state coverage before they can estimate. The fix is to make sketches and wireframes *visible team artifacts* — share them in Slack with a one-sentence framing ("rough shape, want structural feedback, not visual"), not hide them.

### 2. Lo-fi forever

The opposite failure. The designer produces only sketches and wireframes because "we're moving fast" and hi-fi is "polish". Engineering has to guess component state; the pricing page goes out looking rough; the investor deck has placeholders. The fix is to recognise which conversations specifically require hi-fi (engineering handoff, external-facing, usability testing) and to invest in hi-fi exactly for those.

### 3. "The Figma file is the spec"

The designer treats a hi-fi Figma file as self-documenting and skips the spec / design-brief step. Engineers read the file, miss a state, ship the bug, retrospect "the design didn't call that out." A hi-fi mockup is a necessary but not sufficient part of the engineering handoff; a short spec that names the states, the component selections, and the key interactions is the other half. The handoff contract is detailed in [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/).

## A worked example

Imagine the founding team is deciding whether to add a "share summary" action to the AI legal-summary MVP from [chapter 01](01-scope-compression-and-galls-law.md).

- Monday: the CEO proposes it in Slack. **Response: sketch** on a FigJam board, 5 minutes. Three options for where the action sits (header, inline, floating). Share in the thread.
- Tuesday: the team agrees it should be inline. **Response: wireframe** of the summary view with the inline action added. Share in the design-review channel.
- Wednesday: the engineers ask if it should open a modal, a drawer, or navigate to a new route. **Response: lo-fi mockup** of each option, 20 minutes. Team picks drawer.
- Thursday: ready to build. **Response: hi-fi mockup** of the drawer with every state (open, submitting, success, error, permission-denied). This is what engineering reads into Dev Mode.
- Friday: before shipping, user research wants to pre-test the flow with one participant. **Response: clickable prototype** in Figma, 30 minutes. Participant tests it; one small copy change; engineer ships.

Total elapsed designer time: ~3 hours across the week, with the right conversation happening at each rung. A hi-fi-by-default week would have spent 3 hours on Monday's mockup alone and still not have had the drawer vs. modal conversation at the right level.

## What NOT to carry at this chapter's altitude

- *AI prototyping tool specifics* — [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/).
- *Full state-coverage treatment* — [chapter 05](05-information-architecture-flow-and-state-coverage.md).
- *Running a usability test on a prototype* — [`mod-102`](../mod-102-discovery-and-small-n-research/) chapter 03.

## Summary

- **Five rungs**: sketch, wireframe, lo-fi mockup, hi-fi mockup, clickable prototype. Each answers a different question in a different kind of conversation.
- **Match fidelity to the conversation**: the right fidelity is the one that just barely answers the question at hand. Over-fidelity is an attention tax; under-fidelity is a comprehension tax.
- **Jump the ramp for variants of known surfaces; walk it sequentially for novel surfaces.** Each rung locks a specific decision before the next.
- **AI prototyping tools** make the prototype rung cheaper than it used to be; the choice of rung still matters, the cost of a wrong choice is lower.
- **Anti-patterns**: hi-fi by default, lo-fi forever, treating the Figma file as the spec.

[Chapter 05](05-information-architecture-flow-and-state-coverage.md) moves to the artifacts the ramp produces — information architecture, flow diagrams, and state coverage — and the platform-HIG grounding for each.
