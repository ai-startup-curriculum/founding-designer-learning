# lab-02: Craft-Bar Seeding — Decoding One Reference Product into Dated Craft-Bar Entries

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (works well in a pair where one learner drives the reference product while the other writes the entries). Browser-only against public URLs plus markdown writing. No codebase, no Figma required.

## Objective

Pick **one live reference product the team already admires**, walk five to seven specific interactions, and decode each into a **dated, attributed craft-bar entry** in the exact shape [chapter 03](../03-design-review-and-critique.md) specifies — mixed good-example and anti-pattern entries, each naming a specific interaction (not a product), each citing the surface of *your* product it maps to, each with a dated header and a 60–120-word rationale. Produce one `craft-bar-seed.md` with five-to-seven entries, a retirement-discipline note at the bottom, and a one-paragraph *"what this reference study taught me about our own house craft bar"* reflection.

This lab is the **reference-study muscle** for [chapter 03](../03-design-review-and-critique.md). Where [exercise 03](../exercises/exercise-03-design-review-and-critique-ritual.md) **builds the full six-artefact critique ritual kit** (cadence doc, craft-bar document, written-first critique template filled with a real problem, monthly calibration plan, async channel conventions, non-designer one-pager), this lab runs **one focused reference study** on a specific product — the same shape the chapter's monthly calibration-against-a-reference ritual takes — producing the five-to-seven entries that seed the craft-bar document the exercise then grows. The exercise is the ritual kit deliverable; the lab is the first calibration session that proves the format works.

Doing this lab before exercise 03 means the exercise's "at least five good examples and five anti-patterns" requirement is already half-seeded with real entries from a real walkthrough. Doing it after reinforces the monthly calibration cadence so the craft-bar document stays alive instead of ossifying.

## Prerequisites

- Read [chapter 03 — Design Review and Critique](../03-design-review-and-critique.md) in full, with specific attention to:
  - *"The craft bar in the open"* — the running document of *good examples we point at* and *anti-patterns we have rejected*; dated-and-attributed rule; the retirement-discipline rule.
  - *"Calibration against a reference"* — the monthly or quarterly reference-study ritual; the three-things prompt (what the product does / what it explicitly does not do / what we would borrow or learn from); the rotating-reference discipline.
- A web browser.
- A plaintext editor.
- **One live reference product open in a tab.** The chapter names several — treat these as **candidates** that may have changed since authoring; pick one whose craft is a step ahead of where your team currently ships:
  - [Linear](https://linear.app/) — command palette, cycle view, keyboard-driven interactions. <!-- needs-research: confirm URL is live at lab date -->
  - [Arc Browser](https://arc.net/) — tab archive animation, sidebar, split view. <!-- needs-research: confirm URL -->
  - [Raycast](https://www.raycast.com/) — launcher, quicklinks, extension marketplace. <!-- needs-research: confirm URL -->
  - [Framer](https://www.framer.com/) — the editor UI, insert menu, animation controls. <!-- needs-research: confirm URL -->
  - [Stripe Dashboard](https://dashboard.stripe.com/) — forms, tables, empty states (requires a free Stripe account). <!-- needs-research: confirm URL -->
  - [Things](https://culturedcode.com/things/) — macOS native app; keyboard shortcuts, animation. <!-- needs-research: confirm URL -->
- Optional: screenshot tool (macOS `Cmd+Shift+4`, Windows `Snip & Sketch`, or any browser extension) for the entries themselves. The chapter's example entries include either a short Loom link or a URL — a screenshot is the cheapest version.
- About 40 KB of disk for the deliverable plus whatever the screenshots cost.

## What you will produce

One file: `craft-bar-seed.md`, roughly 2–3 pages plus screenshots, with:

- **Five to seven dated-and-attributed entries** — a mix of good-example and anti-pattern entries, each naming a specific interaction (not a product), each with a 60–120-word rationale, each mapping to a surface of *your* product. Chapter 03 suggests the rough mix is roughly 2:1 good-to-anti-pattern at founding stage.
- **A retirement-discipline note at the bottom** — one paragraph on how entries get retired and the chapter's rule that *an anti-pattern impossible to avoid for three months either gets re-litigated or the rule was wrong*.
- **A reflection paragraph** — 100–200 words on *what this reference study taught me about our own house craft bar* — the gap between what the reference ships and what your team currently ships, named specifically.
- **A rotation plan** — three future reference candidates for the next three monthly calibration sessions, chosen to widen the pool (per chapter 03: a Linear walkthrough this month, a Pentagram case-study walkthrough next month, a Rauno Freiberg micro-interaction compilation the month after — the transferability of the craft lesson is the point).

Optional stretch: an index-card summary of the five-to-seven entries for pinning in Slack, a retirement candidates list (entries in your team's existing craft-bar that may have become impossible to follow), a "non-designer prompts" paragraph tuned to the reference product you picked.

---

## Steps

### Step 1 — Scaffold the file and pick the reference (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-112-labs/lab-02 && cd ~/mod-112-labs/lab-02
touch craft-bar-seed.md
mkdir -p screenshots
```

Paste the scaffold:

```markdown
# Craft-Bar Seed — <reference product> walkthrough on <date>

Chapter reference: `03-design-review-and-critique.md`.
Reference product: <name + URL>.
Date: <YYYY-MM-DD>.
Walkthrough driver (you): <name or initials>.
Our product surfaces most relevant for this reference: <2–3 surface names>.

## Entries

### <YYYY-MM-DD> — GOOD / ANTI-PATTERN (<author initials>): <specific interaction name>

![screenshot](screenshots/entry-01.png)

<60–120 words: what the interaction does; what it explicitly does not do;
the surface of our product it maps to; what we would borrow, or the rule
we would reject.>

---

### <YYYY-MM-DD> — ...

---

## Retirement discipline

<One paragraph: how entries get retired, the three-months-impossible-to-avoid rule>.

## Reflection — what this reference study taught me about our own craft bar

<100–200 words>.

## Rotation plan — next three monthly calibrations

1. <Reference candidate + one-line "what I expect to find">
2. <Reference candidate>
3. <Reference candidate>
```

Pick the reference product. **Rule of thumb**: a product your team already admires and a step or two ahead of where your product currently ships. Not a direct competitor (that pulls the session into product strategy, not craft); not something radically different (`a hardware packaging reference` is legitimate — per chapter 03, "the transferability of the craft lesson is the point" — but a first-time reference study lands harder on a product analogous to yours).

**Expected output:** Scaffold saved; reference product named in the header; two or three surfaces of *your* product noted at the top so the entries can map to them consistently.

### Step 2 — Pick five to seven specific interactions (~10 min)

**The hardest step of this lab.** Chapter 03's rule is clear: *specific interactions, not whole products*. "Linear's command palette" is weaker than "Linear's command-palette fuzzy-match with recent-items ordering and Cmd+Enter submit". The second names a specific moment the team can decode, debate, and either steal or reject.

Open the reference product. Navigate as a first-time user and as a power user. Write down five to seven candidate interactions. Candidates for a Linear reference (example — pick your own set from your own reference):

- Issue-creator open (C → type title → Cmd+Enter submit).
- Command palette fuzzy match + recent-items ordering.
- Cycle-view header — the week-range picker, the progress bar, the hover-affordance on each issue count.
- Keyboard-shortcut overlay (?) — the modal shape, grouping, and dismiss behaviour.
- Status-change interaction — the single-key status transitions and the inline-feedback animation.
- Priority-change interaction — same affordance, different modifier.
- Empty-state copy on the Inbox view.

Candidates for an Arc Browser reference:

- Tab-archive animation (tabs fold into the sidebar with a 200ms easing).
- The split-view drop zone and the hover state.
- New-tab space-switching gesture and the colour-fade transition.
- The address-bar / command-bar hybrid.
- The pinned-site vs. open-tab distinction and its typography.
- The empty "new tab" state.

Candidates for Raycast — launcher invocation, root-search ranking, extension-store insertion into the launcher, quicklink creation flow, the preference-pane information architecture. Candidates for Framer — insert-menu structure, animation-controls direct-manipulation, responsive-view handoff from desktop to mobile, component-editing nested-state model.

**Rules while picking**:

- Each candidate is one moment the user hits, not a whole screen or flow.
- At least five candidates; no more than seven (the entry-writing cost compounds).
- At least one candidate that is **currently a weakness in your own product** — so the entry maps to a surface where your team would borrow, not just an aesthetic admire.
- At least one candidate that is **a potential anti-pattern** — the chapter is explicit that the mix includes "anti-patterns we have rejected"; the walkthrough must surface at least one *"we would not do this because…"*.

**Expected output:** Five to seven candidate interactions named in a scratch list at the bottom of the file (not yet full entries); at least one explicitly flagged as a probable anti-pattern.

### Step 3 — Walk each interaction and capture a screenshot (~10 min)

For each candidate, open the interaction in the browser or app, walk through it, and grab a screenshot or a screen recording.

- For keyboard-driven interactions, capture the before-state, the key press, and the after-state (three screenshots stitched is fine).
- For animated interactions, a Loom or Quicktime screen-recording link is cleaner than screenshots; the chapter notes some entries will link to a short Loom where fair-use allows. For a lab, a single-frame screenshot is enough.
- For interactions that require account state (Linear workspace, Stripe account), an un-logged-in screenshot of a public marketing-page demo of the same interaction is a legitimate fallback.

Save screenshots under `screenshots/` with filenames that match the entry number: `screenshots/entry-01-linear-issue-creator.png`, `screenshots/entry-02-linear-command-palette.png`, etc.

**Expected output:** One screenshot (or short Loom link) per candidate, saved under `screenshots/`, filenames mapped to entry numbers.

### Step 4 — Write the entries in chapter-03 format (~25 min)

For each candidate, write a full craft-bar entry in the shape chapter 03 specifies. The format:

```markdown
### <YYYY-MM-DD> — GOOD / ANTI-PATTERN (<author initials>): <specific interaction name>

![screenshot](screenshots/entry-NN-<slug>.png)

<60–120 words covering:
- What the interaction does (one or two sentences).
- What the interaction explicitly does *not* do — "restraint is often the
  craft move" per the chapter.
- The surface of *our* product this maps to — one sentence naming where
  the lesson applies.
- The borrow / reject — what we would steal, or the rule we would adopt
  (for GOOD), or what we would consciously avoid (for ANTI-PATTERN).>

---
```

Reference anchors from [chapter 03](../03-design-review-and-critique.md):

- **Every entry is dated and attributed** so a new hire can trace who flagged what and when.
- **A specific interaction, not a whole product.** *"Linear's issue-creator Cmd+Enter submit"*, not *"Linear's UI"*.
- **The three-things prompt** from the monthly calibration drives the body: what the product does / what it explicitly does not do / what we would borrow or learn from.
- **Anti-patterns can be from competitors, from the team's own past work, or from well-known dark patterns.** Name them without naming the team if the team is a peer company; the point is the pattern, not the shame.

Worked example (good-example):

```markdown
### 2026-12-15 — GOOD (JF): Linear's issue-creator Cmd+Enter submit

![entry-01](screenshots/entry-01-linear-issue-creator.png)

Opening the issue-creator (C), typing the title, hitting Cmd+Enter to submit,
all without touching the mouse. The whole flow takes ~3s. The restraint
is that there is no animation on submit — the creator closes instantly
and the issue appears at the top of the list, no spinner, no toast. Maps
to our quick-add flow (currently ~7s because we're waiting on a modal
close animation and a toast). The borrow is the no-animation-on-success
rule — if the keyboard is driving, the interaction is faster than the
animation can be useful. Commit for the next quick-add pass.

---
```

Worked example (anti-pattern):

```markdown
### 2026-12-15 — ANTI-PATTERN (JF): "Are you sure?" modal on reversible archive

![entry-04](screenshots/entry-04-linear-archive.png)

Observed on a competitor's archive-project flow (not Linear — Linear
specifically avoids this). The modal asks "are you sure you want to
archive this?" with a primary blue button. Archive is a reversible
action — the project moves to the archive view and can be restored
with one click. If we have to ask "are you sure", the action is too
destructive to be one click away; fix the entry point, don't add a
confirmation. Maps to our delete-workspace flow (currently has an
"are you sure" modal we should remove and replace with an undo toast).
Exception: hard delete of billing-relevant data, which is non-reversible
and warrants the confirm step.

---
```

**What to avoid while writing** (chapter-03 named failures, re-stated):

- *"Linear — good design"* — no specific interaction, no rationale. This is a bookmark, not a craft-bar entry. Don't let any of your entries collapse to this.
- *"We want this to be like Linear"* — no mapping to a specific surface of your product; the entry gives future-you nothing to execute against.
- Over-long entries (200+ words) — the 60–120-word ceiling exists because any longer and the entry is a case study. Keep it tight.
- Vague mapping (*"maps to our product overall"*) — if the entry doesn't name one surface, the reference lesson doesn't transfer. Rewrite the mapping line until it names a flow the team could put a ticket against.

**Expected output:** Five to seven entries complete, each with a dated-and-attributed header, a screenshot, a 60–120-word body following the three-things + borrow-or-reject structure, and a specific mapping to a surface of your own product.

### Step 5 — Write the retirement-discipline note (~5 min)

At the bottom of the entries section, a one-paragraph retirement-discipline note drawn directly from chapter 03:

```markdown
## Retirement discipline

Per chapter 03, every entry is dated and attributed, and entries get
retired when they go stale. The specific rule: *if an anti-pattern
has been impossible to avoid for three months, either the team
re-litigates the rule or the rule was wrong.* A craft-bar that only
grows accumulates contradictions. We revisit the entries quarterly
at the design-system retro; entries older than two quarters without
being referenced in a review move to a `/retired` subsection.
```

Why this matters: a craft-bar doc without retirement discipline becomes a wall of rules the team cannot actually follow, and the designer-lead loses the ability to point at the doc when a *this feels off* comment needs a specific grounding — too many of the rules are already dead. Naming the retirement rule in the doc itself is the structural defence.

**Expected output:** Retirement-discipline note written in your team's voice.

### Step 6 — Write the reflection paragraph (~10 min)

A 100–200-word reflection titled *"what this reference study taught me about our own craft bar"*. The reflection is the part that compounds.

Template:

```markdown
## Reflection — what this reference study taught me about our own craft bar

- **The one rule I will adopt this quarter:** <one sentence naming the
  single borrow from the five-to-seven entries that will move the most
  craft on our own product>.
- **The one anti-pattern I will go audit:** <one sentence naming where
  in our product we probably have an instance of one of the entries'
  rejected patterns — find and ticket it this week>.
- **The gap between what <reference> ships and what we ship:** <one
  sentence naming where the gap is widest and one sentence naming the
  specific next step to close it>.

<Free prose of ~80 words naming what the walkthrough made you notice
about your own eye — the "what we have been grading on a curve of the
room without realizing" observation. Push past the first answer; the
specific version is more useful than the generic.>
```

**Expected output:** Reflection complete with at least one named rule to adopt, one named anti-pattern to audit, and one specific gap identified.

### Step 7 — Rotate for next three calibrations (~5 min)

Per chapter 03, **the reference pool stays wide or the team's critique vocabulary narrows**. Name three future reference candidates for the next three monthly sessions, each from a different category:

- One **product** reference (another AI startup, a design-first app, a developer tool).
- One **brand or editorial** reference (a Pentagram case study, an editorial site, a magazine layout).
- One **cross-category** reference (hardware packaging, a physical-product's unboxing, a game UI, a car-dashboard redesign) — per the chapter, *"the transferability of the craft lesson is the point"*.

Template:

```markdown
## Rotation plan — next three monthly calibrations

1. <reference + URL> — <one line "what I expect to find">.
2. <reference + URL> — <one line>.
3. <reference + URL> — <one line>.
```

Rule: no two consecutive sessions on the same category. If the last three sessions were all SaaS products, the next one is a brand system or a physical product.

**Expected output:** Three future references named with URLs and expected-find lines.

### Step 8 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] Five to seven entries, each dated, attributed with initials, labelled GOOD or ANTI-PATTERN.
- [ ] Each entry names a **specific interaction**, not a whole product or screen.
- [ ] Each entry's body is **60–120 words**, covers the three-things prompt (what the product does / what it explicitly does not do / what we would borrow or learn from), and maps to one specific surface of *your* product.
- [ ] At least one entry is an ANTI-PATTERN (the mix is roughly 2:1 good-to-anti-pattern; not all GOODs).
- [ ] Each entry has a screenshot or a Loom link.
- [ ] The retirement-discipline note is present and names the three-months-impossible rule.
- [ ] The reflection names at least one rule to adopt, one anti-pattern to audit, and one specific gap.
- [ ] The rotation plan names three future references across three different categories.
- [ ] The whole file is under 3 pages of Markdown plus screenshots and reads in ~5 minutes.
- [ ] If any entry maps to *"our product overall"* instead of one named surface, rewrite the mapping line until it names a specific flow.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Index-card version for Slack.** Collapse the five-to-seven entries into a single index-card-sized summary (~150 words total) suitable for pinning in the team's `#design` channel. The compression forces you to cut everything except the borrow-or-reject sentence on each entry; the card is the artefact that stays visible between monthly sessions.
- **Retirement candidates sweep.** Open your team's existing craft-bar doc (or the one you will start). List entries older than two quarters that have not been referenced in a critique or ship review. Flag each as *retain / retire / re-litigate* per the chapter-03 rule. Attach the sweep as an appendix.
- **Non-designer prompts.** Write three to five first-impression-comprehension prompts (per chapter 03's *"strangers critique first-impression comprehension"* rule) tuned to the surfaces your entries mapped to. Prompts the team can ask a new hire in their first week — *"when you first open this screen, what do you think it is for?"* — not *"do you like it?"* prompts.
- **Pair walkthrough.** Run the five-to-seven interactions live with one teammate (even if not a designer — an engineer or founder is fine). Capture their observations next to yours; the gap between the two eyes is itself calibration signal. Where the teammate reads a detail you missed is the three-things-prompt in action.
- **A second reference, same week.** Run a compressed version against a second reference (20 minutes total, three entries), chosen deliberately from a different category than the first. Pair the two in the deliverable. Chapter 03's rotation rule compounds when you feel the difference between two categories back-to-back — a SaaS product read and then a brand-system read, within an hour, is calibration you can't fake.
- **Craft-bar lineage.** Trace one of your entries back to its own reference — if you borrowed from Linear, where did Linear borrow it from? If you rejected an "are you sure" pattern, where was it first popularized and why has it stuck? The lineage is the adult version of the craft-bar entry; three or four entries deep is where the design-reasoning muscle lives.

## What this lab is not

- **It is not [exercise 03](../exercises/exercise-03-design-review-and-critique-ritual.md).** Exercise 03 **builds the full six-artefact critique ritual kit** — cadence doc, craft-bar document with at least 5 goods + 5 anti-patterns, written-first critique template filled with a real design problem, monthly calibration plan, async channel conventions, non-designer one-pager. This lab **runs one focused reference study** against one product and produces the five-to-seven entries that seed exercise 03's craft-bar document. Doing both produces the reference study (this lab) and the full ritual (the exercise) that reinforce each other.
- **It is not a competitor analysis.** The output is a craft-bar seed with mapping to *your* product, not a sales-enablement deck about where the reference product is weak or strong. If an entry reads as a comparative knock, rewrite it.
- **It is not a product-strategy exercise.** The entries name *craft* moves (interaction, animation, restraint, copy, hierarchy) — not strategy moves (pricing, positioning, go-to-market). If you catch yourself writing *"Linear's growth loop is better than ours"*, that's a different document.
- **It is not a design-system audit.** The entries can reference components, but the audit of your own library — which tokens are being referenced literally, which components have drifted — is [chapter 04](../04-design-ops-minimum-viable-workflow.md) territory and lives in the quarterly design-system retro, not here.
- **It is not a running critique.** The entries are *craft-bar* entries — exemplars and rejected patterns — not critique notes on a work-in-progress. Critique is the [chapter 03](../03-design-review-and-critique.md) weekly ritual with the written-first 400-word memo; the craft-bar doc is the standing reference the critique language draws from.
- **It is not a brand-system build.** The entries can reference brand moments, but the brand-token file, the type stack, and the OG template belong in [mod-106](../../mod-106-founding-stage-brand-identity/) and [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/). This lab is at the craft-moment altitude, not the system altitude.
