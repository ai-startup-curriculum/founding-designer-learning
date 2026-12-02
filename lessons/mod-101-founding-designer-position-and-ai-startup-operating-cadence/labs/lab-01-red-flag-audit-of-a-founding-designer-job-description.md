# lab-01: Red-Flag Audit of a Founding Designer Job Description

**Estimated duration:** 60–75 minutes

**Mode:** Guided, hands-on, individual (can be run in a pair for cross-check).

## Objective

Practise applying chapter 01's level-ladder framing and red-flag checklist to a **real, externally-authored** Founding Designer job description, and produce a short reviewer's memo that names the role's actual level, scope drift, and the specific peer owners the JD is implicitly asking the designer to absorb.

This lab is the *reader* companion to [exercise-01](../exercises/exercise-01-role-scope-and-deferral-contract.md), which writes your own scope-and-deferral contract. The exercise builds; this lab reads. The two use the same chapter but exercise distinct muscles.

## Prerequisites

- Read chapter 01 — [The Founding Designer on the Level Ladder](../01-role-on-the-level-ladder.md).
- Skim chapter 05 — [Reconciling PM-Shaped Work Before a PM Is Hired](../05-pm-overlap-and-reconciliation.md), especially the audit table.
- A real, currently-live-or-recently-closed Founding Designer / "Design Lead at seed startup" / "First Designer" job description. Pull it from a public listing (Read.cv, Wellfound, LinkedIn, company careers pages). Do not use your own employer's listing.
- A plaintext editor and a terminal. All deliverables are a single Markdown file.

## What you will produce

One file: `jd-audit-<company-slug>.md`, roughly 400–600 words, structured per the steps below. Suitable to share with a peer Founding Designer or to attach to your own notes before taking a first-round call.

---

## Steps

### Step 1 — Capture the raw JD (5 min)

Create a working directory for this lab and save the job description as a local file so you can mark it up offline.

```bash
mkdir -p ~/mod-101-labs/lab-01 && cd ~/mod-101-labs/lab-01
touch jd-raw.md jd-audit.md
```

Open `jd-raw.md` and paste the JD verbatim. Note the URL and the capture date at the top:

```markdown
# [Company Name] — Founding Designer JD
Source: <url>
Captured: YYYY-MM-DD

---

<paste JD here>
```

**Expected output:** `jd-raw.md` contains the JD with a source link and a capture date.

### Step 2 — Place the role on the level ladder (10 min)

Open `jd-audit.md` and start the audit. The first section places the role against chapter 01's level ladder. Copy this template into `jd-audit.md`:

```markdown
# JD audit — [Company Name]

## 1. Level placement
- Family: [AI Startup / AI Workforce / AI Engineering / AI Governance / unclear]
- Advertised level: [IC / Lead / Head of … / unclear]
- Chapter-01 level implied by the JD body: [10 / 25 / 30 / 40 / 50+]
- Match or mismatch: [match / mismatch — explain in one sentence]
```

Fill it in by comparing the JD to chapter 01:

- If the JD says "report to the Head of Design," the implied level is a product-design IC inside an existing design org (not a level-30 Founding Designer).
- If the JD says "you will own design end-to-end from day one," that is consistent with level 30.
- If the JD says "define the design-org structure and hire a team of 5," that is level 40+ (or Head of Design at level 50+) wearing level-30 clothes.

**Expected output:** Section 1 of `jd-audit.md` filled in. If the family is not clearly AI Startup, name that drift; the rest of the audit still runs but the calibration changes.

### Step 3 — Audit against the six red-flag signals (15 min)

Chapter 01 names six red-flag signals. Walk them one at a time. Add this table to `jd-audit.md`:

```markdown
## 2. Red-flag signals
| # | Signal (chapter 01) | Present in this JD? | Evidence quote | Severity |
|---|---|---|---|---|
| 1 | "We need someone to own design, product, and engineering at MVP" | | | |
| 2 | "You will report to the Head of Design" | | | |
| 3 | "We just need the pixels — the PM will drive discovery" | | | |
| 4 | "Can you also pick the pricing tiers?" | | | |
| 5 | "Can you sit in on the Series A pitch and own the deck?" | | | |
| 6 | "We don't need a design system yet — just ship Figma files for each feature" | | | |
```

For each row:

- Scan the JD for a phrase or responsibility that maps to the signal. Paraphrasing in the JD still counts — e.g., "wearing many hats across product, growth, and engineering" maps to signal 1.
- In the "Evidence quote" column, paste the specific sentence(s) from the JD.
- Score severity on a 3-point scale: `low` (soft language, likely negotiable), `medium` (named as a deliverable, not an aspiration), `high` (named as a hiring criterion or a thing the role will own).

**Expected output:** A six-row table where each row is either marked `no — not present` or has an evidence quote + severity. If three or more rows are `medium` or `high`, the JD is describing a role that chapter 01 would say does not fit the Founding Designer definition.

### Step 4 — Name the implicit peer owners (10 min)

Every red-flag item points at a peer curriculum that the JD is implicitly asking the designer to absorb. Add a short section that names them, using the "What the peers own" table from chapter 01 as the lookup:

```markdown
## 3. Implicit peer absorption
For each medium/high red flag in section 2, name the peer who should own it:

- Red flag [#]: [e.g. "pricing tiers"] → owner: `startup-product-gtm-curriculum` (peer, level 30). Interface: Founding Designer designs the pricing page and usage-meter UI; GTM picks the numbers.
- …
```

Reference specifically:

- `founder-ceo-curriculum` for narrative, deck content, fundraising.
- `cto-curriculum` for engineering architecture, model choice, infra.
- `startup-product-gtm-curriculum` for pricing strategy, growth loops.
- `ai-risk-engineer-learning` for safety / guardrail backend.
- `ai-privacy-engineer-learning` for consent / data-use backend.
- `cpo-curriculum` (level 40) for roadmap-as-artifact ownership.

**Expected output:** Section 3 names a peer owner for every medium/high red flag, with the chapter-01 interface language ("you design X, they decide Y").

### Step 5 — Write the recommendation (10 min)

Close the audit with a two-paragraph recommendation. Add:

```markdown
## 4. Recommendation
- Take-the-call / clarify-before-call / pass: [one of the three]
- If clarify-before-call: list the 2–4 specific questions you would ask to re-level the role in the first conversation.
- If take-the-call: name the one surface you would ask the hiring manager to walk through live to confirm the JD matches what they will actually ask of you.
- If pass: name the single factor that disqualified the role (level mismatch, scope absorption, or a different family entirely).
```

Rules of thumb (not hard rules):

- Zero red flags present → `take-the-call`.
- 1–2 medium red flags → `clarify-before-call` is usually correct.
- 3+ medium red flags, or any `high` severity on signals 1, 2, or 3 → `pass` or very hard `clarify-before-call`.

**Expected output:** A decision + the specific questions or confirmations that follow from it.

### Step 6 — Sanity check against chapter 05 PM overlap (10 min)

The JD may be silent about PM-shaped work but imply you will carry it. Add a final short section:

```markdown
## 5. PM-shaped work audit (chapter 05)
- Does the JD mention a PM on staff? [yes / no / unclear]
- If no: list PM-shaped surfaces the JD asks you to own that chapter 05 says a Founding Designer *carries* pre-PM-hire (discovery, opportunity mapping, lightweight PRDs, prioritisation inputs, funnel instrumentation).
- List any PM-shaped surfaces the JD asks you to own that chapter 05 says should stay with the CEO (pricing / positioning / model-selection / investor communication). These are second-order red flags.
```

**Expected output:** A clear statement of which PM-shaped work you would be carrying by default in this role, and whether any of it is the kind chapter 05 says to route to the CEO.

### Step 7 — Checkpoint (5 min)

Re-read the completed `jd-audit.md` end-to-end. Verify:

- [ ] Section 1 names a specific chapter-01 level, not "ish."
- [ ] Section 2 is a complete 6-row table with evidence quotes for any row marked present.
- [ ] Section 3 cites peer curricula by name for every medium/high red flag.
- [ ] Section 4 ends in a single verb (`take`, `clarify`, `pass`).
- [ ] Section 5 distinguishes PM-shaped work you *would* carry from PM-shaped work you *should route* to the CEO.
- [ ] The whole document is under one page. If it is longer, you are quoting the JD too much; cut.

If any checkbox fails, go back and tighten before you count the lab as complete.

---

## Stretch

- Run the lab a second time against a JD you consider clearly *healthy* (ideally one you already respect). Note where the red-flag signals come up empty — the lab calibrates your eye through contrast as much as through finding problems.
- Pair up with a peer Founding Designer and swap JDs + audits. Ask them to name the single sentence in your audit that is most ambiguous and rewrite it.
- Keep a running folder of audits over a quarter and look for pattern drift — specific companies, specific recruiters, specific stages tend to produce specific red-flag clusters.

## What this lab is not

- It is not a decision aid about whether to join a specific company. Compensation, equity, mission, team, and timing are not in scope here.
- It is not exercise 01. Exercise 01 writes your own contract. This lab reads someone else's offer.
- It is not a rewrite of the JD. If you want to propose one, do it after the audit and clearly separate the two artifacts.
