# Public Design Systems — Compare-Points to Argue With

## Why this chapter

Chapters 01–05 authored a founding-stage design system: a brief, a Figma library, a token file, a pipeline, a code stack. All of that was written at the altitude of one Founding Designer; the only comparisons made were against the Radix / shadcn / Tailwind ecosystem the stack is built on.

This chapter widens the frame: **the seven mature public design systems that are worth studying as a Founding Designer, and what to borrow from each.** Every one of these systems was built by a team of 10–100 people over 3–10 years; they are not blueprints for a founding-stage system. They are **compare-points you argue with** — reference shapes for component inventories, documentation style, token structure, and accessibility discipline. Borrow the component shape, not the scale. Borrow the documentation style, not the headcount.

The seven, grouped by what they are especially useful for:

- **Shopify Polaris** — documentation style, voice-and-tone, component-usage guidance.
- **Atlassian Design System** — token structure, theming, and migration-note discipline.
- **GitLab Pajamas** — single-person-authorable scope, open-sourced-from-day-one discipline, clear deprecation notes.
- **Salesforce Lightning Design System (SLDS)** — enterprise-scale component catalogue; the inventory shape is what to study.
- **GOV.UK Design System** — accessibility as a first-class requirement; plain-language documentation; progressive-enhancement default.
- **Material Design 3 (M3)** — token system, theming primitives, dynamic colour, motion.
- **Apple Human Interface Guidelines (HIG)** — platform-native interaction primitives; the "what a button is" baseline reference.

The chapter looks at each in turn, calls out the one or two things worth taking at founding stage, and names the things that belong to a later role.

## Shopify Polaris — documentation style

[Shopify Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm current Polaris URL --> is Shopify's design system for the Shopify admin. It is one of the oldest continually-maintained SaaS design systems and the one most often held up as the reference for **how a component page should read**.

### What to borrow

- **The component page structure.** Each Polaris component has a canonical structure: a one-sentence summary of what the component is for; a visual example; the `anatomy` of its parts; `when to use` and `when not to use` lists; accessibility notes; content guidelines (what to write *inside* the component); interactive examples with props. The consistency across hundreds of components is the Polaris signal. At founding stage, a single page in `DESIGN_SYSTEM.md` or a one-line component description does the job — but **the shape of thinking** ("when to use / when not to use / what to write inside") is worth adopting even for internal documentation.
- **Content guidelines.** Polaris documents not just the component but the copy that goes inside it — error messages are specific and actionable, button labels are verbs, confirmation dialogs ask a specific question. [Polaris's content guidelines](https://polaris.shopify.com/content/) <!-- needs-research: confirm current Polaris content guidelines URL --> are one of the most useful public resources for product-writing craft.
- **The explicit "when not to use" sections.** A Button component's page explicitly says: "do not use for navigation; use a Link". A Toast's page says: "do not use for critical errors that need acknowledgement; use a Dialog." The negative examples are as important as the positive.

### What NOT to copy

- **The scale.** Polaris is maintained by a dedicated Shopify design-systems team. The number of components (dozens), the depth of documentation per component (pages of guidance), the maintenance of versioned releases — all require headcount a founding-stage team does not have.
- **The React / web-components bifurcation.** Polaris ships both React and web-component versions; that is a Shopify-scale concern.

### The founding-stage take-away

Adopt the **shape of thinking** per component ("what is it for / when to use / when not to use / what copy goes inside"). Keep it to one or two sentences in `DESIGN_SYSTEM.md` or the Figma component description. Do not attempt the full Polaris documentation depth; attempt the **one-sentence version** of each section.

## Atlassian Design System — token structure and theming

[Atlassian Design System](https://atlassian.design/) is Jira / Confluence / Trello's shared system. Its two most studyable surfaces are:

- **[The token system](https://atlassian.design/tokens/design-tokens)** <!-- needs-research: confirm current Atlassian tokens URL -->. Atlassian was an early public adopter of role-based semantic tokens with explicit light / dark variants, and their public documentation describes the system in detail. The token names follow a `color.{type}.{context}` convention (`color.text.subtle`, `color.background.accent.blue.subtler`) that is sometimes verbose and sometimes revealing — reading it is a useful exercise even if you ultimately prefer a shorter naming scheme like Tailwind's or shadcn's.
- **Migration documentation.** Atlassian has publicly documented the migration from an older legacy token structure to the current semantic layer. The [design-tokens migration guide](https://atlassian.design/tokens/design-tokens) — in particular the "how we migrated" narrative — is a rare public artefact describing the real cost of restructuring a mature token system.

### What to borrow

- **Role-based token naming.** Atlassian's tokens are explicitly role-named (`color.text.danger`, `color.background.success`, `color.border.focused`). A founding-stage system does not need the depth, but the pattern is worth copying.
- **Explicit light-and-dark pairings.** Atlassian documents each token's value in both themes, side-by-side. Chapter 04's build pipeline produces exactly this; use Atlassian's docs as a sanity check on your own naming.
- **Migration-note discipline.** When Atlassian renames a token, the docs call out the old name, the new name, and the migration path. Chapter 01's three-tier change classification is Atlassian's practice in miniature.

### What NOT to copy

- **The token-name length.** `color.background.accent.blue.subtler` is readable but typing it 50 times a day erodes quickly. Shorter names (`bg-accent-subtle`) convey the same role in half the characters. Atlassian's verbosity reflects a very large product surface; at founding stage, lean short.
- **The deprecation infrastructure.** Atlassian has formal deprecation windows, codemods, and a linter. That is Series B+ machinery; chapter 01's "do the migration in-session" discipline is the founding-stage version.

### The founding-stage take-away

Study the token names. Consider stealing the **role-first** convention and the **light-dark pairing** documentation. Resist stealing the verbose naming or the deprecation apparatus.

## GitLab Pajamas — the small-team shape

[GitLab Pajamas](https://design.gitlab.com/) <!-- needs-research: confirm current Pajamas URL --> is unusually useful as a founding-stage reference because it is **open-source and radically transparent** about how it is built and maintained. Decisions are made on public issues; the roadmap is visible; the scope is argued in public. It is also, historically, built by a smaller team than Polaris or Atlassian.

### What to borrow

- **The transparent decision-making.** Pajamas's component decisions are visible in GitLab issues. A founding-stage Founding Designer can read how a specific component was debated, what alternatives were considered, and what the final argument was. For specific components — the Dropdown, the Dialog, the Toast — this is one of the few public sources of "why is it this shape?" material.
- **The documentation-as-code pattern.** Pajamas's documentation lives in the same repo as the component code. Changes to a component require changes to the docs in the same MR (merge request). This is a convention worth adopting at founding stage: `DESIGN_SYSTEM.md` sits next to `components/`, and changes to the component update the markdown in the same commit.
- **The deprecation narrative.** Pajamas's deprecations are documented in-line in the docs with a visible "deprecated" badge and a link to the replacement. Even at founding stage, a visible in-page "deprecated" marker (where you have one — rare, see chapter 01) is better than a silently-renamed component.
- **Open-sourced from day one.** Pajamas is public because GitLab is public. A founding-stage system is not usually public, but the discipline of "write it as if someone external will read it" is worth adopting from the start. A design system you can imagine open-sourcing is a design system you can hand off to the first design-system hire.

### What NOT to copy

- **The depth of CONTRIBUTING docs, governance, and external-contributor processes.** These exist because Pajamas accepts external contributions; a founding-stage system has none.
- **The Figma library organisation.** Pajamas is a multi-file library; a founding-stage system is one file.

### The founding-stage take-away

Pajamas is the right **shape** reference for a founding-stage system — closer in scale to what one or two people can own, with public-facing documentation discipline that is a pleasant forcing function. Read a few Pajamas component pages to calibrate what one person can produce.

## Salesforce Lightning Design System — the inventory shape

[Lightning Design System (SLDS)](https://www.lightningdesignsystem.com/) <!-- needs-research: confirm current SLDS URL --> is Salesforce's design system for the Salesforce Platform UI. It is the largest of the seven in sheer component-catalogue count — hundreds of components, dozens of patterns.

### What to borrow

- **The inventory shape.** SLDS's component catalogue is a comprehensive map of "every thing a business application contains" — alerts, avatars, badges, breadcrumbs, cards, checkboxes, checkbox-groups, chips, combobox, data-tables, date-pickers, dropdowns, etc. Reading the list is a useful exercise: it names components you did not yet know you needed, and components you probably never will. Use SLDS as a **sanity check on your own inventory** ("does this product have a Breadcrumbs component? Should it?"). The answer will usually be "no, not yet" — which is the correct founding-stage answer.
- **The pattern-level documentation.** SLDS documents *patterns* (common page shapes — list view, record detail, form, dashboard) in addition to components. Patterns are the layer most founding-stage systems skip entirely, and that is usually correct — but the SLDS pattern pages are worth glancing at when you are designing the equivalent surface for the first time, to notice the components you forgot you needed.
- **Accessibility tokens.** SLDS has been explicit about accessibility tokens (focus rings, high-contrast variants) for longer than most; the shape is worth cross-referencing.

### What NOT to copy

- **The visual style.** SLDS is a Salesforce visual language — dense, formal, enterprise. It is specific to the product and almost certainly not what a founding-stage AI startup is shipping.
- **The size.** The breadth of the SLDS catalogue is not a target; it is the shape of a system serving an enterprise CRM. A founding-stage inventory of 25 components can feel small next to SLDS's hundreds, and that is correct.

### The founding-stage take-away

Use SLDS as an inventory check-list, not a target. If your product has a surface SLDS has a component for and you have hand-built it ad hoc, consider promoting it to a component in your own inventory. If SLDS has a component you don't have and don't need, note it and move on.

## GOV.UK Design System — accessibility and plain language

[GOV.UK Design System](https://design-system.service.gov.uk/) <!-- needs-research: confirm current GOV.UK Design System URL --> is the design system for UK government digital services. It is unique in this list because it is built under a legal accessibility mandate (UK equality-of-service law and WCAG AA compliance) and serves a user population that includes every adult in the UK regardless of ability, language, or device.

### What to borrow

- **Accessibility as a first-class requirement, not a floor.** Every component is documented with its accessibility behaviour — keyboard interaction, screen-reader output, high-contrast rendering. The [GOV.UK component pages](https://design-system.service.gov.uk/components/) <!-- needs-research: confirm current GOV.UK components URL --> are the modal example of how to document accessibility alongside the visual and behavioural spec. Chapter 09 of this track picks up accessibility in depth; GOV.UK is the public artefact to compare against.
- **Plain-language content.** GOV.UK's components document the copy guidance explicitly — error messages in plain English, forms that avoid jargon, button labels that describe the action. The [GOV.UK content style guide](https://www.gov.uk/guidance/style-guide) and [design system content pages](https://design-system.service.gov.uk/get-started/) are useful references for in-product writing.
- **Progressive enhancement.** GOV.UK components work without JavaScript (where possible) and progressively enhance. For an AI product that largely assumes JS, this is less relevant — but the discipline of "what is the server-rendered baseline?" is worth asking even once.
- **Research-backed decisions.** GOV.UK publishes the research behind many component decisions. When you are deciding how to shape your Alert or your form-field error state, a 15-minute read of the GOV.UK equivalent will typically teach you something.

### What NOT to copy

- **The visual style.** GOV.UK is deliberately plain. If your brand identity (mod-106) is anything other than "a government utility", the GOV.UK look is wrong for you.
- **The scope of the content style guide.** GOV.UK's content guide is enormous because it applies to every digital service in government. A founding-stage product needs a one-page voice-and-tone document (mod-106 chapter 03), not GOV.UK's hundred-plus pages.

### The founding-stage take-away

Treat GOV.UK as the **accessibility and content-plainness reference**. Study the Alert, Input, Checkbox, Radio, and Button pages at minimum; use them as the quality bar for your own component documentation of those same components.

## Material Design 3 (M3) — tokens, theming, motion

[Material Design 3](https://m3.material.io/) is Google's current design-system specification. It is the most comprehensive public design-system documentation on the web — covering tokens, components, motion, accessibility, theming, dynamic colour, platform-specific guidance.

### What to borrow

- **The tokens system.** M3's [design-tokens overview](https://m3.material.io/foundations/design-tokens/overview) introduced many of the ideas now codified in the W3C DTCG format — role-based naming, light / dark variants as a first-class concept, a clear primitive-to-semantic separation. The "reference → system → component" three-layer is the full form of what chapter 03 called the two-layer (primitive + semantic); M3's third layer is the component-local token layer, which is usually overkill at founding stage.
- **The motion system.** [M3's motion documentation](https://m3.material.io/styles/motion/overview) is the modal reference for duration tokens, easing-curve tokens, and the "standard" vs "emphasised" split that mod-106 chapter 05 borrowed. If your product's motion signature is not yet opinionated, M3's defaults are a reasonable starting point.
- **Dynamic colour.** M3's dynamic-colour / Material You system takes a seed colour and produces an entire accessible palette automatically. At founding stage you probably author your palette by hand (mod-106 chapter 04), but the M3 dynamic-colour framework is the public state of the art for "palette from one seed" and worth studying.
- **Component anatomy diagrams.** Every M3 component page has an anatomy diagram naming every part. The naming becomes the vocabulary you argue with; `Container`, `Label`, `Leading icon`, `Trailing icon` are M3 vocabulary that has become near-universal.

### What NOT to copy

- **The Material visual language.** M3 is a specific aesthetic — the shape, shadow, elevation system is Material-coded. Dropping it into a non-Material product reads as "an Android app on the web". Borrow the token structure, borrow the motion curves, do not borrow the visual.
- **The component-local token layer.** M3's third layer (component-local tokens like `md.sys.color.primary` → `md.comp.button.filled.container.color`) is thorough and almost always overkill for a founding-stage system. The two-layer system from chapter 03 is enough.
- **The sheer surface area.** M3's component catalogue has roughly 50 components. Most founding-stage products need 25 or fewer. Use M3 as a reference, not a target.

### The founding-stage take-away

M3 is the **tokens-and-motion reference** — the most thorough public documentation of how role-based tokens, dark mode, motion curves, and typography scales fit together. Read the tokens section and the motion section; skip the components section unless you are looking for a specific anatomy diagram.

## Apple Human Interface Guidelines — platform behaviour baseline

[Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) is Apple's design-and-interaction guide for iOS, macOS, iPadOS, watchOS, visionOS, and tvOS. Unlike the others in this list, HIG is **not a token system or component library** — it is a behaviour and interaction specification. It describes what a button *is* on each Apple platform; what gestures a scroll view supports; how modal presentation works on an iPad vs an iPhone; how colour and type adapt to Dynamic Type, Reduce Motion, Increase Contrast, and the system dark-mode setting.

### What to borrow

- **The "what is a <component>?" baseline.** HIG's descriptions of what a Button is, what a Menu is, what a Tab Bar is, are the reference. When you are designing a component and uncertain whether an interaction is standard, the HIG page is the fastest answer. ("Does pressing-and-holding a button do anything?" — HIG will tell you what users expect on that platform.)
- **Platform-adaptive thinking.** HIG forces the designer to think about Reduce Motion, Increase Contrast, Dynamic Type, Bold Text, and Differentiate Without Color as first-class settings. The web has analogues (`prefers-reduced-motion`, `prefers-contrast`, user font-size scaling) and most founding-stage systems under-serve them. HIG is the public reference for what respecting the user's system preferences actually looks like.
- **SF Symbols.** Apple's [SF Symbols](https://developer.apple.com/sf-symbols/) <!-- needs-research: confirm current SF Symbols URL --> is a free icon library designed to match Apple's typography. For Apple-platform-first products, SF Symbols is the right default icon set. (For web products, [Lucide](https://lucide.dev/) <!-- needs-research: confirm current Lucide URL --> or [Phosphor](https://phosphoricons.com/) <!-- needs-research: confirm current Phosphor URL --> are equivalent defaults.)

### What NOT to copy

- **The visual style.** HIG is Apple's platform language; the visual system is not meant to be lifted into a non-Apple product.
- **The exhaustive platform coverage.** HIG covers six platforms; a founding-stage product has at most one or two. Read only the platform you are on.

### The founding-stage take-away

HIG is the **interaction-correctness reference** for Apple-platform products. Even if the product is web-first, the HIG pages for common components (Button, Menu, Alert, Toast) describe the user expectation most users have been trained on, because most users carry an iPhone.

## Cross-cutting patterns — what all seven do that you should do

Reading all seven systems, a handful of practices recur across every one of them. Worth adopting even at founding stage, even in the minimum form:

- **Every component has an anatomy diagram.** Polaris, M3, SLDS, Pajamas, Atlassian, GOV.UK all do this; it is the fastest way for a reader to internalise the parts of a component. At founding stage, a Figma frame of the Button with labelled parts in the library file is enough.
- **Every component has a "when to use / when not to use" pair.** Negative examples are as useful as positive ones.
- **Accessibility is documented per component, not as a separate chapter.** GOV.UK is the gold standard, but all seven do this to some degree. The founding-stage version is one line in the Figma component description or `DESIGN_SYSTEM.md`.
- **Tokens are role-based, with light and dark side-by-side.** Every one of the seven shows both themes. Chapter 04's build pipeline produces this; cross-check that your output matches.
- **Documentation and code live in the same place.** Pajamas and Polaris lead here; the pattern of docs-next-to-code is worth adopting at founding stage as `DESIGN_SYSTEM.md` next to `components/`.

## What NOT to carry at this chapter's altitude

- **The Series B + brand-strategy layer** of these systems (Polaris Marketing, Material Marketing, the Atlassian brand site). These are separate from the design system and belong to a later marketing / brand role.
- **The multi-product governance** (how Shopify maintains Polaris across the admin + Hydrogen + Hydrogen UI, how Atlassian maintains Atlassian across Jira / Confluence / Trello). Not applicable at one-product scale.
- **Full accessibility audits per component** — chapter 09 of this track treats accessibility properly.
- **Scope-defence, handoff, and what belongs to the next role** — chapter 07.

## Summary

- **Seven public systems worth studying as a Founding Designer** — Polaris, Atlassian, Pajamas, Lightning, GOV.UK, Material 3, Apple HIG.
- **Polaris** for documentation style and content guidelines (one-line versions at founding stage).
- **Atlassian** for role-based token naming and migration-note discipline.
- **Pajamas** for small-team shape, open-decision-making, and docs-next-to-code.
- **SLDS** for inventory sanity-checking; use as a check-list, not a target.
- **GOV.UK** for accessibility and plain-language content; the public bar is high.
- **Material 3** for the tokens system, motion curves, and dynamic colour; borrow structure, not visual.
- **Apple HIG** for interaction-correctness baseline across platforms; use as the "what is a component?" reference.
- **Cross-cutting**: all seven have anatomy diagrams, when-to-use / when-not-to-use pairs, per-component accessibility, role-based tokens with light-and-dark pairings, docs-next-to-code. Adopt the smallest form of each at founding stage.

Chapter 07 picks up the fence: **what this module deliberately defers, how to defend the scope in a founder conversation, and how the system is handed off cleanly to the first design-system hire at Series A or later.**
