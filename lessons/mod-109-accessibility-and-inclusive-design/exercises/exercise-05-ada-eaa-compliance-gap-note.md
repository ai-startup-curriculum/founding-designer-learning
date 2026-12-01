# exercise-05: ADA / EAA Compliance Gap Note

**Estimated effort:** 1 hour

## Objective

Produce a **compliance gap note** — a one-page internal document — that states your product's current posture against the ADA (US) and the European Accessibility Act (EU) legal baselines from [chapter 05](../05-ada-and-eaa-legal-baseline.md), names the gaps, and sets the remediation plan with owners and dates.

The note is the artefact a founder, a counsel, or an enterprise-sales lead can read and come away with an accurate picture. It is also the raw material for the first-pass VPAT / ACR and the Accessibility Statement.

## Prerequisites

- Read [chapter 05 — The Legal Baseline](../05-ada-and-eaa-legal-baseline.md).
- Completed [exercise 01](exercise-01-wcag-22-aa-journey-audit.md) and [exercise 03](exercise-03-wave-and-axe-scan-and-triage.md) — you need an inventory of current accessibility findings to be honest in the note.
- Awareness of **where your product is sold** — US only, EU included, enterprise vs consumer, federal procurement in scope or not.
- Access to the current [VPAT 2.5 template from ITI](https://www.itic.org/policy/accessibility/vpat) <!-- needs-research: confirm URL and version -->.

## Problem statement

The founder is in a sales conversation with an enterprise customer in Germany. The customer's procurement team asks "are you EAA-compliant?" The founder needs an answer they can give in good faith, and you need the backup document that supports it. This exercise is building that document before the question arrives.

The specific question: **what is the honest state of our product against the legal accessibility baselines in our go-to-market geographies, and what is the dated, owned plan to close the gaps?**

A standing disclaimer: this exercise is designer-literacy, not legal advice. **The note should be reviewed by counsel before any commitment is made to a customer, regulator, or public audience.**

## Requirements

### Part 1 — scope the geographies (~10 min)

Determine which legal regimes apply:

- **US — ADA Title III** (private sector public-accommodation web). Applies if any users are in the US.
- **US — ADA Title II** (state / local government). Applies if you sell to or process data for US state / local government entities.
- **US — Section 508** (federal procurement). Applies if you sell to US federal agencies or federal contractors.
- **EU — European Accessibility Act (EAA)**. Applies to private-sector digital products / services sold into the EU in-scope sectors (e-commerce, banking, communications, media, transport, terminals) effective 28 June 2025 <!-- needs-research: confirm -->.
- **UK — Equality Act 2010** <!-- needs-research: confirm applicability of UK Equality Act 2010 to web accessibility and whether statutory guidance exists --> and the [UK Public Sector Bodies (Websites and Mobile Applications) Accessibility Regulations 2018](https://www.legislation.gov.uk/uksi/2018/952/contents/made) <!-- needs-research: confirm --> for public-sector sales.
- **Other jurisdictions** — Canada (AODA in Ontario, ACA federally), Australia (DDA), etc. Add as go-to-market reaches.

Write the scoping paragraph:

```markdown
## Scope
- Product: Example AI, web application at app.example.com + marketing site
  at example.com.
- Users: US (primary), EU (growing), UK (small).
- Sales motion: self-serve + enterprise. Enterprise deals in US and EU
  include procurement questionnaires that require VPAT / ACR.
- No current federal government sales.
```

### Part 2 — state current posture (~15 min)

For each applicable regime, state the current conformance posture. Be honest; use the Partially Supports / Does Not Support vocabulary.

Example:

```markdown
## Current posture

### WCAG 2.2 Level AA (operating standard; satisfies ADA, EAA, Section 508)
- Status: Partially Supports.
- Covered: WCAG 2.2 AA floor for product login, dashboard, chat interface,
  and marketing homepage / pricing. All automated-audit Critical and
  Serious resolved as of <date>.
- Known gaps (Partially Supports):
  - 1.4.3 Contrast — `--color-text-muted` sits at 3.9:1 on dark background
    in two settings-page surfaces. Remediation ticket A11Y-21; targeted
    for v1.4 (end of Q1).
  - 2.5.7 Dragging Movements — Kanban board has no keyboard alternative
    yet for reordering cards. Remediation ticket A11Y-42; targeted for
    v1.5.
  - 1.2.5 Audio Description — product demo video on homepage lacks audio
    description for visual-only content. Remediation ticket A11Y-33;
    targeted for Q2.

### ADA Title III (US)
- Operating to WCAG 2.2 AA as the de facto standard.
- No current litigation or demand letters.

### European Accessibility Act (EU, effective 28 June 2025)
- In-scope sectors: not primarily in-scope (we are not e-commerce,
  banking, communications, media, transport, or terminals). Counsel
  review pending to confirm scope status.
- Operating to WCAG 2.2 AA, which exceeds EN 301 549's current WCAG 2.1
  AA reference.

### Section 508
- Not currently selling to federal; operating to WCAG 2.2 AA preemptively.

### UK Equality Act 2010
- Operating to WCAG 2.2 AA; counsel review for UK public sector pending.
```

### Part 3 — identify the gaps and remediation plan (~15 min)

A gap is any Partially Supports / Does Not Support item that is not yet remediated. Group by:

- **Fix-this-sprint** gaps (Critical / Serious findings).
- **Fix-this-quarter** gaps.
- **Deferred-to-Series-A-readiness** gaps (third-party audit, user research with disabled users, additional ATs).

For each gap:

- Short description.
- WCAG criterion (if applicable).
- Owner (person, not team).
- Target date.
- Ticket reference.
- Status.

Example:

```markdown
## Gaps and remediation

| # | Description | WCAG | Owner | Target | Ticket | Status |
|---|-------------|------|-------|--------|--------|--------|
| 1 | muted-text contrast below 4.5:1 in dark theme | 1.4.3 | @designer | 2027-01-31 | A11Y-21 | in progress |
| 2 | Kanban board: no keyboard alternative for drag-to-reorder | 2.5.7 | @engineer | 2027-02-28 | A11Y-42 | planned |
| 3 | homepage demo video: no audio description | 1.2.5 | @designer | 2027-03-31 | A11Y-33 | planned |
| 4 | third-party accessibility audit | — | @founder | 2027-06-30 | A11Y-SA-01 | deferred to Series A readiness |
| 5 | user research session with blind / low-vision user | — | @designer | 2027-06-30 | A11Y-SA-02 | deferred to Series A readiness |
```

### Part 4 — the Accessibility Statement and VPAT pipeline (~10 min)

State the current status of the two public-facing artefacts:

```markdown
## Public artefacts

- **Accessibility Statement**: live at example.com/accessibility.
  Last reviewed: <date>. Next review: quarterly (end of Q1 2027).
  Contact: accessibility@example.com. SLA: 5 business days to acknowledge,
  30 days to respond with remediation plan.

- **VPAT / Accessibility Conformance Report**: self-assessed, version 1.0,
  dated <date>. Based on WCAG 2.2 AA. Available on request at
  accessibility@example.com. Third-party ACR deferred to Series A readiness.
```

### Part 5 — review and route (~10 min)

- **Review the note with counsel** — or at minimum, flag to the founder that counsel review is the next step before any commitment on the back of this document.
- **Save the note at `docs/legal/accessibility-gap-note-<date>.md`** in the repo (or wherever legal-adjacent docs live).
- **Set a quarterly review reminder** so this document stays current. The gaps change; the posture changes; the regimes evolve.

## Starter guidance

- **Honesty is the only safe default.** A note claiming full conformance that the audit from exercise 03 contradicts is worse than no note. Procurement teams read these; counsel reads these; truth-telling matters.
- **"Partially Supports" with a remediation plan is a professional posture.** It is what mature companies' VPATs look like. Aiming for "Supports" on every row of the first VPAT is unrealistic; aiming for honest "Partially Supports" with dated remediation is the credible target.
- **Dates with owners, not dates alone.** An unowned date is a date that will slip.
- **Counsel is cheap compared to lawsuits.** An hour of counsel review of this note costs less than ten minutes of the lawsuit it prevents.
- **Do not cite specific legal interpretations without counsel review.** Scope-of-law statements ("the EAA does / does not apply to us") should be either confirmed with counsel or flagged as "pending counsel review".
- **Operating to WCAG 2.2 AA simplifies everything.** 2.2 AA is above 2.1 AA (EAA / EN 301 549 reference), above 2.0 AA (current Section 508), and above the de facto Title III floor. One standard, multiple regimes satisfied.
- **If the product has a native mobile app** (iOS / Android) in addition to web, the note should name that app too. ADA Title II explicitly covers mobile apps; EAA likewise. Mobile ATs (VoiceOver on iOS, TalkBack on Android) have their own gaps.

## Acceptance criteria

The exercise is complete when:

- A gap note exists at `docs/legal/accessibility-gap-note-<date>.md`.
- The scope paragraph names applicable regimes clearly.
- Current posture is stated per regime, honestly, with Partially Supports / Does Not Support language.
- Gaps are enumerated with WCAG criteria, owners, target dates, tickets, and status.
- Public artefacts (Accessibility Statement, VPAT / ACR) status is named.
- Counsel-review plan is explicit (even if the review has not yet happened).
- A quarterly review cadence is set.

## Stretch goals

- **Draft the first-pass VPAT 2.5 INT.** Using the ITI template, fill every WCAG success criterion row based on the audit findings. 1–2 hours for a founding-stage product. Routes to counsel for review.
- **Draft the Accessibility Statement.** Use the [WAI statement generator](https://www.w3.org/WAI/planning/statements/) <!-- needs-research: confirm URL -->. Publish at `/accessibility`. 30 minutes.
- **Map your contracts.** If existing customer contracts have accessibility clauses or SLAs, catalogue them. If they conflict with the gap note's posture, flag to the founder immediately.
- **Build the enterprise-security-questionnaire answer bank.** For each of the six questions in [chapter 05](../05-ada-and-eaa-legal-baseline.md), draft a crisp answer referencing the VPAT and the gap note. Sales-readiness in a week.
- **Monitor the regulatory environment.** Set a monthly alert for ADA Title III rulemaking developments, EAA enforcement guidance, and EN 301 549 updates. The landscape is actively evolving in 2026–2027.
- **Compare the gap note against a competitor.** Pull a competitor's public Accessibility Statement and VPAT; where they claim "Supports" and you claim "Partially Supports", understand the gap honestly. Where they claim nothing, note that too.
