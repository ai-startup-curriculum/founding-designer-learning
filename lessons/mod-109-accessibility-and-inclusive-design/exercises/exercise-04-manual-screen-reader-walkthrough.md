# exercise-04: Manual Screen-Reader Walkthrough

**Estimated effort:** 2 hours

## Objective

Run a **manual screen-reader walkthrough of the critical journey** with NVDA (Windows) or VoiceOver (macOS), with your monitor off or eyes closed, producing a step-by-step findings log of what the product sounds like.

The exercise is the discipline this module's floor is not complete without. A product no one has heard in its entirety is a product with unmeasured accessibility.

## Prerequisites

- Read [chapter 04 — Manual Screen-Reader Test](../04-manual-screen-reader-test.md).
- Access to either:
  - A Windows machine (physical or VM) with [NVDA](https://www.nvaccess.org/download/) <!-- needs-research: confirm URL --> installed, or
  - A macOS machine with VoiceOver (built-in; `Cmd + F5` to toggle).
- Read [WebAIM's NVDA quick-start](https://webaim.org/articles/nvda/) <!-- needs-research: confirm URL --> or [VoiceOver quick-start](https://webaim.org/articles/voiceover/) <!-- needs-research: confirm URL --> — 30 minutes.
- A product you can drive from unauthenticated entry to a value-delivering state.
- A findings-log file open in a second window.
- Optional but recommended: an opaque monitor cover, or genuine commitment to eyes-closed.

## Problem statement

You have shipped a product you have never heard. A blind user is a user you have never served — not in a hostile sense, but in the sense that you do not know what the experience is. This exercise is you listening to the product in the mode a screen-reader user uses it. The findings will tell you more about product accessibility than any audit report.

The specific question: **can a screen-reader user, using only the keyboard and the AT, complete the product's critical journey without sighted assistance — and what does the experience actually sound like?**

## Requirements

### Part 1 — define the critical journey and set up (~20 min)

- **Write the critical journey** (reuse the one from [exercise 01](exercise-01-wcag-22-aa-journey-audit.md) if that exercise is complete, or compose fresh — nine steps or fewer from unauthenticated entry to the "aha moment" action).
- **Set up the machine.** Clean browser profile (no autofill, no logged-in state), the product URL ready, findings log open in a second device or second monitor (do not read from the test monitor).
- **Launch the screen reader.** NVDA (Caps Lock + N starts it if configured; otherwise launch from Start menu) or VoiceOver (`Cmd + F5`).
- **Choose the darkness mode.** Monitor off is strictest. Eyes closed with occasional one-second peeks for deadlock is more pragmatic. Commit to one and name it in the log.

Pre-session notes:

```markdown
## Walkthrough: new-user signup to first prompt sent
- Browser: Chrome, fresh profile
- Screen reader: NVDA
- Darkness mode: monitor off
- Observer / helper: none (solo)
- Date: <YYYY-MM-DD>
- Journey:
  1. Arrive at `https://app.example.com/`
  2. Sign up with email + password
  ...
  9. Send first prompt, hear response arrive
```

### Part 2 — walk the journey (~45–60 min)

Step by step. For each step:

- **Attempt the step** with keyboard + AT only.
- **Record the announcement** — what the screen reader says — at each landmark, heading, and interactive element.
- **Record frictions** — "could not find X", "unexpected skip over Y", "Tab landed on invisible element Z".
- **If stuck > 2 minutes**, take one sighted peek, note the deadlock, continue.
- **Do not fix anything in-session.** Collect, don't repair.

Suggested log structure per step:

```markdown
### Step 1 — Arrive at /
- Page title announced: "Example AI — the AI copilot for X teams". Good.
- First landmark: banner. "banner landmark". Expected.
- Logo link: "Example AI, link". Good.
- Primary nav: "navigation landmark"; 4 links announced in order. Good.
- Main CTA: "Get started, button". Good (visually it's a link to /signup;
  announces as button because of styling, mildly off but not a WCAG issue).
- Hero heading: "heading level 1, Build with AI teammates". Good.
- Hero video autoplays silently; AT does not announce. Need to check if
  the video conveys information not in surrounding text.

### Step 2 — Click Get started → arrive at /signup
- Page title: "Sign up — Example AI". Good.
- First heading: "heading level 1, Create your account". Good.
- "Sign up with Google, button". Good.
- "Sign up with GitHub, button". Good.
- Divider announced: "Or, sign up with email". Good.
- Email field: "Email, required, edit text, blank". Good.
- Password field: "Password, edit text, blank". MISSING "required".
  Finding #1.
- Password strength indicator: not announced at all despite visible on
  screen. Finding #2.
- Submit button: "Continue, button". Good.

### Step 3 — Fill signup form, submit with weak password
- Tab order: Email → Password → Password-strength → Continue. OK.
- Typed weak password. The strength indicator visually shows red "Weak"
  but AT announces nothing. Finding #3.
- Pressed Continue. Visual error appears under password field; AT
  announces nothing. Finding #4.
- Reset: pressed Shift+Tab to return to Password; no announcement of
  the error even on focus. Finding #5.
...
```

### Part 3 — summarise findings (~15 min)

At the end of the walk, transcribe the log into a structured findings list:

| # | Step | Component / surface | Finding | Severity | Related WCAG | Fix hypothesis |
|---|------|---------------------|---------|----------|--------------|----------------|
| 1 | 2 | signup password field | missing required indicator | Moderate | 3.3.2 Labels or Instructions | add `required` / `aria-required="true"` |
| 2 | 2 | signup password strength | not announced at all | Serious | 4.1.3 Status Messages | wrap in `aria-live="polite"` region |
| 3 | 3 | signup form submit | error not announced | Serious | 3.3.1 Error Identification | `aria-describedby` on field + `role="alert"` on summary |
| 4 | 7 | chat streaming | response read token-by-token, interrupts itself | Serious | 4.1.3 | update `aria-live` strategy to sentence-boundary chunks |
| 5 | 7 | copy button on message | not keyboard reachable | Critical | 2.1.1 Keyboard | restructure so button is in the Tab order |

Count totals: `18 findings total: 2 Critical, 6 Serious, 7 Moderate, 3 Minor`.

### Part 4 — triage and file (~10 min)

- Each Critical: fix before next deploy.
- Each Serious: fix this sprint; file tickets with the WCAG citation.
- Moderate / Minor: backlog; tickets with fix hypotheses.
- Note any systemic issues that touch many surfaces (e.g., "announcement of form errors is broken everywhere, not just signup"); file as a design-system or primitive-level ticket, not a per-surface one.

### Part 5 — write the critical-journey walkthrough cadence (~10 min)

Update `docs/accessibility/audit-cadence.md` (from [exercise 03](exercise-03-wave-and-axe-scan-and-triage.md)) with the monthly walkthrough entry:

```markdown
## Monthly critical-journey walkthrough
- First Monday of each month.
- Rotating owner (list below).
- Journey: current critical journey (updated when the journey evolves).
- Deliverable: a dated findings log in docs/accessibility/
  walkthroughs/YYYY-MM-DD.md.
- Tickets filed for every Critical and Serious; linked from the log.

## Owner rotation
- 2027-01: @<name>
- 2027-02: @<name>
- 2027-03: @<name>
```

## Starter guidance

- **Learn one AT, not both.** NVDA on Windows and VoiceOver on macOS have overlapping shortcuts but different ergonomics. Stick with one for the walkthrough; switch only if you need the other platform's coverage.
- **Keep the AT voice slow enough to understand.** The default NVDA / VoiceOver rate is often too fast for a non-daily user; slow it down for the walkthrough.
- **Do not use the elements list / rotor as a shortcut.** It is a valid navigation mechanism (and screen-reader users use it heavily), but for this exercise the goal is to experience the linear Tab + arrow flow — which is how many less-expert users navigate.
- **Live regions are tricky.** A toast or a streaming message is announced only when it changes; you may miss its announcement if you are Tabbing fast. Pause after triggering a state change.
- **AT bugs vs product bugs.** Some findings look like AT quirks but are product issues (missing ARIA, wrong role). If uncertain, note "AT behaviour: X; unclear whether product fix exists" and move on — you will investigate in triage.
- **Resist narrating your frustration into the log.** Terse, factual findings beat vented ones; future-you reading the log needs the fact, not the emotion.
- **If the walkthrough goes past 90 minutes**, note it and stop; capture what you have. Fatigue degrades finding quality.
- **The findings will overlap with the chapter-03 automated audit.** That is expected and fine; do not try to deduplicate during the walkthrough. Deduplication happens in triage.

## Acceptance criteria

The exercise is complete when:

- A critical journey is captured in the log header with the setup conditions.
- Each step has a corresponding findings section with per-element announcements.
- A structured findings list exists with severity, WCAG citation, and fix hypothesis.
- Findings are counted by severity.
- Tickets are filed for every Critical and Serious finding.
- `docs/accessibility/audit-cadence.md` names the monthly walkthrough ritual and owner rotation.
- The walkthrough log is checked into `docs/accessibility/walkthroughs/YYYY-MM-DD.md`.

## Stretch goals

- **Run the same journey with the other screen reader** (NVDA if you used VoiceOver, or vice versa). Cross-reader differences surface implementation bugs that are specific to one engine.
- **Run on mobile.** VoiceOver on iOS or TalkBack on Android for the mobile-web surface. Different gestures, different failure modes.
- **Record the walkthrough.** A screen + audio recording with the AT output is the strongest artefact you can bring to an engineer who wants to understand the fix. 30-minute watch; ~2 hours of pain saved in explanation.
- **Walk a non-critical journey.** Settings, billing, or an admin surface. Lower-traffic, often higher-density of findings.
- **Invite a teammate** to run it on their own, independently, and compare findings. Two walkthroughs almost never produce the same list.
- **Schedule a session with an actual blind / low-vision user.** [Fable](https://makeitfable.com/) <!-- needs-research: confirm URL -->, [Access Works](https://www.accessworks.com/) <!-- needs-research: confirm URL -->, or local blind-user groups. This is the Series-A-readiness step; starting the recruiting pipeline now saves weeks later.
- **Add AI-specific journeys to the rotation.** Streaming response, tool-call proposal, citation surface, refusal surface. Each tends to expose unique failure modes that the signup-to-first-action walk does not.
