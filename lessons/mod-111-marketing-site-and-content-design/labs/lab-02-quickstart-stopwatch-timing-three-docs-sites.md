# lab-02: Quickstart Stopwatch — Timing Three Live AI-SDK Quickstarts Against the Five-Minute Contract

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual. Requires free-tier API keys on **two of three** AI-SDK vendors (any that will issue a key without credit card or with a trivial free-tier credit) plus a fresh shell. **No production data is written anywhere.** Everything in this lab runs against vendor sandbox / free-tier endpoints; the deliverable is a stopwatched written report, not a shipped integration.

## Objective

Walk the published `/docs/quickstart` of **three live AI-SDK products** end-to-end — **install, auth, run first example, see output** — with a stopwatch, and produce one `quickstart-timing-report.md` that scores each quickstart against the six-clause contract from [chapter 03](../03-docs-and-dx-surface.md) (five-minute budget, copy-pasteable correct current code, single success criterion, no hidden environment assumptions, one next step, tested on a cadence). The deliverable is a crib sheet of **what worked**, **what broke**, and **what each failure teaches you about writing your own quickstart**.

This lab is the **quickstart-reading-and-testing muscle** for [chapter 03](../03-docs-and-dx-surface.md). Where [exercise 02](../exercises/exercise-02-docs-and-quickstart-ia.md) **designs the docs IA tree, the quickstart, an API reference page, a recipe, and the example-gallery index for your own product**, this lab **runs three real quickstarts with a stopwatch**, producing the lived evidence that the five-minute contract is a real contract and not an aspirational phrase. The exercise is the design deliverable; the lab is the three-walkthrough crib sheet that makes the subsequent quickstart you author tighter.

Doing this lab before exercise 02 means the exercise's "write the quickstart contract spec" step is grounded in observed drift (where the vendors broke the contract, how it felt, what the fix would have been). Doing it after reinforces the testing habit so your own quickstart gets re-tested every two weeks, not once at launch.

## Prerequisites

- Read [chapter 03 — The Documentation and DX Surface](../03-docs-and-dx-surface.md) in full, especially *The quickstart contract* section.
- A plaintext editor and a terminal.
- **A stopwatch** — your phone timer, `time` on the command line, or a browser stopwatch. You will time each step.
- **A fresh shell** — a new terminal window with no vendor env vars pre-set. (The point is to measure the published quickstart against a cold-start reader.)
- Node 18+ **or** Python 3.10+ installed. (You pick the language the quickstart offers; one is enough per vendor.)
- Three AI-SDK vendors open in tabs — pick any three that currently issue a free-tier API key without credit card or with a trivial credit. The chapters name several as references:
  - [Anthropic](https://docs.anthropic.com/) <!-- needs-research: confirm Anthropic docs URL at lab date -->
  - [OpenAI](https://platform.openai.com/docs) <!-- needs-research: confirm OpenAI docs URL -->
  - [Resend](https://resend.com/docs) <!-- needs-research: confirm Resend docs URL -->
  - [Stripe](https://docs.stripe.com/) <!-- needs-research: confirm Stripe docs URL -->
  - [Supabase](https://supabase.com/docs) <!-- needs-research: confirm Supabase docs URL -->
  - [Linear](https://linear.app/developers) <!-- needs-research: confirm Linear docs URL -->
  - [Vercel](https://vercel.com/docs) <!-- needs-research: confirm Vercel docs URL -->
  - **Your own product's quickstart** is also a valid pick for the third slot if it exists.
  - **Pick vendors whose free tier does not require a credit card** where possible; if a card is required, use it only on a vendor you already trust and set a spend cap in the dashboard.
- About 60 KB of disk for the deliverable. The temp code written during the walkthrough can be deleted afterwards.

## What you will produce

One file: `quickstart-timing-report.md`, roughly 3–4 pages, with:

- **Quickstart 1 — \<vendor\> \<language\>** — the four-step stopwatch log (install / auth / first call / see output), the observed pass-or-fail on each of the six contract clauses, one surprise, one fix proposal.
- **Quickstart 2 — \<vendor\> \<language\>** — same shape.
- **Quickstart 3 — \<vendor\> \<language\>** — same shape.
- A **contract scorecard** — one row per vendor, six columns (one per clause), each cell a pass/partial/fail with a one-line note.
- A **forward-rule library** — three verbatim-paste-able sentences you can drop into your own quickstart spec (for exercise 02 or your real product), each grounded in a specific break you observed.

Optional stretch: re-run one vendor's TypeScript quickstart after running the Python one (same vendor, different language) and note whether the two language-tabs are kept in sync; test a vendor's quickstart from scratch again two weeks later and note any drift.

---

## Steps

### Step 1 — Scaffold the file and pre-create the three accounts (~10 min)

Create the working directory and scaffold:

```bash
mkdir -p ~/mod-111-labs/lab-02 && cd ~/mod-111-labs/lab-02
touch quickstart-timing-report.md
mkdir -p vendor-1 vendor-2 vendor-3
```

Pre-create any accounts that need email verification **before** you start the stopwatch. The point of the stopwatch is to measure the chapter's five-minute contract, which assumes the reader already has an account (the quickstart's first sentence is "I have an account"). Pre-creating the accounts is not cheating — it is honouring the contract's starting point.

Paste the scaffold:

```markdown
# Quickstart Timing Report — Three Live Quickstarts Against the Chapter 03 Contract

Chapter reference: `03-docs-and-dx-surface.md` (The quickstart contract).
Walkthrough date: <YYYY-MM-DD>.

## Quickstart 1 — <vendor name> — <language>

### Source
- URL:
- Language picked (Python / TypeScript / Node / curl):
- Account status entering the lab (fresh / pre-created / existing):

### Stopwatch log (target: under 5 minutes total)
| Step | Target | Observed | Notes |
|------|--------|----------|-------|
| 1. Install | 30 s | | |
| 2. Auth (get key, export env var) | 30 s | | |
| 3. Run first call | 30 s | | |
| 4. See output | 5 s | | |
| **Total** | **~2 min working + reading** | | |

### Six-clause contract scoring
- (1) Five-minute budget: pass / partial / fail —
- (2) Copy-pasteable, correct, current code: pass / partial / fail —
- (3) Single success criterion stated and matched: pass / partial / fail —
- (4) No environment assumptions beyond stated: pass / partial / fail —
- (5) Exactly one next step at the bottom: pass / partial / fail —
- (6) Tested on a cadence (inferable from "last updated" or from drift observed): pass / partial / fail —

### One surprise
- (A specific thing you did not expect — a hidden dependency, a renamed method, a working
  Apple-pay-style wallet button inside the SDK response, a model-selection trap. Be
  concrete; this is the part of the report that teaches the most.)

### One fix proposal
- (What the vendor could change to move a partial or fail to a pass. Not a rewrite; a
  specific, scoped change — "add a 'requires Node 18+' line at the top" or "replace
  `and you're good to go` with 'You should see: `{\"id\": \"msg_...\"}`'".)

---

## Quickstart 2 — <vendor name> — <language>
... same shape ...

## Quickstart 3 — <vendor name> — <language>
... same shape ...

## Contract scorecard
| Vendor | 1. Budget | 2. Code | 3. Success | 4. Environment | 5. Next step | 6. Cadence |
|--------|-----------|---------|------------|----------------|--------------|------------|
| Vendor 1 | | | | | | |
| Vendor 2 | | | | | | |
| Vendor 3 | | | | | | |

## Forward-rule library
1.
2.
3.
```

**Expected output:** `quickstart-timing-report.md` scaffolded with three empty quickstart sections, three empty vendor directories, and the three pre-created accounts logged in on your browser.

### Step 2 — Walk Quickstart 1 with a stopwatch (~15 min)

Open the vendor's `/docs/quickstart` (or whatever the vendor's equivalent is called — "Get started", "Hello world", etc.; if the vendor has multiple quickstarts, pick the one the **top-level `/docs` page links to first** — the forwardable one).

**Before you start**:

- Clear any cached env vars: `unset OPENAI_API_KEY ANTHROPIC_API_KEY RESEND_API_KEY ...` (adjust for your vendor).
- Open the quickstart in a fresh browser tab; do not use an in-browser auto-fill of past keys.
- `cd vendor-1`.
- Start the stopwatch.

**Walk the quickstart**:

1. Follow the published steps **verbatim**. Do not use docs you already know; use only what the quickstart shows. If the step says `pip install <foo>`, run exactly that; if the step shows an API key placeholder `sk_test_...`, use the real key the quickstart provisioning page just gave you. **Pin each of the four sub-steps' observed times**: install, auth, first call, see output.
2. If a step fails — a `ModuleNotFoundError`, a 401, a 404, a "method does not exist" — **log the failure, then keep going** by reading around the quickstart (the reference, a recipe, Stack Overflow). The point is to measure what a careful reader does when the quickstart breaks the contract, not to abandon the walk.
3. Stop the stopwatch when the quickstart's stated success criterion is matched **on your screen**. If the criterion is vague ("and you're good to go"), stop when the first non-trivial output lands.

Reference anchors from [chapter 03](../03-docs-and-dx-surface.md):

- **Clause 1 — five-minute budget**: install (30 s), auth (30 s), run first example (30 s), see output (5 s) — roughly two minutes of working + three minutes of reading. If total is > 5 minutes, log a fail; if > 10 minutes, log a double-fail.
- **Clause 2 — copy-pasteable, correct, current code**: did every code block run verbatim? Was any method signature out of date vs. the published SDK version? Was the code tabbed between languages, and did the language you picked work?
- **Clause 3 — single success criterion**: does the quickstart end at a specific observable output, or does it trail off with "and you're good to go"?
- **Clause 4 — no environment assumptions beyond stated**: did the quickstart require `pnpm`, a GPU, a specific shell, billing enabled, a particular region, or a permission scope without saying so?
- **Clause 5 — one next step at the bottom**: exactly one CTA? Or a menu of eight?
- **Clause 6 — tested on a cadence**: is there a visible "last updated" date, a "quickstart tested against SDK v0.X.X" footer, or (indirectly) evidence of drift suggesting it was not tested recently?

**Expected output:** Quickstart 1 section fully filled in — stopwatch log with observed times per step, six contract-clause scores with one-line evidence per clause, one surprise, one fix proposal.

### Step 3 — Walk Quickstart 2 with the same discipline (~15 min)

Repeat Step 2 for the second vendor. Same fresh shell (new `unset`, fresh `cd vendor-2`, fresh stopwatch). Same walk-the-published-steps-verbatim discipline.

Emphases to pay attention to that Vendor 1 may not have had:

- **The language-tab behaviour**. Does the vendor tab between `curl` / `python` / `node` / `typescript`? Is the tab state persistent as you scroll? Did the tab you picked actually work, or was the Python code "mostly right" and the TypeScript the one the team actually tests?
- **The auth surface**. Did the quickstart link to the dashboard page where you create the API key, or did it leave you to find it? Was the env-var name consistent between the dashboard copy and the code block?
- **The first-call response shape**. Did the response match what the quickstart promised? Did it include any fields that are not documented on the reference page?
- **The error handling**. If the first call failed (rate-limited, bad model name, region mismatch), was the error message actionable? Did the quickstart anticipate the error?

**Expected output:** Quickstart 2 section fully filled in.

### Step 4 — Walk Quickstart 3 with the same discipline (~15 min)

Repeat for the third vendor. By now you have a rhythm; keep the stopwatch going, keep the notes concrete.

Emphases to pay attention to that Vendors 1 and 2 may not have had:

- **The quickstart-to-next-step hand-off**. Does the bottom link to exactly one next recipe, or to a menu? Does the recipe actually extend the quickstart's result, or is it an unrelated topic?
- **The published vs. shipped SDK version**. Run `pip show <sdk>` or `npm list <sdk>` after the install. Compare the installed version to the one the quickstart claims it was tested against (if it says).
- **The forwarder test**. Could you have sent only the quickstart URL to a colleague with no additional context and expected them to succeed? Or did your walk rely on a second tab (the reference, a Stack Overflow, the dashboard)?

**Expected output:** Quickstart 3 section fully filled in.

### Step 5 — Fill in the contract scorecard (~10 min)

Compile the three quickstarts' per-clause scores into the scorecard table. One row per vendor, six columns (one per contract clause), each cell a pass / partial / fail with a one-line note.

A strong shape (yours will differ by vendor):

```markdown
## Contract scorecard

| Vendor | 1. Budget (≤5 min) | 2. Code (correct, current) | 3. Success criterion | 4. Environment | 5. Next step | 6. Cadence |
|--------|--------------------|-----------------------------|----------------------|----------------|--------------|------------|
| Vendor 1 | pass (3m14s) | pass | pass — "prints a one-paragraph summary" matched | partial — assumed `pip` not `pipx` | pass — one link to the streaming recipe | partial — no "last tested" footer but no drift observed |
| Vendor 2 | fail (7m42s) | partial — TS tab worked; Python tab referenced a method renamed in v2.0 | fail — "and you're good to go" | fail — assumed billing enabled; got 402 | fail — eight next steps listed | fail — Python example last tested against v1.4 per git blame; shipped SDK is v2.1 |
| Vendor 3 | pass (4m05s) | pass | pass — exact JSON blob matched | pass — explicit "Node 18+" line at the top | pass — one next step | pass — footer reads "Quickstart tested 2026-11-03 against @vendor/sdk v0.14.2" |
```

**Expected output:** Scorecard filled in for all three vendors across all six clauses. At least one fail or partial somewhere on the table (the three quickstarts will almost never all pass all six; the chapter is honest about this).

### Step 6 — Forward-rule library (~10 min)

Fill in the **Forward-rule library** at the bottom. Three verbatim-paste-able sentences — each grounded in a specific break or pass you observed — you can drop into your own `/docs/quickstart` spec (for exercise 02 or your real product).

Each sentence should be a **pastable design rule**, not a summary. The reader of your eventual quickstart spec (DX engineer, next hire, future you in six months) should get, in one sentence, what pattern applies, why it applies, and the specific discipline that enforces it.

A strong shape (yours will differ by what you observed):

```markdown
## Forward-rule library

1. **Single success criterion, matched on the reader's screen.** The last step of the
   quickstart reads: "You should see — `<the exact plausible output>`" and the output
   the reader sees in their terminal matches the one in the docs, character-for-character;
   "and you're good to go" is a quickstart-failure that cost vendor 2 a verifiable
   seven-minute walk because the reader cannot tell whether they succeeded.

2. **No environment assumptions beyond stated.** The quickstart page opens with a
   short "Requirements" block naming the Node / Python version, the package manager,
   the billing state, and the region; any assumption not in that block routes around
   itself for the quickstart's duration — vendor 2's 402 on step 3 was an invisible
   "billing enabled" assumption that cost the whole walk.

3. **Quickstart tested on a cadence, footer-dated.** Every quickstart ends with
   "Quickstart tested YYYY-MM-DD against `<sdk>` v`<version>`"; the test is a fresh
   shell and a fresh account; drift between the footer date and the shipped SDK
   version is the DX engineer's (or Founding Designer's, pre-hire) first-responder
   bug — vendor 3's footer-date discipline was the single biggest positive signal of
   the three quickstarts, and vendor 2's absence of it predicted the broken Python tab.
```

Rules for writing yours:

- **Each snippet is one sentence (or one logical sentence with semicolons) and names: the contract clause, the surface rule, the specific discipline that enforces it, with a concrete observation from the walk.**
- **Each snippet is paste-able verbatim into a quickstart spec.** No references to "the designer", "the DX engineer", or "we" — just the rule.
- **Each snippet names a vendor-observed break or pass.** "The quickstart should be clear" is not a rule; "vendor 2's 402 on step 3 was an invisible 'billing enabled' assumption" is.

**Expected output:** Three forward-rule sentences, each pastable, each grounded in a specific contract-clause observation from the walk.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three quickstarts have the full stopwatch log, the six-clause scoring, one surprise, and one fix proposal.
- [ ] Observed step times are real numbers from the stopwatch, not estimates.
- [ ] The scorecard has 18 cells filled in (3 vendors × 6 clauses) with one-line evidence per cell.
- [ ] At least one fail or partial is on the table — the three quickstarts are not all green.
- [ ] The forward-rule library has three sentences, each paste-able as-is into a future spec, each grounded in a vendor-observed break or pass.
- [ ] The whole file is under 4 pages of Markdown and reads in ~5 minutes.
- [ ] No API keys or secrets are pasted anywhere in the deliverable. If you accidentally pasted `sk_test_...` or a real key, redact it before saving.
- [ ] The vendor-1 / vendor-2 / vendor-3 temp directories are either deleted or scrubbed of secrets. (`rm -rf vendor-1 vendor-2 vendor-3` is fine.)

If any checkbox fails, go back and tighten before counting the lab complete.

---

## Stretch

- **Re-walk one vendor's other language tab.** Pick the vendor that offered both Python and TypeScript; walk the quickstart again in the second language from a fresh shell. Are the two tabs kept in sync? Does one shaded "works" while the other has a renamed method or a missing import? This is the single most common chapter-03 "copy-pasteable, correct, current code" break — the lead language is tested, the other is not.
- **Re-walk one vendor two weeks later.** Put a two-week reminder on your calendar. Walk the same vendor's quickstart again from a fresh shell. Any drift? New package version, renamed method, different auth flow, different first-call response shape. The two-week-cadence test from the chapter is the operational discipline; experiencing the drift between runs is the lesson.
- **OpenAPI spec vs. reference-page drift.** Pick one vendor that publishes its OpenAPI spec. Compare the parameters on a specific endpoint between the spec (`/openapi.json` or similar) and the human-written reference page. Note where the human page is ahead, behind, or diverging. This is the chapter-03 "auto-generated reference is cheaper to keep in sync but has a worse default readability" trade-off in practice.
- **Changelog cross-check**. Pull up each of the three vendors' `/changelog` (or equivalent). Does the changelog reflect the version your quickstart landed on? Is the changelog hand-edited and flat-voiced (chapter 03's shape), or is it a per-PR dump? Add a short "changelog notes" line to each vendor's section.
- **Add the report to your docs-decisions archive.** Commit `quickstart-timing-report.md` to `docs/decisions/` or similar. Reference the three forward-rule sentences from your own quickstart spec. When a founder next says "our quickstart is fine, we don't need to re-test it", the report is the ten-minute answer.
- **Pair cross-check.** If you can pair with another learner, each of you walk the same three vendors independently. Where your observed times diverge is interesting — the chapter's five-minute budget is a median target, not a floor; a walk that takes you 4m and your pair 9m on the same vendor usually means the walk requires background the quickstart failed to state (a Node version, a region, a billing posture).

## What this lab is not

- **It is not [exercise 02](../exercises/exercise-02-docs-and-quickstart-ia.md).** Exercise 02 **designs the full docs IA tree, a complete quickstart page in two languages, one API reference page, one recipe, the example-gallery index, and a quickstart-contract spec** for your own product. This lab **walks three live vendors' quickstarts with a stopwatch** and produces a reusable crib sheet — no design file, no IA tree, no new content. Doing both produces the timing report (this lab) and one designed quickstart (the exercise) that reinforce each other.
- **It is not a vendor comparison for purchase decisions.** The lab is not building a "which AI SDK should we standardize on" matrix. The output is a design-literacy artefact about the quickstart surface, not a procurement deliverable.
- **It is not a security or correctness audit of the vendors.** If a quickstart fails, the right output is a forward-rule for your own writing, not a GitHub issue filed against the vendor (unless you want to, which is kind).
- **It is not a reference-site tear-down.** The lab tests the quickstart surface only. The full API reference, the recipe surface, the example gallery, the changelog — those are separate tear-downs; [lab-03](lab-03-seo-and-og-baseline-audit-of-a-live-site.md) covers one of them (`/changelog` as part of the broader SEO/OG surface) and the rest live in future labs or are researched via [exercise 02](../exercises/exercise-02-docs-and-quickstart-ia.md).
- **It is not a usability test.** The stopwatched walk is a surface-audit, not a user-research session. [mod-102](../../mod-102-discovery-and-small-n-research/) covers five-session discovery patterns on an actual product; this lab is the one-person "can the published contract survive a careful reader".
- **It is not the quickstart spec.** The lab produces three forward-rule sentences that go **into** the Quickstart Contract section of your own docs spec. The spec itself is the exercise-02 deliverable.
