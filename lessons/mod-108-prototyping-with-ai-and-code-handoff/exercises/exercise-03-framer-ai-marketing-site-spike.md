# exercise-03: Framer AI Marketing Site Spike

**Estimated effort:** 2 hours

## Objective

Ship a **working marketing-site spike** for your product in Framer AI — hero, feature band, pricing, FAQ, deployed to a real URL — and compare the output against a hand-authored Framer site (or against a coded Next.js alternative). The exercise builds the muscle for chapter 03's Framer AI section: the day-one marketing-site surface a Founding Designer ships in an afternoon, and the honest judgement about when Framer is the right platform vs when to migrate.

## Prerequisites

- Read [chapter 01](../01-the-ai-prototype-portfolio.md) and [chapter 03](../03-lovable-framer-ai-and-artifacts.md).
- A [Framer](https://www.framer.com/) <!-- needs-research: confirm current Framer URL --> account with Framer AI available.
- Your [mod-106 brand sprint](../../mod-106-founding-stage-brand-identity/) outputs — logo, type, colour, voice. Framer AI needs direction; your brand is the direction.
- A rough positioning statement for the product. One paragraph of "what is this and who is it for".

## Problem statement

You are the Founding Designer. Today is day five of the company. The founder wants a marketing site at `yourstartup.com` live by end of week with a wait-list form. Framer AI is the fastest path to a credible site. This exercise is the rehearsal.

## Requirements

### Part 1 — the brief (~15 min)

Write the five-part Framer AI prompt from chapter 03:

1. **Product positioning in one line.**
2. **Target audience.**
3. **Positioning themes.** (Trust? Speed? Compliance? Openness? Whichever one is the top value for your audience.)
4. **The site shape.** Hero, three-feature band, pricing, FAQ, CTA footer. No blog yet. (Or whatever shape matches your scope.)
5. **The visual direction.** Reference your brand tokens; name the type and colour you're using.

The brief should be a single tight page. Treat it as the marketing-site version of the Lovable prompt from exercise 02 — specificity in = specificity out.

### Part 2 — the Framer AI generation (~30 min)

- **Paste the brief into Framer AI.** Generate the first site.
- **Open each page.** Verify hero, features, pricing, FAQ, and CTA render.
- **Iterate in Framer AI.** "The hero should be left-aligned with a product screenshot on the right instead of full-width." "The pricing page should have three tiers, not two." "Add a logo band of 'As seen in / Trusted by' placeholders above the feature band."
- **Then switch to the Framer editor.** Framer AI is a starting point; the Framer editor is where you do the real work. Spend the remaining time on this part refining — real copy, real screenshots (even if they are from a Figma mockup), real brand colours, real type scale.

By the end of 30 minutes you should have a Framer site that reads as 80% of the way to shipping.

### Part 3 — the alignment and copy pass (~45 min)

The Framer AI output is a scaffold; your content design (see [mod-111](../../mod-111-marketing-site-and-content-design/)) is the ship-ready layer. Do:

- **Rewrite every hero line in your voice.** "AI-powered document review for solo lawyers" is a scaffold; your real hero might be "The contract has a clause on page 17. Find it in thirty seconds." Different.
- **Replace stock imagery with real screenshots** — either from your product, your Figma mockups, or your v0 prototypes (exercise 01).
- **Validate colour and type.** Every colour on the site should be one of your 8–12 brand colours; every type size should be from your scale.
- **Add real CTA destinations.** "Join wait list" should hit a real Framer form (Framer supports form handling). "View pricing" should scroll to the pricing section.
- **Set up SEO basics.** Page title, meta description, Open Graph image. Framer has settings for these.
- **Set up a wait-list form.** A single email input, a submit CTA, a success state. Save submissions to Framer's CMS or wire to your real email provider.

### Part 4 — publish and share (~15 min)

- **Set up a custom domain.** If you have one (`yourstartup.com`), point it to Framer per [Framer's domain documentation](https://www.framer.com/help/articles/connect-a-custom-domain/). <!-- needs-research: confirm current Framer custom-domain URL --> If not, publish to `yourstartup.framer.website` for now.
- **Verify SSL** and that the site loads on a cold browser.
- **Test the wait-list form.** Submit a test entry; confirm it lands in the CMS or your email provider.
- **Verify mobile.** Open on a real phone. Does the site survive at 375px width?
- **Run [Lighthouse](https://developer.chrome.com/docs/lighthouse)** <!-- needs-research: confirm current Lighthouse URL --> or [PageSpeed Insights](https://pagespeed.web.dev/) <!-- needs-research: confirm current PageSpeed Insights URL --> against the published URL. Framer sites typically score reasonably well; note any regressions.

Capture a screenshot of the live site in both desktop and mobile widths.

### Part 5 — the comparison and decision note (~15 min)

Write a short note in `docs/notes/` comparing the Framer output against the hypothetical coded alternative:

- **What did Framer AI do well?** Specific wins: speed, CMS, SEO, form handling, hosting.
- **What did Framer AI do poorly?** Specific losses: visual control you had to fight for, components you wish you could have authored from scratch, SEO/performance limitations.
- **What would a Next.js alternative have cost?** Order-of-magnitude estimate: a week vs an afternoon.
- **Is Framer the right production platform for the next six months?** A yes/no, with one-sentence reasoning.
- **What triggers a migration to Next.js / Astro?** Three concrete triggers. "When we need per-customer landing pages." "When the SEO team wants programmatic pages." "When the marketing site needs to render product content from the same API."

The note is the decision rule for the Series-A moment covered in chapter 03.

## Starter guidance

- **Specific positioning beats pretty layout.** A Framer site with mediocre layout and sharp positioning converts; a Framer site with gorgeous layout and generic positioning does not. Spend most of your refinement time on copy.
- **Use real screenshots, not stock.** The one thing that most signals "this is a real product" to a visitor is a screenshot of the actual product — even an early, honest one. Stock imagery signals "this is a landing page a founder bought on Squarespace".
- **Framer has strong motion defaults.** Scroll-linked motion, hover effects, page transitions. Use them lightly — one well-placed scroll effect is better than six. Accessibility consideration: make sure `prefers-reduced-motion` turns them off.
- **The wait-list form is the whole point** at this stage of company-building. If the form does not work, the site does not work. Test it before celebrating.
- **Keep the site scoped.** Hero + features + pricing + FAQ + CTA is enough for day five. Adding a blog, docs, careers page, and case studies is month-four work, not day-five work.
- **Framer AI is iterative.** Expect to re-prompt 5–10 times on the AI side plus 20–30 edits in the Framer editor. The combined work is 90 minutes well-spent.

## Acceptance criteria

The deliverable is complete when:

- A one-page written brief exists.
- A Framer site is published at a shareable URL (custom domain or Framer subdomain).
- The site has at least five sections: hero, features band, pricing, FAQ, CTA footer.
- Every colour, type size, and radius matches your brand tokens from [mod-106](../../mod-106-founding-stage-brand-identity/).
- Hero copy is in your product's voice; stock imagery has been replaced with real screenshots.
- A wait-list form works end-to-end — submit lands in Framer CMS or your email provider.
- The site is mobile-responsive; verified at 375px width.
- SEO basics are in place: page title, meta description, Open Graph image.
- A short comparison-and-decision note exists, naming wins, losses, migration triggers, and the yes/no on Framer-for-six-months.

## Stretch goals

- **Set up an A/B test on the hero headline.** Framer supports variant testing; author two headlines, ship both, measure conversion on the wait-list form over a week. This is the start of marketing-site iteration discipline (see [mod-111](../../mod-111-marketing-site-and-content-design/)).
- **Wire real analytics.** [Plausible](https://plausible.io/) <!-- needs-research: confirm current Plausible URL --> or [Fathom](https://usefathom.com/) <!-- needs-research: confirm current Fathom URL --> for privacy-friendly analytics; or GA4 if the company has already picked it. Measure pageviews on the Framer site; confirm the form conversion is being tracked.
- **Add a docs section.** Framer's CMS handles docs reasonably well for a small set of topics. Add a 3-page docs section with a sidebar nav. The question to answer: does Framer still feel right when the site has 20+ pages?
- **Try the same prompt in a coded alternative.** Spin up a Next.js project with [shadcn/ui](https://ui.shadcn.com/) and author the same five-section site by hand or with Cursor. Compare the time (expect 4x longer), the visual quality (expect comparable), and the per-change speed (expect Framer to win for small changes, Next.js to win for programmatic work).
- **Do the content-design pass fully.** For every piece of copy on the site, run it through your product's voice checklist. Rewrite until each line sounds like your product and not like a Framer AI default.
