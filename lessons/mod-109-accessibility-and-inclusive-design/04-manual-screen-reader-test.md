# Manual Screen-Reader Test — NVDA, VoiceOver, and the Critical Journey

## Why this chapter

Chapter 03's automated audit catches the mechanical half of accessibility. This chapter is **the other half** — the one you only find by driving the UI the way a screen-reader user drives it, with your eyes closed or the screen off, listening to the assistive-technology output and noticing what is missing, wrong, or incoherent.

A founding team that ships without ever running a manual screen-reader test is a team that **does not know what their product sounds like**. They may have read all the labels and know what they wrote, but they have never heard them read in sequence, and sequence is what makes the difference between usable and unusable. The way a screen reader announces a complete flow — "heading level 1, Projects; link, Create project; button, Settings; button, Account menu, pop-up button; main region; heading level 2, Recent" — is either something a blind user can navigate by or something they can't, and you cannot tell which without listening.

This chapter covers the floor:

- **The two screen readers to install.** NVDA for Windows and VoiceOver for macOS / iOS. One each; cross-platform coverage comes from running both for critical surfaces.
- **The critical-journey concept.** Not "the entire product"; the one or two flows that cover the product's reason for existing.
- **How to run the walkthrough.** A 60–90-minute structured session with a scorecard, not a vibes-check.
- **What good sounds like.** The common patterns of "this is announced right" and "this is wrong" in a shadcn / Radix / Next.js stack.
- **What to do with findings.** How to triage, who owns the fix, how the critical-journey test becomes a recurring discipline.

Chapter 02 is the ARIA / Radix foundation this chapter tests the behaviour of; chapter 03 is the mechanical pass this chapter picks up where it left off.

## The two screen readers to install

The two assistive technologies with substantial installed base among blind and low-vision users on the Western web:

- **[NVDA (NonVisual Desktop Access)](https://www.nvaccess.org/)** <!-- needs-research: confirm current NV Access URL --> — free, open-source, Windows-only. The most widely-used screen reader in WebAIM's periodic [Screen Reader User Survey](https://webaim.org/projects/screenreadersurvey10/) <!-- needs-research: confirm current WebAIM screen reader user survey URL and that NVDA remains a top-tier reader -->.
- **[VoiceOver](https://support.apple.com/guide/voiceover/)** <!-- needs-research: confirm current VoiceOver user guide URL --> — built into macOS, iOS, iPadOS. The default on Apple platforms, and the only way to test the iPhone / iPad surface a mobile-web user actually experiences.
- **JAWS (Freedom Scientific)** <!-- needs-research: confirm current JAWS URL and that it is still commercially shipping --> — commercial, paid, Windows. Still substantial installed base in some contexts (government, enterprise). Not required at founding stage; pick up at Series A if selling into enterprises where JAWS is dominant.
- **TalkBack** (Android, built-in) — mobile Android equivalent of VoiceOver. Not required at founding stage unless the product has a significant Android-mobile-web user base.

The founding-stage starter set is **NVDA on Windows + VoiceOver on macOS**. If your team is Mac-only, [a Windows virtual machine with NVDA](https://www.nvaccess.org/download/) <!-- needs-research: confirm current NVDA download URL --> runs in Parallels / VMware / UTM in under 30 minutes.

### Minimum keyboard shortcuts to know

You will not learn either screen reader in an hour. You will learn enough in an hour to run a critical-journey test, which is a different and lower bar.

**NVDA (Windows, Chrome or Firefox):**

- `Caps Lock` = NVDA modifier key (configurable).
- `Caps Lock + Down Arrow` = read continuous from cursor.
- `Tab` / `Shift + Tab` = next / previous focusable element.
- `H` / `Shift + H` = next / previous heading.
- `K` / `Shift + K` = next / previous link.
- `F` / `Shift + F` = next / previous form field.
- `B` / `Shift + B` = next / previous button.
- `D` / `Shift + D` = next / previous landmark.
- `Caps Lock + F7` = elements list (see every link, button, heading on the page).
- `Insert + Esc` = stop speaking.

**VoiceOver (macOS, Safari):**

- `Cmd + F5` = toggle VoiceOver on / off.
- `Control + Option` = VO modifier key.
- `VO + Right Arrow` / `VO + Left Arrow` = next / previous element.
- `VO + Space` = activate current element.
- `VO + U` = open rotor (navigate by headings, links, form controls, landmarks).
- `VO + A` = read everything from here.
- `Control` = stop speaking.
- `Tab` / `Shift + Tab` = next / previous focusable element (works normally; VO reads each as you land).

Both screen readers have [a gentle quick-start](https://webaim.org/articles/nvda/) <!-- needs-research: confirm current WebAIM NVDA article URL --> and [VoiceOver quick-start](https://webaim.org/articles/voiceover/) <!-- needs-research: confirm current WebAIM VoiceOver article URL --> documentation at WebAIM; 30-minute reads.

## The critical-journey concept

A founding-stage product has one or two flows that matter above all others. The critical journey is:

- **The signup → first-value flow.** New user arrives, creates account, is onboarded, completes the "aha moment" action. Usually 3–6 screens.
- **The primary daily action.** For an AI product, usually: open the app, start a new chat / task / project, complete it, return to the entry point.

That is the critical journey. Not "the entire product"; the two paths a blind user takes most often. The test is: **can a screen-reader user complete the critical journey with no sighted assistance?**

Not "is every component accessible", which is a longer and less urgent question. Not "does every page meet WCAG 2.2 AA", which is the audit of chapter 03. The specific question is: **does the user reach the goal, using only the screen reader and the keyboard?**

If the answer is no, the product is not usable by a blind user, regardless of how clean the audit reports are. If the answer is yes but requires 40 extra keystrokes or a counterintuitive sequence, the product is usable in a technical sense but hostile; prioritise the friction accordingly.

### Defining the critical journey for this product

Write it down before the test. A paragraph, with named steps:

> **Critical journey: new user to first agent run.**
>
> 1. Arrive at `/signup` via a marketing link.
> 2. Fill signup form (email, password or SSO) and submit.
> 3. Land on onboarding (3 steps: welcome, workspace name, invite teammates).
> 4. Skip the invite step.
> 5. Land on `/dashboard`.
> 6. Click "New conversation".
> 7. Type a prompt and send.
> 8. See the response stream in.
> 9. Return to dashboard; see the new conversation in history.

Nine steps. The test will walk each one.

## How to run the walkthrough

A 60–90-minute structured session.

### Pre-session setup (10 min)

- Pick a machine with a fresh profile (no autofill, no logged-in state) in the target browser.
- Have the critical journey written on a second device or a printout — do not read it from the same screen.
- Open a scorecard document in a second-monitor or notes app.
- Launch the screen reader. Turn the monitor off, or close your eyes, or use an opaque cover. The point is that your sighted perception is not helping.

### The walkthrough (40–60 min)

Walk the journey, step by step, using only the keyboard and the screen-reader. For each step:

- **Attempt the step.** No peeking.
- **If stuck**, note why — "could not find the signup form", "pressed Tab but nothing happened", "the button announced no label".
- **If stuck for more than two minutes**, allow yourself one sighted check to proceed, and record the stop.
- **Record the announcement**. For each landmark / heading / interactive element you encounter: what did the screen reader say? Is it the right thing?
- **Do not fix anything in-session.** The point is to collect findings, not to interrupt the flow.

Keep a running log by step:

```
Step 1 — Arrive at /signup
  - Page title announced: "Signup — Acme". Good.
  - First heading: "Create your account". h1. Good.
  - First form field: announced "Email, required, edit text". Good.
  - Second form field: announced "Password, edit text". MISSING "required".
  - Submit button: announced "Button". NO LABEL. Fail.

Step 2 — Fill signup form
  - Typing works.
  - Pressed Tab from Email to Password. Order correct.
  - On error (bad email format), error text appeared visually but was NOT announced.
  - aria-describedby missing on Email field.
```

### Post-session analysis (10–20 min)

Collect the log into a triage document. For each finding:

- **Severity.** Blocking (the user cannot proceed) / Serious (the user can proceed but is confused) / Minor (the user proceeds with a small roughness).
- **WCAG citation** if the finding maps to a specific criterion.
- **Component or surface** that owns the fix.
- **Fix hypothesis** — usually one line.

The triage document is the deliverable. It feeds the next sprint's accessibility work.

## What good sounds like

A critical-journey walkthrough on a well-built shadcn + Radix + Next.js product should sound like:

### On entering a page

- Page title announced on load.
- The first heading (an `<h1>`) is announced as "heading level 1, …".
- Landmarks are present: a `<main>`, a `<nav>`, a `<header>`.

### On tabbing through

- Each interactive element has a programmatic name: "Email, required, edit text, blank", "Continue, button".
- Focus is visible (sighted check later) and lands where the DOM says it should.
- Hidden elements (closed dialogs, collapsed accordions) are skipped — not focusable, not read.

### On activating

- A button with `Enter` or `Space` does what its name promised.
- A dialog opens; focus moves into the dialog; the dialog's title is announced.
- A menu opens; focus moves into the menu; arrow keys move between items; Enter activates.
- On close of a dialog or menu, focus returns to the element that opened it.

### On filling a form

- Each field has a label, a required indicator if required, and a `aria-describedby` for any help text.
- Errors are announced — either as the field is corrected (`aria-live`) or when focus moves to the field (programmatic association).
- Validation does not interfere with filling: fields do not become inaccessible mid-type, error messages do not steal focus unexpectedly.

### On streaming content (an AI product's unique surface)

- The chat log is in an `aria-live="polite"` region.
- Each incoming message is announced once, not every 300ms as new tokens arrive.
- The user can stop the announcement by interacting (typing, pressing Escape, etc.).
- When the response completes, the user hears "done" or "response complete" — not just abrupt silence (tested with VoiceOver and NVDA; the specific announcement varies).

## What wrong sounds like — a common-failures catalogue

A typical first critical-journey walkthrough surfaces 10–30 findings. The common shape:

- **"Button, button, button."** Three unlabelled icon buttons in a row. Fix: `aria-label` or visually-hidden text.
- **"Group, group, group."** A `role="group"` with no `aria-label` on each — commonly from a hand-rolled radio set that should have been Radix Radio Group.
- **"Image, image, image."** Decorative images not marked `alt=""`; AT announces the file name.
- **"Heading level 1, heading level 3."** A heading hierarchy that skips; the `<h3>` is visually small so someone set it to `<h3>`, but structurally it is the next heading under `<h1>` so it should be `<h2>`.
- **"Blank, blank, blank."** An unlabelled form field. Fix: `<Label htmlFor>` properly associated.
- **Silent form error.** User submits an invalid form; the UI shows a red border, but AT announces nothing. Fix: `aria-live` region for the summary OR `aria-describedby` linking the field to its error on focus.
- **Modal with no return focus.** User opens a modal, closes it, focus lands at document root; user has to Tab from the top of the page to resume. Fix: Radix Dialog handles this; a DIY modal does not.
- **Tooltip announced as "Tooltip, button".** A hover-triggered tooltip on a button that doesn't dismiss on blur; the content is announced in-line with the button label, making the label unintelligible. Fix: use Radix Tooltip, which handles this correctly.
- **Live region spam.** A toast system using `aria-live="assertive"` fires on every notification, interrupting the user mid-task. Fix: `aria-live="polite"` for non-urgent toasts; `assertive` only for errors the user must act on.
- **Streaming chat that re-announces on every token.** Either the `aria-live` region updates too often, or the re-render strategy is wrong. Fix: `aria-live="polite"` + `aria-atomic="false"` + update only when a sentence boundary is reached.

A list of twenty of these is the normal first-audit yield. Fixing the primitives (Button label pattern, Icon-button requirement, Form-field association) cascades fixes across every surface that uses them.

## The AI-aware journey — a specific screen-reader test

AI-aware products have failure modes a generic walkthrough misses. A supplementary pass focusing specifically on:

### Chat / agent surfaces

- **Streaming message announcement.** Put VoiceOver / NVDA in a response; is each sentence read, is the whole thing re-read, is nothing read?
- **Tool-call proposal.** A tool-call card appears; the screen reader should announce its type ("Tool call proposed: web search; press Enter to approve, Shift+Tab to inspect"). If the card appears silently, it is invisible to AT.
- **Citation cards.** A citation link in a message should be reachable by keyboard and announced ("link, citation 1, example.com"). A popover with the snippet should be openable on focus.
- **Refusal / safe-completion.** When the model refuses, the refusal text must be announced like any other response — not styled as a muted aside the AT skips.
- **Confidence surface.** A confidence indicator ("Low confidence" badge) should be announced alongside the message content, not as an icon the AT names "image".

### Agent and automation surfaces

- **Status transitions.** When the agent moves from "working" to "waiting for approval" to "complete", each transition should be announced (small, polite `aria-live` region).
- **Multi-step task progression.** A step list ("Step 2 of 4: Reviewing files") should be a `role="status"` or an `aria-live` region.
- **Error / halted states.** When the agent stops because of an error, the error must be announced immediately; a silent halt is indistinguishable from a working agent.

[mod-104](../mod-104-ai-specific-ux-patterns/) and [mod-105](../mod-105-agent-interaction-and-tool-calling-ux/) describe the pattern inventory; this chapter is about *testing* those patterns with AT.

## Cadence and ownership

### Who runs the walkthrough

A critical-journey walkthrough is 60–90 minutes. At founding stage, the designer runs the first, the implementing engineer runs the second (so both have heard the product), and after that someone on the team runs it monthly.

The best cadence: **monthly critical-journey walkthrough on main**, rotating owner. The walkthrough owner for the month writes up the findings and schedules them with engineering. Over six months, the monthly discipline produces a product that is much more accessible than any Series-A-era audit retrofit could produce.

### Where the user test fits

The walkthrough-by-designer is **a necessary first pass**. It is not a substitute for **a session with an actual blind / low-vision user**, which is the strongest signal available and the one most founding teams defer indefinitely.

Running a 1-hour session with a screen-reader user, recruited through:

- **[Access Works](https://www.accessworks.com/)** <!-- needs-research: confirm Fable (formerly Access Works) URL; the Fable platform runs user research with disabled participants -->,
- **[Fable](https://makeitfable.com/)** <!-- needs-research: confirm current Fable URL -->,
- **the local chapter of the [American Council of the Blind](https://www.acb.org/)** <!-- needs-research: confirm current ACB URL and that they facilitate user-research introductions --> or [RNIB](https://www.rnib.org.uk/) <!-- needs-research: confirm current RNIB URL --> for European contexts,

produces 10× the signal of a designer walkthrough. Budget this for the Series A readiness sprint; it is the highest-leverage single hour you can spend on accessibility as a product matures.

## Pairing the manual pass with the automated pass

The automated pass (chapter 03) and the manual pass (this chapter) complement each other:

| Issue type | Automated catches | Manual catches |
|---|---|---|
| Missing `alt` | ✓ | ✓ (via "image, image, image") |
| Missing form label | ✓ | ✓ (via "blank, blank") |
| Low contrast | ✓ | — |
| Missing `<main>` landmark | ✓ | ✓ (via awkward navigation) |
| Invalid ARIA | ✓ | — |
| Illogical focus order | — | ✓ |
| Focus trap in modal that never releases | — | ✓ |
| Unannounced error | ✓ (partial — detects missing association) | ✓ |
| Unintelligible screen-reader announcement | — | ✓ |
| Streaming chat that spams AT | — | ✓ |
| Tool-call card that is silent | — | ✓ |
| Modal with no return-focus | — | ✓ |
| Illogical reading order | — | ✓ |

The manual pass covers the right-hand column. The automated pass covers the left. Both are cheaper than the Series-A retrofit.

## What NOT to carry at this chapter's altitude

- **The automated pass** — chapter 03.
- **The legal baseline** — chapter 05.
- **Inclusive design beyond compliance** — chapter 06.
- **The handoff checklist** — chapter 07.

## Summary

- **A critical-journey screen-reader walkthrough is the half of accessibility the audit cannot catch.** Running it is non-negotiable for a product any blind user will touch.
- **Install NVDA for Windows and VoiceOver for macOS.** JAWS and TalkBack are Series-A additions.
- **Learn the minimum shortcuts to drive each.** 30 minutes of WebAIM's quick-start articles is enough to run a walkthrough; it is not enough to be an expert.
- **Define the critical journey explicitly** before the test. Signup to first value, plus the primary daily action. Nine steps or so.
- **Walk the journey monitor-off / eyes-closed**, logging the announcement at each step. Do not fix in-session; collect findings.
- **Expect 10–30 findings on a first walkthrough.** Common shapes: unlabelled buttons, decorative images announced, skipped headings, silent form errors, modals without return-focus.
- **AI products have unique failure modes** — streaming message spam, silent tool-call cards, unannounced refusals, status transitions that never speak.
- **Run monthly, rotate the owner.** User-test with an actual screen-reader user at Series A readiness.
- **Automated and manual passes complement, not replace, each other.** The audit is necessary; the walkthrough is where you find the bugs the audit cannot see.

Chapter 05 picks up **the legal baseline** — the ADA and European Accessibility Act framing that makes WCAG 2.2 AA a procurement-level requirement, not just an engineering preference.
