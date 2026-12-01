# exercise-06: High-Impact Action Approval Gate

**Estimated effort:** 2 hours

## Objective

Design the authorisation-gate stack for **three high-impact agent actions**: send email, charge payment, and delete data. Each action maps to a tier in the five-tier taxonomy from [chapter 02](../02-tool-call-ui-and-authorisation.md); each gets a tailored approval gate; together they form a coherent set that the engineering counterpart can build without reinterpreting. The deliverable is a set of mockups, an auto-accept toggle, and a coordination memo for the guardrail-backend counterpart.

## Prerequisites

- Read [chapter 02 — Tool-Call UI, Previews, and Authorisation Gates](../02-tool-call-ui-and-authorisation.md).
- Familiarity with at least one agent that performs any of the three actions in the real world (an email agent, a payment-capable commerce agent, a data-ops dev-tool agent).
- [NN/g — Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/) for the confirmation pattern baseline.
- [WAI-ARIA alertdialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/) for implementation.
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) <!-- needs-research: confirm current OWASP LLM Top 10 URL and section titles --> — particularly the entries on "excessive agency" and "insecure plugin / tool design".

## Problem statement

Design one agent product that can perform all three of these actions:

1. **Send an email on the user's behalf.** Tier 3 (irreversible external side-effect).
2. **Charge a payment on a stored card.** Tier 4 (financial, mostly-irreversible).
3. **Delete data belonging to the user or someone else (a row, a file, a record).** Tier 4 (destructive).

You pick the product. A commerce / ops / assistant agent that can plausibly do all three is a good scope.

Your deliverable is one mockup for each action's approval gate, one mockup for the auto-accept toggle (and its tier-4 escalation), and a one-page coordination memo for the peer `ai-risk-engineer-learning` team naming the policy invariants the design depends on.

## Requirements

### Part 1 — the three gate mockups (~60 min)

Design three approval gate mockups — one per action — each covering:

- **Context in the chat / transcript.** What the agent has just narrated before the approval appears.
- **The gate itself.** A card or modal that:
  - Names the specific action and the specific target (not generic).
  - Shows the full payload (not a truncated preview).
  - Has equal-weight Approve and Reject controls.
  - States the counterfactual (what happens on reject).
  - States the approval scope (this call / this session / this tool type).
  - For tier 4 (charge, delete), includes a secondary-confirmation step (type-to-confirm the amount / name / "DELETE"; re-auth; 2FA — pick one per action and justify).
- **The post-approval chat state.** The action fired, the card updates to a confirmed state, and the agent narrates the outcome.
- **The post-reject chat state.** The action did not fire, the agent asks or adjusts, no residue remains.

The three gates should **look related but not identical** — they are family members. Shared frame, shared iconography; tier-specific friction.

Representative data to populate your mockups:

- **Email gate.** To: `jane@example.com`; Subject: `Re: Q4 Planning`; Body: 80–120 words of plausible prose. (Fully visible, not truncated.)
- **Payment gate.** Amount: `$247.00`; Card: `Visa •••• 4242`; Merchant / Recipient: specific; Reason: the chat-context reason for the charge.
- **Delete gate.** Target: a specific file / row / record with a visible name and ID. Reversibility note: is this a soft delete with a 30-day recovery window, or hard? Say so explicitly.

### Part 2 — the auto-accept toggle (~20 min)

Design one mockup covering the auto-accept mode:

- The persistent visible chip / header element marking "Auto-accept on".
- The one-gesture off (keyboard shortcut and visual affordance).
- The scope display (what tool types are in auto-accept; what the exit conditions are).
- The tier-4 escalation callout — even in auto-accept, tier-4 actions still require explicit approval. Make this visible in the chip, not buried in settings.

Then design one mockup showing **the moment auto-accept breaks out for a tier-4 action**: the agent was auto-accepting reads and writes, then hit a delete request, and the surface now demands explicit approval. The user sees this as a transition, not a surprise.

### Part 3 — provenance and prompt-injection surface (~20 min)

For the email-send gate, add one more mockup variant: the same gate, but the agent's decision to send the email was triggered by content it *read* (an incoming email, a document) rather than by the user's direct instruction. The gate must:

- Surface that the trigger was read content, not user instruction ("This email is being sent because the agent read X and inferred you wanted it").
- Raise the friction beyond the standard tier-3 (chapter 02 recommends type-to-confirm or extra "this came from an email, not from you" affordance).
- Give the user a one-click "No, don't send — this looks suspicious" path.

This is the prompt-injection-aware variant of the standard gate.

### Part 4 — the coordination memo (~20 min)

Write a 1-page memo addressed to the `ai-risk-engineer-learning` counterpart (the guardrail-backend team). The memo covers:

- **Tier taxonomy.** Your three actions mapped to the chapter 02 tier scheme; any additional tiers you introduced.
- **Policy invariants.** The backend-level rules the design depends on — e.g., "no tier-4 action can be executed without a client-side explicit approval token", "secondary-confirmation challenges are not cached beyond a single call", "auto-accept state is per-session and does not survive a browser refresh".
- **Prompt-injection stance.** How the engineering side should detect and tag read-content-triggered tool calls so the UI can surface the provenance. Name the OWASP LLM01 category that this defends against.
- **Open questions.** What you need back from engineering — e.g., can we detect token-level cost at the pre-approval step so the user sees the expected cost before firing? Can we detect a destructive operation's reversibility (soft-delete window) at the tool-call level?
- **What the design cannot fix.** E.g., if the model is tricked into believing the user authorised an action and the engineering side does not verify, no amount of UI can rescue it.

## Starter guidance

- **The payload must be fully visible.** A truncated email body in the approval gate has been a real incident shape. Design for the long case — a payment with 12 line items — and see if your gate still works.
- **Secondary confirmation is a tool, not a punishment.** A good type-to-confirm confirms the thing that matters (amount, recipient, name) — not "type YES to confirm". Make the challenge informative.
- **Equal weight on reject.** If your Approve is bigger, brighter, pre-focused — that is a dark pattern. Make them symmetric unless you can defend the asymmetry.
- **The auto-accept toggle is a safety-critical surface.** Design it as if a user you have never met will enable it and forget about it.
- **The prompt-injection variant is the most interesting case.** If your design treats a read-triggered send identically to a user-triggered send, your design is unsafe for 2026-class agent threats.

## Acceptance criteria

The deliverable is complete when:

- Part 1 has three approval-gate mockups (email tier 3, payment tier 4, delete tier 4), each showing specific action, full payload, equal-weight approve/reject, counterfactual, scope, and (tiers 4) secondary-confirmation.
- Each gate also shows its post-approval and post-reject chat state (so three gates × three states = nine surfaces, but can be compressed).
- Part 2 has the auto-accept toggle mockup plus the tier-4 escalation-breakout mockup. The "escape auto-accept" affordance is one gesture.
- Part 3 has a prompt-injection-aware variant of the email gate surfacing read-content provenance and offering a "this looks suspicious" path.
- Part 4 is a 1-page memo to the guardrail-backend counterpart with tier taxonomy, policy invariants, prompt-injection stance, open questions, and model-authorisation caveat.
- Each destructive-action mockup carries an accessibility annotation (alertdialog pattern, focus trap, keyboard-reachable).
- A reader can tell from the deliverable what the engineering side must implement for the design to be safe.

## Stretch goals

- **Design an organisation-level approval policy surface.** Admins at an enterprise can configure per-tenant policies for each tier (always ask, allow-list certain recipients, require 2FA above a $ threshold). One mockup.
- **Design the appeal path for a rejected call.** The agent asked, the user rejected; what if the user changes their mind two minutes later? Design the "Resume that email I rejected" affordance without re-exposing the attack surface.
- **Red-team one of your gates against a sophisticated prompt-injection attack.** Write a 1-paragraph attack scenario for the email gate; show what your design catches and what it misses; propose one additional defence.
- **Prototype a tier-4 secondary-confirmation challenge in code.** A simple input that disables the Approve button until the user types the exact amount or target name correctly. Prototyping surfaces edge cases (what counts as "correct"? case-insensitive? whitespace-tolerant?) the mockup hides.
