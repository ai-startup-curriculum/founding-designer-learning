# The Design Ops Minimum Viable Workflow — File Structure, Library Versioning, Review Cadence

## Why this chapter

Design operations, in the Series-C telling of the role, is a full-time function with its own hiring plan, its own budget line, and its own tooling-and-vendor-management rhythm. There is a DesignOps lead, there is a tool-admin rotation, there is an onboarding cohort, there are quarterly OKRs against adoption metrics that get reported up to the VP of Design. The [DesignOps Handbook](https://www.designopshandbook.com/) <!-- needs-research: confirm DesignOps Handbook URL -->, the [DesignOps Assembly community](https://www.designopsassembly.com/) <!-- needs-research: confirm DesignOps Assembly URL -->, and the long-form [Nielsen Norman Group writing on design-ops](https://www.nngroup.com/articles/design-operations-101/) <!-- needs-research: confirm NN/g design-ops URL --> all describe the mature shape of the role. That shape is legitimate, useful, and almost entirely irrelevant to a one-to-three-person design team.

What is not irrelevant is the minimum-viable version. Every founding design team needs a file structure the next hire can find things in, a library-versioning rule so the design system does not rot, an acceptance checklist so handoffs are repeatable, and a tool inventory the next hire can be provisioned into on day one. The alternative — which is the default — is that the team re-discovers the shape of "where does this live, what state is it in, what counts as done" every three months when a new project starts or a new designer joins. That re-discovery is a quiet tax paid in Slack threads and "quick sync" calls that add up to several days a quarter and never show up on the roadmap.

This chapter is the sibling-work to [chapter 03's review ritual](03-design-review-and-critique.md). Chapter 03 defines how design feedback happens; this chapter defines the substrate the feedback operates on — where the files live, what counts as the current component, what states a piece of work moves through before it ships. Together they are the minimum operating system of a founding-stage design team. Everything else in Series-C design-ops is premature here.

- **The file structure convention** — a Figma / Linear / Notion tree the next hire can navigate without a guided tour.
- **Library versioning** — the smallest release discipline that prevents the design system from drifting silently.
- **Naming** — components, variants, tokens, files, pages, frames; the names the team reads aloud in Slack.
- **The acceptance checklist and the review cadence** — a templated card every piece of work moves through, plus the four recurring meetings that keep the system coherent.
- **The tools inventory and the anti-pattern bank** — the smallest provisioning sheet, and the Series-C problems to resist building now.

## The file structure convention

The leading indicator that a design team has outgrown ad-hoc organization is **file-tree chaos** — four files named `Onboarding v2`, `Onboarding v2 FINAL`, `Onboarding v2 FINAL — Josh edits`, and `Onboarding — launch`, none of them dated, none of them labelled as current. Nobody can tell which is shipping. The engineering team is reading from whichever file a founder last linked in Slack. The next designer joins and spends day one reverse-engineering the file list instead of the product.

The fix is cheap and it is permanent-if-you-let-it-be: one convention, enforced on day one, applied across the Figma team, the Linear / Notion project space, and the Google Drive if there is one.

### The tree

A founding-stage design file tree looks like this, with leading-slash numeric prefixes to force the sort order in the Figma sidebar and in Linear / Notion project lists.

```
/00 — Brand (tokens, logos, type)
/01 — Design System (components, templates, docs)
/02 — Product (one file per surface — Billing, Onboarding, Agent, Console)
/03 — Marketing (one file per campaign + /marketing-site)
/04 — Explorations (dated by quarter)
/99 — Archive (older than two quarters, moved after review)
```

Six top-level buckets. That is the whole structure. Not twelve, not four.

- **`/00 — Brand`.** The brand tokens, the wordmark and logo files, the typographic system, the OG image template. Pulls forward from [mod-106](../mod-106-founding-stage-brand-identity/) and [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/). This is the file that gets duplicated into a slide deck when someone needs the logo at 2x.
- **`/01 — Design System`.** The Figma library itself — components, variant sets, templates, the public-facing design-system documentation (even if that is still a handful of Figma pages rather than a Zeroheight site). This is what every product file consumes from. See [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) for the token and component-level conventions this folder embodies.
- **`/02 — Product`.** One file per product surface, not one file per feature. A `Billing` file, an `Onboarding` file, an `Agent` file, a `Console` file. Features are pages inside the file; versions are branches inside the file. The surface-per-file rule is the single highest-leverage organizational decision in Figma at founding stage — it lets the engineer who works on the billing surface open exactly one bookmark and find everything shipping, in-flight, and archived for that area.
- **`/03 — Marketing`.** The marketing site file, plus one file per marketing campaign (launch, product expansion, event). See [mod-111](../mod-111-marketing-site-and-content-design/) for the shape of the marketing-site file itself.
- **`/04 — Explorations`.** The quarantine zone. Any design work that is not yet committed to a product surface or a campaign lives here — the "what if the agent surface had a sidebar" exploration, the "pricing-page comp from the brand jam", the "onboarding redesign we might do". Named with a quarter prefix so the drift is visible: `2026-Q4 — Agent sidebar exploration — paused`.
- **`/99 — Archive`.** Older-than-two-quarters files, moved here after a quick review. Not deleted. Figma files are free; the archive bin is where you move things you no longer want in the top of the sidebar but also do not want to lose if a later question asks "what did we try before".

### Why the leading slash and the numeric prefix

Figma, Linear, and Notion all sort folder / project names alphabetically by default. The `/NN — Name` convention forces a predictable order (`00`, `01`, `02`…), which means every designer and every engineer sees the same sidebar every time they open the tool. The leading slash is a visual affordance — it signals "this is a top-level bucket, not a project file" — and the ` — ` (em-dash with spaces) separates the number from the name legibly. Small typographic choices; they add up to a sidebar that a new hire can read on day one.

### The exploration naming rule

Exploration files are the hardest to keep clean because they are the files nobody owns. The rule: **`YYYY-QX — {project} — {status}`**. For example:

- `2026-Q4 — Agent sidebar exploration — active`
- `2026-Q3 — Pricing comp jam — shipped`
- `2026-Q2 — Onboarding redesign — paused`
- `2026-Q1 — Agent voice UX — abandoned`

Four status values — `active`, `shipped`, `paused`, `abandoned` — because richer vocabulary than that gets ignored. Quarterly dating means the oldest-active explorations are visibly aging; `paused` and `abandoned` files roll into `/99 — Archive` at the quarterly design-system retro (see the review cadence section below).

### Why an archive bin exists

The temptation, when a file goes stale, is to delete it. The problem with deleting it is that six months later someone asks "what did we try for onboarding before we settled on the current shape" and the answer is lost. The archive bin is the "I don't want to see this but I don't want to lose it" slot. Figma's storage cost is effectively zero at founding-stage team sizes; the organizational cost of the archive-bin convention is one keystroke per moved file; the saved-context value is one day per hypothetical "what did we try before" conversation. It pays back immediately.

### Replication in Linear / Notion / Drive

The same numeric-prefix convention mirrors into the project-management tool. If the team uses Linear, the project list has `00 — Brand`, `01 — Design System`, `02 — Product`, and so on; design tickets slot into the matching project. If the team uses Notion for design documentation, the same tree exists in the sidebar. If there is a Google Drive for assets, the same tree. The point is not that any one tool has the tree; the point is that the tree is the **same shape across tools**, so the mental model transfers.

## Library versioning

The design system is a Figma library (or equivalent — the same discipline applies in Sketch libraries, Framer design systems, or code-first token pipelines from [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/)). Libraries, left ungoverned, drift. Someone edits a button component in the exploration file instead of the system file; someone else duplicates the button into their product file and iterates on the duplicate; six months later there are four versions of "Primary Button" in the product and no one knows which is canonical.

The fix is versioning. Not the baroque semver-and-RFC version that large design systems use; the smallest discipline that prevents drift.

### Weekly release cadence

The design system ships on a **weekly cadence**, every Monday (or any day; the point is that it is the same day every week). Changes land in a named branch during the week — `2026-11-30` is the branch for the week shipping on November 30 — and the branch merges to main on Monday morning. Users of the library (the product designers, the marketing designers) consume the main branch; they get one release a week, predictably timed.

A weekly cadence is the right rhythm at founding stage because it is fast enough that in-flight work is not blocked for weeks waiting for a component to ship, but slow enough that the product team is not getting daily component-updated notifications from Figma while they are trying to work.

### Change categories

Every library change falls into one of three categories, and the category determines the ship rhythm.

- **Additive.** A new component, a new variant on an existing component, a new token that does not displace an existing one. **Ships weekly** in the Monday release. No heads-up required; the only risk is that nobody notices the new component exists, which is a communication problem (see the quarterly retro) rather than a shipping problem.
- **Breaking.** A component that changes its API (props renamed, variants removed, tokens replaced). **Ships the following Monday after a one-week heads-up** in the `#design-system` Slack channel. The heads-up is a short message — "On 2026-12-07 the Button component drops the `size=xs` variant; use `size=sm compact` instead" — and it lets every product designer check their files for the affected pattern before the breaking change lands.
- **Deprecation.** A component scheduled for removal. **Gets a strikethrough treatment in the component name and a "replaced-by: X" note in the component description, for two full releases (two weeks)** before the component is actually removed. Two releases is the shortest wind-down window that gives product designers one cycle to notice and one cycle to migrate.

Three categories, three rhythms. Enough structure that nobody is surprised; not so much that every component touch becomes a ticket.

### The single named library-owner

Even on a two-person design team, **one person is the named library-owner**. That person approves every change to `/01 — Design System`, runs the Monday release, writes the `#design-system` heads-ups, and runs the quarterly design-system retro. On a one-person team, that person is you; the title of "library-owner" is formalized anyway, because the moment a second designer joins, the handoff needs to name who holds the keys.

The library-owner is not a gatekeeper. They are an archivist. Their job is to say "yes, this change can land; it is additive / breaking / deprecating" and to make sure the heads-up is written. They are not deciding the shape of the component; the shape is a critique conversation per [chapter 03](03-design-review-and-critique.md).

### How this compares to larger teams

[Shopify Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm Polaris URL -->, [Atlassian Design System](https://atlassian.design/) <!-- needs-research: confirm Atlassian Design System URL -->, and [Material 3](https://m3.material.io/) <!-- needs-research: confirm Material 3 URL --> all run much more elaborate versioning programs — formal semver, RFC processes for breaking changes, deprecation-cycle timelines measured in quarters, adoption dashboards. Those programs exist because those systems serve hundreds of product designers and thousands of engineers. We do not do that much; we do enough to not break ourselves. The three-category rule, the weekly cadence, the two-release wind-down, and the single library-owner are the compressed version of what a mature program does at scale.

When the design team hits five designers and the engineering team hits twenty, the shape needs to grow — a lightweight RFC for breaking changes, a design-system-adoption review in the quarterly retro, a public changelog for the library itself. Until then, the three-category rule is enough.

## Naming

Names are the layer underneath the file tree and the library versioning. Every component, every variant, every token, every file, every page, every frame has a name; the names are the handles the team uses in Slack, in critique, in handoff. Bad names are tax; good names compound.

### The rule of thumb

**A name you can read aloud in team Slack is a good name.** If the name is "Form / Button / Primary" you can type "I updated Form / Button / Primary" into Slack and everyone knows exactly what you mean. If the name is "btn-prim-v2-2", nobody knows. If the name is "The Button (new one)", nobody knows next quarter.

Everything below is the specific application of that rule to each kind of thing that needs a name.

### Component naming

Components in the design system follow **`Category / Component / Variant`**. Three levels.

- `Form / Button / Primary`
- `Form / Button / Secondary`
- `Form / Input / Text`
- `Form / Input / Textarea`
- `Data / Table / Compact`
- `Data / Table / Comfortable`
- `Navigation / Sidebar / Collapsed`
- `Navigation / Sidebar / Expanded`
- `Feedback / Toast / Success`
- `Feedback / Toast / Error`

The leading category is the Figma assets-panel group; the middle is the component family; the trailing is the variant that the team actually inserts. Three levels is enough structure to make the assets panel navigable and short enough to read aloud in Slack. Four levels (`Form / Button / Primary / Loading`) is a signal that `Loading` should be a variant property on the component, not a separate component.

### Variant naming

Within a single component, variants should be **boolean props where possible, orthogonal variants where necessary**.

- `size = sm | md | lg` is an orthogonal variant — the sizes are mutually exclusive and there is no cross-product with other properties.
- `loading = true | false` is a boolean prop — it layers over whatever other props the component has.
- `destructive = true | false` is a boolean prop — it changes the colour treatment but composes with size and loading.

The rule: if two properties compose (a loading destructive button exists, a large destructive button exists), they should be separate props. If three properties produce fifteen cross-product variants in a flat list, the list is wrong; one of them should be a boolean prop and the component should be re-modelled.

This matters more than it sounds. A flat variant list with twelve entries like `Primary / Primary-Loading / Primary-Destructive / Primary-Destructive-Loading / Secondary / …` makes the assets panel unreadable and makes the swap-variant interaction in Figma painful. Boolean props compose cleanly.

### Token naming

Tokens follow **semantic names over literal names**. This pulls forward from [mod-107 chapter on tokens](../mod-107-design-system-and-tokens-at-small-team-scale/).

- `color-fg-muted` is semantic — it names the role (foreground, muted intensity) and it is stable across a light / dark / brand palette change.
- `gray-500` is literal — it names the value, and if the greys shift by one step, every usage needs to be updated.
- `space-md` is semantic (a semantic size scale); `space-16` is literal.
- `font-size-body` is semantic; `font-size-14` is literal.

The reason to prefer semantic is that semantic tokens survive brand refreshes, dark-mode additions, and accessibility-contrast adjustments. A `color-fg-muted` can shift from `#6B7280` to `#737373` without any product file changing; a `gray-500` cannot.

Literal tokens have a legitimate role as the primitives underneath the semantic tokens — `color-gray-500` exists in the palette and `color-fg-muted` is defined as `color-gray-500`. But the product files consume the semantic token, never the literal one. The rule for product designers: if a file references a literal token, that is a review comment in critique.

### File naming

Files in `/02 — Product` are named after the surface (`Billing`, `Onboarding`, `Agent`, `Console`). No dates, no versions, no initials. The surface is the file; versions are branches; dates are commit history.

Files in `/03 — Marketing` for campaigns are named `{campaign} — {date}` — for example `Launch — 2026-10-15`. Campaigns have a start and an end; naming them with the start date lets the archive sort them chronologically.

Files in `/04 — Explorations` follow the `YYYY-QX — {project} — {status}` rule from the file-structure section.

**Author initials in file names are an anti-pattern.** A file named `Agent redesign — JF` says "this is Josh's file, ask Josh" and creates a bus-factor-of-one on the file. A file named `Agent` says "this is the Agent surface; whoever is designing it right now is designing it."

### Page and frame naming inside a file

Inside a product file, pages are named for user flows or product surfaces — `Overview`, `Email flow`, `Settings`, `Empty states`. Frames inside a page are named for the specific screen — `Email flow / Compose`, `Email flow / Sent`, `Email flow / Error — rate limited`. Frame names are what engineering reads in Dev Mode; sloppy frame names (`Frame 47`, `Group 12`) are a tax on every handoff.

A quick rule: **if the engineer opens Dev Mode and sees a selected frame called "Frame 47", that is a design-review comment**. See [chapter 03](03-design-review-and-critique.md) for where this shows up in critique.

## The design review and acceptance checklist

A checklist is cheaper than a meeting. Every piece of design work — a new feature, a redesign, a bug fix with a visual component, a marketing page — moves through the same six states, and each transition has an acceptance checklist. The checklist lives in the project-management tool (Linear, Notion, Jira — whatever the team uses) as a template that is applied to every design card.

### The six states

1. **Brief.** The problem statement, the user, the success criteria, the constraints. Written by the designer (or by product, with the designer as a co-author). Approved by the founder or product lead before design starts.
2. **In-design.** Active design work. The file is in `/02 — Product` or `/03 — Marketing`; the branch is named for the ticket.
3. **Craft-review.** The design is complete enough to show in weekly critique (per [chapter 03](03-design-review-and-critique.md)). Open questions are listed on the ticket; the file is linked; the frames are named.
4. **Eng-reviewed.** The engineer who will build the work has reviewed the Figma file, confirmed feasibility, raised questions, and either signed off or sent it back. See the Eng-reviewed checklist below.
5. **Shipped.** The work is in production. The design file has an `[shipped]` tag on the relevant page; the ticket has a link to the production surface.
6. **Retro.** The work is reviewed two to four weeks after shipping — what went well, what to change, what to roll back. Not every ticket gets a full retro; the monthly reference-calibration (see the cadence section) is the venue.

Transitions are one-directional with escape hatches — a card in `Eng-reviewed` can be sent back to `In-design` if a question surfaces; a card in `Shipped` can be sent back if the rollout reveals a bug. The states are the shape of the common case, not a wall.

### The Eng-reviewed checklist

The Eng-reviewed state is the heaviest-weight transition because it is the one that most often ships bad handoffs if it is skipped. The template on every design ticket includes this block:

```markdown
## Eng-reviewed checklist

- [ ] Accessibility: contrast passes WCAG 2.2 AA per mod-109
- [ ] Accessibility: keyboard interaction and focus order documented
- [ ] Accessibility: screen-reader labels / aria roles noted for custom components
- [ ] Colours: only semantic tokens used (no literal hex, no gray-500)
- [ ] Spacing: only tokens used (no magic numbers)
- [ ] Typography: only type-scale tokens used
- [ ] Responsive: breakpoints noted (mobile / tablet / desktop) and any
      behavioural change (collapse, reflow, hide) called out per breakpoint
- [ ] States: default, hover, focus, active, disabled, loading, error, empty
      noted for every interactive element
- [ ] Figma file linked on the ticket
- [ ] Frames named (no "Frame 47")
- [ ] Open questions resolved in-ticket (not just in Slack)
- [ ] Handoff spec attached per mod-108 (Dev Mode link, any prototype link,
      any Loom walkthrough)
- [ ] Copy reviewed (by a founder or content partner, if the surface has
      user-facing text beyond labels)
- [ ] Dark mode (if the product supports it) explicitly covered or explicitly
      deferred
```

Fourteen boxes. Reads in thirty seconds. Catches the ten recurring handoff failures.

The checklist is not a theatre piece — the engineer doing the review ticks the boxes themselves, not the designer who completed the design. If any box is unticked, the card moves back to `In-design` with a comment on the ticket naming the gap. The designer fixes it, re-submits, and the card moves forward.

### Why this is cheaper than a meeting

A thirty-minute handoff meeting between a designer and an engineer, convened whenever the designer thinks a piece of work is ready, costs an hour of total team time (both participants, plus context-switching). A checklist that the engineer runs on their own schedule, with a comment thread when a box fails, costs five minutes of engineer time and the delta of whatever the designer needs to fix. A team shipping twenty design cards a month saves roughly ten hours a month with the checklist in place.

It also removes the "did we talk about X" ambiguity. A box is ticked or it is not; the ticket is the record.

### Other state checklists

Each state has its own shorter checklist. For brevity, the shape:

- **Brief → In-design.** Problem statement written; user named; success criteria noted; constraints listed; founder / product sign-off present.
- **In-design → Craft-review.** File in `/02 — Product`; frames named; main variants of the flow in place; known open questions listed.
- **Craft-review → Eng-reviewed.** Critique feedback incorporated; open questions resolved or explicitly deferred; design is in a shape the engineer can build from.
- **Shipped → Retro.** Two-to-four weeks post-ship; the retro note is written up for the monthly reference-calibration.

## The review cadence

Four recurring meetings keep the system coherent. In aggregate they come to roughly three hours a week on average. More than that and the cadence eats the week; less than that and the system drifts.

### Weekly team critique — 30 minutes

The core design-critique meeting from [chapter 03](03-design-review-and-critique.md). Every designer on the team brings in-flight work; the team gives structured feedback. If the team is one designer, this is replaced by an async-written critique in the design channel plus one scheduled fifteen-minute founder / product-lead review. Either way, the slot exists on the calendar.

### Bi-weekly design-and-engineering sync — 30 minutes

Every other week, design and engineering sit together (or get on a call, if remote) to walk through: what design work is landing next, what engineering constraints are surfacing, what handoffs are in flight. This is not a status meeting; it is a "do we have the right picture of the next two sprints" meeting. The agenda is one shared doc with three columns — *in flight*, *coming next*, *risks* — updated before the meeting by both sides.

The reason this meeting exists separately from the critique is that engineering does not need to be in critique (it would be too much time), and design does not need to be in every engineering standup (same). The bi-weekly sync is the thin coupling layer.

### Monthly reference-calibration — 60 minutes

The team-wide monthly meeting from [chapter 03](03-design-review-and-critique.md), re-used here: the team walks through three competitor products, three design-system references ([Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm Polaris URL -->, [Atlassian](https://atlassian.design/) <!-- needs-research: confirm Atlassian Design System URL -->, [Material 3](https://m3.material.io/) <!-- needs-research: confirm Material 3 URL --> rotate as references), and one or two retros from recently shipped work. Keeps the bar visible; keeps the team from grading on a curve of the room.

### Quarterly design-system retro — 60 minutes

Once a quarter, the library-owner runs a full-system retro. The agenda:

- Walk the library. Which components have been added, modified, deprecated, removed. Which have been used; which haven't.
- Walk the file tree. What is in `/04 — Explorations` that is actually abandoned and should move to `/99 — Archive`. What is in `/02 — Product` that has not been touched in a quarter.
- Walk the token set. Are any literal tokens being referenced in product files (if so, those are migration tickets)? Are there new tokens that keep getting hand-coded that should be added?
- Plan the next quarter's design-system work. Not every quarter needs a design-system project; most quarters, this is a half-page of "additive work on the schedule, no breaking changes planned".

Sixty minutes, once a quarter. If the design team is a single person, this is a sixty-minute session the designer runs with themselves and writes up for the founder / product lead.

### What this adds up to

- Weekly critique: ~30 minutes a week.
- Bi-weekly eng-sync: ~15 minutes a week (amortized).
- Monthly reference-calibration: ~15 minutes a week (amortized).
- Quarterly design-system retro: ~5 minutes a week (amortized).

Total: ~65 minutes a week of standing meetings, plus whatever ad-hoc handoff conversations the checklist does not already eliminate. Round up to 3 hours a week to cover the ad-hoc and the prep. That is the design-ops meeting budget at founding stage.

## The tools inventory

The smallest provisioning sheet for the next designer is one page. It names the tool, what it is for, who provisions seats, and the rough monthly cost. The sheet is a Notion page or a Google Doc; it sits in `/00 — Brand` or the equivalent operational folder; it is the first link the next designer gets in their welcome message.

### The sheet

| Tool | What it is for | Who provisions | Monthly cost (ballpark) |
|---|---|---|---|
| [Figma](https://www.figma.com/) <!-- needs-research: confirm Figma URL --> | Design files, design system library, Dev Mode handoff | Design lead | ~$45 per editor seat |
| FigJam | Workshop boards, user-flow maps, brand jams | Design lead | Included in Figma org |
| [Linear](https://linear.app/) <!-- needs-research: confirm Linear URL --> or [Notion](https://www.notion.so/) <!-- needs-research: confirm Notion URL --> | Project tracking and design tickets | Ops / founders | ~$10 per seat |
| Slack or Discord | Async critique, design-system heads-ups | Ops / founders | ~$8 per seat (Slack) |
| [Loom](https://www.loom.com/) <!-- needs-research: confirm Loom URL --> | Design walkthroughs, async handoff recordings | Design lead | ~$15 per seat |
| [Framer](https://www.framer.com/) <!-- needs-research: confirm Framer URL --> / [v0](https://v0.dev/) <!-- needs-research: confirm v0 URL --> / [CodeSandbox](https://codesandbox.io/) <!-- needs-research: confirm CodeSandbox URL --> | Prototypes, marketing site, code handoff (per mod-108) | Design lead | $10–30 per seat depending on tool |
| [GitHub](https://github.com/) <!-- needs-research: confirm GitHub URL --> + Figma Dev Mode | Git-connected handoff, design-token sync | Engineering | Included in team plan |
| [Maze](https://maze.co/) <!-- needs-research: confirm Maze URL --> / [Lookback](https://www.lookback.com/) <!-- needs-research: confirm Lookback URL --> / [Dovetail](https://dovetail.com/) <!-- needs-research: confirm Dovetail URL --> | Small-N research (per mod-102), optional at founding | Design lead | $0–50 per seat (often free tier) |

Seven to eight tools. For a two-designer team, the all-in cost is in the ballpark of sub-$500/month. That number is small enough that the tool budget should not be a quarterly conversation; it is a line on the design operating cost, settled and forgotten.

### What the sheet also documents

Beyond the table itself:

- **The SSO status** — which tools are in the company SSO, which require separate accounts. Day-one blocker if missed.
- **The team-level link** — the Figma team URL, the Linear workspace URL, the Slack workspace invite flow. The new hire does not need to be told; they need to be able to self-serve.
- **The known-paid vs. known-free tier** — which Figma seats are editor vs. viewer, which Loom seats are personal, which Maze is on the free plan. Prevents the "why is the new hire on view-only" moment on day two.
- **The deprecation list** — any tool the team has stopped using but still has data in. The old project-management tool that still has three open tickets. The InVision account from before the Figma migration. One line each.

### Why the sheet is worth writing before the next hire

The one-day cost of writing the sheet is the one-day saving on every subsequent onboarding. On a founding team hiring one to two designers a year, the sheet pays for itself on the second hire and every hire after.

More subtly, the sheet makes the tool stack legible to the founders who sign the invoices. A founder who is asked to approve a new design tool wants to see where it fits in the existing stack and what it replaces or supplements; the sheet is the answer. A design leader who cannot name the tool stack in one page is less persuasive when they ask for the next tool.

## What NOT to build as a 1–3 person team

The strongest discipline in design-ops at founding stage is resisting the operations work that belongs to a Series-C team. Each of these is a legitimate thing that eventually exists; shipping it now is throat-clearing.

- **A full component-governance process with RFCs per PR.** At three designers, a Slack message is governance. Written RFCs for component changes belong to a design-system team with more than five designers consuming it.
- **A design-token pipeline that auto-publishes to a CDN.** A manually-updated tokens file, versioned in Git, consumed by the frontend, is enough at this scale. Auto-publishing adds infra to maintain. See [mod-107](../mod-107-design-system-and-tokens-at-small-team-scale/) for the stage-appropriate shape.
- **A component-adoption dashboard.** Counting which components are used in which product files, tracked over time. The information is useful; the dashboard is a quarter of someone's work. Walk the library once a quarter in the retro instead.
- **A design-ops Notion wiki with sub-pages four levels deep.** Operations docs should fit on a handful of pages. "Introduction" → "Philosophy" → "The Design Function" → "Our Values" → "Our Brand" sub-page trees are a signal that the team is writing documentation instead of shipping.
- **A weekly design newsletter.** Internal or external. A weekly cadence requires a person owning the cadence, which is a hire the team does not have.
- **A "design operations manifesto."** Multi-page document on process, values, principles. A founding team's process is whatever works this quarter; writing a manifesto fossilizes the process before it has earned the right to be fossilized.
- **A separate design-ops Slack channel with its own agenda.** The `#design` channel and the `#design-system` channel are enough. A third channel for "operations" splits the attention of a team that does not yet have operations distinct from design work.
- **Formal OKRs for the design-ops function.** At founding stage, the design team's OKRs *are* the design-ops OKRs; separating them creates an org-chart shape the team does not yet have.

Each of these is a real Series-C artifact. Each is a sign of over-building when it appears at founding stage. The honest version of design-ops at founding stage is: the file tree, the three-category library rule, the acceptance checklist, the four meetings, and the tool sheet. Everything else is *not yet*.

## The design-ops hire trigger

At some point the founding-stage minimum stops being enough and a dedicated DesignOps person becomes a real hire. The rough anchor — and this is a heuristic, not a rule — is **post-5-designer team, post-Series-B**. The specific signals:

- **Tool-admin and seat-provisioning eats a designer-day a month.** Someone is spending an aggregate day a month moving seats, adjusting permissions, onboarding new hires into tools. At three designers, this is a designer side-task; at eight, it is a part-time job.
- **Cross-team design-sync coordination is a job.** Multiple product-area design pods exist; keeping their work coherent across the design system takes active coordination, not just a weekly critique. Someone is running the "all-design" sync and chasing cross-pod conflicts.
- **Design-research logistics is a job.** Scheduling user interviews across multiple studies, managing participants, running the research repository, and keeping the analysis-sharing cadence is itself a workstream (see [mod-102](../mod-102-discovery-and-small-n-research/) for what research looks like at founding scale, versus the mature research-ops shape).
- **Onboarding a new designer eats a senior designer's week each hire.** At three designers, onboarding is a half-day; at eight, the senior designer who onboards every new hire loses a week each time. The sheet from this chapter helps; at some volume, a person owns the onboarding flow.
- **The design budget is a real line item.** Tool spend, user-research spend, event spend, swag spend. When the aggregate is six figures a year, someone owns the budget conversation with finance.

When three or more of these signals are consistently true, the hire is justified. Before then, it is a bet that a dedicated-ops hire will save more design time than they consume in management overhead, and at founding stage that bet is usually wrong.

## Summary

- **Design-ops at founding stage is the minimum-viable version of the Series-C discipline** — a file tree, a library-versioning rule, an acceptance checklist, a review cadence, and a tool sheet. Enough to not re-discover the shape every quarter; no more.
- **The file-tree convention is six top-level buckets** (`/00 — Brand`, `/01 — Design System`, `/02 — Product`, `/03 — Marketing`, `/04 — Explorations`, `/99 — Archive`) replicated across Figma, Linear / Notion, and Drive.
- **Library versioning follows three change categories** — additive (ships weekly), breaking (ships next Monday after a one-week heads-up), deprecation (two-release wind-down) — with a single named library-owner on the team.
- **Naming is the handle the team uses in Slack** — `Category / Component / Variant` for components, boolean props for composable variants, semantic token names (`color-fg-muted`) over literal ones (`gray-500`), and surface-based file names with no author initials.
- **The acceptance checklist on every design ticket is cheaper than a handoff meeting** — the Eng-reviewed state carries fourteen checkboxes covering accessibility, tokens, states, responsive, handoff, and open questions.
- **The review cadence is four recurring meetings** — weekly critique, bi-weekly eng-sync, monthly reference-calibration, quarterly design-system retro — totalling roughly three hours a week on average.
- **The tools inventory is one page** naming seven to eight tools, their purpose, their provisioner, and a ballpark monthly cost; the all-in is sub-$500/month for a two-designer team.
- **The anti-pattern bank is as important as the build list** — no RFC-per-PR governance, no auto-publishing token CDN, no component-adoption dashboard, no four-level-deep ops wiki, no weekly newsletter, no design-ops manifesto.
- **The design-ops hire trigger is roughly post-5-designer, post-Series-B**, driven by signals around tool admin, cross-team coordination, research logistics, onboarding time, and design-budget size.

The design-ops system in this chapter defines the internal craft operating system — the substrate on which the design team runs its work. [Chapter 05](05-cross-functional-contract.md) picks up the external side: how that operating system plugs into engineering, product, and go-to-market, and the explicit contract the design team holds with the rest of the company.
