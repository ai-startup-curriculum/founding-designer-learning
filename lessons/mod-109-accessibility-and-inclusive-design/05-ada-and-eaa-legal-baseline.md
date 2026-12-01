# The Legal Baseline — ADA, the European Accessibility Act, and the Enterprise Procurement Reality

## Why this chapter

A founding designer at an AI startup is not a lawyer and should not be making legal decisions unassisted. But they are the first person in the company who will be asked, on an enterprise sales call or in an RFP, **"is your product accessible?"** — and the answer "yes" has load-bearing legal and commercial consequences that every founding designer should understand well enough to answer honestly and not accidentally over-commit.

This chapter frames the legal baseline founding-stage startups selling into enterprise must clear, with specific focus on:

- **The Americans with Disabilities Act (ADA)**, the dominant US web-accessibility legal framework.
- **The US DOJ 2024 ADA Title II rule**, which cites WCAG 2.1 AA as the specific technical standard for state and local government and — more consequential for most startups — sets the tone for the private-sector case law.
- **The European Accessibility Act (EAA)**, effective **28 June 2025**, which covers private-sector digital products sold in the EU and references a WCAG-aligned standard.
- **Section 508**, the US federal procurement standard.
- **The VPAT / ACR** as the document that translates all of the above into a sales artefact.

The chapter is **non-legal advice**. It is designer-literacy on the regulatory environment, so you can read the enterprise-security questionnaire, write the honest VPAT, and know when to escalate to counsel.

A standing disclaimer: law and regulation change; enforcement actions evolve; specific thresholds and deadlines get updated. **Verify every date, citation, and standard with an attorney before relying on it for a commercial commitment**. The `needs-research` markers throughout this chapter flag the specific items to confirm.

## The ADA — the US web-accessibility frame

### What the ADA is

The [Americans with Disabilities Act of 1990](https://www.ada.gov/) <!-- needs-research: confirm current ADA.gov URL --> is the US civil-rights statute prohibiting discrimination on the basis of disability. It has multiple titles; the two relevant to the web:

- **Title II** — state and local government services (including websites and web applications).
- **Title III** — "public accommodations" operated by private entities. Historically covered physical stores, hotels, restaurants, offices. Case law has extended this to websites with nexus to a physical public accommodation; the extension to pure-digital-only businesses is more contested.

Both titles are enforced by the US Department of Justice (DOJ) and are also actionable via **private lawsuits** — which is the enforcement surface most founding teams will first encounter.

### The 2024 DOJ Title II rule

In April 2024 the US DOJ finalised a rule under ADA Title II explicitly adopting **WCAG 2.1, Level AA** as the technical standard for state and local government web content and mobile apps <!-- needs-research: confirm DOJ 2024 Title II rule final-rule date and that WCAG 2.1 AA is the adopted standard — rule is at 28 CFR Part 35 -->. Compliance deadlines:

- **Public entities with a population of 50,000 or more**: **24 April 2026** <!-- needs-research: confirm exact compliance date -->.
- **Public entities with a population of less than 50,000 and special district governments**: **26 April 2027** <!-- needs-research: confirm smaller-entity deadline -->.

Why this matters to a startup that is not a government:

- **It makes WCAG 2.1 AA the explicit DOJ-cited standard** for the first time in formal rulemaking on the web. Private-sector ADA Title III case law frequently references what DOJ considers the standard; the new rule now provides a concrete reference.
- **Startups selling to government entities (RFPs, procurement) will be asked for WCAG 2.1 AA**. That reference is now explicit and legally weighted.
- **WCAG 2.2 AA (the floor in [chapter 01](01-wcag-22-aa-baseline.md)) is a superset of 2.1 AA.** A product that meets 2.2 AA meets 2.1 AA; no change in daily practice is required.

### ADA Title III — private-sector websites

Title III of the ADA covers "places of public accommodation". Whether a pure-digital business counts is a **circuit split** in US federal courts — some circuits (Ninth, First) have found that pure-digital services are covered; others have required a nexus to a physical place of business. The DOJ has long maintained, without formal rulemaking on Title III, that ADA covers websites of public accommodations and that WCAG is the appropriate standard.

The practical founding-stage reality:

- **ADA Title III private lawsuits are common.** Thousands of ADA web-accessibility lawsuits are filed per year in US federal court, concentrated in the Second, Ninth, and Eleventh Circuits <!-- needs-research: confirm current ADA-website-lawsuit annual totals; the Seyfarth Shaw annual report is often cited -->.
- **Most settle.** Plaintiffs' demand letters typically require remediation plus a defined timeline plus legal fees; cases that go to trial are rare.
- **Serial filers exist.** A small number of plaintiffs' firms file many cases per year; some are legitimate advocates, some are opportunistic. A founding startup is not the typical target, but the exposure scales with public visibility.
- **Early remediation is the cheapest defence.** A product with WCAG 2.2 AA conformance and a current VPAT is a much harder target for a drive-by lawsuit; most will settle or move on.

### What a founding startup does

- **Operate to WCAG 2.2 AA** (chapters 01–04 are the mechanics).
- **Maintain a current VPAT / Accessibility Conformance Report** (see below).
- **Have an accessibility statement on the marketing site** (see below).
- **If sued, call counsel immediately.** Do not respond to a demand letter on your own.

## The European Accessibility Act — effective 28 June 2025

### What the EAA is

[Directive (EU) 2019/882](https://eur-lex.europa.eu/eli/dir/2019/882/oj) <!-- needs-research: confirm current EUR-Lex URL for the EAA; verify the directive number and that 2019/882 is the citation --> — the European Accessibility Act — is EU legislation that **requires private-sector accessibility across a defined list of digital products and services**. It was adopted in 2019; the **transposition deadline for EU member states was 28 June 2022**, and the **date of application — the date at which affected products and services must comply — is 28 June 2025** <!-- needs-research: confirm 2025-06-28 effective date and transposition status across member states -->.

The EAA covers:

- **E-commerce services**.
- **Consumer banking services**, including e-banking.
- **E-books and dedicated software**.
- **Electronic communications services** (phone, messaging) and their emergency communications.
- **Audiovisual media services** (programming access).
- **Passenger transport services** (web and mobile apps).
- **Consumer terminal equipment** (self-service terminals, payment terminals, ticketing machines).

The specific technical standard referenced is **[EN 301 549](https://www.etsi.org/standards#page=1&search=EN%20301%20549)** <!-- needs-research: confirm current ETSI EN 301 549 URL and current version -->, the European harmonised standard for ICT accessibility. EN 301 549 incorporates WCAG by reference — the current version aligns to WCAG 2.1 AA; a future EN 301 549 update is expected to reference WCAG 2.2.

### What the EAA means for a startup

- **If you sell a digital product or service to EU consumers that falls within scope, you must comply by 28 June 2025.**
- **"Microenterprises" (fewer than 10 employees and under €2 million turnover) providing services are exempted from some obligations** <!-- needs-research: confirm microenterprise exemption text and scope in Directive 2019/882 Article 4(5) -->, but the exemption is narrow and should be verified with counsel for a specific product.
- **Enforcement is national.** Each EU member state has transposed the EAA into national law with its own enforcement regime; penalties and procedures vary.
- **Procurement requires it.** EU public and private buyers increasingly require EAA / EN 301 549 conformance in RFPs; even a startup outside strict scope will see it in enterprise sales conversations.

### What a founding startup does

- **If selling into the EU, assume EAA scope unless counsel confirms otherwise.** The cost of operating to WCAG 2.2 AA (which exceeds EN 301 549's WCAG 2.1 AA references) is low; the cost of a wrong scope-call is high.
- **Keep an Accessibility Statement that is compatible with EAA requirements.** Chapter below.
- **In sales conversations, cite EN 301 549 and the operative WCAG level.** "We meet WCAG 2.2 AA, which exceeds the WCAG 2.1 AA level referenced in EN 301 549." Clean, honest, auditable.

## Section 508 — US federal procurement

[Section 508 of the Rehabilitation Act](https://www.section508.gov/) <!-- needs-research: confirm current Section 508 URL --> requires US federal agencies to make their information and communication technology accessible. The current Revised 508 Standards (2017) harmonise with **WCAG 2.0 Level AA**; the standard has not formally been updated to 2.1 or 2.2 but there is active work toward it <!-- needs-research: confirm current Section 508 WCAG alignment; verify whether the Access Board has updated to 2.1 or 2.2 -->.

For a founding-stage startup not selling to federal government, Section 508 is not directly binding. It becomes relevant when:

- **Selling to a federal agency or a federal contractor.** The procurement requires a Section-508-compliant VPAT.
- **A federal customer resells or uses your software downstream.** Many enterprise customers inherit federal requirements; the VPAT is their flow-down to you.

Operating to WCAG 2.2 AA satisfies 508's WCAG 2.0 AA reference.

## The Accessibility Conformance Report — the VPAT

### What a VPAT is

A **Voluntary Product Accessibility Template (VPAT)** is a document, authored by the vendor, stating the accessibility conformance of a specific product against one or more standards. The current template is **[VPAT 2.5 from the Information Technology Industry Council (ITI)](https://www.itic.org/policy/accessibility/vpat)** <!-- needs-research: confirm current ITI VPAT URL and latest version number -->; it has four editions:

- **VPAT 2.5 WCAG** — WCAG 2.0 / 2.1 / 2.2.
- **VPAT 2.5 508** — Revised Section 508.
- **VPAT 2.5 EU** — EN 301 549.
- **VPAT 2.5 INT** — all three combined, the "international" edition.

The output of the completed VPAT is called an **Accessibility Conformance Report (ACR)** — same document, different name depending on whether it has been filled in.

### What an ACR looks like

For each WCAG success criterion in scope (A, AA, AAA) the report has a **conformance level** and **remarks**.

- **Supports** — the product meets this criterion.
- **Partially Supports** — some functionality meets, some does not. Remarks describe the gap.
- **Does Not Support** — the product does not meet this criterion. Remarks describe.
- **Not Applicable** — the criterion does not apply (e.g., 1.2.2 captions, for a product with no media).
- **Not Evaluated** — the product's conformance to this criterion has not been assessed. VPAT 2.5 allows this only for Level AAA.

Example row:

```
Criterion: 1.4.3 Contrast (Minimum) (Level AA)
Conformance Level: Partially Supports
Remarks: Body text and UI components meet the 4.5:1 and 3:1 thresholds in
both themes. One decorative label in the dashboard sidebar (the "BETA" chip)
currently sits at 3.8:1 in dark mode; remediation scheduled for v1.4.
```

A VPAT that claims "Supports" everywhere and takes 10 minutes to generate is a VPAT nobody trusts. A VPAT with a handful of honest "Partially Supports" rows and documented remediation plans is a procurement-friendly artefact.

### Who writes the VPAT

The vendor writes it. "Third-party audits" produce a VPAT signed by the auditor; that is the gold standard for enterprise sales. Founding-stage reality:

- **Self-assessed VPAT** is the starting point. The founding designer or the implementing engineer completes it after running the audit flow from chapters 03 and 04.
- **Third-party audit** becomes worth the money around **enterprise sales readiness** — typically Series A. Vendors include Deque, Level Access, TPGi <!-- needs-research: confirm current accessibility consultancy landscape and vendor names -->. Costs run $5k–$50k depending on surface area.

### Where the VPAT lives

Published on the marketing site, usually at a URL like `/accessibility` or `/legal/accessibility`. Linked from the site footer. Updated each major release.

Enterprise procurement teams will download it and compare against their own internal accessibility checklist; a product that cannot produce the file is treated as "unknown conformance", which is procurement-equivalent to "does not comply".

## The Accessibility Statement — the marketing-site surface

An **Accessibility Statement** is a public page on the marketing site describing:

- **The standard the product targets** (WCAG 2.2 Level AA).
- **The scope** (what surfaces, in what languages, on what platforms).
- **The current conformance status** (fully conformant / partially conformant / non-conformant).
- **Known limitations** (specific surfaces or features that do not yet meet the standard, with remediation timelines).
- **How to request accessible alternatives** (email, support form) and the SLA for response.
- **How to report accessibility issues** (email, form, dedicated address).
- **Last reviewed date**.

The EAA and a number of national regimes (e.g., [EU public-sector accessibility directive 2016/2102](https://eur-lex.europa.eu/eli/dir/2016/2102/oj) <!-- needs-research: confirm current EU Directive 2016/2102 URL --> for public-sector web, [Section 508 for US federal](https://www.section508.gov/)) have specific statement-content requirements. The [Web Accessibility Initiative Accessibility Statement generator](https://www.w3.org/WAI/planning/statements/) <!-- needs-research: confirm current W3C/WAI accessibility statement generator URL --> produces a compliant draft in under 30 minutes.

## The accessibility statement sits alongside the privacy policy

Think of the accessibility statement as a peer of the privacy policy and the terms of service — a standing legal / disclosure document that is updated on a cadence, linked from the footer, read by procurement teams and by regulators.

A product with a privacy policy and terms of service but no accessibility statement reads as a product where accessibility has not been thought about. The three together read as table stakes.

## The sales motion — reading the enterprise security questionnaire

A typical enterprise security questionnaire includes:

- **"Does the product conform to WCAG 2.1 (or 2.2) Level AA?"** — answer with your current VPAT / ACR citation.
- **"Please attach your most recent VPAT / ACR."** — you need the file to exist.
- **"How does the product support screen readers?"** — reference the chapters 02 / 04 work: Radix foundation, manually tested with NVDA and VoiceOver on critical journeys.
- **"What is your remediation SLA for accessibility defects?"** — have a written SLA; a 30-day SLA for serious defects is a credible founding-stage number.
- **"Who is the accessibility owner in your company?"** — name a person. At founding stage, this is usually the founding designer.
- **"Do you conduct third-party accessibility audits?"** — honest answer; if not yet, say when planned.

A founding team that can answer all six questions crisply differentiates itself in enterprise sales. The time to prepare these answers is well before the first enterprise deal is in flight.

## What the law does not require (but inclusive design does)

The law is a floor. A product that meets WCAG 2.2 AA, has a VPAT, and complies with the EAA can still be hostile to users with cognitive disabilities, users on slow networks, users whose first language is not English, users with situational or temporary impairments. Those are the inclusive-design surfaces [chapter 06](06-inclusive-design-beyond-compliance.md) picks up.

The common conflation: "we're accessible" meaning "we meet WCAG". Legally defensible; experientially inadequate. The next chapter is the gap.

## What NOT to carry at this chapter's altitude

- **The technical AA baseline mechanics** — chapters 01–04.
- **Inclusive design beyond compliance** — chapter 06.
- **The handoff checklist** — chapter 07.
- **Specific legal advice.** This chapter is designer-literacy; not law. **Call counsel for anything load-bearing.**

## Summary

- **The ADA is the dominant US web-accessibility statute.** Title II (government) got explicit WCAG 2.1 AA rulemaking from DOJ in 2024, with 2026 / 2027 compliance deadlines. Title III (private sector) has long been enforced through private lawsuits that reference WCAG as the de facto standard.
- **The European Accessibility Act is effective 28 June 2025.** Covers a defined list of private-sector digital products and services sold into the EU. References EN 301 549, which in turn references WCAG (currently 2.1 AA). Microenterprise exemptions exist but are narrow — verify with counsel.
- **Section 508 is the US federal procurement standard.** Currently WCAG 2.0 AA, with 2.1 / 2.2 updates in progress. Relevant when selling to federal agencies or federal contractors.
- **WCAG 2.2 AA is the operating practice** that satisfies all three regimes at or above their current technical level. A product operating to 2.2 AA is defensible across US (ADA, 508) and EU (EAA) jurisdictions for most purposes.
- **A VPAT / ACR is the sales artefact.** Self-assessed is the founding-stage starting point; third-party audit becomes worth the spend around Series A enterprise readiness. Live at a public URL; updated per major release; honest about Partially Supports.
- **The Accessibility Statement is the standing marketing-site disclosure** — standard, scope, status, limitations, contact, SLA, last-reviewed date. A peer of the privacy policy, not an afterthought.
- **The enterprise security questionnaire is the first legal test.** Six questions a founding team should be able to answer crisply; preparing the answers before the first enterprise deal is cheap differentiation.
- **Call counsel for load-bearing decisions.** This chapter is designer-literacy. It is not legal advice; nothing here substitutes for an attorney familiar with the specific jurisdiction and product.

Chapter 06 picks up **inclusive design beyond compliance** — the cognitive, situational, network, and language dimensions that WCAG and the law do not fully cover but that materially shape who can use the product.
