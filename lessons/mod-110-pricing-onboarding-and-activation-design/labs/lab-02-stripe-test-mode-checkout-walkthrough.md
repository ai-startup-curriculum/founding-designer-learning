# lab-02: Stripe Test-Mode Checkout Walkthrough — Hosted, Embedded, and the Customer Portal

**Estimated duration:** 75–90 minutes

**Mode:** Guided, hands-on, individual. Requires a free Stripe account in **test mode** (no card ever charged, no production data). The whole lab runs against Stripe's hosted sandbox plus the Customer Portal; the deliverable is a written crib sheet, not a shipped integration.

## Objective

Use Stripe's test mode to **walk the three surfaces you do not need to build** — a hosted Checkout Session, an embedded Checkout Session, and the Customer Portal — and produce one `stripe-walkthrough-notes.md` that catalogues **what Stripe gives you for free** (the surface Stripe owns), **what you still own** (the surrounding six surfaces from [chapter 04](../04-stripe-checkout-and-elements.md)), and **what the test-mode behaviour reveals about the production decision** (SCA / 3DS, failed-payment UX, trial-to-paid transition, proration honesty).

This lab is the **Stripe-surface-literacy muscle** for [chapter 04](../04-stripe-checkout-and-elements.md). Where [exercise 04](../exercises/exercise-04-stripe-elements-checkout-integration.md) **writes the decision memo and designs the six surrounding surfaces** (pre-checkout, post-checkout, billing settings, failed-payment banner, receipt email, trial-ending reminder), this lab **walks the Stripe-owned surface end-to-end in test mode** so the decision memo and the surface designs are grounded in observed behaviour rather than doc skim. The exercise is the design decision + the shipped artefacts; the lab is the walkthrough that makes "hosted gives you X for free" a concrete statement rather than a secondhand claim.

Doing this lab before exercise 04 means the decision memo's "what hosted and embedded give you for free" paragraph is written from direct observation, not from the chapter's bullet list. Doing it after reinforces the surface-reading habit so the next payments-adjacent design task is a thirty-minute decision, not a two-hour rabbit-hole.

## Prerequisites

- Read [chapter 04 — Checkout Integration with Stripe](../04-stripe-checkout-and-elements.md) in full.
- A Chromium or Firefox browser, able to accept redirects to `checkout.stripe.com`.
- A plaintext editor.
- A **Stripe test-mode account** — the free `stripe.com/sign-up` <!-- needs-research: confirm Stripe signup URL at lab date --> dashboard. The account can be brand new; you will not provision production keys, add a real bank account, or activate payouts. Everything in this lab runs in **test mode** (the mode toggle in the Dashboard's top-right; `sk_test_...` and `pk_test_...` keys only).
- [Stripe's test card numbers](https://docs.stripe.com/testing) <!-- needs-research: confirm Stripe testing docs URL --> open in a second tab — in particular:
  - `4242 4242 4242 4242` — generic success.
  - `4000 0027 6000 3184` — requires 3DS authentication (SCA challenge).
  - `4000 0000 0000 9995` — insufficient funds (failed-payment flow).
  - `4000 0000 0000 0341` — succeeds on first charge, fails on recurring (dunning simulation).
- [Stripe Checkout docs](https://docs.stripe.com/payments/checkout) <!-- needs-research: confirm URL --> and [Stripe Customer Portal docs](https://docs.stripe.com/customer-management) <!-- needs-research: confirm URL --> open as scan references.
- About 60 KB of disk for the deliverable. **No `node_modules` and no code**; everything runs via the Stripe Dashboard's built-in "preview" / "create test session" surfaces or against the Dashboard-provided demo links. **If your Stripe account version does not expose a one-click test Checkout Session in the Dashboard, the Stripe-hosted `stripe.com/docs/payments/checkout` page includes a live-rendered demo you can walk against with the test cards above** — note that path in Step 2 and continue.

## What you will produce

One file: `stripe-walkthrough-notes.md`, roughly 3–4 pages, with:

- **Walkthrough 1 — Hosted Checkout** — what you saw, what Stripe gave you, what the URL / brand hand-off looked like, what the SCA challenge did, what the success redirect did.
- **Walkthrough 2 — Embedded Checkout** — same shape, with the on-domain surface delta explicit.
- **Walkthrough 3 — Customer Portal** — the paying-user surface for payment-method update, invoice download, plan change, cancellation.
- A **surface-ownership table** — one row per surface in the journey, marking who owns it (Stripe / product) and one-line evidence from the walkthrough.
- A **test-card findings table** — four rows (3DS success, insufficient funds, dunning simulation, generic success), each with what Stripe showed the user, what the Dashboard event stream showed the engineer, and the design implication for the product-owned banner.
- A **"what Elements would additionally demand"** section — a short list of behaviours Stripe handled for free on hosted/embedded that you would own on Elements, grounded in what you actually observed.

Optional stretch: a receipt-email branding configuration pass, a trial-mode walkthrough, a plan-change / proration walkthrough, or a Stripe Dashboard branding setup handoff doc.

---

## Steps

### Step 1 — Create the Stripe test account and scaffold the file (~10 min)

Sign up at [stripe.com/sign-up](https://stripe.com/sign-up) <!-- needs-research: confirm URL -->. You can skip the "activate your account" / banking-details step — test mode is available immediately without activation. **Verify you are in test mode** via the Dashboard header: the mode toggle in the top-right should read "Test mode" with an orange / warning styling (the exact colour and copy may have shifted since authoring; the key is the explicit test-mode indicator).

Create a test Product and Price so you have something to check out against:

1. Dashboard → **Product catalogue** → **Add product**.
2. Name: `Lab Pro` (or similar).
3. Price: `$20.00 USD`, **recurring, monthly**.
4. Save. Copy the resulting `price_...` identifier; you will reference it in Steps 2 and 3.

Create the working file:

```bash
mkdir -p ~/mod-110-labs/lab-02 && cd ~/mod-110-labs/lab-02
touch stripe-walkthrough-notes.md
```

Paste the scaffold:

```markdown
# Stripe Test-Mode Walkthrough Notes

Chapter references: `04-stripe-checkout-and-elements.md`.
Account: test mode only.
Walkthrough date: <YYYY-MM-DD>.
Product: Lab Pro — $20 / month recurring (test).

## Walkthrough 1 — Hosted Checkout
### What I saw
- Session URL (host):
- Brand hand-off evidence (URL bar, header, favicon, footer):
- Payment methods offered (card, Apple Pay, Google Pay, Link, Klarna, local — note region):
- Fields collected (email, address, name on card, tax ID — Y/N for each):
- Loading / skeleton state behaviour:
- Mobile vs desktop pass (one sentence each):

### SCA / 3DS behaviour (card: 4000 0027 6000 3184)
- Challenge surface:
- Redirect target:
- Loading-state copy:
- Return to Stripe after challenge:
- Success redirect to the configured success URL:

### Success redirect
- URL pattern:
- Query params Stripe appended:
- What the engineer gets vs what the user sees:

### What Stripe owned (observed, not inferred)
-
### What I still own (per chapter 04 six surfaces)
-

---

## Walkthrough 2 — Embedded Checkout
### What I saw
- Mount surface (iframe / web component):
- URL stayed on my domain? (Y/N + evidence)
- Form surface vs. page surface — who owns which?
- Headers / product summary / legal links I could wrap around the form:

### SCA / 3DS behaviour (same card)
- Mid-flow redirect (if any):
- Did the user leave my domain for the challenge? (Y/N)
- Return behaviour:

### Success handling
- Where the completion event lands (webhook):
- Where the UI transition happens (my page vs. Stripe's embed):

### Delta vs hosted
-

---

## Walkthrough 3 — Customer Portal
### What I saw
- Portal URL:
- Features enabled by default:
- Update payment method flow:
- Invoice download:
- Plan change flow:
- Cancel subscription flow — number of clicks to done:

### Feature parity vs. an in-product Billing page I would build
-

## Surface-ownership table
| Surface | Stripe / Product | Evidence from walkthrough |
|---|---|---|

## Test-card findings table
| Card | What Stripe showed the user | What the Dashboard event stream showed | Product design implication |
|---|---|---|---|

## What Elements would additionally demand
-
```

**Expected output:** `stripe-walkthrough-notes.md` scaffolded; one test product and recurring price created and copied.

### Step 2 — Walkthrough 1: Hosted Checkout (~20 min)

Create a Stripe-hosted Checkout Session against the test product.

The simplest path, if your Dashboard version exposes it: Dashboard → **Payments** → **Checkout** → **Create test session** (exact navigation may have moved; look for "create a Checkout Session" or "preview checkout"). Pick the test price you created in Step 1. For `success_url` and `cancel_url`, Stripe accepts placeholder URLs in test mode — `https://example.com/success` and `https://example.com/cancel` work.

If that path is not available in your Dashboard: open the [Stripe Checkout product page](https://stripe.com/payments/checkout) <!-- needs-research: confirm --> or the [Checkout docs example](https://docs.stripe.com/payments/checkout) <!-- needs-research: confirm --> — both historically include a live-rendered demo you can walk against using the test cards above. The exact behaviour will be the same as a real Checkout Session; the observation pass is identical.

Walk the hosted Checkout surface end-to-end:

1. Open the generated Checkout URL in a fresh tab. Note the **URL host** — expect `checkout.stripe.com` or a Stripe-controlled subdomain.
2. Scan the page top to bottom. Note what is visible: logo (the configured business / Stripe fallback), product summary, payment-method selector, card fields, address collection (if enabled), tax-line (if Stripe Tax enabled on the price), promotion-code field (if configured), consent-on-terms checkbox (if configured). Fill in the "What I saw" block.
3. Toggle to a mobile viewport (375 px). Note what changed. Fill in the "mobile vs desktop pass" line.
4. Enter test card `4242 4242 4242 4242` with any future expiry and any CVC and ZIP (123 and 12345 are common). Submit. Observe:
   - Success redirect — the URL you land on (your configured `success_url` plus Stripe-appended query params).
   - The query params Stripe appended (`session_id` typically; note the exact set).
5. In the Dashboard, open the **Events** feed (left nav → Developers → Events, or equivalent). Observe the events Stripe emitted for the completed session: at minimum `checkout.session.completed`, `customer.created` (for new customers), `payment_intent.succeeded`, `invoice.paid` (for recurring), `subscription.created`. Note which events are the ones a webhook listener would subscribe to in production.
6. Return to the Checkout URL (or create a fresh session) and run the **SCA / 3DS card** `4000 0027 6000 3184`. Observe:
   - The 3DS challenge surface — does it appear inline in a Stripe-styled modal, or does the page redirect to a bank URL and back?
   - The loading-state copy Stripe shows during the challenge.
   - Approve the challenge (the test flow has an "Approve" button on the 3DS mock). Observe the return to Stripe and then the success redirect.
7. Fill in the "SCA / 3DS behaviour" block and the "Success redirect" block.

Reference anchors from [chapter 04](../04-stripe-checkout-and-elements.md):

- Stripe-hosted Checkout — **"PCI SAQ A, SCA / 3-D Secure, Apple Pay / Google Pay / Link, Wallets, Klarna / Afterpay / local methods, automatic tax (with Stripe Tax enabled), address collection, promotion codes, and the whole running-product edge-case behaviour Stripe has tuned over a decade. Launched in minutes."**
- **"The user sees `checkout.stripe.com` in the URL bar. The page layout is Stripe's. You can set your logo and a few colours; you cannot restructure the form."**

Fill in the "What Stripe owned (observed, not inferred)" list from what you just saw — the payment-method surface, the SCA challenge, the loading states, the tax line, the wallet buttons, the receipt email that lands in your inbox automatically. **Fill it from direct observation, not from the chapter.**

Fill in the "What I still own" list against the six surrounding surfaces chapter 04 names: pre-checkout confirmation, post-checkout success, billing portal integration, receipts/invoices, failed payments, email stack. None of these were on the hosted Checkout page itself; all six are the product's.

**Expected output:** Walkthrough 1 fully filled in with concrete URLs, concrete payment methods observed, concrete 3DS behaviour described, and the owned-vs-Stripe split grounded in direct observation.

### Step 3 — Walkthrough 2: Embedded Checkout (~15 min)

The embedded Checkout path is the same Checkout Session machinery with a different mount — instead of redirecting the user to `checkout.stripe.com`, the session is embedded in your page via a Stripe-served iframe or web component.

The simplest observation path, without writing code: open the [Embedded Checkout docs](https://docs.stripe.com/payments/accept-a-payment?platform=web&ui=embedded-form) <!-- needs-research: confirm URL and whether it exposes a live demo at lab date --> or the [Embedded Checkout product page](https://stripe.com/payments/checkout#embedded) <!-- needs-research: confirm URL --> — Stripe historically includes a live demo of the embedded UI on these pages. Interact with it using the same test cards.

For each of the following, note the specific delta vs. the hosted walkthrough:

1. **Mount surface.** Is the Checkout UI inside an iframe (common) or a web component (`<stripe-embedded-checkout>` or similar)? Inspect the DOM via DevTools. Note what you can style on the outer page vs. what is locked inside Stripe's iframe.
2. **URL stability.** Does the browser URL stay on the demo page's domain throughout, or does Stripe redirect for any step? (Hosted redirects to `checkout.stripe.com`; embedded should stay on the demo page's domain.)
3. **Surrounding surface.** Does the demo page show a header, product summary, or legal links wrapping the Checkout form? Note what the demo team chose to put there; this is the surface area the product owns on embedded that hosted gives up.
4. **SCA / 3DS challenge handling on embedded.** Run the 3DS card again. Does the challenge appear inline inside the iframe, or does the browser redirect to a bank URL and back?
5. **Success handling.** On completion, does the embedded demo show its own "success" surface on the host page (Stripe fires a completion event; the host page swaps its own UI) or redirect? Note the specific behaviour.

Reference anchor from [chapter 04](../04-stripe-checkout-and-elements.md):

- Stripe Embedded Checkout — **"The user stays on your domain. You can wrap the checkout with your product's header, product summary, and legal links without leaving the page. The checkout form itself is still Stripe-controlled; you style only the outer surface. The brand hand-off is softer (same URL, same header) but not eliminated."**

Fill in the Walkthrough 2 block and the "Delta vs hosted" summary line.

**Expected output:** Walkthrough 2 fully filled in with the mount surface named (iframe or web component), the URL-stability observation, the on-domain wrapping possibilities, the 3DS handling delta, and the success-event handling delta.

### Step 4 — Walkthrough 3: Customer Portal (~15 min)

The Customer Portal is the paying-user surface Stripe prebuilds for update-payment-method, invoice download, plan change, cancellation. On the hosted stack enabling it is a configuration toggle; on the lab, you walk it end-to-end against the subscription you created in Walkthrough 1.

In the Dashboard:

1. Navigate to **Settings → Billing → Customer Portal** (exact path may have shifted; look for "Customer Portal" or "Billing Portal" under Billing / Settings).
2. Verify the default enabled features: **Update payment method**, **Download invoices**, **Switch plans**, **Cancel subscription**, **Update billing address**. Turn **Switch plans** on explicitly; add your test price as a switchable option alongside itself (or add a second test price for a second tier). Save.
3. Generate a portal session for the test customer you created in Walkthrough 1: there is typically a "Preview" link on the Customer Portal settings page, or a "Create portal session" button on the customer's record. Open the resulting URL in a fresh tab.

Walk the Customer Portal surface:

1. **Update payment method.** Click Update → observe the Stripe-hosted card-update UI. Submit a different test card (`4000 0566 5566 5556` — Visa debit success). Return to the portal; the payment-method row should reflect the new card.
2. **Invoice download.** Scroll to the Invoices section. Click an invoice. Observe the Stripe-hosted invoice page (PDF-rendered), the branding fields on it (logo, business name, tax ID if configured), and the download button.
3. **Plan change.** Click Switch plans → observe the plan-comparison surface. Pick a different tier (or the same one) and confirm. Observe the **proration surface** — Stripe tells the user "You'll be charged $X.XX today, prorated for N days remaining in this cycle." **Note the exact phrasing.**
4. **Cancel subscription.** Click Cancel subscription → observe the cancel-confirmation surface. Note the specific date the plan ends (end-of-period vs. immediate), the one-click reactivation link on the confirmation, the email that lands in your inbox.
5. **Count clicks.** From the portal landing page to a completed cancellation, how many clicks? Chapter 03's bar is **fewer than four**. Note whether the Stripe Customer Portal clears the bar.

Reference anchors from [chapter 04](../04-stripe-checkout-and-elements.md):

- **"Link to it from the product's own Billing settings page. A `Manage subscription in Stripe →` link is fine; a full embed is not necessary."**
- **"Preserve feature parity. Everything the user can do in your Billing page (cancel, change plan, download invoice) they can do in the Stripe Portal. Do not fragment."**

Fill in the Walkthrough 3 block and the "Feature parity vs. an in-product Billing page I would build" line.

**Expected output:** Walkthrough 3 fully filled in with concrete flows walked end-to-end, the proration copy captured verbatim, the cancel click-count explicit, and a one-line feature-parity note on what you would and would not duplicate in your own Billing page.

### Step 5 — Test-card findings table (~10 min)

Run the remaining two test cards and fill in the four-row test-card findings table.

- **`4000 0000 0000 9995` — insufficient funds.** Start a fresh Checkout session (you can reuse the hosted or embedded from Steps 2 or 3). Enter the card; submit. Observe:
  - What Stripe shows the user — the error copy, the retry affordance, whether the form stays populated.
  - What the Dashboard event stream shows — look for `payment_intent.payment_failed` with the decline reason code.
  - The product design implication — your **failed-payment banner** copy (chapter 04: "Your card was declined — [Update payment method]", not "URGENT: Account suspended!").
- **`4000 0000 0000 0341` — succeeds on first charge, fails on recurring (dunning simulation).** This card is harder to walk live inside a 75-minute lab because the dunning simulation requires the recurring invoice to fire. Two options:
  - **Option A (recommended, five minutes).** Walk the first charge with this card; observe `payment_intent.succeeded` and `invoice.paid`. For the recurring fail, read [Stripe's dunning / recovery documentation](https://docs.stripe.com/billing/revenue-recovery/smart-retries) <!-- needs-research: confirm URL --> and note what Stripe does (SmartRetries, email reminders, grace period) rather than walking it live. Fill the table row from the docs + your observation of the first successful charge.
  - **Option B (stretch, thirty minutes).** Use the Dashboard's **Test clock** feature (`Developers → Test clocks`) to advance time past the billing cycle so the recurring invoice fires. Observe the `invoice.payment_failed` event, the retry schedule, and the eventual `subscription.updated` state change. Fill the table row from live observation.
- **Generic success recap (`4242 4242 4242 4242`).** You already walked this in Step 2; fill in the row as the baseline reference against which the two failure modes contrast.
- **SCA / 3DS recap (`4000 0027 6000 3184`).** You already walked this in Step 2; fill in the row as the "Stripe handled the SCA surface for free; here is what the user saw" reference.

Reference anchor from [chapter 04](../04-stripe-checkout-and-elements.md):

- **"No fire-and-brimstone email copy. Dunning emails are a brand moment. `Your card was declined — [Update payment method]` is more effective and less damaging than `URGENT: Account suspended!`."**
- **"An in-product banner when a payment is overdue, pointing to the billing portal. A grace period where the paid plan continues to work for a few days — set in Stripe Billing settings. Downgrade behaviour when grace expires."**

**Expected output:** Test-card findings table with four rows (generic success, 3DS, insufficient funds, dunning simulation), each cell populated from direct observation except the dunning-row-via-docs variant which is clearly flagged.

### Step 6 — Surface-ownership table and "What Elements would additionally demand" (~10 min)

Fill in the two synthesis blocks.

**Surface-ownership table.** One row per surface in the end-to-end journey. Suggested rows:

- Pre-checkout confirmation (modal or page between Upgrade click and Stripe).
- Checkout UI itself (card fields, wallet buttons, 3DS challenge, address, tax line).
- Success redirect / success page.
- Receipt email.
- Billing settings page (in-product).
- Customer Portal (update card, invoices, plan change, cancel).
- Failed-payment banner in-product.
- Dunning / retry schedule.
- Trial-ending reminder email.
- Compliance (PCI, SCA, tax).

For each: mark **Stripe** or **Product** (or **Shared** with a note), and one-line evidence from the walkthrough. For example: *"Checkout UI itself — Stripe — observed at `checkout.stripe.com`; I could not restructure the form or add fields."*

**What Elements would additionally demand.** From what you observed Stripe handling for free on hosted/embedded, list the behaviours the product would need to own on an Elements build. Chapter 04 names: the wallet-button surface, inline validation surfacing, loading states, error-handling UI, Stripe PaymentIntent lifecycle, the SCA challenge flow (via `confirmPayment`), retry logic, mobile keyboard / viewport interaction. **Ground each bullet in what you observed in the walkthrough** — not what the chapter tells you.

Reference anchors from [chapter 04](../04-stripe-checkout-and-elements.md):

- Stripe Elements — **"Full control of the surface. The checkout looks like your product and nothing else. Weeks of engineering vs. a day. Ongoing maintenance of a checkout flow that Stripe keeps improving under you. Higher PCI compliance scope (SAQ A-EP)."**
- **"Poorly-built Elements checkouts routinely underperform hosted by 10–30% because the team did not invest in the retry logic, the 3DS challenge, the wallet buttons, the loading states, or the copy."**

**Expected output:** Surface-ownership table with ≥ 8 rows; "What Elements would additionally demand" list with ≥ 5 bullets, each grounded in a specific observation from Walkthroughs 1–3.

### Step 7 — Checkpoint (~5 min)

Re-read the whole deliverable end-to-end. Verify:

- [ ] All three walkthroughs have every field in their scaffold populated. No blank cells. `N/A` is allowed where the lab path did not surface a specific behaviour (e.g., Apple Pay in a non-Apple-Pay region) — called out explicitly, not left blank.
- [ ] Every walkthrough names the specific host / URL pattern observed.
- [ ] The surface-ownership table has ≥ 8 rows with the Stripe / Product split marked and one-line evidence.
- [ ] The test-card findings table has four rows with observable details per cell; the dunning-row-via-docs variant is flagged if used.
- [ ] The "What Elements would additionally demand" list has ≥ 5 bullets, each grounded in a specific observation (not a chapter quote).
- [ ] No real card number, no production key, no activation data was entered at any point. The Dashboard mode indicator still reads "Test mode".
- [ ] The whole file is under 4 pages of Markdown and reads in ~5 minutes.
- [ ] The three forward-facing claims from chapter 04 that this lab tests directly are all evidenced: (1) hosted gives you PCI SAQ A, SCA, wallets, local methods for free; (2) the product still owns six surrounding surfaces regardless of integration shape; (3) hosted or embedded is the founding-stage default.

If any checkbox fails, go back and walk the specific surface again before counting the lab complete.

---

## Stretch

- **Receipt-email branding configuration.** In the Dashboard, navigate to **Settings → Branding** (or equivalent). Upload a test logo, set the primary colour to a brand hex, set the business name and support email. Re-run the Walkthrough 1 Checkout; capture the receipt email that lands; compare to the un-configured baseline. Note three specific surface deltas (logo placement, colour accents, "From" name).
- **Trial-mode walkthrough.** In the Dashboard, add a 7-day trial period to the test price. Create a new Checkout session; walk through with the generic success card. Observe how the session copy changes ("Try free for 7 days, then $20/mo" or similar). Note the Dashboard event stream — does `invoice.paid` fire immediately, or does Stripe create a trial-state subscription with a future charge? Capture one sentence on the pre-checkout copy change this would drive in the product's surrounding surface.
- **Plan-change and proration walkthrough.** Add a second test price (`Lab Team — $60 / month`). Via the Customer Portal (or a fresh session), switch the test customer from Lab Pro to Lab Team mid-cycle. Capture the **verbatim proration copy** Stripe shows. Compare to [chapter 04's](../04-stripe-checkout-and-elements.md) rule: *"the pre-checkout confirmation needs to show the prorated amount honestly (`You'll be charged $7.31 now — pro-rated for 11 days remaining in your cycle`)"*. Does Stripe's copy clear the bar? Note what you would adjust if you were writing the product-side pre-checkout surface.
- **Stripe Dashboard branding setup handoff doc.** Produce the handoff doc [exercise 04's Part 3](../exercises/exercise-04-stripe-elements-checkout-integration.md#part-3--the-stripe-dashboard-branding-configuration-10-min) describes — logo and icon paths, primary colour hex, business name, support email and URL, which payment methods to enable, Checkout session parameters, Customer Portal configuration — grounded in what you walked in Steps 2 and 4. A full stretch merges the lab-02 observation with the exercise-04 deliverable.
- **Dunning-via-test-clock.** Use the Dashboard's **Test clocks** feature to advance the test customer's billing cycle past the next invoice. Observe `invoice.payment_failed` on the dunning card, the SmartRetries schedule, the email Stripe sends automatically, and the eventual state transition. Compare to [chapter 04's](../04-stripe-checkout-and-elements.md) "grace period where the paid plan continues to work" pattern. This stretch materially informs the product's failed-payment banner and downgrade flow.
- **Pair cross-check.** If you can pair with another learner, each of you walks the three surfaces independently and then compares. Where you disagree on "Stripe owned X" vs "Product owned X" is the lesson — the boundary is clearer in some surfaces than in others (receipt email: Stripe sends, product brands — Shared), and the disagreement is where the ownership language sharpens.

## What this lab is not

- **It is not [exercise 04](../exercises/exercise-04-stripe-elements-checkout-integration.md).** Exercise 04 **writes the decision memo** (hosted vs. embedded vs. Elements), **designs the six surrounding surfaces** (pre-checkout, post-checkout, billing settings, failed-payment banner, receipt email, trial-ending reminder), writes the Stripe Dashboard branding handoff doc, lists the analytics events, and writes the compliance paragraph — all for a chosen founding-stage product. This lab **walks Stripe's test-mode surfaces on paper** and produces an observation crib sheet — no decision memo, no surface designs, no shipped artefacts. Doing both means the exercise's "what hosted gives you for free" and "what the product still owns" paragraphs are written from direct observation rather than doc skim.
- **It is not a Stripe integration tutorial.** The lab does not install the Stripe SDK, write any backend code, configure webhook listeners, or deploy anything. Stripe's own [quickstart docs](https://docs.stripe.com/payments/quickstart) <!-- needs-research: confirm URL --> are the integration tutorial; this lab is one layer upstream of that — the designer-literacy walkthrough that informs what to spec.
- **It is not production data.** Every step runs in **test mode**. Do not enter a real card number at any point; do not activate the Stripe account's payouts in this lab; do not create real customers or real products. If you accidentally slip to Live mode in the Dashboard, close the tab and re-open in Test mode.
- **It is not a compliance review.** The lab observes PCI / SCA / tax surfaces but does not establish compliance posture — counsel and the engineering lead own that call. [Chapter 04's](../04-stripe-checkout-and-elements.md) "Tax, compliance, and the regulatory surface" section names what to flag; the lab produces the ground-truth surface observations that inform the flag.
- **It is not the pricing decision.** The lab does not critique the $20 price point or the Pro / Team tier split used in the test product. Those are deferred decisions ([chapter 06](../06-ownership-boundary-with-gtm.md)). The lab critiques the **checkout surface shape** — what Stripe handles, what the product handles, what the transition between them feels like.
