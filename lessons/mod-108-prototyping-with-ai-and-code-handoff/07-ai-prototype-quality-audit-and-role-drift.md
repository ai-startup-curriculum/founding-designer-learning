# AI Prototype Quality Audit and the Role-Drift Signal

## Why this chapter

Chapters 01–06 covered the prototyping tools and the handoff contract. This final chapter is about two things that are easy to dismiss and expensive to ignore:

- **The quality audit** — how to tell a credible AI-generated prototype from one that is "a demo hallucinating as a prototype". Ethan Mollick's co-intelligence framing applied to design work, plus a concrete rubric the designer runs over every prototype before showing it to anyone.
- **The role-drift signal** — the pattern where "Design Engineer" or "Design Engineer (Founding)" hiring posts are supplanting "Founding Designer" at some AI startups, and what the designer has to do to carry the hybrid work without letting the design mandate get hollowed out.

These are the political and judgement-call parts of the module, and they are the parts that most separate a Founding Designer who will thrive in 2026 from one who will not. Tools can be learned on a weekend. The audit stance and the role-drift awareness are habits built over quarters.

This chapter covers:

- **Mollick's co-intelligence framing** and why it matters for designer-AI collaboration.
- **The failure modes** of AI-generated prototypes — the specific ways they look right and are wrong.
- **The audit rubric** — eight concrete checks to run before any AI-prototype ships.
- **The role-drift pattern** — how design-engineer titles reshape expectations, and how to carry the hybrid work without conceding the design mandate.
- **Writing the design mandate**, in the form founders will read and remember.

## Mollick's co-intelligence framing

### The framing

Ethan Mollick's book [*Co-Intelligence: Living and Working with AI*](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/) <!-- needs-research: confirm Penguin Random House URL for Mollick's Co-Intelligence --> (Portfolio / Penguin, 2024) frames AI tools as a collaborator — specifically, a collaborator with four persistent properties:

1. **Always invite AI to the table.** The default assumption is that any task benefits from trying the AI first; the outlier is a task where the AI would clearly be worse.
2. **Be the human in the loop.** The AI's output is one input; your judgement is another. Final decisions are yours.
3. **Treat it like a person** — give it context, role, constraints. (Mollick is clear that this is a *metaphor*, not a claim about machine sentience; it is a prompting heuristic that works.)
4. **Assume this is the worst AI you will ever use.** The capabilities compound; design workflows that will still make sense in two years, not workflows that are brittle to a six-month capability bump.

For the Founding Designer, principle 2 is the operative one. The AI tool produces an artefact; the designer is responsible for the artefact. The artefact's failure mode is not "the AI is wrong"; it is "I shipped something I did not catch".

### What co-intelligence does *not* mean

Three misreadings that show up at founding stage.

- **"The AI is my design partner."** No. The AI is a fast collaborator who has no taste, no context about your customers, and no accountability. Design partnership requires shared stake; AI tools have none.
- **"The AI knows what good design looks like."** It has seen a lot of design. It can produce competent mean-of-the-distribution outputs. It cannot distinguish the mean from the best, and it has no mechanism to value your customers' specific lens.
- **"If I spent more on tokens, it would be right."** The quality ceiling of current-generation AI prototyping tools is limited by the training data and the model architecture, not by your prompt budget. Prompt engineering raises the floor; it does not raise the ceiling.

The co-intelligence framing is useful because it holds those three misreadings at bay. The AI contributes; you decide; the ship is yours.

### A worked loop

A healthy AI-assisted design loop at founding stage:

1. **Set the context.** Who is the user, what is the surface, what are the constraints, what has been decided.
2. **Prompt specifically.** All five tools from chapters 02–03 reward specific prompts.
3. **Generate variants.** Three to five is usually enough.
4. **Pick on judgement.** The AI generated the options; you decide which is right. The decision is *not* delegable.
5. **Iterate deliberately.** Each follow-up prompt should narrow the output, not just reroll it.
6. **Audit against the rubric** (below). The output is yours once it passes.
7. **Ship.** With your name on it.

Step 4 is the one Mollick's framing exists to defend. It is also the one most compressible under founder-mode pressure ("just ship it, the AI's version is fine"). Guard it.

## The failure modes of AI-generated prototypes

Six specific ways AI-prototype output goes wrong, each with a worked example.

### Failure 1 — the plausible layout that is actually generic

AI tools produce layouts that look like the median of their training data. For a dashboard, that median is a left sidebar, a top bar, a grid of KPI cards, and a central table. For a chat interface, the median is a left conversation list, a right message pane, and a composer at the bottom.

The failure: the generated layout is *fine*, but it is also *generic*. The product's distinguishing visual voice — if any — has been flattened to the shape of every other product the AI has seen.

**The audit question:** "Would a user, shown this prototype and three screenshots of competitor products, be able to tell which one is ours?" If no, the layout is generic and the design work is unfinished.

### Failure 2 — the plausible interaction that is actually broken

AI tools often generate interactions that look correct and are subtly wrong. Examples:

- A `Dialog` that closes on click outside, but does not close on `Escape`.
- A form submit that validates on blur but not on submit, so the user can click "Save" on an invalid form and nothing happens.
- A search box that filters on keystroke, but with no debounce, so every character triggers a full re-render.
- A list with virtualisation that works for 100 items and breaks for 10,000 because the generated code loads them all into memory first.

**The audit question:** "Have I walked every interactive element with keyboard, with incorrect input, and with the largest realistic data size?" If any of those were skipped, the interaction audit is incomplete.

### Failure 3 — the plausible content that is off-voice

AI-generated copy is almost always adequate — grammatical, clear, polite. It is almost never on-voice — matching your brand's cadence, formality, domain-specific vocabulary, or deliberate idiosyncrasies.

The failure manifests as microcopy that reads as "AI copy": "Welcome back! Let's get started." when your product's voice is "Hello. Pick up where you left off.". Or "Please enter a valid email address." when your voice is "That doesn't look like an email.".

**The audit question:** "Would I, left to write this from scratch, write it this way?" If not, the content needs a rewrite. This is especially sharp for AI startups whose brand voice is a core differentiator — see [mod-106](../mod-106-founding-stage-brand-identity/).

### Failure 4 — the plausible accessibility that is not WCAG-compliant

AI tools, especially v0 and Cursor-generated code, have gotten much better at baseline accessibility — Radix primitives help, shadcn conventions help, and the model has been fine-tuned on a lot of accessibility-aware code. But the output is not reliably AA-compliant.

Specific regressions:

- Focus-visible rings that have been overridden by a `focus:outline-none` left in the code.
- Alt text on images that is a hallucinated description of the image, not the actual intent.
- Form labels that are visually present but not semantically associated (`<label>` without `for`, or `aria-label` on an input with a visible label, which leads to double-reading).
- Colour-contrast failures when the AI picked `text-muted-foreground` against a `bg-muted` background without checking contrast.

**The audit question:** "Does this pass `axe-core` and `jsx-a11y` lint on the first run?" If not, fix before shipping. See [mod-109](../mod-109-accessibility-and-inclusive-design/) for the full treatment.

### Failure 5 — the plausible state coverage that is only the happy path

A prototype that shows the default state is not finished. Real products exist in many states: loading, empty, partial, error, offline, degraded, permission-denied, paused, rate-limited. AI prototyping tools almost always draw the happy path and either skip the other states or draw them unconvincingly.

**The audit question:** "Do I have an empty state, a loading state, a partial-data state, a recoverable error state, and an offline state for this surface — all drawn and all specified?" If any of these are missing, the state coverage is incomplete. See [mod-103](../mod-103-zero-to-one-product-design/) for the full state-coverage treatment.

### Failure 6 — the plausible AI surface that mishandles trust

For AI products specifically, a sixth failure mode: prototypes that draw the happy-path AI interaction but mishandle the trust surfaces. Examples:

- A chat composer with no refusal state — "what does this look like when the model declines to answer" is undrawn.
- An assistant message with citations but no handling of the "no citations" case or the "the citations are to low-confidence sources" case.
- A tool-call card that shows an "executing" state and a "complete" state but no failed state.
- A confidence indicator that's always green in the mockups.

**The audit question:** "For every AI surface, have I drawn the refusal, the uncertainty, the failure, and the low-confidence states?" See [mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/) for depth.

## The audit rubric — eight checks before shipping

A concrete pre-ship audit a Founding Designer runs over every AI-prototype. Takes 10–15 minutes; catches the common failures above before they reach the founder or the engineer.

```markdown
## AI-prototype audit rubric (v1)

Before marking a prototype ready to show / hand off / ship:

1. [ ] Distinctiveness — would a user tell this from competitor
       screenshots? If no, redraw until yes.

2. [ ] Interaction — every interactive element walked with keyboard,
       incorrect input, and the largest realistic data size.

3. [ ] Content — microcopy rewritten in the product's voice; no
       "Welcome back!" placeholders shipped.

4. [ ] Accessibility — `axe-core` passes; focus-visible rings present;
       labels and alt text correct; contrast verified in both themes.

5. [ ] State coverage — empty, loading, partial, error, offline drawn
       and specified. For AI surfaces, add: refusal, low-confidence,
       tool-call failure.

6. [ ] Tokens — no raw colours, spacing, or type values; every value
       bound to a token or Tailwind theme entry.

7. [ ] Scope — the prototype answers one question, not three. If three
       questions, split into three prototypes.

8. [ ] Ownership — I am prepared to defend every decision in this
       prototype as mine. The AI generated it; I shipped it.
```

The rubric is in `DESIGN_SYSTEM.md` or a sibling file; every prototype is audited before leaving the designer's hands. The checklist is the mechanism; the discipline is the designer's.

### What NOT to put on the audit

Three tempting items that do not belong at founding stage:

- **"Code passes production unit tests."** Prototypes are not production code. Lovable output especially will fail many production tests; that's expected. Audit catches design failures, not engineering ones.
- **"Localised into all supported languages."** Unless the product is multi-locale from launch, English is fine for the prototype.
- **"Full WCAG AAA."** AA is the founding-stage floor. AAA is a deferred target; adding it here makes the checklist decorative.

The audit is the shortest list that still prevents the specific failures above. Any longer and it will not be run; any shorter and the failures leak through.

## The role-drift pattern — "Design Engineer" supplanting "Founding Designer"

### The signal

Scan 2025–2026 hiring pages at AI startups and a specific pattern is visible:

- Post titled "Design Engineer (Founding)" or "Design Engineer #1". The job description reads as "a Founding Designer who ships React", sometimes explicitly, sometimes wrapped as "you'll own the design system and ship components".
- Post titled "Founding Product Designer, AI-native stack". The job description includes "you must be comfortable shipping production React components via Cursor" — not optional, not "a plus".
- Post that was titled "Founding Designer" a year ago, now titled "Founding Designer / Design Engineer", with the same scope.

A few concrete observations from the market (as of late 2026):

- Vercel, Linear, Stripe, Raycast, Figma, and a long tail of smaller AI-native startups all have either a Design Engineer role or an explicit design-engineer expectation in their Founding Designer posts. <!-- needs-research: confirm which of these companies currently have Design Engineer roles or design-engineer expectations in Founding Designer posts; this list is plausible but should be verified against current postings before citing in production work -->
- The shift is faster at infrastructure-and-developer-tools startups than at consumer products.
- Pay bands are rising to match; design-engineer roles at seed stage are often paid at senior-engineer levels.

### What the pattern means

Three readings, each true in part.

- **Reading 1 — the compression is real.** AI tools have genuinely compressed the gap between "design" and "code"; some companies are rationally hiring one role where they'd previously hired two.
- **Reading 2 — some of the shift is backfilling for the missing design hire.** "Design Engineer" is sometimes a way to hire an engineer-shaped person to do design-shaped work at engineer-shaped scope. The design mandate shrinks; the engineering ergonomics win.
- **Reading 3 — the title market is churning.** Some of the posts will revert to "Founding Designer" in 2027 once the first design-engineer hires at seed-stage companies are forced to make brand, research, and pricing decisions they were not scoped for.

A Founding Designer in 2026 has to be able to work across all three readings.

### The three stances

Three stances a Founding Designer might take toward the design-engineer drift.

- **Resist.** "I'm a designer, not an engineer, and I will not write React." Viable in some markets (strong consumer brands, highly-visual products), increasingly hard in AI-infrastructure. Honest; limits the companies that will hire you.
- **Hybrid.** "I design, I prototype, and I ship presentational components to the repo; I do not own production code." The lane from [chapter 04](04-cursor-design-engineer-environment.md). The modal founding-designer-in-2026 stance.
- **Concede.** "I'm a Design Engineer; I write React, I own the frontend, and the brand / research / marketing-site work is a secondary concern." Viable at one specific kind of company (infrastructure-heavy, no brand sensitivity); the design mandate is not the primary role.

The healthy stance for most Founding Designers at AI startups is **Hybrid**, with the four-question decision rule from chapter 04. Carry the component-ship work; defend the brand, research, pricing-UX, marketing-site, and design-system-stewardship work as the designer's mandate.

### The signs the role is drifting the wrong way

Three symptoms a Founding Designer should notice:

- **"Just ship it" overrides the audit.** The founder's expectation is that every AI-prototype is ready to merge. Pushback on the audit reads as slowness; the eight-point rubric gets collapsed to "does it compile".
- **Design decisions are made in PR reviews, not in design sessions.** The engineer opens a PR, the designer leaves a comment on the colour of the Button, the engineer resolves it. No Figma, no spec, no decision log. Six months of this and the product has no coherent visual voice.
- **The second designer is hard to hire.** The company has priced the role as "senior React engineer with a good eye"; real designers decline because the mandate is too narrow.

Each symptom is a signal the hybrid stance is unbalanced — the engineer-shaped work has crowded out the designer-shaped work. The response is not "write less code"; it is **re-establish the design mandate**, below.

## Writing the design mandate

The most effective defence against role drift is a written design mandate — one page, in `DESIGN_SYSTEM.md` or `README.md`, that names what the Founding Designer owns, what is scoped to the hybrid, and what is explicitly not the designer's job.

A founding-stage design mandate example:

```markdown
## Design mandate — Founding Designer, <company>

### Owns end-to-end

- Product UX: the shape of every user-facing surface.
- Brand identity: logo, typography, colour, voice, motion signature.
- Design system: Figma library, tokens, `components/ui/`,
  `components/app/` presentational primitives.
- Marketing site: design and iterate in Framer.
- Pricing / onboarding / activation UX: flow, copy, conversion.
- Research: continuous discovery; small-N usability.
- Design-review ritual: once a week, with founder and engineering.

### Shares with engineering

- Component code in `components/ui/` and `components/app/`:
  the designer can ship presentational and reversible changes;
  engineering ships the rest (see Design-Engineer Contract).
- Accessibility: the floor is WCAG 2.2 AA; the designer owns the
  specs and acceptance, engineering owns the implementation.

### Not the designer's job (at founding stage)

- Backend: API design, database schema, authentication.
- Production engineering: routing, state management beyond the
  component level, tests, deploy pipeline.
- Business model: pricing strategy, go-to-market, growth loops.
- Legal: trademark clearance, privacy policy drafting.

Revisit this mandate at the first product-manager hire and at the
Series A.
```

The mandate is one page. It is in the repo. The founder reads it at hire time; the first engineer reads it at hire time; the second designer reads it at hire time. Everyone knows the lanes.

### When to renegotiate

The mandate is not static. Revisit it at three milestones:

- **First product-manager hire.** Some of the product-strategy work now moves to the PM; the mandate narrows toward craft.
- **First dedicated engineer for the frontend (sometimes titled Design Engineer).** The share-with-engineering boundary moves; the designer may step back from code and up into leadership ([mod-112](../mod-112-design-program-leadership/)).
- **Series A.** The second designer is hired. The Founding Designer's scope often shrinks into a Head-of-Design-shaped role; much of chapter 04's hybrid work migrates to the second designer.

At each milestone, rewrite the mandate. The old version lives in git history as a record of what the role used to be.

## The 2026-specific headline

Two patterns to internalise:

- **The AI-prototype velocity is real; the design mandate is finite.** Shipping fast matters; shipping fast while quietly losing the design mandate is losing. The audit and the mandate are the mechanisms that let the designer ship fast *without* losing the mandate.
- **The role market will move again.** Design Engineer is 2024–2026. By 2028 the title market will have moved; possibly back to Founding Designer with a code-literacy expectation, possibly further into Design Engineer, possibly into something unnamed. The durable skill is **craft + leverage + awareness of the role conversation**, not any one title.

A Founding Designer in 2026 who audits every prototype, writes the mandate, and carries the hybrid work with judgement is well-positioned for whichever direction the market moves next.

## What NOT to carry at this chapter's altitude

- **Full co-intelligence treatment** — read Mollick directly; the framing here is the design-work-specific application.
- **Full accessibility programme** — [mod-109](../mod-109-accessibility-and-inclusive-design/).
- **AI-UX pattern language in depth** — [mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/).
- **Hiring the second designer and the design-review ritual** — [mod-112](../mod-112-design-program-leadership/).

## Summary

- **Mollick's co-intelligence framing** — invite AI in, be the human in the loop, treat it like a context-needing collaborator, design workflows that will still work in two years. The operative principle is "the artefact is yours".
- **AI-prototype failure modes are specific** — generic layouts, broken interactions, off-voice copy, partial accessibility, missing states, mishandled trust surfaces. Each has an audit question.
- **The eight-point audit rubric** — distinctiveness, interaction, content, accessibility, state coverage, tokens, scope, ownership. Fifteen minutes before shipping; catches the common failures.
- **The role-drift pattern** — Design Engineer titles are supplanting Founding Designer at some AI startups. Three stances (resist / hybrid / concede); hybrid is modal; signs the hybrid is slipping include the audit being overridden, design decisions being made in PRs, and the second designer being hard to hire.
- **Write the design mandate** — one page in the repo naming what the designer owns, what is shared, what is explicitly not the designer's job. Renegotiate at PM, Design Engineer, and Series-A milestones.
- **The durable skill is craft + leverage + role awareness**, not any single title. The 2026 market will not be the 2028 market; the designer who holds all three survives either.

This closes the module. The next module, [mod-109 — Accessibility and Inclusive Design](../mod-109-accessibility-and-inclusive-design/), picks up the WCAG 2.2 AA floor that this module referenced but did not treat in depth.
