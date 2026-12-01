# Resources — mod-103: Zero-to-One Product Design

Curated reading and tooling for the seven chapters of this module. Everything linked here is either a primary / authoritative source or the vendor / specification documentation for a tool or framework the chapter names. Use the groupings to find the right reference for the chapter you are working through. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — Scope Compression and Gall's-Law Simple-System-First

Core references for the zero-to-one scope discipline:

- John Gall — *Systemantics* / *The Systems Bible* ([author overview](https://en.wikipedia.org/wiki/John_Gall_(author))). The source of Gall's Law. Short, aphoristic; worth reading the law in its original context.
- Eric Ries — [*The Lean Startup*](http://theleanstartup.com/). The canonical source of the MVP definition the chapter uses verbatim.
- Marty Cagan — [*Inspired: How to Create Tech Products Customers Love*](https://www.svpg.com/inspired-how-to-create-products-customers-love/) and the [SVPG articles archive](https://www.svpg.com/articles/). The product-bet frame (desirability / viability / feasibility / usability) extended for AI with ethics / safety.
- Marty Cagan — [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/). The organisational-shape companion to *Inspired*.
- Paul Graham — [How to Start a Startup](https://paulgraham.com/start.html) and [Do Things That Don't Scale](https://paulgraham.com/ds.html). The founder-stage framing of the core bet and the hand-crafted early-user cadence.
- Paul Graham — [Founder Mode](https://paulgraham.com/foundermode.html). The founder context-switch pattern the module operates inside.
- [Y Combinator Startup School](https://www.startupschool.org/). Supplementary. The pre-PMF search frame the chapter inherits from.
- Prior-module anchor: [mod-101 — The Founding Designer Position and the AI-Startup Operating Cadence](../mod-101-founding-designer-position-and-ai-startup-operating-cadence/) and [mod-102 — Founding-Stage Discovery and Small-N Research](../mod-102-discovery-and-small-n-research/).

## Chapter 02 — Nielsen's Ten Heuristics, Regrounded on AI SaaS

Nielsen Norman Group canonical heuristic references:

- Jakob Nielsen — [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/). The source text; re-read whole.
- Jakob Nielsen — [Severity Ratings for Usability Problems](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/). The four-level severity scale the exercises use.
- Jakob Nielsen — [How to Conduct a Heuristic Evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/). The canonical multi-evaluator method the chapter compresses.
- Jakob Nielsen — [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). The 100 ms / 1 s / 10 s thresholds referenced for heuristic 1 and for the loading state in chapter 05.
- [NN/g — AI & Machine Learning topic](https://www.nngroup.com/topic/ai-machine-learning/). Applied AI-UX research grounding the AI-era deltas.

Primary AI-UX references for the AI-era delta:

- [Google People + AI Guidebook (PAIR)](https://pair.withgoogle.com/guidebook) — especially the [Patterns library](https://pair.withgoogle.com/guidebook/patterns). The most useful single AI-UX reference. Deeper treatment in [`mod-104`](../mod-104-ai-specific-ux-patterns/).
- [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/) and the [18 Guidelines for Human-AI Interaction (Amershi et al., CHI 2019)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/). The Guideline numbering the chapter cites.
- [Apple Human Interface Guidelines — Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence). Apple-platform AI-UX baseline.
- [IBM Design for AI](https://www.ibm.com/design/ai/). The IBM AI design framework.
- [Vercel AI SDK UI patterns](https://sdk.vercel.ai/docs/ai-sdk-ui/overview). The currently-converging chat / streaming conventions.
- [Cursor documentation](https://docs.cursor.com/). Working reference for agent-UX conventions in a developer tool.

## Chapter 03 — Affordances, Signifiers, and Modern SaaS Patterns

Norman's foundational references:

- Don Norman — [*The Design of Everyday Things*](https://www.basicbooks.com/titles/don-norman/the-design-of-everyday-things/9780465050659/). The source of the affordance / signifier distinction. Read the 2013 "revised and expanded" edition.
- Don Norman — [Signifiers, Not Affordances](https://jnd.org/signifiers_not_affordances/). The follow-up essay that sharpens the distinction specifically for software interfaces.
- Dieter Rams — [Ten Principles for Good Design](https://www.vitsoe.com/us/about/good-design). The craft-bar reference cited in chapters 03 and 07.

Component / pattern references:

- [Material Design 3 — Components](https://m3.material.io/components). The vetted-components library.
- [Apple HIG — Components](https://developer.apple.com/design/human-interface-guidelines/components). The platform-components library for Apple platforms.
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) — especially the [Patterns index](https://www.w3.org/WAI/ARIA/apg/patterns/). The accessibility-grounded pattern reference; deeper in [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- [Radix UI primitives](https://www.radix-ui.com/primitives). The headless-component library the module's recommended shadcn stack is built on.
- [shadcn/ui](https://ui.shadcn.com/). The pragmatic-default component library referenced across chapter 03 and in [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).
- [Tailwind CSS](https://tailwindcss.com/docs). The utility-CSS layer most founding-stage teams combine with shadcn.
- [NN/g — Toggle-Switch Guidelines](https://www.nngroup.com/articles/toggle-switch-guidelines/). Toggle vs. checkbox vs. radio decision reference.
- [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/). The destructive-action confirmation reference.
- [Linear Method](https://linear.app/method). The reference implementation of the command-palette expert-affordance pattern.
- [Figma — Best Practices](https://help.figma.com/hc/en-us/sections/16537323731991-Best-practices). The Figma team's own best-practices archive.

## Chapter 04 — The Fidelity Ramp

Sketching and lo-fi references:

- Bill Buxton — [*Sketching User Experiences*](https://billbuxton.com/#SUEBook). The long-form case for sketching as a serious design artifact.
- Dan Roam — [*The Back of the Napkin*](https://www.danroam.com/the-back-of-the-napkin/). The structural case for sketching in professional work.
- [Figma — Wireframing with FigJam](https://help.figma.com/hc/en-us/articles/360040449633-Wireframe-with-FigJam). The vendor docs for the wireframing surface the module defaults to.
- [Figma Community wireframe kits](https://www.figma.com/community). Searchable library of free wireframe kits for quick starts.

Mockup and prototype references:

- [Figma Variables guide](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma). The token-layer feature that makes lo-fi cheap to produce.
- [Figma Dev Mode](https://help.figma.com/hc/en-us/sections/19725196028951-Dev-Mode). The engineering-handoff surface referenced for the hi-fi rung.
- [Figma — Prototype with advanced interactions](https://help.figma.com/hc/en-us/articles/360040328193-Prototype-with-advanced-interactions). The Figma prototyping docs.

AI-prototyping tools (deeper in [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/)):

- [Figma Make](https://www.figma.com/make/). Figma's AI-code prototyping surface.
- [Vercel v0](https://v0.dev/). React / Tailwind code-generation prototyping.
- [Lovable](https://lovable.dev/). AI full-stack prototyping.
- [Framer AI](https://www.framer.com/ai). Framer's AI-generation surface.
- [Anthropic Artifacts](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them). In-chat interactive artifact rendering.
- [Cursor](https://cursor.com/). Design-engineer hybrid environment.
- Ethan Mollick — [*Co-Intelligence*](https://www.hachettebookgroup.com/titles/ethan-mollick/co-intelligence/9780316580052/) and [One Useful Thing](https://www.oneusefulthing.org/). Framing on human + AI co-work relevant to prototype-with-AI practice.

Testing-on-prototype references:

- [Maze — Prototype testing](https://help.maze.co/hc/en-us/categories/360003138232-Prototype-tests). Unmoderated prototype-testing docs.
- [Lookback](https://support.lookback.com/). Moderated remote-session testing.
- Prior-module anchor: [mod-102 chapter 03 — Five-User Usability Tests](../mod-102-discovery-and-small-n-research/03-five-user-usability-tests.md).

## Chapter 05 — Information Architecture, Flow Diagrams, and Full State Coverage

IA references:

- Peter Morville & Louis Rosenfeld — [*Information Architecture: For the Web and Beyond*](https://www.oreilly.com/library/view/information-architecture-4th/9781491913529/). The canonical IA reference ("polar bear book").
- Jesse James Garrett — [*The Elements of User Experience*](https://www.jjg.net/elements/). Short, foundational; useful for the vocabulary / IA layer.
- [NN/g — Information Architecture topic](https://www.nngroup.com/topic/information-architecture-ia/). Applied IA research archive.

Platform HIGs and component libraries:

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — [Foundations](https://developer.apple.com/design/human-interface-guidelines/foundations), [Navigation bars](https://developer.apple.com/design/human-interface-guidelines/navigation-bars), [Loading](https://developer.apple.com/design/human-interface-guidelines/loading), [Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators), [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts), [Machine Intelligence](https://developer.apple.com/design/human-interface-guidelines/machine-intelligence), [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility), [Motion](https://developer.apple.com/design/human-interface-guidelines/motion).
- [Material Design 3](https://m3.material.io/) — [Foundations](https://m3.material.io/foundations), [Components](https://m3.material.io/components) (buttons, cards, dialogs, navigation, progress indicators, snackbars, text fields), [Styles](https://m3.material.io/styles) (colour, elevation, motion, typography), [Interaction states](https://m3.material.io/foundations/interaction/states/overview).

Flow-diagram tooling:

- [FigJam](https://help.figma.com/hc/en-us/categories/5721554872215-FigJam). In-Figma whiteboarding.
- [Miro](https://miro.com/). Multi-purpose whiteboarding at founding scale.
- [Whimsical](https://whimsical.com/). Purpose-built flowcharts.
- [Mermaid](https://mermaid.js.org/). Markdown-embedded flowcharts for Linear / Notion / GitHub.

State-coverage and AI-error reference:

- [Google PAIR patterns — Feedback + Control, Errors + Graceful Failure, Onboarding](https://pair.withgoogle.com/guidebook/patterns). The AI-specific state-design reference.
- [NN/g — Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). The loading-latency thresholds.
- [Material Design 3 — Motion](https://m3.material.io/styles/motion/overview) and [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion). State-transition motion guidance.

## Chapter 06 — Async Design Critique Without Peer Designers

Design-critique references:

- Julie Zhuo — [personal site / writing archive](https://www.juliezhuo.com/) and her [First Round Review archive](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/). Mechanics of design feedback and manager-of-design practices scaled down to founding stage.
- [*Discussing Design* — Adam Connor & Aaron Irizarry](https://www.oreilly.com/library/view/discussing-design/9781491902400/). The canonical book on critique as a practice.
- Marty Cagan — [*Empowered*](https://www.svpg.com/empowered-ordinary-people-extraordinary-products/). The "designer owns the decision; team is input" frame.
- [Linear Method](https://linear.app/method). The ritual-as-cadence framing the weekly critique inherits from.
- Shishir Mehrotra — [The Rituals Every Leader Needs to Adopt for Hypergrowth](https://review.firstround.com/the-rituals-every-leader-needs-to-adopt-for-hypergrowth-from-coda-ceo-shishir-mehrotra/). Ritual vocabulary referenced for the weekly-review shape.

Evidence-grounding (routes to prior modules):

- [mod-102 — Founding-Stage Discovery and Small-N Research](../mod-102-discovery-and-small-n-research/). The source of the discovery evidence used for critique grounding.
- [mod-102 chapter 06 — From Evidence to Decision](../mod-102-discovery-and-small-n-research/06-evidence-to-decision-handoff.md). The design-brief / kill-note artifacts that feed into critique.

## Chapter 07 — Ship vs. Polish at Founding Stage

The two-force references:

- Reid Hoffman — [The Iterative Approach to Product Design](https://www.linkedin.com/pulse/20140317114042-1213-the-iterative-approach-to-product-design/). The "embarrassed by the first version" essay in its original context.
- Paul Graham — [Do Things That Don't Scale](https://paulgraham.com/ds.html). The early-adopter-tolerance frame.
- Dieter Rams — [Ten Principles for Good Design](https://www.vitsoe.com/us/about/good-design). The craft-bar frame.
- Julie Zhuo — [First Round profile](https://review.firstround.com/julie-zhuo-on-the-making-of-a-great-manager/). The craft-bar-as-team-artifact frame.
- Brian Chesky — summarised in [Founder Mode (Paul Graham)](https://paulgraham.com/foundermode.html) and [First Round Review coverage](https://review.firstround.com/). The craft-and-brand-as-one-surface frame.

First-impression and trust-bar research:

- NN/g — [First Impressions: Why Users Can't Stop Judging](https://www.nngroup.com/articles/first-impressions-human-automaticity/). The first-60-seconds research the four-question framework uses.
- NN/g — [Help Users Recover from Errors](https://www.nngroup.com/articles/error-recovery/). The error-state craft-bar reference.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — especially [Success Criterion 2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum) and [SC 2.4.13 Focus Appearance](https://www.w3.org/TR/WCAG22/#focus-appearance). The accessibility craft-bar invariants.

Accessibility and legal craft-bar (defers deeper to [`mod-109`](../mod-109-accessibility-and-inclusive-design/)):

- [US DOJ ADA web-accessibility rule](https://www.ada.gov/resources/web-guidance/). The US legal baseline.
- [European Accessibility Act (Directive 2019/882)](https://eur-lex.europa.eu/eli/dir/2019/882/oj). The EU legal baseline, effective 2025-06-28.

Monetisation-adjacent craft-bar (defers deeper to [`mod-110`](../mod-110-pricing-onboarding-and-activation-design/)):

- [Stripe Checkout / Elements](https://docs.stripe.com/elements). The vetted-checkout UX the module recommends to avoid self-rolling payment flows.

## Supplementary — background reading beyond this module

Not required for chapters 01–07 but the natural next readings:

- Jeff Patton — [*User Story Mapping*](https://www.jpattonassociates.com/user-story-mapping/). Complementary to Ries's MVP; shaped the "walking skeleton" reading of what to ship first.
- Erika Hall — [*Just Enough Research*](https://abookapart.com/products/just-enough-research). Compressed, practical research-method reference aligned with founding-stage constraints.
- Robert Hoekman Jr. — [*Designing the Obvious*](https://www.robertjr.com/) <!-- needs-research: URL / publisher verification for the current edition -->. Short practical zero-to-one design book.
- Ryan Singer — [*Shape Up*](https://basecamp.com/shapeup). The Basecamp-methodology counter-reference to the weekly-release cadence; worth reading to understand the trade-off even if you ship weekly.
- [Stripe Press — *Working in Public* (Nadia Eghbal)](https://press.stripe.com/working-in-public). The writing-forward operations lens design critique inherits from.
- [EU AI Act Article 50](https://artificialintelligenceact.eu/article/50/). Transparency obligations that start to touch design surfaces as the product matures; picked up in [`mod-104`](../mod-104-ai-specific-ux-patterns/) and [`mod-109`](../mod-109-accessibility-and-inclusive-design/).

See the track-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) for the full authoritative-references catalog this curriculum is grounded in.
