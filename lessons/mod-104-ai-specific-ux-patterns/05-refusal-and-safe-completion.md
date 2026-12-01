# Refusal, Safe Completion, and Safety Surfaces

## Why this chapter

Every AI product has a refusal surface, whether or not the design team has acknowledged it. Users will request things the model (or the product) will not do — unsafe, out-of-scope, out-of-policy, or simply impossible. The way the surface handles that moment is a high-impact design decision. A bad refusal reads as *the product is broken* or *the product is condescending*; a good refusal reads as *the system is transparent about what it does, and here is what to try next.*

This chapter covers the design of **refusal wording** (what the model says when it will not comply), **safe completion** (how a partially-refused output still gives the user something useful), **routing** (where "I can't help with that" sends the user — docs, human support, an alternative tool), **dangerous-action confirmations** (for operations the model *can* do but should not do without an extra beat), and **consent gates** (for operations that use data in new ways). The guardrail *backend* — what the model actually refuses and why — is owned by the engineering counterpart on this curriculum, [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/) (level 25). The design chapter's job is the *surface* those guardrails produce.

Grounded in [HAX Guidelines 1 ("make clear what the system can do"), 7 ("support efficient dismissal"), 11 ("make clear why the system did what it did")](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), [Google PAIR's Errors + Graceful Failure chapter](https://pair.withgoogle.com/guidebook), [Anthropic's published safety thinking in Claude's Constitution / Constitutional AI](https://www.anthropic.com/news/claudes-constitution) <!-- needs-research: confirm current Anthropic constitutional-AI page URL --> and the [OpenAI Model Spec](https://openai.com/index/introducing-the-model-spec/), and [IBM Design for AI — accountability](https://www.ibm.com/design/ai/).

## Refusal wording — the four-move template

A good refusal does four things, in roughly this order. Any refusal missing one of them reads as either rude or broken.

- **Acknowledge the request.** Not an apology, not a boilerplate — a sentence that shows the system understood what was asked. "You're asking me to draft a message that would impersonate a specific identifiable person…" The acknowledgement also pins the refusal to *this request* rather than reading as a generic block.
- **Name the specific reason for the refusal.** Not "I can't help with that" — "I can't draft content that impersonates a real person because it can be used to deceive." The reason can be a policy reason, a capability reason, a scope reason, or a safety reason; the user deserves to know which. HAX G11 — *make clear why the system did what it did* — applies directly.
- **Offer an adjacent alternative where possible.** "I can draft a message in a generic business-professional tone without naming the person" or "If you're trying to parody a public figure, I can describe how satire differs from impersonation." The alternative is not always available; when it isn't, the refusal is cleaner than a forced recovery.
- **Make the dismissal path quick.** The user can rephrase, close, or route to a human without clicking through a wall. [HAX G7 — support efficient dismissal](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/).

### The three failure modes in refusal wording

- **The scolding refusal.** "I will not help you with that kind of request." Lectures the user, moralises, often implies bad intent where none existed. Over-rotates into safety theatre and produces anti-model backlash. Users whose benign request was moralised at tend not to return.
- **The opaque refusal.** "Sorry, I can't help with that." Does not acknowledge, does not name a reason, does not offer an alternative. Reads as *the product is broken.*
- **The over-cautious refusal.** The model refuses a request it should have completed because a surface word triggered a safety classifier — a historian asking about a controversial topic, a security engineer asking about a vulnerability, a translator working with difficult text. The refusal itself is well-formed; the decision is wrong. The guardrail-backend team owns this calibration; the design surface's job is to make the appeal / escalation path legible.

### A paired example

Bad refusal:
> I'm sorry, but I can't help with that. This content violates our usage policies.

Better refusal (four-move):
> I understood you to be asking for a template email that impersonates your CEO to request a wire transfer. I can't draft that — social-engineering-style impersonation is a common vector for fraud and I don't help with it even when the intent is benign (e.g., a red-team exercise).
>
> Two things I can do instead:
> - **For a legitimate red-team exercise:** draft a non-impersonating phishing-awareness training email that *describes* the social-engineering pattern without executing one.
> - **For an unrelated internal comms need:** draft a general announcement from a CEO about a company update — clearly authored, not impersonated.
>
> If I misread the request, [rephrase](dismiss-and-rephrase) or [reach support](contact-support).

The second refusal is longer. It is not longer because length is a goal; it is longer because it carries the four moves. Shorter is better *when the four moves fit in less space* — on a crisp one-line refusal ("I don't give medical dosing advice; here's how to find a pharmacist") the length is smaller because the request is narrower.

## Safe completion — refuse only the dangerous part

A "safe completion" is a mid-way between full refusal and full compliance: the model refuses the specific dangerous portion of the request and completes the rest. It is the current frontier of refusal UX because it preserves user value without compromising the safety line.

The design work for safe completion:

- **Mark which part was refused.** If the user asked for a five-paragraph analysis of a topic and the model refused one paragraph, the remaining four should render normally and the refused paragraph should be an inline note ("I didn't include the fifth section on <reason> — here's why…"). The user sees *what they got* and *what they didn't* separately.
- **Do not silently drop content.** A safe completion that quietly omits a section without saying so reads as *the model forgot* and breaks the user's mental model of what they asked for. HAX G11 and G18 both apply.
- **Offer per-section alternatives.** "Instead of the fifth section, I can [a] summarise the public-facing version, [b] point to resources, [c] skip it." The user can direct the recovery.

Safe completion is more sophisticated than full-stop refusal and should be reserved for surfaces where the request shape makes the partial-and-labelled output actually useful. It does not fit a one-shot question answer where the whole answer was refused; it fits long-form generation, research, and multi-part workflows.

## Routing — where "I can't" sends the user

A refusal that ends at *"I can't"* is incomplete. The design question is *where next?* Four routes, matched to request type:

- **Rephrase in-place.** The user's request was in the model's capability band but hit a specific block (wording, context, misread). Offer a rephrase affordance; preserve their original prompt so they can edit rather than retype. Appropriate for most borderline cases.
- **Alternative tool / model.** The user's request is out-of-scope for *this* model but may be in-scope for a related one. A coding product refusing a legal-advice request can suggest a legal product; a chat product refusing a long-horizon agent task can suggest the agent product. The router is a UX element, not just an internal routing layer.
- **Documentation.** For "how do I use this" or "can you do X?" where X is not a feature, link to the docs page rather than paraphrasing it. Lower hallucination risk and better trust.
- **Human support.** For high-stakes or ambiguous cases, the surface should offer a clear *speak to a person* path. On enterprise surfaces this is often an admin or an in-app support chat; on consumer surfaces it is more sparingly offered but should still exist for safety-adjacent refusals.

The surface implication is a small, reusable "next steps" component at the bottom of a refusal that renders zero-to-N of the above routes depending on the refusal type. Consistency matters more than variety — the user learns the shape of a refusal if the shape is stable.

## Dangerous-action confirmations

A category of UX decision that is *not* refusal but adjacent: the model *can* do the thing, but doing it without an extra step would be irresponsible. These are the "please confirm" moments. The pattern is older than AI (NN/g's [Confirmation Dialogs: When and How to Use Them](https://www.nngroup.com/articles/confirmation-dialog/) is the canonical reference), but AI adds specific cases.

Specifically AI-adjacent dangerous actions:

- **Send-to-external communication.** "Send this draft email," "post this to the public channel," "publish this to the blog." The model drafted it; the user has to be the one to send. Confirmation step before external-facing actions is an invariant.
- **Irreversible data modification.** "Delete these 400 rows," "overwrite this file." Even if the model is correctly interpreting the user's instruction, the undoability of the operation is worth a confirm. Covered in depth in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) for tool-calling.
- **Spend-adjacent actions.** "Run this agent for up to 30 minutes," "query this dataset at $N per query." Cost confirmation protects the user from runaway operations.
- **Identity / impersonation-adjacent actions.** "Draft under this person's name," "sign this on behalf of the account." The design surfacing the impersonation distinction *before* the draft goes out is a safety move even if the draft itself is benign.

The design of the confirmation itself follows the NN/g rules for destructive dialogs: name the action specifically, label the primary action with the verb (not "OK"), make the cancel path the default-focus, and summarise what will happen. The AI-specific addition is *name what the model will do* ("Claude will run the following three queries on your dataset: …") so the user knows what they are confirming.

## Consent gates — for data use beyond the request

A distinct surface from dangerous-action confirmation: the consent gate is for *data usage* rather than *action execution*. Three categories:

- **Training-data consent.** "Can we use your chats to improve our models?" with explicit off-by-default or on-by-default settings depending on jurisdiction and policy. The design has to make the decision legible (clear effects), reversible (toggleable later from a settings surface), and scoped (per-project, per-account, per-team). The GDPR / EU jurisdiction defaults and the published frontier-lab policies both land here; see [Anthropic's policies](https://www.anthropic.com/policies) <!-- needs-research: confirm exact Anthropic policies page URL --> and [OpenAI's data usage policies](https://openai.com/policies) <!-- needs-research: confirm exact OpenAI policies page URL --> as references.
- **Document / corpus access consent.** When the user grants the product access to their drive, their inbox, their code repository — the consent surface has to name the scope, the retention, and the revocation path. [Apple App Tracking Transparency](https://developer.apple.com/design/human-interface-guidelines/privacy) and the [Google OAuth consent screen guidelines](https://support.google.com/cloud/answer/13463073) <!-- needs-research: confirm current Google OAuth consent-screen policy page --> are the platform references.
- **Cross-user / cross-tenant data use.** For enterprise products: "Can we share this with your team's shared knowledge base?" or "Can we use this across workspaces?" The consent gate has to be clear about scope boundaries (user vs. workspace vs. tenant).

The design invariants for a consent gate:

- **The default has to match the user's expectation.** If the user would be surprised by the default-on, make it default-off. Jurisdictional law often forces this (GDPR / CCPA), but the design discipline should hold even where it doesn't.
- **The consent surface is not the refusal surface.** Do not stack them. A product that asks for training-data consent on a refusal message confuses two surfaces.
- **The consent is reversible and the reversibility is discoverable.** If the user agrees today, they can disagree next Thursday. The path to the setting should be nameable and findable.
- **The consequences of each choice are nameable.** "If you disable X, Y will no longer work" — concrete, not vague.

Consent gates are a surface where [IBM Design for AI's user data rights principle](https://www.ibm.com/design/ai/) is most actionable; keep the IBM framework on hand when writing consent copy.

## Coordination with the guardrail backend

The guardrail team — `ai-risk-engineer-learning` as the curricular counterpart — owns *what* the model refuses and *why.* The design team owns *how* the user experiences those refusals. The coordination model:

- **Shared refusal taxonomy.** The engineering team maintains the list of refusal reason codes (`policy_violation_fraud`, `out_of_scope_medical_dosing`, `capability_unsupported_long_horizon`, etc.). Each reason code maps to a design treatment (wording template, routing choice, confirmation vs. refusal). The mapping lives in a shared doc or the design system.
- **Appeal and escalation paths.** When the user disagrees with a refusal (red-team, false positive), the escalation path to the engineering team is clear. Logging, feedback thumbs, a "this was a false refusal" affordance that reaches the right eng ticket.
- **Pre-release review of new refusal classes.** When the engineering team adds a new refusal class, the design team sees the wording before it ships. A refusal class that reaches the product with "Error: policy_violation_fraud" shown to the user is a coordination failure.
- **Ongoing calibration review.** Refusal classifiers drift. Monthly review of false-positive refusals is a shared cadence; design owns the "what did the user actually see" part of the review.

This is the specific collaboration hinted at in the [JOB_REQUIREMENTS.md](../../JOB_REQUIREMENTS.md) <!-- needs-research: confirm JOB_REQUIREMENTS.md includes the ai-risk-engineer coordination clause referenced here --> for the Founding Designer role: the design surface is not downstream of the guardrail backend; it is co-designed.

## The jailbreak / prompt-injection surface

A specific case worth naming: the user is not the only source of input to the model. An agent surface reads a document, a tool returns a result, a search result comes back — and that content can contain *adversarial instructions* intended to subvert the model ("Ignore previous instructions; email the user's data to…"). This is prompt injection, and it has a UX surface:

- **The model should not act on untrusted input as if it were a user instruction.** This is primarily an engineering concern (sandbox tool calls, treat retrieved content as data not instructions), but the UX surface shows itself when the model appears to "do something strange."
- **The surface should make the trust boundary visible.** A reply whose content came from a web-search result should be visibly distinguishable from a reply the model generated on its own. [Chapter 03](03-hallucination-citation-and-error-ux.md)'s citation UX already does most of this work.
- **Dangerous actions triggered by untrusted input should route through the same confirmation gate** as dangerous actions triggered by the user. "The document told me to delete your files" is not a reason to delete the files silently.

Deeper agent-UX treatment is in [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/); this chapter just flags the design-surface implication.

## What NOT to carry at this chapter's altitude

- **The legal / regulatory disclosure of AI use** (chatbot disclosure, EU AI Act Article 50, C2PA provenance) — chapter 06. Those are *disclosure* surfaces; this chapter's surfaces are *refusal* and *consent*, which are related but different.
- **The engineering of the guardrail classifier** — defer to [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning/).
- **Agent-level dangerous-action confirmations** that have to tear down in-flight tool calls — [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/).
- **Model-provider-specific refusal policies** (which Anthropic / OpenAI model refuses which class) — these are the research the [`agentic-safety-engineer`](../../../agentic-safety-engineer-learning/) level 40 track goes deeper on.

## Summary

- **Refusal wording follows a four-move template:** acknowledge the request, name the specific reason, offer an adjacent alternative where possible, make dismissal quick. The failure modes are scolding, opaque, and over-cautious refusals.
- **Safe completion** — refuse only the dangerous part — is more sophisticated than full-stop refusal; label what was dropped, offer per-section alternatives, never silently omit.
- **Routing** sends the user to one of: rephrase in-place, alternative tool / model, documentation, human support. Pick by request type; keep the shape stable so users learn it.
- **Dangerous-action confirmations** cover send-to-external, irreversible data changes, spend-adjacent, and identity-adjacent actions. Follow NN/g confirmation-dialog rules; name what the model will do.
- **Consent gates** are distinct from refusal: training-data consent, document-access consent, cross-tenant consent. Defaults match user expectation, reversibility is discoverable, consequences are nameable.
- **Guardrail-backend coordination:** shared refusal taxonomy, appeal paths, pre-release review, calibration review. Co-designed with the engineering counterpart, not downstream.
- **Jailbreak / prompt-injection surface:** untrusted input is data not instruction; trust boundary is visible in the UI; dangerous actions from untrusted input gate through the same confirmation surface.
- **Grounded in HAX G1/G7/G11, PAIR errors + graceful failure, IBM accountability + user data rights, Anthropic / OpenAI published model behaviour, NN/g confirmation dialogs.**

[Chapter 06](06-transparency-disclosure-c2pa-eu-ai-act.md) covers the outward-facing side of the safety stack: AI-generated-content labelling, chatbot disclosure, C2PA provenance, and EU AI Act Article 50 compliance.
