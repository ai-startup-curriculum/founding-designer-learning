# lab-01: Marketing-Site Tear-Down — Three Live AI-Startup Homepages, One Decoded Crib Sheet

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (works well in a pair where one learner scans aloud while the other maintains the decoded crib sheet). No codebase, no installs — the whole lab is browser-only against public URLs and markdown writing.

## Objective

Tear down **three live AI-startup-adjacent marketing homepages** into the chapters 01 + 02 extraction matrix — **the seven week-one URLs, the hero shape (demo-first / docs-first / video-first), the headline-subhead-category slot, the CTA pair, the audience split, the feature band, social proof, FAQ, footer** — and produce one `marketing-site-tear-down.md` with the three homepages decoded in the same shape, each annotated with what to keep, what to cut, and the one-sentence design rule you would carry forward into your own marketing site.

This lab is the **marketing-site-reading muscle** for [chapter 01](../01-marketing-site-surface.md) and [chapter 02](../02-landing-page-hero-and-conversion.md). Where [exercise 01](../exercises/exercise-01-landing-page-hero-and-conversion-pattern.md) **designs a full founding-stage homepage end-to-end** (hero, CTA, audience split, feature band, social proof, FAQ, footer, critique memo), this lab runs **three paper-only tear-downs** of live reference homepages, producing a reusable scanning reference the designer consults on every future marketing-site build. The exercise is the design deliverable; the lab is the three-page tear-down that makes the subsequent design work faster and better-informed.

Doing this lab before exercise 01 means the exercise's "open three competitor homepages side-by-side" step is already done and the hero-shape and CTA debates in the critique memo are grounded in observed patterns. Doing it after reinforces the scanning habit so the next marketing-site audit is a fifteen-minute pass, not a ninety-minute one.

## Prerequisites

- Read [chapter 01 — The Marketing Site as a Founding-Stage Surface](../01-marketing-site-surface.md) and [chapter 02 — Landing Page Hero and Conversion Pattern](../02-landing-page-hero-and-conversion.md) in full.
- A web browser.
- A plaintext editor.
- Three homepages open in tabs. The chapters name several live references — treat these as **candidates** that may have changed since authoring; pick whichever three remain live and span the hero-shape taxonomy:
  - **A demo-first hero** — e.g. [v0](https://v0.app/), [Replicate](https://replicate.com/), [OpenAI](https://openai.com/), [Claude](https://claude.com/product/overview). <!-- needs-research: confirm each URL is live at lab date -->
  - **A docs-first hero** — e.g. [Stripe](https://stripe.com/), [Resend](https://resend.com/), [Supabase](https://supabase.com/), [Anthropic's API platform](https://claude.com/platform/api). <!-- needs-research: confirm each URL -->
  - **A video-first hero** — e.g. [Linear](https://linear.app/), [Cursor](https://cursor.com/), [Granola](https://www.granola.ai/). <!-- needs-research: confirm each URL -->
- About 60 KB of disk for the deliverable. No `node_modules`.

## What you will produce

One file: `marketing-site-tear-down.md`, roughly 3–4 pages, with:

- **Page 1 — demo-first reference** decoded into the extraction matrix, with a keep / cut / forward-rule line.
- **Page 2 — docs-first reference** decoded the same way.
- **Page 3 — video-first reference** decoded the same way.
- A **synthesis** section naming the two things every page has in common and the two things the three pages disagree on.
- A **forward-rule library** — three verbatim-paste-able sentences you can drop into the critique memo for exercise 01 or your own marketing-site spec.

Optional stretch: a fourth page tear-down for a site that violates a specific chapter-01 pitfall (ghost-city blog, unknown-logo strip, empty `Enterprise` nav link), a footer-column audit against the chapter 01 inventory, or a mobile-viewport pass against each page.

---

## Steps

### Step 1 — Scaffold the file (~5 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-111-labs/lab-01 && cd ~/mod-111-labs/lab-01
touch marketing-site-tear-down.md
```

Paste the scaffold:

```markdown
# Marketing-Site Tear-Down — Three Live Homepages Decoded

Chapter references: `01-marketing-site-surface.md`, `02-landing-page-hero-and-conversion.md`.
Tear-down date: <YYYY-MM-DD>.

## Page 1 — <product name> (<hero shape>)

### Source
- URL:
- Hero shape (demo-first / docs-first / video-first):
- Target audience signal (developer / team / enterprise / consumer):

### Three visitor jobs — coverage pass
- Curious reader — above-the-fold answer to "what is this, is it for me":
- Evaluator — the scroll-length of evidence they need (API shape, security, pricing, customers):
- Forwarder — the per-topic URLs the page gives them (`/pricing`, `/docs/quickstart`, FAQ anchors):

### Hero
- Category pre-headline (if any):
- Headline (verb-forward? names the transformation? too generic?):
- Subhead (specific? lead with three adjectives? hedge with "the easiest way to..."?):
- Hero visual — shape and quality (live demo / code snippet / product recording / slideshow-anti-pattern):
- Primary CTA verb and destination:
- Secondary CTA verb and destination (exactly one? two? three?):

### Audience split
- Single-audience / dual-audience-two-CTAs / audience-split-from-nav / forced-modal-anti-pattern:
- Is there a visible `Enterprise` or `For Teams` pivot?  Does it lead somewhere real?

### Below-the-fold
- Feature band count (3–5 target) and headline shape (verb-forward vs. nouns-only):
- Social proof shape (logo strip / named testimonial / metric callout / omitted) and quality:
- FAQ present? Accordion? Deep-linkable? Covers the six founding-stage topics?

### Top nav + footer
- Top-nav links in order (Docs, Pricing, Changelog, Blog, Customers, Enterprise, Sign in):
- Footer columns and whether any are padded with placeholders:
- Week-one URLs linked in footer (per chapter 01's seven):
- Any ghost-city or empty-promise surfaces linked (per chapter 01 pitfalls):

### Keep / cut / forward-rule
- One thing I would keep:
- One thing I would cut:
- One-sentence forward rule for my own marketing site:

---

## Page 2 — <product name> (<hero shape>)
... same shape ...

## Page 3 — <product name> (<hero shape>)
... same shape ...

## Synthesis
- What all three pages have in common:
- Where the three pages disagree:

## Forward-rule library
1.
2.
3.
```

**Expected output:** `marketing-site-tear-down.md` scaffolded with three empty tear-down sections plus the synthesis and forward-rule library.

### Step 2 — Tear down Page 1: a demo-first reference (~15 min)

Open the demo-first reference page you picked. Read it top to bottom once before writing anything. Then fill each field in the scaffold.

Reference anchors from [chapter 02](../02-landing-page-hero-and-conversion.md):

- **Demo-first works when** the product has a single, legible interaction that produces a visibly surprising output in under five seconds, and the demo can run without an account.
- **Demo-first costs** — public endpoint cost-per-request budget, abuse mitigation (rate limits, Turnstile/hCaptcha, content filter), latency floor (one second or you lose the visitor), evergreen maintenance.
- **Anti-patterns to flag** — a demo that is really a slideshow, a demo that only works for a toy example the visitor cannot generalize from, a hero that pairs the demo with a second competing visual (hybrid-hero anti-pattern).

A strong shape (yours will differ in phrasing and the specific product):

```markdown
## Page 1 — v0 (demo-first)

### Source
- URL: https://v0.app/
- Hero shape: demo-first — in-page prompt-to-generated-UI widget.
- Target audience signal: designer + developer; React / shadcn / Tailwind ecosystem.

### Three visitor jobs — coverage pass
- Curious reader: types a prompt in the hero, sees a UI render in seconds — the product
  is shown, not described; the "what is this" lands in about three seconds.
- Evaluator: can read the generated code, inspect the component tree, see the stack
  (Next.js + Tailwind + shadcn), scroll to feature band for "what else does it do".
- Forwarder: can send the URL with "try the prompt yourself" and know the recipient
  will see the same first-second payoff.

### Hero
- Category pre-headline: "Generate UI with a prompt" (or similar — category + verb).
- Headline: verb-forward, names the transformation ("ship a UI in minutes").
- Subhead: specific — names the stack and the audience.
- Hero visual: live interactive prompt-and-output; latency is in the right band.
- Primary CTA: "Try v0" (or "Start free") — self-serve.
- Secondary CTA: exactly one — likely "View on GitHub" or "See examples".

### Audience split
- Single-audience: developer-and-designer-combined; no forced-choice modal.

### Below-the-fold
- Feature band: three to five verb-forward features under the hero.
- Social proof: logos of known teams using v0; no unknown-logo strip.
- FAQ: present on the pricing page more than the homepage.

### Top nav + footer
- Nav: Templates, Chat (product), Community, Enterprise, Pricing, Docs.
- Footer: four columns including Product / Resources / Company / Legal; no
  placeholder padding spotted.

### Keep / cut / forward-rule
- Keep: the live, latency-tight demo as the hero — the product does the explaining.
- Cut: the Community link in the top nav if the forum traffic cannot sustain it (test:
  does the linked surface look lived-in or ghost-city?).
- Forward rule: "A demo-first hero is only honest when the demo responds in under one
  second, works without an account, and the output is legible to the cold visitor in
  under five seconds — otherwise reach for video-first."
```

Write the Page 1 section in the shape above, using the live page as the source. Keep each field under two lines. The goal is scanability for a future reader, not completeness.

**Expected output:** Page 1 section fully filled in, with the URL, the hero shape, every one of the extraction blocks populated, and the keep / cut / forward-rule trailing lines.

### Step 3 — Tear down Page 2: a docs-first reference (~15 min)

Open the docs-first reference page you picked. Read it top to bottom once, then fill in the Page 2 section against the same scaffold.

Reference anchors from [chapter 02](../02-landing-page-hero-and-conversion.md):

- **Docs-first works when** the audience is developer-first, the API is the primary surface, and the API shape in the reader's language is the most-persuasive artefact.
- **Docs-first does not work when** the audience is non-developer — the snippet becomes clutter.
- **Signals to pay attention to that the demo-first page may not have**: tab-switcher between languages (`curl` / `python` / `node` / `typescript`), authenticity of the snippet (does it match the current SDK? is it runnable verbatim?), whether the primary CTA is "Get an API key" vs. "Read the docs", and whether the snippet links to the quickstart in the docs.

Emphases to pay attention to:

- **Snippet length** — six to twelve lines is the chapter's band; longer and the hero turns into a reading task.
- **Language tabs** — does the tab state persist? How many languages? Is each one tested?
- **Secondary CTA shape** — "View on GitHub" is a strong signal of seriousness for open-source products; "Book a demo" alongside "Get an API key" is the dual-audience shape from chapter 02.
- **Enterprise pivot** — is there a `For Teams →` or `Enterprise →` link visible in the hero or in the nav? Does it lead to a dedicated landing page (Shape 1) or is it a 400-word "contact us" (chapter 01's anti-pattern)?

**Expected output:** Page 2 section fully filled in, with the docs-first snippet shape, the language-tab behaviour, the CTA pair, the audience-split shape, and the forward-rule line.

### Step 4 — Tear down Page 3: a video-first reference (~15 min)

Open the third reference page you picked. Read it top to bottom once, then fill in the Page 3 section.

Reference anchors from [chapter 02](../02-landing-page-hero-and-conversion.md):

- **Video-first works when** the product's value comes from a multi-step flow, the "before" and "after" are both necessary to show, or a public demo surface is too expensive to ship.
- **Video-first anti-pattern** — a slideshow-with-voiceover is worse than no video; the visitor can tell the difference in three seconds.
- **Freshness cost** — the recording has to be re-shot every time the UI changes; commit to a cadence (monthly at launch) or the video rots fast at founding stage.

Emphases to pay attention to:

- **Is the video an actual product recording, or is it a slideshow?** The three-second test.
- **Is it soundless-safe?** Autoplay-with-sound is usually blocked; the hero must work muted.
- **Is the recording current with the product's shipped UI?** If the hero shows a UI version you cannot find in the product, the hero is stale.
- **Does the video loop or require a tap?** Autoplay-on-loop vs. tap-to-play is a design choice; both work; which did this site pick and why?

**Expected output:** Page 3 section fully filled in; the slideshow-vs-real-recording signal is explicit; the freshness-cost observation (does the video look fresh?) is noted; the forward-rule line names one deliberate choice from this page you would carry into your own video-first design.

### Step 5 — Synthesis (~10 min)

Fill in the **Synthesis** section at the bottom of the file.

**What all three pages have in common.** Expect to name:

- All three have a **sharp, verb-forward headline** of ten words or fewer, and a subhead that extends the headline with specifics.
- All three have **exactly one primary CTA** (not two, not three) and a single secondary CTA.
- All three lead with the **transformation the product delivers** (what you can now do), not the mechanism.
- All three ship a **footer with four columns of real surfaces** and no empty "Resources" dropdown.
- All three have a **category name** somewhere in the hero (pre-headline, nav subtitle, or subhead) so the visitor does not have to infer the category.

**Where the three pages disagree.** Expect to name:

- **Hero shape.** Each is tuned to the product (demo for single-interaction, docs for developer API, video for multi-step workflow); no two use the same shape, but each is defensible for its product.
- **Primary CTA verb.** "Start free" / "Get an API key" / "Try it now" / "Sign up" / "Get started" — the verb reveals the onboarding posture (self-serve vs. request-access), per chapter 02's archetypes.
- **Audience split.** Some ship Shape 1 (single homepage, enterprise pivot); some ship Shape 2 (audience-split from nav); none ship Shape 3 (single-audience only) when the business has two audiences — note which shape each page uses.
- **Feature-band shape.** Some use three features (focused product); some use five (multi-capability product); the shape reveals the product's scope.
- **Social proof.** Logo strip vs. named testimonial vs. metric callout vs. omitted — which did each page pick, and is it honest?
- **Changelog placement.** Is `/changelog` in the top nav, the footer only, or missing entirely?

Two to four bullets each is enough. The synthesis is where the three decoded homepages teach you the shape of a marketing site in general — which is the point.

**Expected output:** Synthesis section filled in with 2–4 bullets per side.

### Step 6 — Forward-rule library (~10 min)

Fill in the **Forward-rule library** at the bottom. Three verbatim-paste-able sentences — one per decoded page — you can drop into the exercise-01 critique memo or your own homepage spec.

Each sentence should be a **pastable design rule**, not a summary. The reader of the memo (founder, PM, GTM, incoming designer) should get, in one sentence, what pattern applies, why it applies, and the specific discipline that enforces it.

A strong shape (yours will differ):

```markdown
## Forward-rule library

1. **Demo-first hero.** A demo-first hero only works when the demo responds in under
   one second, runs without an account, and produces output the cold visitor can
   recognize in under five seconds; otherwise the hero is a toy that undersells the
   product and video-first is the honest alternative.

2. **Docs-first hero.** A docs-first hero ships six to twelve lines of a real,
   runnable, current-SDK code snippet in a tabbed language control, defaults to the
   reader's last-selected language, and pairs with a self-serve primary CTA ("Get an
   API key") plus exactly one secondary ("Read the docs" or "View on GitHub").

3. **Video-first hero.** A video-first hero is an actual product recording
   (not a slideshow, not a voiceover), soundless-safe, autoplayed on loop, re-shot on
   a committed cadence as the UI changes; a video-first hero without a re-shoot
   cadence rots within one product release and becomes an anti-trust signal.
```

Rules for writing yours:

- **Each snippet is one sentence (or one logical sentence with semicolons / em-dashes) and names: the hero shape, the surface rule, the specific discipline that enforces it.**
- **Each snippet is paste-able verbatim into a design memo or spec.** No references to "the designer", "the engineer", or "we" — just the rule.
- **Each snippet is specific enough to argue against a bad draft.** "The hero should be clear" is not a rule; "the demo must respond in under one second" is.

**Expected output:** Three forward-rule sentences, each pastable, each naming hero shape + surface discipline + enforcing detail.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three pages have every field in the extraction matrix populated. No blank cells. `N/A` is allowed where the chapter pattern genuinely does not apply (e.g., `/changelog` on a page that does not carry one) — but `N/A` is called out explicitly, not left blank.
- [ ] Every page names the URL, the hero shape, and the target audience signal.
- [ ] Every page has the three trailing lines: keep, cut, forward rule.
- [ ] The synthesis has 2–4 bullets per side (common and disagreement).
- [ ] The forward-rule library has three sentences, each paste-able as-is into a design memo.
- [ ] The whole file is under 4 pages of Markdown and reads in ~5 minutes.
- [ ] Every chapter-01 and chapter-02 anti-pattern you spotted on any page is reflected in that page's "cut" line (ghost-city blog, unknown-logo strip, slideshow-video, demo-slideshow, nav mirrors eng repo, waitlist on a self-serve product, two or three secondary CTAs, forced-audience interstitial, empty "Enterprise" link, "No open roles" careers page).
- [ ] The three forward-rule sentences would survive being pasted into a future spec without the author in the room to explain them.

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Tear down a fourth page**. Pick either (a) a site that hits a specific chapter-01 pitfall end-to-end (ghost-city `/blog`, unknown-logo strip, `/resources` catch-all dropdown with mostly-empty children) or (b) a developer-and-enterprise product whose homepage tries to serve both with one language (chapter 02's "lands with neither audience" failure). Decoding one failure mode end-to-end sharpens the pattern-recognition more than three "mostly-reasonable" pages alone. Flag the specific chapter-01 or chapter-02 anti-pattern it hits.
- **Footer-column audit.** Open the chapter-01 week-one URL inventory (`/`, `/pricing`, `/docs`, `/changelog`, `/security`, `/contact`, `/terms`, `/privacy`, `/dpa`) and verify each one is reachable from each page's footer. Note any site that is missing `/security` or `/dpa` — the enterprise champion opens those before the second conversation, and their absence is a trust-signal failure.
- **Mobile-viewport pass.** Resize the browser to 375 px and re-scan each of the three pages. Does the hero visual stack cleanly below the headline? Does the primary CTA become full-width? Does the nav collapse into a hamburger? Does the feature band stack vertically or try to force horizontal scroll? Add a short "mobile notes" paragraph to each page's section.
- **Pair cross-check.** If you can pair with another learner, each of you tears down the three pages independently and then compares. Where you disagree on the keep / cut / forward-rule is the lesson — one of you likely scored a hero shape differently, or one of you marked an anti-pattern as acceptable that the chapter says to cut.
- **Add the tear-down to your design-system docs.** Commit `marketing-site-tear-down.md` to `docs/design-decisions/` or similar. Reference the three forward-rule sentences from your own homepage spec. When a founder next forwards a competitor homepage with "why don't we do this?", the tear-down is the three-minute answer.

## What this lab is not

- **It is not [exercise 01](../exercises/exercise-01-landing-page-hero-and-conversion-pattern.md).** Exercise 01 **designs a full homepage** for your own (or a chosen reference) product — hero, feature band, social proof, FAQ, footer, in both themes and both widths, plus a 400–600 word critique memo. This lab **decodes three live pages on paper** and produces a reusable reference — no design file, no critique memo, no new surfaces. Doing both produces the tear-down (this lab) and one designed homepage (the exercise) that reinforce each other.
- **It is not a competitive-analysis deck.** The lab is not building a marketing comparison or a feature parity grid for sales enablement. The output is a design-literacy artefact that lives with the designer.
- **It is not brand-strategy work.** The lab does not critique the brand voice, logo, or type system on the three pages — those are [mod-106](../../mod-106-founding-stage-brand-identity/) territory. The lab critiques the **surface shape**: hero pattern, CTA pair, audience split, feature-band discipline, social proof honesty, FAQ coverage, footer sanity.
- **It is not a usability test.** The lab does not involve real users, user-recorded sessions, or think-alouds. The three pages are tear-down surfaces, not user-research subjects — [mod-102](../../mod-102-discovery-and-small-n-research/) covers five-session discovery patterns on an actual product.
- **It is not the homepage spec.** The lab produces three forward-rule sentences that go **into** the Design Rationale or Decisions section of a future homepage spec. The spec itself follows the [mod-108 handoff contract](../../mod-108-prototyping-with-ai-and-code-handoff/) pattern.
