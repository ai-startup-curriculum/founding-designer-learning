# The In-Product Upgrade Moment — Contextual Upsell, Limits, and Retention-Friendly Deactivation

## Why this chapter

The pricing page converts a cold visitor to a free account ([chapter 01](01-pricing-page-surface.md)). The onboarding funnel converts an account to an activated user ([chapter 02](02-activation-funnel-first-session.md)). This chapter is the **third conversion surface**: the moment inside the product where an activated free user hits a boundary and is offered the paid plan — and the mirror-image moment where a paying user tries to cancel.

Both surfaces are design-sensitive. A badly-designed upgrade moment either converts no one (too hidden) or trains the user to hate the product (too aggressive). A badly-designed cancellation flow either loses customers it could have saved (no save-attempt at all) or traps them (a "Roach Motel" dark pattern that the [FTC's 2024 Click-to-Cancel rule](https://www.ftc.gov/legal-library/browse/rules/negative-option-rule) <!-- needs-research: confirm FTC Click-to-Cancel final rule URL and current status given 2024 court challenges --> and the [EU Consumer Rights Directive](https://eur-lex.europa.eu/eli/dir/2011/83/oj) <!-- needs-research: confirm EU CRD URL --> now explicitly ban).

The Founding Designer owns both surfaces as design artefacts, not as business policy. The decision about *which features sit behind the paywall, what the hard caps are, how long the trial is* is a pricing-strategy decision ([chapter 06](06-ownership-boundary-with-gtm.md) draws the line with [`startup-product-gtm-curriculum`](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) <!-- needs-research: confirm peer repo URL -->). The *moment design* — when the upsell appears, what it says, how the user clears it, how they cancel without being trapped — is this chapter.

The chapter walks:

- **The contextual upsell.** When it fires; the three-part shape; avoiding the paid-plan-tax feel.
- **Usage-approaching-limit.** 50% / 80% / 100% affordances; the countdown problem; honest signals.
- **Hard vs. soft paywalls.** Blocking the action vs. letting it through with a nudge; founding-stage defaults.
- **Reactivation and win-back.** Dormant free users; expired-trial users; the one-email-and-leave rule.
- **Retention-friendly deactivation.** Cancel flow; pause-instead; the dark-pattern taxonomy and the legal baseline.
- **AI-specific upgrade moments.** Token limits, model-tier upgrades, context-window caps, memory and personalisation surfaces.

Reference work: [Nielsen Norman Group on upsell UX](https://www.nngroup.com/) <!-- needs-research: confirm Nielsen Norman Group has written material on in-product upsell patterns -->, [Harry Brignull's *Deceptive Patterns* taxonomy](https://www.deceptive.design/) <!-- needs-research: confirm deceptive.design URL, previously darkpatterns.org -->, the FTC and EU rules cited above, and publicly-observable upgrade moments at [Dropbox](https://www.dropbox.com/) <!-- needs-research: confirm Dropbox limit-reached moment -->, [Figma](https://www.figma.com/) <!-- needs-research: confirm Figma limit-reached moment -->, [Vercel](https://vercel.com/) <!-- needs-research: confirm Vercel overage moment -->, and [Linear](https://linear.app/) <!-- needs-research: confirm Linear upgrade moment -->.

## The contextual upsell

A contextual upsell appears **at the moment the user would get more value from the paid plan**, in the surface that would deliver that value. It is not a banner on the dashboard that lives forever; it is a thing that fires when the user tries to do a thing.

### The three-part shape

```
┌─────────────────────────────────────────────────┐
│  You've used your 10th project this month       │
│                                                 │
│  Free plans include 10 projects. Pro removes    │
│  the cap and adds <relevant features>.          │
│                                                 │
│  [Upgrade to Pro — $20/mo]    [Not now]         │
└─────────────────────────────────────────────────┘
```

- **The headline is the observed event in the user's words.** "You've used 10 projects" states the fact. Not "Upgrade!" and not a pitch; a description of the thing the user just tried to do.
- **The body explains the gap and names the plan.** One sentence on the cap. One sentence on what the upgrade unlocks — the upgrade-relevant features first, the full tier is a link.
- **Two CTAs.** Primary is the upgrade, labelled with the plan name and the price. Secondary is "Not now" (not "Close", not just an X). The user gets to keep moving.

### When it fires — four founding-stage triggers

- **Limit reached.** The free plan cap is hit (projects, seats, messages, API calls, storage). Covered in [usage-approaching-limit](#usage-approaching-limit) below.
- **Feature attempted.** The user clicks something only paid plans can do — "Export to PDF", "Invite guest", "Enable SSO", "Add second team member". The upsell appears in the modal that *would have been* the feature, labelled as "This is a Pro feature".
- **Scale reached.** A quiet threshold — the user has created 20 items, invited 3 teammates, logged in 10 days in a row. The product is clearly being used; a soft prompt is appropriate.
- **Time-based.** 7 days after signup, or 3 days after trial expiry. Weakest trigger; mostly exists because the other three did not fire.

The first two are high-intent moments; the upsell converts there at multiples of the time-based pattern. Design and instrumentation ([chapter 05](05-analytics-funnel-and-cohort-wire.md)) should concentrate on moments one and two.

### Anti-patterns to avoid

- **The persistent nag banner.** A "Upgrade to Pro!" banner that lives in the top chrome forever. The user learns to ignore it; worse, they learn to associate the product with being sold to.
- **The modal on every third page load.** Users exit the tab.
- **The upsell dressed as a product tour.** "Click here to try the new export feature!" — click → modal → "You need to upgrade." Trains the user not to click anything.
- **The upsell that cannot be dismissed on a mobile viewport.** The "X" button is behind the keyboard; the user cannot escape. Acceptance review ([mod-108](../mod-108-prototyping-with-ai-and-code-handoff/) <!-- needs-research: confirm mod-108 handoff chapter --> ) catches this.
- **Comparative framing that insults the current plan.** "Still on Free?" is a bad headline. The user is not "still" on anything; they are on a valid product tier.

### Writing the upsell copy

The copy carries most of the weight. A rough template:

> **\<Observed-event headline in user's words\>.**
> \<What the limit or feature is\>. \<The one or two plan-relevant features\>.
> \[Upgrade to \<plan\> — $\<price\>\]  \[Not now\]

Warm, specific, honest. The anti-pattern is marketing register ("Unlock more!", "Supercharge!"). The brand voice work from [mod-106](../mod-106-founding-stage-brand-identity/) <!-- needs-research: confirm mod-106 chapter on voice --> applies here as much as anywhere; the upsell is a voice test.

## Usage-approaching-limit

If the product has usage limits (projects, messages, tokens, seats, storage), users need to see where they are. The failure mode is the user who hits 100% and is blocked, with no warning. The design mitigation is graduated visibility.

### The three thresholds

A workable founding-stage shape uses three thresholds: 50%, 80%, and 100%. They escalate in visibility.

- **50% — ambient awareness.** A usage pill or a small meter in the settings area reads "50 / 100 messages this month". No notification. The user can discover the state if they look.
- **80% — in-context nudge.** A small inline banner or toast: *"You've used 80% of your free messages. Pro gets unlimited. \[See plans\]"*. Not a modal; a sidebar card or a dismissable toast. The user can keep working.
- **100% — the hard moment.** The user hits the cap. Now the pricing model matters ([chapter 01](01-pricing-page-surface.md)):
  - **Hard cap**: the next action is blocked; a modal explains and offers upgrade. This is a conversion moment and a frustration moment at the same time.
  - **Soft cap with overage**: the action completes; a small banner afterwards says *"You've gone over your limit. The next 5,000 messages will be billed at $0.02 / message. \[Manage limits\]"*. Less frustrating; works for usage-based plans.
  - **Soft cap with grace**: the action completes; the user is warned but not billed on the first overage. Common on seat-based plans ("One extra teammate is free for 14 days").

### Avoiding countdown theatre

A bad usage meter counts down to a limit with increasing alarm colour and threatening copy — red bar flashing at 95%, email "Your account is about to break!" The user's blood pressure rises but their plan does not. The result is a brand that feels mercenary.

A good usage meter is **neutral when below 80%**, **warm-but-direct at 80%**, and **honest at 100%**. Red is reserved for "something is broken"; limit-approaching is a muted yellow or just plain information. The upsell at 100% is calm and gives the user an alternative ("Add overage billing", "Upgrade", "Wait until next month").

### Honest signals

If the limit is daily, the meter resets daily. If monthly, monthly. The bar must match the billing cycle. A meter that seems to count forever without resetting trains the user that the product is lying to them.

### Accessibility floor

The usage meter is informational; screen-reader users need the number too. The `<progress>` element is the native fit, with `aria-valuetext` carrying the human-readable value ("50 of 100 messages used this month"). [mod-109 chapter 01](../mod-109-accessibility-and-inclusive-design/01-wcag-22-aa-baseline.md) <!-- needs-research: confirm mod-109 chapter 01 slug --> floor applies.

## Hard paywall vs. soft paywall

A paywall is any surface where a feature or action requires the paid plan. Two shapes.

### Hard paywall

The free user clicks the gated feature; a modal or redirect explains the feature is Pro; the free user cannot proceed. Example: "Export to PDF" on a free analytics plan.

- **Pro**: the upgrade moment is concentrated; the paid-plan value is clear; conversion-on-click is relatively high.
- **Con**: the free user is blocked from an intended action; a brittle brand moment if poorly handled.

### Soft paywall

The free user clicks the gated feature; the feature runs but at reduced quality / with a watermark / with a limit. Example: free plan "Export to PDF" exports a 3-page watermarked PDF; Pro exports unlimited pages, no watermark.

- **Pro**: the user gets something, tastes the feature, remembers it exists.
- **Con**: dilutes the paid plan's distinctness; some users stay on the free version forever precisely because the soft paywall was enough.

### Choosing between them

Founding-stage defaults, as a starting point for discussion with founders:

- **Hard paywall** for *collaboration features* (invite, shared workspace), *admin / security* (SSO, audit log), *integrations* (Slack, API access). These are objective capabilities; the user either has them or does not.
- **Soft paywall** for *quality or quantity caps* (messages / month, project count, export resolution, model tier). Usage-shaped; the user keeps the free version meaningful.

The pricing-strategy call ([chapter 06](06-ownership-boundary-with-gtm.md)) determines which specific features sit where. The Founding Designer designs the moment in both cases.

### The dead-end hard paywall

The worst hard paywall shape: user clicks a button, sees "This feature requires Pro", gets a single "Upgrade" CTA, no close. The user who is not ready to upgrade now has two choices — upgrade or close the tab. Most close the tab.

The fix: **always offer three paths from a hard paywall** — Upgrade (primary), See all plans (secondary — opens pricing page), Not now (tertiary — closes the modal and returns the user to where they were). The user keeps agency.

## Reactivation and win-back

Two user cohorts need their own moment design.

### Dormant free users

A free user who signed up, activated, and then stopped returning. A single email 7–14 days after the last session is the founding-stage pattern. Subject lines that do not insult: "You were working on \<Project Name\> last week" (specific, non-salesy) beats "We miss you!" (gross).

In-product: when the dormant user does return, the first-session treatment from [chapter 02](02-activation-funnel-first-session.md) does *not* re-apply. Show the user's own content; do not re-onboard a returning user as if they were new. The signal of "this is your workspace, welcome back" is a line of copy, not a wizard.

### Expired trial

A user who started a paid trial and did not convert. The moment they land back in the product after expiry is sensitive. Two patterns.

- **Expiry grace.** The product continues to work for 7 days at the trial tier, with a persistent banner. Gentle; allows the user to convert when ready.
- **Expiry downgrade.** The product drops to the free tier (if there is one) or to a read-only state (if there is not). Honest; forces the decision.

Pick one with the founders. A product with a free tier should default to expiry-downgrade (the user still has the product, just in its free shape). A product with no free tier (trial-only) should offer expiry grace so the user does not slam into a read-only wall.

## Retention-friendly deactivation

The cancellation flow is a design surface. It is also a regulated one — the [FTC's Click-to-Cancel rule](https://www.ftc.gov/legal-library/browse/rules/negative-option-rule) <!-- needs-research: confirm current status of FTC Click-to-Cancel final rule given 2024 legal challenges and whether it is in force at time of authoring --> requires that cancelling is as easy as signing up, and the EU's Consumer Rights Directive and various member-state consumer-protection regimes prohibit the dark-pattern shapes below. Counsel sign-off before shipping is mandatory.

### The honest cancel flow

```
Settings → Billing → Cancel subscription
   ↓
[Why are you cancelling?]  (optional, 4-radio)
   ↓
[Here's what you'll keep / lose]  (facts, not pleading)
   ↓
[Pause instead]  (if the reason suggests it)   [Cancel]
   ↓
[Confirmation — you've cancelled]
   (date your plan actually ends; link to re-activate)
```

Six properties of a clean flow.

- **Discoverable.** Cancel is in Settings → Billing; not in a help-centre article; not behind "contact support".
- **Fewer than 4 clicks** from the main product UI to the done state.
- **Reason is optional** and never a gating field. The user's time is not a research panel.
- **The confirmation is specific.** Not "Your account is cancelled" (ambiguous — now? end of billing period?). It says: *"Your Pro plan ends on \<date\>. You'll keep access until then. On \<date\> you'll drop to Free."*
- **Reactivation is one click.** The confirmation email and the in-product banner both carry a "Reactivate" link.
- **Pause-instead is offered only when relevant.** "Going on vacation?" is a valid reason for pause. "Too expensive" is not; offering pause when the reason is pricing is a dark pattern.

### Save attempts that are not dark patterns

A save attempt is the interstitial between "Cancel" and the confirmation. It is legal and usually welcome if it is **relevant, short, and single-CTA-skippable**.

- **A discount offer.** "Pause the plan at 50% off for 3 months" — fine if the user can decline it and continue cancelling with one click.
- **A plan downgrade.** "Go to the $5 Starter plan instead of cancelling" — fine with the same escape path.
- **A feature spotlight.** "Did you know Pro includes \<X\>?" — fine as a single banner, not as a multi-step wizard.

The rule of thumb: **one save attempt, one click to skip past it, honest copy.** More than that and you are in dark-pattern territory.

### The dark-pattern taxonomy to avoid

Reference [Harry Brignull's taxonomy at deceptive.design](https://www.deceptive.design/) <!-- needs-research: confirm URL --> for the full list. The ones most often seen in cancel flows:

- **Roach Motel.** Easy to sign up, hard to cancel. The whole shape of the flow being legally defective.
- **Confirmshaming.** "Are you sure? You'll lose access to \<features\>. [Cancel my account] [Keep my benefits]". The decline button is written to shame the user.
- **Misdirection.** The primary visual button is "Keep my plan"; the "Cancel" is a text link. The user who intends to cancel has to resist the visual pull.
- **Hidden cost on return.** The user cancels, is told "you can rejoin any time at the same price", and finds on return that the price is higher.
- **Forced continuity.** A free trial auto-converts to a paid plan with no reminder email before the charge.

Every one of these shows up on competitor products. Every one is a brand liability and (depending on jurisdiction) a legal one. The founding-stage answer is "none of them, ever" — the founders will not miss the 2% of saved cancellations they bought; they will miss the reputational cost when a journalist, a Hacker News thread, or a regulator notices.

### The Fogg-model of a save attempt

A frame worth thinking in: [BJ Fogg's Behaviour Model](https://behaviormodel.org/) <!-- needs-research: confirm behaviormodel.org URL --> says behaviour requires motivation × ability × prompt. The user cancelling is prompted and able; what dropped is motivation. A save attempt that raises motivation (reminding them of value, offering a smaller plan) is legitimate. One that **reduces ability** (adding friction, hiding the cancel button) is a dark pattern.

## The AI-specific upgrade moments

AI products have upgrade moments the generic SaaS taxonomy does not fully cover.

### Token / message / credit caps

The usage meter shape above applies directly. One founding-stage nuance: the user does not intuitively understand what a "token" is. Prefer **messages**, **turns**, **prompts**, or **requests** in the user-facing meter unless the audience is API developers who already think in tokens.

### Model-tier upgrades

A product with multiple underlying models (fast/cheap vs. slow/smart) often puts the smart model behind the paid tier. The moment: the free user selects the smart model; the dropdown shows it as "Pro" (greyed-out with a lock icon); selection offers upgrade.

Pattern: do *not* silently let the free user select the smart model and then produce a worse answer from the cheap one. That is dishonest. Lock visibly; explain why; offer upgrade.

### Context-window and memory caps

AI products that persist conversation memory often cap it on the free tier (e.g., 10 saved threads, 30-day memory). The upgrade moment lives on the memory-management surface. Soft-paywall shape: the cap is enforced ("Oldest memory purged to make room") but the product still works.

### Fine-tune and personalisation caps

Fine-tunes, custom instructions, and personalised agents are frequently paid-tier features. The free user discovers them in Settings; the paid tier unlocks them. Hard-paywall shape works here — these are discrete capabilities, not quantities.

## Summary

- **The contextual upsell fires at the moment the user would get more value from the paid plan**, in the surface that would deliver it, with a three-part shape: observed-event headline, one-sentence explanation, two CTAs. Not a persistent banner.
- **Usage-approaching-limit uses three thresholds** — 50% ambient, 80% in-context nudge, 100% hard or soft cap — with honest, non-alarm-shaped signalling and screen-reader-accessible meters.
- **Hard paywalls** fit objective-capability features (SSO, invite, integrations); **soft paywalls** fit quality or quantity caps (messages, exports, model tier). Always offer three paths from a hard paywall, never a dead end.
- **Reactivation and win-back** split into dormant free (one email, no re-onboarding) and expired trial (expiry grace vs. expiry downgrade with free tier). Pick one explicitly.
- **The cancel flow is discoverable, short, fact-based, honest about dates, one-click reactivatable.** Save attempts are one-step, one-click-skippable, relevant.
- **No dark patterns, ever.** Roach Motel, confirmshaming, misdirection, forced continuity — all are brand and legal liabilities. The FTC's Click-to-Cancel rule and the EU's consumer-rights regimes have moved from aspirational to enforced.
- **AI-specific upgrade moments** include token/message caps (prefer human units), model-tier upgrades (visible lock, not silent downgrade), context-memory caps, and fine-tune/personalisation features.

[Chapter 04](04-stripe-checkout-and-elements.md) picks up the payment surface the upgrade moment points to — the Stripe Checkout vs. Stripe Elements vs. custom-checkout decision and its conversion-cost trade-off.
