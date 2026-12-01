# exercise-03: In-Product Upgrade Moment and Retention-Friendly Cancellation

**Estimated effort:** 2 hours

## Objective

Design the in-product upgrade surface *and* its mirror cancellation surface for a founding-stage AI product — grounded in [chapter 03](../03-in-product-upgrade-moment.md). Ship the contextual upsell at three distinct trigger moments, the usage-approaching-limit affordances at 50 / 80 / 100 %, and the cancel-and-save flow. Audit the whole set against the [deceptive.design taxonomy](https://www.deceptive.design/) <!-- needs-research: confirm URL --> and name the legal baseline.

The deliverable is the moment designs + a short memo arguing they are retention-friendly rather than extractive. Real numbers (which features are paywalled, what the overage is) are placeholders; the surface is the subject.

## Prerequisites

- Read [chapter 03 — The In-Product Upgrade Moment](../03-in-product-upgrade-moment.md).
- The product from exercises 01 and 02.
- A design tool with the design-system tokens from [mod-107](../../mod-107-design-system-and-tokens-at-small-team-scale/) <!-- needs-research: confirm mod-107 slug -->.
- The [FTC Click-to-Cancel final rule](https://www.ftc.gov/legal-library/browse/rules/negative-option-rule) <!-- needs-research: confirm FTC Click-to-Cancel URL and current status --> and the [EU Consumer Rights Directive (2011/83/EU)](https://eur-lex.europa.eu/eli/dir/2011/83/oj) <!-- needs-research: confirm URL --> open for reference.
- [Harry Brignull's deceptive-pattern taxonomy](https://www.deceptive.design/) <!-- needs-research: confirm URL --> as the audit lens.

## Problem statement

The team shipped the first version of the paid tier three months ago. Conversion of activated users to paid is 4%; benchmark is 8–15%. The free-to-paid moment currently fires as a persistent "Upgrade to Pro!" banner at the top of the dashboard; usage limits are communicated via a 100-%-reached-only email; the cancel flow is behind a "contact support" link in the help centre.

Your assignment: **redesign the upgrade moment as three high-intent triggers, design the three-threshold usage meter, and redesign the cancel flow as a short, discoverable, legally-defensible path.** Argue every surface against retention rather than extraction.

## Requirements

### Part 1 — three contextual upsell moments (~45 min)

Design the upsell at three distinct triggers from chapter 03.

- **Trigger A — Limit reached.** The free user hits the monthly-message cap. Modal appears inline; three-part shape (observed-event headline, one-sentence explanation, two CTAs — Upgrade and Not now). Must handle *both* hard-cap and soft-cap-with-overage outcomes (two variants).
- **Trigger B — Feature attempted.** The free user clicks a feature only paid plans can do — your choice from "Export to PDF", "Invite guest", "Enable SSO", "Add second team member". Modal replaces the feature it would have shown; labelled "This is a Pro feature"; three paths (Upgrade, See all plans, Not now).
- **Trigger C — Scale reached.** The user has quietly reached a milestone (20 items created, 10 days active, 3 teammates invited). A soft, dismissable in-context nudge (sidebar card or toast, not a modal).

For each trigger:

- Light and dark theme.
- Copy written in brand voice from [mod-106](../../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 slug -->. No "Unlock!" / "Supercharge!" / "Still on Free?" anti-patterns.
- CTA labels name the plan and price ("Upgrade to Pro — $20/mo") not just the verb.
- Keyboard-reachable, Radix `:focus-visible` ring, Escape closes, focus returns to trigger. The accessibility floor applies.

### Part 2 — three-threshold usage meter (~25 min)

Design the usage affordances at 50 %, 80 %, and 100 % per chapter 03.

- **50 % — ambient awareness.** A usage pill or meter in the settings area, plus a spot in the primary product chrome. Neutral colour. No notification.
- **80 % — in-context nudge.** A small inline banner or toast when the user is in the surface that consumes the metered resource. Warm-but-direct copy. Dismissable. "See plans" link.
- **100 % — the hard moment.** Two variants:
  - Hard cap: the next action is blocked; upsell modal from part 1 trigger A appears.
  - Soft cap with overage: the action completes; a small "You've gone over" banner follows, with the overage rate ($0.02 / unit as a placeholder) and a "Manage limits" link.
- The meter uses the native `<progress>` element or an accessible equivalent. `aria-valuetext` carries the human-readable value for SR users. [mod-109 chapter 02](../../mod-109-accessibility-and-inclusive-design/02-aria-authoring-practices-and-radix.md) <!-- needs-research: confirm mod-109 chapter 02 slug --> floor applies.
- The alarm colour is reserved for broken states — not for "approaching limit".

### Part 3 — hard paywall vs. soft paywall inventory (~15 min)

Write a short table (~10 rows) listing features / capabilities in the product and marking each as:

- Hard paywall (blocked for free users; upsell on click).
- Soft paywall (works but limited for free users; e.g., watermarked export, cheap model, cap reached).
- Free (no paywall).

Argue the choice in one line per row. Chapter 03 defaults: objective capabilities (SSO, invite, integrations) → hard; quality / quantity caps → soft. You can override the default — justify.

Flag: this table is the designer's **recommendation**; the actual decision is a shared call with founder and [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL --> ([chapter 06](../06-ownership-boundary-with-gtm.md)).

### Part 4 — retention-friendly cancel flow (~30 min)

Design the full cancel flow end-to-end. Five surfaces minimum.

- **Entry point.** `Settings → Billing → Cancel subscription`. Discoverable; not behind "contact support".
- **Reason prompt (optional).** 4 radio options + "Other"; field is **not** gating. Explicit "Skip" button.
- **The facts screen.** One screen telling the user what they keep (data, account, free tier) and what they lose (features, seats, overage billing). No pleading. The specific date the plan actually ends.
- **Pause-instead offer.** Shown **only** when the reason suggests it (vacation, short break). Not when the reason is "too expensive". One click to accept pause, one to decline.
- **Confirmation screen.** Specific date the plan ends. One-click reactivation link. Confirmation email mentioned.
- **Transactional email.** A short cancellation-confirmation email template with the same date and a reactivation link.

For each screen:

- Light and dark theme.
- Four or fewer clicks from main product UI to the done state.
- Primary button is the action the user intended (Cancel, not "Keep my plan"). No confirmshaming copy. No misdirection via visual-weight contrast.
- Keyboard-reachable, screen-reader-tested. The confirmation screen's success state is announced via a polite live region.

### Part 5 — deceptive-pattern audit (~15 min)

Audit everything in parts 1–4 against the chapter 03 taxonomy (Roach Motel, confirmshaming, misdirection, hidden cost on return, forced continuity) and the full [deceptive.design taxonomy](https://www.deceptive.design/) <!-- needs-research: confirm URL -->. Produce a 6–10 row table:

| # | Pattern | Where I checked | Verdict | Note |
|---|---------|-----------------|---------|------|

A clean verdict is "Not present"; a "Partial" means a sibling pattern is near the line and you should flag it to the founder and counsel.

Separately, write one paragraph summarising the FTC Click-to-Cancel and EU Consumer Rights Directive posture: does your flow clear the bar? If uncertain, flag for counsel review.

### Part 6 — AI-specific upgrade moments (~10 min)

Walk chapter 03's AI-specific list and design at least two of:

- Token / message / credit cap (prefer human units in the user-facing meter).
- Model-tier upgrade (lock visible, explain why, offer upgrade — do not silently downgrade).
- Context-window / memory cap (soft paywall shape).
- Fine-tune / personalisation surface (hard paywall shape).

One Figma frame per chosen moment.

## Starter guidance

- **Design the trigger first, surface second.** For each upsell, answer "when does this fire" before "how does it look". The trigger is the hard part.
- **Write the copy out loud.** If it would sound gross read aloud, it reads gross on screen. "Still on Free?" is a bad sentence.
- **The 100 % moment is a brand moment.** The user is at their limit; they might be frustrated. Warm, specific, honest wins.
- **The usage meter is boring on purpose.** Red is for broken; approaching-limit is an ambient signal, not a threat.
- **Test the cancel flow in reverse.** Pretend you are a user who wants to cancel and has 30 seconds. Start on the dashboard; can you be done in 30 seconds? If not, the flow has friction that isn't earning its weight.
- **No dark patterns, ever.** The 2% of saved cancellations a Roach Motel buys will cost you a Hacker News thread. The right answer is always "easy to cancel, honest about dates, one-click reactivate".
- **Reason-for-cancellation must be optional** or you have failed the Click-to-Cancel bar.
- **Save-attempts are legal if relevant and skippable.** "Pause for vacation" is fine; "Here are 12 features you'll lose" is confirmshaming.

## Acceptance criteria

The exercise is complete when:

- Three contextual upsell designs (Limit reached, Feature attempted, Scale reached) delivered as Figma frames in both themes, with correct three-part shape and three-paths-from-hard-paywall rule respected.
- Usage meter at 50 % / 80 % / 100 % (both hard-cap and soft-cap variants) in both themes, with accessible `<progress>` or equivalent.
- Hard-vs-soft paywall inventory (~10 rows) with one-line justification each, explicitly flagged as a recommendation for shared decision with founder / GTM.
- Cancel flow with five surfaces (entry → reason → facts → pause-instead-if-relevant → confirmation) plus the confirmation email, in both themes, four-or-fewer clicks, no deceptive patterns.
- Deceptive-pattern audit table (6–10 rows) with clean verdicts, plus the paragraph on FTC / EU-CRD posture.
- Two AI-specific upgrade moments designed.
- All surfaces meet WCAG 2.2 AA floor from [mod-109](../../mod-109-accessibility-and-inclusive-design/) <!-- needs-research: confirm mod-109 slug -->.
- The deliverable is cross-referenced to exercise 01 (same pricing-page tiers) and exercise 02 (same activation metric).

## Stretch goals

- **A/B test candidates.** Three A/B tests of the upsell moment that would be worth running if traffic supported it — hypothesis, primary metric, expected lift. Pre-registered per [chapter 05 experimentation](../05-analytics-funnel-and-cohort-wire.md#feature-flag-aware-experimentation).
- **A failed-payment / dunning banner.** Chapter 04's handoff from chapter 03 — the banner when a recurring charge fails and the user is on the grace period.
- **A reactivation surface.** The returning-after-cancel user lands in the product; design the moment.
- **A win-back email.** The email sent 30 days after cancellation offering return. Chapter 06 flags lifecycle email as shared; the template is designer territory.
- **A one-page memo for the founder** arguing why *not* to add the three most common dark patterns competitors use in this space. Useful when the founder reads a growth-hacker blog post.
- **A small user research plan.** Five 15-minute conversations with recently-cancelled users: what happened, would they consider returning, what would it take. Chapter 02's small-N research pattern applied to churn.
