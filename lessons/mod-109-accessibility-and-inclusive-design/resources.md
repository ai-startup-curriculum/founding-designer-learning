# Resources — mod-109: Accessibility and Inclusive Design at Zero-to-One

Curated reading, tooling, standards, and legal references for the seven chapters of this module. Every reference is either primary / authoritative source material, vendor / platform documentation, or named by chapter text. Groupings follow the chapter order. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — The WCAG 2.2 AA Baseline

Primary standards:

- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) <!-- needs-research: confirm current WCAG 2.2 Recommendation URL and version -->. W3C Recommendation, October 2023.
- [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) <!-- needs-research: confirm current Understanding WCAG 2.2 URL -->. Normative supporting document — criterion-by-criterion explanations with examples.
- [Techniques for WCAG 2.2](https://www.w3.org/WAI/WCAG22/Techniques/) <!-- needs-research: confirm URL -->. How-to techniques mapping to each criterion.
- [WCAG 2.2 Quick Reference (How to Meet)](https://www.w3.org/WAI/WCAG22/quickref/) <!-- needs-research: confirm URL -->. Interactive filterable checklist; the designer's daily reference.

Shorter working checklists:

- [WebAIM WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist) <!-- needs-research: confirm current WebAIM WCAG checklist URL -->. The shortest usable checklist.
- [A11y Project Checklist](https://www.a11yproject.com/checklist/) <!-- needs-research: confirm current A11y Project checklist URL -->. Community-maintained.
- [Deque WCAG 2.2 Quick Reference](https://www.deque.com/blog/) <!-- needs-research: confirm Deque WCAG 2.2 reference URL -->. Vendor-published.

Contrast tooling:

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) <!-- needs-research: confirm URL -->. The default tool.
- [APCA (Advanced Perceptual Contrast Algorithm)](https://www.myndex.com/APCA/) <!-- needs-research: confirm URL -->. Next-generation contrast under consideration for WCAG 3.0.
- [Colour Contrast Analyser (TPGi)](https://www.tpgi.com/color-contrast-checker/) <!-- needs-research: confirm current TPGi colour contrast checker URL -->. Desktop app for designers.

Writing on the WCAG floor:

- [WAI — Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) <!-- needs-research: confirm URL -->.
- [Smashing Magazine — The A11Y Project / WCAG explainer articles](https://www.smashingmagazine.com/category/accessibility/) <!-- needs-research: confirm URL -->.

## Chapter 02 — WAI-ARIA Authoring Practices and Radix UI

Primary references:

- [WAI-ARIA 1.2 Specification](https://www.w3.org/TR/wai-aria-1.2/) <!-- needs-research: confirm current WAI-ARIA 1.2 URL and version -->. The normative ARIA spec.
- [WAI-ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/) <!-- needs-research: confirm current APG URL -->. The pattern library.
- [APG Patterns index](https://www.w3.org/WAI/ARIA/apg/patterns/) <!-- needs-research: confirm URL -->. Per-widget authoritative references.
- [APG Example implementations](https://www.w3.org/WAI/ARIA/apg/example-index/) <!-- needs-research: confirm URL -->.
- [HTML Living Standard](https://html.spec.whatwg.org/) <!-- needs-research: confirm current HTML Living Standard URL -->. The first rule of ARIA sends you here.

Headless component libraries:

- [Radix UI Primitives](https://www.radix-ui.com/primitives) <!-- needs-research: confirm URL -->. The founding-stage default.
- [Radix Primitives documentation](https://www.radix-ui.com/primitives/docs/overview/introduction) <!-- needs-research: confirm URL -->.
- [shadcn/ui](https://ui.shadcn.com/) — styled wrappers over Radix.
- [React Aria Components (Adobe)](https://react-spectrum.adobe.com/react-aria/) <!-- needs-research: confirm URL -->. Broader widget coverage than Radix.
- [Headless UI (Tailwind Labs)](https://headlessui.com/) <!-- needs-research: confirm URL -->. Smaller surface; alternative.
- [Ariakit](https://ariakit.org/) <!-- needs-research: confirm current Ariakit URL -->. Another headless alternative.
- [cmdk](https://cmdk.paco.me/) <!-- needs-research: confirm current cmdk URL -->. Combobox / command surface.

Validation tooling:

- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) <!-- needs-research: confirm URL -->.
- [axe Accessibility Linter (VS Code)](https://marketplace.visualstudio.com/items?itemName=deque-systems.vscode-axe-linter) <!-- needs-research: confirm URL -->.

Writing on ARIA:

- [Léonie Watson — "ARIA, Accessibility APIs and coding like you give a damn"](https://tink.uk/) <!-- needs-research: confirm current Tink.uk URL and relevant ARIA posts -->.
- [Smashing Magazine — "The A11Y of ARIA"](https://www.smashingmagazine.com/category/accessibility/) <!-- needs-research: confirm URL -->.
- [Steve Faulkner — "ARIA in HTML" spec work](https://www.w3.org/TR/html-aria/) <!-- needs-research: confirm current ARIA-in-HTML spec URL -->.

## Chapter 03 — Automated Audit (WAVE and axe)

The two tools:

- [WebAIM WAVE](https://wave.webaim.org/) <!-- needs-research: confirm URL -->.
- [WAVE browser extension](https://wave.webaim.org/extension/) <!-- needs-research: confirm URL -->.
- [Deque axe DevTools (browser extension)](https://www.deque.com/axe/devtools/) <!-- needs-research: confirm URL -->.
- [axe-core (open-source engine)](https://github.com/dequelabs/axe-core) <!-- needs-research: confirm URL -->.
- [Deque University axe rules documentation](https://dequeuniversity.com/rules/axe/) <!-- needs-research: confirm URL -->.

CI integrations:

- [jest-axe](https://github.com/nickcolley/jest-axe) <!-- needs-research: confirm URL -->.
- [vitest-axe](https://github.com/chaance/vitest-axe) <!-- needs-research: confirm vitest-axe URL -->.
- [@axe-core/playwright](https://playwright.dev/docs/accessibility-testing) <!-- needs-research: confirm URL -->.
- [@axe-core/puppeteer](https://github.com/dequelabs/axe-core-npm) <!-- needs-research: confirm URL -->.
- [axe-core/react](https://github.com/dequelabs/axe-core-npm/tree/develop/packages/react) <!-- needs-research: confirm URL -->.

Other automated-audit tools:

- [Google Lighthouse](https://developer.chrome.com/docs/lighthouse) <!-- needs-research: confirm URL -->.
- [PageSpeed Insights](https://pagespeed.web.dev/) <!-- needs-research: confirm URL -->.
- [Pa11y](https://pa11y.org/) <!-- needs-research: confirm URL -->. Command-line audit tool.
- [Tenon.io](https://tenon.io/) <!-- needs-research: confirm Tenon.io URL -->. Alternative scanning service.
- [Siteimprove](https://www.siteimprove.com/) <!-- needs-research: confirm URL -->. Enterprise accessibility monitoring.
- [Level Access AMP](https://www.levelaccess.com/) <!-- needs-research: confirm URL and whether AMP is the current product name -->.

VPAT / ACR:

- [VPAT 2.5 template (ITI)](https://www.itic.org/policy/accessibility/vpat) <!-- needs-research: confirm URL and latest template version -->.

## Chapter 04 — Manual Screen-Reader Test

Screen readers:

- [NVDA (NV Access)](https://www.nvaccess.org/) <!-- needs-research: confirm URL -->. Free; Windows.
- [NVDA download](https://www.nvaccess.org/download/) <!-- needs-research: confirm URL -->.
- [VoiceOver (Apple)](https://support.apple.com/guide/voiceover/) <!-- needs-research: confirm URL -->. macOS / iOS / iPadOS; built-in.
- [JAWS (Freedom Scientific / Vispero)](https://www.freedomscientific.com/products/software/jaws/) <!-- needs-research: confirm current JAWS URL and vendor name -->. Commercial; Windows.
- [TalkBack (Google)](https://support.google.com/accessibility/android/answer/6283677) <!-- needs-research: confirm URL -->. Built into Android.
- [Narrator (Microsoft)](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1) <!-- needs-research: confirm URL -->. Built into Windows.
- [Orca (GNOME)](https://help.gnome.org/users/orca/stable/) <!-- needs-research: confirm Orca URL -->. Linux desktop.

Quick-starts for designers:

- [WebAIM — NVDA quick start](https://webaim.org/articles/nvda/) <!-- needs-research: confirm URL -->.
- [WebAIM — VoiceOver quick start](https://webaim.org/articles/voiceover/) <!-- needs-research: confirm URL -->.
- [WebAIM — JAWS quick start](https://webaim.org/articles/jaws/) <!-- needs-research: confirm URL -->.
- [Deque University — screen-reader testing courses](https://dequeuniversity.com/) <!-- needs-research: confirm URL -->.

Research:

- [WebAIM Screen Reader User Survey (periodic)](https://webaim.org/projects/screenreadersurvey10/) <!-- needs-research: confirm URL and version -->. Market-share and usage data for AT.
- [WebAIM Million](https://webaim.org/projects/million/) <!-- needs-research: confirm URL -->. Annual home-page accessibility analysis.

User research with disabled users:

- [Fable](https://makeitfable.com/) <!-- needs-research: confirm URL -->. Platform for research with disabled participants.
- [Access Works](https://www.accessworks.com/) <!-- needs-research: confirm URL -->. Similar platform.
- [American Council of the Blind](https://www.acb.org/) <!-- needs-research: confirm URL -->.
- [Royal National Institute of Blind People (UK)](https://www.rnib.org.uk/) <!-- needs-research: confirm URL -->.

## Chapter 05 — The Legal Baseline (ADA, EAA, Section 508)

US — ADA:

- [ADA.gov](https://www.ada.gov/) <!-- needs-research: confirm URL -->.
- [DOJ 2024 Title II Rule — Nondiscrimination on the Basis of Disability: Accessibility of Web Information and Services of State and Local Government Entities](https://www.ada.gov/resources/2024-03-08-web-rule/) <!-- needs-research: confirm DOJ 2024 Title II final-rule URL and date -->.
- [DOJ ADA Web Guidance](https://www.ada.gov/resources/web-guidance/) <!-- needs-research: confirm URL -->.
- [Title III ADA](https://www.ada.gov/topics/intro-to-ada/) <!-- needs-research: confirm URL -->.

US — Section 508:

- [Section508.gov](https://www.section508.gov/) <!-- needs-research: confirm URL -->.
- [US Access Board — Section 508 Standards](https://www.access-board.gov/ict/) <!-- needs-research: confirm URL -->.

EU — European Accessibility Act:

- [Directive (EU) 2019/882 — European Accessibility Act](https://eur-lex.europa.eu/eli/dir/2019/882/oj) <!-- needs-research: confirm URL and directive number -->.
- [EUR-Lex — summary](https://eur-lex.europa.eu/EN/legal-content/summary/european-accessibility-act.html) <!-- needs-research: confirm URL -->.
- [European Commission — Accessibility Act information](https://ec.europa.eu/social/main.jsp?catId=1202) <!-- needs-research: confirm current EC URL for the EAA -->.
- [EN 301 549 — Accessibility requirements for ICT products and services](https://www.etsi.org/standards#page=1&search=EN%20301%20549) <!-- needs-research: confirm current ETSI URL and latest version -->.
- [EU Web Accessibility Directive 2016/2102 (public-sector web)](https://eur-lex.europa.eu/eli/dir/2016/2102/oj) <!-- needs-research: confirm URL -->.

UK:

- [UK Equality Act 2010](https://www.legislation.gov.uk/ukpga/2010/15/contents) <!-- needs-research: confirm URL -->.
- [UK Public Sector Bodies Accessibility Regulations 2018](https://www.legislation.gov.uk/uksi/2018/952/contents/made) <!-- needs-research: confirm URL -->.

Enterprise / procurement:

- [VPAT 2.5 template (ITI)](https://www.itic.org/policy/accessibility/vpat) <!-- needs-research: confirm URL -->.
- [WAI Accessibility Statement Generator](https://www.w3.org/WAI/planning/statements/) <!-- needs-research: confirm URL -->.

Enforcement data and analysis:

- [Seyfarth Shaw ADA Title III report](https://www.adatitleiii.com/) <!-- needs-research: confirm Seyfarth Shaw ADA Title III blog URL and current annual report -->. Annual US ADA-lawsuit statistics.
- [UsableNet / AccessiBe reports](https://blog.usablenet.com/) <!-- needs-research: confirm URL and current research -->. Industry accessibility-lawsuit tracking.

**Standing disclaimer**: nothing in this section is legal advice. Verify with counsel before any commercial commitment.

## Chapter 06 — Inclusive Design Beyond Compliance

Foundational framing:

- [Microsoft Inclusive Design Toolkit](https://inclusive.microsoft.design/) <!-- needs-research: confirm URL -->. The persistent / temporary / situational frame.
- [Microsoft — Inclusive 101 Manual (PDF)](https://inclusive.microsoft.design/) <!-- needs-research: confirm whether the Inclusive 101 Manual is still hosted and at what URL -->.
- [Kat Holmes — *Mismatch* (MIT Press, 2018)](https://mitpress.mit.edu/9780262038881/mismatch/) <!-- needs-research: confirm URL -->.
- [Mace, Mueller et al. — Universal Design principles (NC State Center for Universal Design)](https://projects.ncsu.edu/ncsu/design/cud/) <!-- needs-research: confirm NC State Center for Universal Design URL -->.

Component craft:

- [Heydon Pickering — Inclusive Components (blog / book)](https://inclusive-components.design/) <!-- needs-research: confirm URL -->.
- [Heydon Pickering — Inclusive Design Patterns (Smashing Magazine, 2016)](https://www.smashingmagazine.com/printed-books/inclusive-design-patterns/) <!-- needs-research: confirm URL -->.
- [Heydon Pickering — personal site](https://heydonworks.com/) <!-- needs-research: confirm URL -->.

Cognitive accessibility:

- [Cognitive Accessibility Task Force (W3C WAI)](https://www.w3.org/WAI/GL/task-forces/coga/) <!-- needs-research: confirm URL -->.
- [COGA — Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/) <!-- needs-research: confirm URL and whether it is a WG Note or Recommendation -->.
- [Dyslexia Style Guide (British Dyslexia Association)](https://www.bdadyslexia.org.uk/advice/employers/creating-a-dyslexia-friendly-workplace/dyslexia-friendly-style-guide) <!-- needs-research: confirm URL -->.
- [Nielsen Norman Group — Writing for the web](https://www.nngroup.com/articles/writing-for-the-web/) <!-- needs-research: confirm URL -->.

Content tools:

- [Hemingway Editor](https://hemingwayapp.com/) <!-- needs-research: confirm URL -->.
- [Readable.io](https://readable.io/) <!-- needs-research: confirm URL -->.
- [A11y Style Guide — content patterns](https://a11y-style-guide.com/) <!-- needs-research: confirm URL -->.

Language, localisation, RTL:

- [MDN — `lang` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang) <!-- needs-research: confirm URL -->.
- [MDN — CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values) <!-- needs-research: confirm URL -->.
- [W3C Internationalisation Activity](https://www.w3.org/International/) <!-- needs-research: confirm URL -->.
- [RTL Styling 101 — Ahmad Shadeed](https://rtlstyling.com/posts/rtl-styling) <!-- needs-research: confirm URL -->.
- [Intl API (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) <!-- needs-research: confirm URL -->.

Performance and low-end devices:

- [Chrome DevTools — throttling](https://developer.chrome.com/docs/devtools/network/#throttle) <!-- needs-research: confirm URL -->.
- [Web Almanac (HTTP Archive)](https://almanac.httparchive.org/) <!-- needs-research: confirm URL and latest edition -->.
- [Web.dev — performance patterns](https://web.dev/learn/performance/) <!-- needs-research: confirm URL -->.
- [Next.js Image optimisation](https://nextjs.org/docs/app/building-your-application/optimizing/images) <!-- needs-research: confirm URL -->.
- [Next.js Bundle Analyzer](https://www.npmjs.com/package/@next/bundle-analyzer) <!-- needs-research: confirm URL -->.

Inclusive language:

- [Conscious Style Guide](https://consciousstyleguide.com/) <!-- needs-research: confirm URL -->.
- [GDS (UK Government Digital Service) — words to avoid](https://www.gov.uk/guidance/style-guide/a-to-z-of-gov-uk-style) <!-- needs-research: confirm URL -->.
- [Microsoft Writing Style Guide — bias-free communication](https://learn.microsoft.com/en-us/style-guide/bias-free-communication) <!-- needs-research: confirm URL -->.

Inclusive imagery and content:

- [Disabled and Here (stock photo collection)](https://affecttheverb.com/disabledandhere/) <!-- needs-research: confirm URL -->.
- [The Gender Spectrum Collection](https://genderphotos.vice.com/) <!-- needs-research: confirm URL and whether still hosted -->.
- [WOCinTech Chat stock photo collection](https://www.flickr.com/photos/wocintechchat/) <!-- needs-research: confirm URL -->.

## Chapter 07 — Accessibility in the Handoff

Inherits from [mod-108 chapter 05](../mod-108-prototyping-with-ai-and-code-handoff/05-handoff-contract-dev-mode-and-done-done.md):

- [Figma Dev Mode guide](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) <!-- needs-research: confirm URL -->.
- [Figma Code Connect](https://www.figma.com/developers/code-connect) <!-- needs-research: confirm URL -->.

Figma accessibility plugins:

- [Able — Friction-free Accessibility](https://www.figma.com/community/plugin/734693888346260052/able-friction-free-accessibility) <!-- needs-research: confirm URL -->.
- [Stark](https://www.getstark.co/) <!-- needs-research: confirm URL -->. Pro suite of accessibility tooling for Figma.
- [Contrast](https://www.figma.com/community/plugin/748533339900865323/contrast) <!-- needs-research: confirm URL -->. Figma plugin for contrast-ratio checks.

Design-system docs patterns:

- [Shopify Polaris — accessibility pages](https://polaris.shopify.com/foundations/accessibility) <!-- needs-research: confirm URL -->.
- [Atlassian Design System — accessibility](https://atlassian.design/foundations/accessibility) <!-- needs-research: confirm URL -->.
- [GitHub Primer — accessibility](https://primer.style/guides/accessibility) <!-- needs-research: confirm URL -->.
- [Carbon Design System — accessibility](https://carbondesignsystem.com/guidelines/accessibility/overview/) <!-- needs-research: confirm URL -->.
- [US Web Design System — accessibility](https://designsystem.digital.gov/documentation/accessibility/) <!-- needs-research: confirm URL -->.

## Cross-module references

Related modules in this track:

- [`mod-104`](../mod-104-ai-specific-ux-patterns/) — AI-UX pattern language; the accessibility of streaming, hallucination, and transparency surfaces lives above this module's floor.
- [`mod-105`](../mod-105-agent-interaction-and-tool-calling-ux/) — agent interaction UX; the accessibility of tool-call lifecycle, approval gates, and multi-step agent transitions.
- [`mod-106`](../mod-106-founding-stage-brand-identity/) — brand identity; typography, colour, voice decisions that this module's floor constrains.
- [`mod-107`](../mod-107-design-system-and-tokens-at-small-team-scale/) — design system and tokens; the shadcn + Radix + Tailwind stack this module's chapter 02 Radix foundation builds on.
- [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/) — the prototyping and handoff contract this module's chapter 07 integrates into.
- [`mod-110`](../mod-110-pricing-onboarding-and-activation-design/) — pricing, onboarding, activation surfaces where this module's floor is applied end-to-end.
- [`mod-111`](../mod-111-marketing-site-and-content-design/) — marketing site and content; accessibility of the public surfaces.
- [`mod-112`](../mod-112-design-program-leadership/) — design program leadership; accessibility program ownership at Series A.

## Supplementary — beyond this module

Not required for chapters 01–07 but useful next reads:

- [W3C WAI — all accessibility resources](https://www.w3.org/WAI/) <!-- needs-research: confirm URL -->. The authoritative portal.
- [Smashing Magazine — Accessibility category](https://www.smashingmagazine.com/category/accessibility/) <!-- needs-research: confirm URL -->.
- [A11y Weekly (newsletter)](https://a11yweekly.com/) <!-- needs-research: confirm URL -->.
- [Deque University](https://dequeuniversity.com/) <!-- needs-research: confirm URL -->. Paid training; worth it for teams moving beyond founding stage.
- [Inclusive Design 24](https://inclusivedesign24.org/) <!-- needs-research: confirm URL -->. Annual free online conference.
- [CSUN Assistive Technology Conference](https://www.csun.edu/cod/conference/) <!-- needs-research: confirm URL -->. The AT-and-accessibility industry conference.

See the track-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) <!-- needs-research: confirm JOB_REQUIREMENTS.md exists at track level --> for the authoritative-references catalogue this curriculum is grounded in.
