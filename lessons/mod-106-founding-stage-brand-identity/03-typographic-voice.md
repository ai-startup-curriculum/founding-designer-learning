# Typographic Voice — Pairings, Scale, Hierarchy, and Licensing

## Why this chapter

For most founding-stage products, type does more brand work than the logo does. Users see the wordmark once in the nav; they read 50+ pieces of type on every page they visit. If the type system is well-tuned — the pairing fits the positioning, the scale is coherent, the hierarchy is clear — the product feels thoughtful even without a symbol, even without illustration, even in default colours. If the type system is sloppy, no brand work downstream can rescue it.

This chapter is the discipline for authoring a founding-stage type system. It covers: how to pick a typeface pair (or a single family) that fits the positioning, how to set a scale that holds together without being either generic or over-engineered, how to encode hierarchy so the user does not have to read every element, how to set voice-and-tone principles for the text the type carries, and — the piece founders most often skip — how to make sure every typeface in the product is licensed for the use you are putting it to.

Chapters 02 (mark), 04 (colour), and 05 (motion) wrap around this one; the type system is the surface that carries the product between those other decisions.

## The licensing audit — do this first

Before picking a typeface, know the licence landscape. Getting this wrong at founding stage is a cheap mistake to fix (swap the typeface); getting it wrong at Series B is expensive (brand refresh, legal clean-up, retroactive licence back-payment).

The common licence shapes:

- **SIL Open Font License (OFL).** Permissive open-source licence; free to use commercially, embed, and modify, with name-reserved and attribution conditions. The licence underneath most [Google Fonts](https://fonts.google.com/) <!-- needs-research: confirm all Google Fonts are OFL (there are also Apache-licensed exceptions) --> entries. Default-safe for software products at founding stage.
- **Apache 2.0.** Also permissive; a small number of Google Fonts use it (notably Roboto <!-- needs-research: confirm Roboto's current licence (historically Apache 2.0) -->). Behaves similarly to OFL for product-use purposes.
- **Commercial desktop licence.** Buy once (or per-user), use on the designer's machine. Does *not* include web use, app embedding, or marketing-site self-hosting. Common on foundries like [Klim Type Foundry](https://klim.co.nz/), [Dinamo](https://abcdinamo.com/), [Grilli Type](https://www.grillitype.com/), [Colophon Foundry](https://www.colophon-foundry.org/) <!-- needs-research: confirm Colophon Foundry's current URL -->.
- **Commercial web licence.** Self-host on a web property; usually priced by monthly page-views or by domains. **This is the licence most founding-stage designers miss**: setting a marketing-site typeface via a desktop-only licence is a violation.
- **Commercial app-embedding licence.** Embed in an app binary. Usually separately priced from the web licence. Required for iOS / Android / Electron apps that ship the font file.
- **Adobe Fonts subscription.** An Adobe Creative Cloud subscription includes web-font and desktop use for the subscribing seats; convenient at a very small team but couples your brand to an Adobe subscription and is weak for app embedding.
- **Monotype / [MyFonts](https://www.myfonts.com/) <!-- needs-research: confirm MyFonts current licensing terms --> / [Type Network](https://typenetwork.com/) <!-- needs-research: confirm Type Network URL -->.** Large-foundry marketplaces with per-use pricing.

At founding stage, the defensible defaults:

- **Prefer OFL / Apache-licensed typefaces (Google Fonts, [Fontshare](https://www.fontshare.com/), GitHub-hosted releases) for product UI and marketing site.** No ongoing licence tracking; survives traffic growth; survives the eventual second-designer hire without a licence-audit scramble.
- **If a commercial typeface is the right design decision, purchase the correct licence tier upfront and record the licence in `brand.md`.** The licence file (receipt, end-user agreement) goes in a shared drive or in-repo; losing the licence paperwork is a costly mistake at Series A when due-diligence asks for it.
- **Never ship a free-for-personal-use-only typeface in a commercial product.** Several high-traffic indie typefaces have personal-use-only tiers; using them commercially without the paid licence is both a legal risk and an ethical one.

## Picking the typeface pair — or the single family

Most founding-stage products ship with either a **single variable family** (one typeface, used at every weight and style the product needs) or a **two-family pair** (one for display / headlines, one for body / UI). The single-family route is cheaper to maintain and almost always right for Stripe-adjacent / Linear-adjacent positioning; the two-family route adds character for Airbnb-adjacent positioning.

A decision frame:

- **Single variable family** when the brand voice is neutral, operator-focused, infrastructural, or technical. The type should recede so the content can carry. Examples that work: [Inter](https://rsms.me/inter/) (variable, OFL — the modal default for software UI), [IBM Plex](https://www.ibm.com/plex/) (free, open-source family with sans / serif / mono siblings), Söhne or Söhne-adjacent geometric sans (commercial, Klim Type Foundry), [Geist](https://vercel.com/font) <!-- needs-research: confirm Geist current licence (Vercel released under OFL) --> (Vercel's open-source sans + mono family).
- **Two-family pair (display + body)** when the brand voice is editorial, warm, consumer-facing, or needs a distinct personality beat. Examples that work: a humanist / editorial serif for display + a geometric sans for body (Airbnb-adjacent); a geometric display sans + a neutral body sans (the "distinctive hero, calm paragraph" shape used on many AI landing pages); a slab or wide display serif + a clean body sans for a warmer-than-Stripe technical product.
- **Specialist third family — monospace** for products that display code, data, logs, or any technical content. Pair with the sans family's stylistic cousin where available (JetBrains Mono with the JetBrains sans; IBM Plex Mono with IBM Plex Sans; Geist Mono with Geist; [Fira Code](https://github.com/tonsky/FiraCode) with Fira Sans).

Two specific rules that avoid most pairing mistakes:

- **Pair across categories, not within.** A geometric sans + a humanist serif is a legible pair; two geometric sans fonts are a muddy pair. The display face and the body face need to differ on at least one dimension (serif vs. sans, humanist vs. geometric, display vs. text) for the hierarchy to read.
- **Pick families that ship as variable fonts if possible.** A variable font is a single file with a weight axis (and often width and optical-size axes) that unlocks arbitrary weights without extra downloads. Inter, Geist, IBM Plex, and most new Google Fonts entries are variable. Variable fonts reduce the type-loading cost and remove the "we only have Regular and Bold" constraint that produces mediocre hierarchy.

A second-order rule, learned the hard way by every designer who has shipped a landing page and a product on the same typeface:

- **The display face has to survive setting at body-text size, and the body face has to survive setting at display-text size.** Users do not read your font-use spec. If the display face loses legibility at 14 px, it will break when a copywriter uses it for a caption. If the body face looks flat and generic at 72 px, it will break when a designer uses it for a hero. Pick faces that hold up at both ends.

## The type scale — a founding-stage version

A type scale is a sequence of sizes with associated line-heights and letter-spacings, used across the product and site. Over-engineered scales (16 tiers, four line-height variants) are a Series B indulgence; under-engineered scales (two sizes — heading and body) look unfinished.

A workable founding-stage scale is **six to eight sizes**, each with a defined line-height and purpose:

| Token          | Size (px, desktop) | Line-height | Use                                         |
|----------------|--------------------|-------------|---------------------------------------------|
| `display-xl`   | 60–72              | 1.05        | Marketing hero only                         |
| `display-lg`   | 44–56              | 1.1         | Section headers on marketing                |
| `display-md`   | 32–40              | 1.15        | Page titles in product                      |
| `heading-lg`   | 24–28              | 1.2         | Card / section titles                       |
| `heading-md`   | 18–20              | 1.3         | Subsection titles, dialog titles            |
| `body-md`      | 15–16              | 1.5         | Primary body text (default)                 |
| `body-sm`      | 13–14              | 1.5         | Secondary text, captions, table body        |
| `label-xs`     | 11–12              | 1.3         | Microcopy, overlines, legal                 |

Notes:

- **Line-height tightens as size grows.** Big type needs less air; small type needs more. A 1.5 line-height on a 60 px hero reads as empty; a 1.2 line-height on a 13 px caption reads as cramped.
- **Mobile has its own scale.** The 60–72 px desktop hero collapses to 36–44 px on mobile; the 15–16 px body stays roughly the same. Build the mobile scale into the token set (`display-xl-mobile`, etc.) or use a responsive clamp.
- **Letter-spacing (tracking) is size-dependent.** Big type can usually have slightly tighter tracking than default (−1% to −2%); small type (12 px and below) usually needs slightly looser tracking (+1% to +3%) for legibility.
- **Weight is a separate axis.** The size tokens above do not encode weight; typical weight tokens are `regular (400)`, `medium (500)`, `semibold (600)`, `bold (700)` with `black (900)` reserved for display. Use `medium` for emphasis in body copy rather than `bold`; `bold` on small text often reads as heavier than intended.
- **Do not invent sizes outside the scale.** If a specific surface needs an 19 px heading, the right move is either to pick the nearest token or to add a new token to the scale — never a one-off.

The scale lives as design tokens (chapter will be picked up in detail in mod-107). The [W3C Design Tokens Format Module](https://www.w3.org/community/design-tokens/) <!-- needs-research: confirm current W3C Design Tokens Community Group URL --> shape is the forward-compatible way to author them; at founding stage a flat JSON or a CSS variables file is enough.

## Hierarchy — making the scale do work

A scale is only half of hierarchy. The other half is **the pattern that renders the scale consistently**: which combination of size, weight, colour, and spacing a given element gets. A founding-stage hierarchy pattern reads like:

- **Primary heading of a page** → `display-md` / `semibold` / primary text colour / 32 px bottom margin.
- **Section header inside a page** → `heading-lg` / `semibold` / primary text colour / 24 px top, 16 px bottom.
- **Subsection header** → `heading-md` / `semibold` / primary text colour / 16 px top, 8 px bottom.
- **Body paragraph** → `body-md` / `regular` / primary text colour / 12 px bottom margin.
- **Caption / secondary metadata** → `body-sm` / `regular` / secondary text colour (chapter 04) / no top margin, follows parent.
- **Microcopy / overlines** → `label-xs` / `medium` / tertiary text colour / `letter-spacing: 0.08em` / `text-transform: uppercase`.

The rule underneath: **use the smallest hierarchy move that still reads**. If a heading already looks like a heading at `body-md` + `semibold` + colour shift, do not also jump to `heading-md`; the additional size move is wasted. Hierarchy is a budget; spend each move where it carries.

A specific test for a hierarchy that works: **can a user who glances at the page for two seconds tell the structure?** If the page reads as a wall of equal-weight text, the hierarchy is under-indexed; if the page reads as jagged with four distinct heading sizes in one scroll-view, the hierarchy is over-indexed.

## Voice-and-tone — the words the type carries

The type system is the vessel; the voice-and-tone is what is poured into it. A founding-stage voice-and-tone system is **four or five principles, not a 30-page style guide**. One workable shape:

- **One primary voice principle.** The single sentence that describes how the product talks. "Terse and operator-coded" (Linear-adjacent). "Warm, plainspoken, confident" (Stripe-adjacent). "Enthusiastic, light-touch, approachable" (consumer-adjacent).
- **Three or four tonal modifiers.** What shifts in different contexts — onboarding (patient), error messages (direct, non-blaming), empty states (encouraging, showing a next step), confirmation dialogs (precise, verb-forward).
- **A do / don't list of 10–20 examples.** The specific phrasings the product uses and the specific phrasings it avoids. "Say 'Delete workspace' not 'Are you sure you want to permanently delete this workspace?'". "Say 'We couldn't reach the server' not 'An unexpected error occurred'". "Say 'Sign in' not 'Log in' — pick one and stick to it".
- **A product-specific vocabulary list.** The 15–30 terms that have specific meaning in this product and the terms to avoid (because they mean something in a competitor's product, or because they are user-hostile jargon).

Grounding references for voice-and-tone work:

- **[Mailchimp Content Style Guide](https://styleguide.mailchimp.com/)** — the canonical open-source reference for product voice-and-tone writing. Readable in an hour; most of the moves transfer directly.
- **[GOV.UK style guide](https://www.gov.uk/guidance/style-guide)** — plain-English discipline, strong on clarity, avoidance of jargon, and inclusive language.
- **[Shopify Polaris content guidelines](https://polaris.shopify.com/content/)** — product-specific writing conventions for a technical B2B product.
- **[Apple Writing Style Guide / App Store content style guide](https://developer.apple.com/design/human-interface-guidelines/writing)** — HIG anchor for apps.
- **[Atlassian Design — Writing guidelines](https://atlassian.design/content/writing-guidelines)** <!-- needs-research: confirm current Atlassian writing-guidelines URL --> — product writing at scale.

A founding-stage voice document that can be read in ten minutes and used immediately beats a 100-page document that nobody opens. The test: a junior writer or a non-design co-founder can draft a new empty-state microcopy and the design reviewer can accept or redirect in two sentences, citing the voice doc.

## Accessibility — making the type readable

Typography has accessibility obligations that are easy to meet and easy to miss. The specific checks for a founding-stage system:

- **Minimum body size.** Do not ship UI with body text smaller than **14 px**, and prefer **16 px** as the body-copy default. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) does not set a hard minimum, but 16 px is the long-established practical floor for comfortable reading. Marketing-site body in particular should be 16 px minimum; 15 px often slips in and should not.
- **Line length.** Body paragraphs should wrap between **45 and 85 characters per line**, roughly 60 ideal. Use CSS `max-width` on body containers (e.g., `max-width: 65ch`), not fixed pixel widths that fail at different viewport sizes.
- **Line-height.** Body text should have line-height ≥ **1.5**; headings can go tighter. This is a [WCAG 2.2 Success Criterion 1.4.12 (Text Spacing)](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) <!-- needs-research: confirm WCAG 2.2 SC 1.4.12 URL --> trigger.
- **Resize to 200% without loss.** Users must be able to zoom text to 200% without content loss or horizontal scrolling. [WCAG 2.2 SC 1.4.4 (Resize Text)](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) <!-- needs-research: confirm WCAG 2.2 SC 1.4.4 URL -->.
- **Do not set body text in all-caps.** All-caps is less legible for most readers and significantly less legible for readers with dyslexia. Reserve all-caps for `label-xs` / overlines, not body.
- **Respect user font-size preferences.** `rem` / `em` units cascade from the user's root font-size setting; `px` units do not. Author the type scale in `rem` so a user who has set their browser font-size to 20 px gets a correspondingly scaled product.

Deeper accessibility treatment lives in [`mod-109`](../mod-109-accessibility-and-inclusive-design/); the four points above are the minimum for an identity to ship without an obvious accessibility defect.

## Setting up the type system in code

A founding-stage type system usually ships as:

- **A font-loading strategy** that avoids a flash-of-invisible-text (FOIT). Self-host via `@font-face` with `font-display: swap` or `font-display: optional`; use a fallback font metric-matched to the primary (so the swap does not shift layout). Tools: [`next/font`](https://nextjs.org/docs/app/api-reference/components/font) <!-- needs-research: confirm current Next.js /font docs URL --> automates most of this for Next.js products; [Fontsource](https://fontsource.org/) for self-hosting Google Fonts in non-Next projects.
- **CSS custom properties** (or Tailwind theme extensions, or design-token files) that encode the size / weight / line-height tokens. The tokens are then consumed by components rather than re-authored per component.
- **One or two canonical type-utility classes / components** (`<Heading level="display-md">`, `<Text size="body-md">`) that enforce the scale. If every component is free to set its own font-size, the scale will drift within six months.
- **A single `fonts.css` or `typography.css`** that declares the `@font-face` entries, the scale CSS variables, and the base styles. Everything else consumes from this file.
- **A one-file type specimen in the product repo.** A `/typography` or `/design-system/type` route that renders the scale, the weights, and sample paragraphs in the actual product shell. This is the single page that answers "what does our type look like now?" without opening Figma.

The deeper system-and-tokens engineering — W3C Design Tokens, Tokens Studio, Style Dictionary — is covered in [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/). At this chapter's altitude, the point is just that the type system is *authored as code*, not only as a Figma file.

## Common anti-patterns

- **Shipping the default Google Font without tracking adjustment.** Most typefaces ship with tracking optimised for 12–16 px body text; set at 48 px without adjustment, they look loose and generic. A 10-minute tracking pass at display sizes distinguishes a careful type system from a lazy one.
- **Four type families in one product.** A display sans + a body sans + a serif + a monospace is usually one family too many. If you cannot defend why each of the four is doing work no other can, consolidate.
- **An unlicensed commercial typeface.** Explained above; still the single most common founding-stage brand violation.
- **Over-engineered scale — twelve heading levels, three body sizes, a numbered weight for every surface.** Hierarchy is a budget; a twelve-level scale spends the budget on invisibility.
- **Under-engineered scale — one heading size, one body size.** Reads as unfinished. Six to eight tokens is the floor.
- **Voice-and-tone absent.** No voice-and-tone principles means every piece of microcopy is a fresh invention; six months later the product reads as five different people writing in five different voices. Fix at founding stage, not at Series A.

## What NOT to carry at this chapter's altitude

- **Colour and contrast decisions.** Chapter 04.
- **Motion signature for text.** Chapter 05.
- **Deeper design-tokens engineering.** [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/).
- **Deeper accessibility work on type.** [`mod-109`](../mod-109-accessibility-and-inclusive-design/).
- **Content-design discipline at scale.** Belongs to the content-design role, not covered in this track.

## Summary

- **Audit licensing first.** Default to OFL / Apache typefaces (Google Fonts, Fontshare, Geist, IBM Plex) at founding stage; if going commercial, buy the correct tier upfront and record it in `brand.md`.
- **Pick one family (variable, variable, variable) for operator-coded positioning, or a two-family pair for warmer / editorial positioning.** Add a monospace if the product displays code or data.
- **Author a 6–8-token type scale** with line-height and tracking baked in. Over-engineering (12+ tokens) is a Series B problem; under-engineering (2 tokens) reads as unfinished.
- **Encode hierarchy as pattern**, not just as scale — the combination of size / weight / colour / spacing that each element gets. Use the smallest hierarchy move that reads.
- **Ship voice-and-tone as one page**: one primary voice principle, three or four tonal modifiers, a do/don't list, a product-specific vocabulary. Mailchimp / GOV.UK / Polaris are the reference anchors.
- **Mind the accessibility floor**: 16 px body, 45–85 character line-length, 1.5 body line-height, 200% resize without loss, no body in all-caps, `rem` not `px`.
- **Author the type system as code** — `@font-face`, CSS variables / tokens, canonical `<Heading>` / `<Text>` components, a one-page type specimen in the product.

Chapter 04 picks up the colour and contrast system — brand colour, semantic colour, dark-mode considerations, and WCAG 2.2 AA contrast baked in from day one.
