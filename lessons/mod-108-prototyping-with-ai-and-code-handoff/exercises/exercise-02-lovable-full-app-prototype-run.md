# exercise-02: Lovable Full-App Prototype Run

**Estimated effort:** 3 hours

## Objective

Produce a **whole-flow prototype** of a slice of your product — three or four screens, with routing, with a mocked backend, deployed to a URL you can share. The exercise is the muscle-building for chapter 03's Lovable section: a credible investor / founder / customer-research demo, from zero to hosted URL in under three hours, with a clear understanding of why the output is **a demo and not a starting point for production code**.

## Prerequisites

- Read [chapter 01](../01-the-ai-prototype-portfolio.md) and [chapter 03](../03-lovable-framer-ai-and-artifacts.md).
- Access to [Lovable](https://lovable.dev/) <!-- needs-research: confirm current Lovable URL --> (or a close equivalent — [Bolt.new](https://bolt.new/) <!-- needs-research: confirm Bolt URL -->, [v0 in app mode](https://v0.dev/), [Replit Agent](https://replit.com/ai) <!-- needs-research: confirm Replit Agent URL --> — each has slightly different properties; name which you're using).
- A clear idea of the flow you want to prototype (ideally from your [mod-102 discovery work](../../mod-102-discovery-and-small-n-research/) or from a current founder question).

## Problem statement

Pick a **three-to-four-screen flow** that answers a specific product question. Good questions and matching flows:

- "Does our signup → first-value flow feel coherent?" → signup, onboarding, empty dashboard, first interaction.
- "Can a lawyer upload a contract and review the extraction without us holding their hand?" → upload, processing state, review view, action.
- "Does the agent-run approval gate feel safe or intrusive?" → chat home, agent proposing a tool call, approval dialog, result view.
- "Is the pricing-and-signup flow confusing?" → pricing page, plan-select, signup, welcome.

The flow should be answerable in three hours with Lovable; it should not be the whole product.

## Requirements

### Part 1 — the prompt brief (~30 min)

Write the six-part Lovable prompt from chapter 03 before touching Lovable itself:

1. **The product in one sentence.** What is it? Who is it for?
2. **The core data model.** What objects exist, what fields, who owns what.
3. **The flows.** Three to four, numbered. Each flow is a sentence: "(1) email magic-link signup → empty dashboard with CTA".
4. **The visual direction.** Tone (serious / playful / dense / airy), colour direction, type direction. Reference your [mod-106 brand sprint](../../mod-106-founding-stage-brand-identity/) outputs if you have them.
5. **The stack constraints.** "React + TypeScript + Tailwind + shadcn/ui. Supabase for auth and data. Dark mode supported."
6. **The non-goals.** Everything you are explicitly not asking for — payments, team invitations, real AI inference, settings, help center.

The brief should be roughly one page. A one-sentence brief produces a generic app; a one-page brief produces an app close to what you wanted.

### Part 2 — the Lovable session (~60 min)

- **Paste the brief.** First prompt. Let Lovable generate the initial app.
- **Click through all flows.** Verify each one renders. Expect most-but-not-all to work on the first try.
- **Iterate in the chat interface.** "The dashboard should show a list of recent documents, newest first, with a status badge." "Make the primary CTA less purple and more slate." "Add a filter dropdown above the list."
- **Capture a short screen recording** of the final flow. Lovable's built-in recorder or a screen-capture tool is fine; the recording is the demo artefact for part 5.

Target: a running, clickable app with your three-to-four flows at the end of 60 minutes. Expect to use 10–20 prompt iterations.

### Part 3 — the alignment pass (~30 min)

Lovable's visual defaults rarely match your brand. Walk the app in both themes and align:

- **Colour.** Replace Lovable's default accent colour with your `--color-accent-default` (copy the hex from your `tokens.css`).
- **Typography.** If Lovable picked Inter and your product uses a different display font, swap it in Lovable's CSS. Use the font-family token from your brand work.
- **Spacing and radius.** If Lovable's default radius is 4px and your system is 8px, globally change the radius token.
- **Logo.** Drop in your real logo from `/public/` or similar.
- **Copy.** Replace Lovable's generic microcopy with your product's voice — headings, button labels, descriptions, empty-state copy.

This should take 30 minutes. Longer means Lovable's defaults were too far from your product; flag it in the reflection note (part 5) as a tool limitation.

### Part 4 — the audit (~15 min)

Run the Lovable app through the audit rubric from [chapter 07](../07-ai-prototype-quality-audit-and-role-drift.md). Specifically check:

- **State coverage.** Click into states Lovable may not have drawn — the empty state before any data is created, the error state when a form fails validation, the loading state while a page is fetching. Flag anything missing.
- **Accessibility.** Keyboard-walk every flow. Does `Tab` move through the primary actions? Does `Escape` close dialogs? Is the focus ring visible?
- **Trust surfaces (for AI flows).** Does the flow show what happens when the model refuses, when the model is uncertain, when a tool call fails? Lovable usually does not; treat it as expected and flag.
- **Mobile.** Narrow the viewport. Does the flow degrade gracefully? Lovable's mobile is usually passable but not polished.

Note every failure. For a *demo*, some failures are acceptable; for a *production codebase*, none are. The distinction is the point.

### Part 5 — the reflection note (~45 min)

Write a one-to-two-page reflection (in `docs/notes/` or your design journal):

- **The audience.** Who was this prototype for? A founder, an investor, a customer in a research session, yourself?
- **The question answered.** What did the prototype let you decide or test that a static mock could not?
- **The three-to-five best outputs** from Lovable — the specific moments the tool produced something cleaner or faster than you would have authored by hand. "The empty-state illustration Lovable picked was better than my sketch."
- **The three-to-five worst outputs** — the moments Lovable's defaults fought you. "The auth flow uses magic-link; the product needs password + 2FA; Lovable's version is misleading to the founder."
- **The "if I used this for production"** list — what specifically would have to be ripped out and rebuilt. Spell out the rebuild cost: authentication, data validation, error handling, accessibility, tenancy, multi-user concerns, real backend.
- **The decision rule for next time.** For what kind of question does Lovable earn its place in your portfolio? For what kind of question would you reach for v0 or Figma clickable prototype instead?

The reflection is the exercise's durable output. The Lovable app is throwaway; the reflection is the muscle.

## Starter guidance

- **Keep the scope tight.** Three screens, not ten. Lovable's quality degrades on breadth; a narrow flow with high polish is better than a wide flow with low polish.
- **Prompt in whole sentences, not bullets.** Lovable responds well to "the dashboard should show a list of recent documents, newest first, with a status badge for each document". Lovable responds poorly to "list, documents, status badge".
- **Do not try to implement real AI.** Mock any model call as a 2-to-5-second delay followed by canned output. The point is the UX, not the inference.
- **Do not merge Lovable's code anywhere.** Even if you love a specific component, do not copy-paste it into your real repo. Rebuild from scratch against your tokens and primitives.
- **Share the URL, not the code.** The deliverable is the hosted app at `your-app.lovable.app`. The GitHub repo Lovable produces is backup, not the ship.
- **Record a demo video.** Thirty seconds of screen capture walking the flow is a better artefact for a founder or investor than a URL they may or may not click. Save it to your design journal.

## Acceptance criteria

The deliverable is complete when:

- A one-page written brief exists, in the six-part structure from chapter 03.
- A Lovable (or equivalent) app is deployed and clickable at a shareable URL.
- Three or four flows render end-to-end; each flow answers the product question the brief named.
- The visual alignment pass has been done — your colour, type, radius, logo, and voice are present; the app no longer looks like a Lovable default.
- The audit rubric has been run; failures are documented.
- A one-to-two-page reflection note exists, naming audience, question answered, best outputs, worst outputs, the "for production" rebuild list, and the next-time decision rule.
- A 30-second screen recording walking the flow is saved alongside the reflection.
- Nothing from the Lovable repo has been copied into the real product codebase.

## Stretch goals

- **Share the URL with a real research participant** (if you have a [mod-102 study](../../mod-102-discovery-and-small-n-research/) running) and ask them to complete the primary flow. The usability signal from clicking a real app vs a Figma prototype is noticeably sharper. Write up the top three findings.
- **Rebuild one flow from the Lovable version against your real stack** — pick the best flow, open your real repo in Cursor, and author the real screens against your tokens and shadcn primitives. Measure the time delta. The exercise shows exactly how much Lovable's shortcut is worth.
- **Try a second tool** — [Bolt.new](https://bolt.new/) <!-- needs-research: confirm Bolt URL -->, [v0 in app mode](https://v0.dev/), or [Replit Agent](https://replit.com/ai) <!-- needs-research: confirm Replit Agent URL --> — with the same brief. Compare the outputs for your use case. Which tool handled auth best? Which handled visual direction best? Add a paragraph to the reflection note.
- **Write the "when to reach for Lovable" paragraph** for your team's design-ops doc. Three sentences: what Lovable is good for, what it is bad for, the decision rule.
- **Capture the full flow as a frame sequence in Figma** — for the audience that prefers a Figma walkthrough to a URL (investors sometimes do). A Figma file with the Lovable screenshots walks nicely in a slide deck.
