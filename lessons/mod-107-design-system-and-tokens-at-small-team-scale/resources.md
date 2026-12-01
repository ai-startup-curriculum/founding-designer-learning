# Resources — mod-107: Design System and Tokens at Small-Team Scale

Curated reading, tooling, and specifications for the seven chapters of this module. Every reference is either a primary / authoritative source or vendor / specification documentation for a tool or pattern the chapter names. Groupings match the chapter order. Where a page could not be verified at authoring time, a `needs-research` marker is inline — flag before citing in production work.

## Chapter 01 — The Lightweight Design System One Person Can Own

Founding-stage scope and inventory frames:

- [Brad Frost — *Atomic Design*](https://atomicdesign.bradfrost.com/) <!-- needs-research: confirm current Atomic Design URL --> and specifically [Chapter 2: Atomic Design Methodology](https://atomicdesign.bradfrost.com/chapter-2/) <!-- needs-research: confirm Atomic Design chapter-2 URL -->. The canonical atoms / molecules / organisms decomposition. At founding stage the frame is conceptual scaffolding; a flatter `components/ui` + `components/app` structure is usually enough.
- [Alla Kholmatova — *Design Systems* (Smashing Magazine)](https://www.smashingmagazine.com/design-systems-book/) <!-- needs-research: confirm Smashing Design Systems book URL -->. A broader survey of design-system practice with useful founding-stage-adjacent framing.
- [Nathan Curtis — EightShapes blog](https://medium.com/eightshapes-llc) <!-- needs-research: confirm Nathan Curtis / EightShapes current blog URL --> on design-system structure, versioning, and operations. Useful for the one-person-can-own thinking even though some posts are written for larger teams.

Version-policy anchors:

- [Semantic Versioning (semver.org)](https://semver.org/). The spec; founding-stage adopts a lite form.
- [Keep a Changelog](https://keepachangelog.com/). A good shape for a human-readable changelog.

## Chapter 02 — Figma Components and Variables

Figma primary documentation:

- [Figma Best Practices](https://help.figma.com/hc/en-us/sections/4403273388055-Best-practices) <!-- needs-research: confirm current Figma best-practices section URL -->. The baseline reference the chapter is grounded in.
- [Figma Variables — Guide](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) <!-- needs-research: confirm current Figma variables guide URL -->.
- [Figma Component Properties](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties) <!-- needs-research: confirm current Figma component-properties article URL -->.
- [Figma Dev Mode](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) <!-- needs-research: confirm current Figma Dev Mode guide URL -->.
- [Figma Modes (for Variables)](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables) <!-- needs-research: confirm current Figma modes-for-variables article URL -->.
- [Figma Instance Swap](https://help.figma.com/hc/en-us/articles/5579474826519) <!-- needs-research: confirm current Figma instance-swap article URL -->.
- [Figma Config 2023 keynote and 2024 announcements](https://www.youtube.com/@Figma) <!-- needs-research: confirm Figma Config / announcement URLs; variables were introduced at Config 2023 -->. Context for the "modern Figma" authoring patterns the chapter uses.

Figma community resources:

- [Figma Design Toolkit](https://www.figma.com/community/file/838687595194148114) <!-- needs-research: confirm current Figma design toolkit community file URL -->.
- [Config talks on design systems in Figma](https://config.figma.com/) <!-- needs-research: confirm current Config conference URL -->.

## Chapter 03 — W3C Design Tokens Format

Primary specifications:

- [W3C Design Tokens Community Group](https://www.w3.org/community/design-tokens/) <!-- needs-research: confirm current W3C Design Tokens CG home URL -->. The standards body.
- [Design Tokens Format Module (Working Draft)](https://tr.designtokens.org/format/) <!-- needs-research: confirm current DTCG Format Module Working Draft URL -->. The format spec; still versioned, check current revision when authoring.
- [Design Tokens GitHub organisation](https://github.com/design-tokens) — [`community-group`](https://github.com/design-tokens/community-group) <!-- needs-research: confirm current community-group repo URL --> and [`tooling-schemas`](https://github.com/design-tokens/tooling-schemas) <!-- needs-research: confirm current tooling-schemas repo URL -->. JSON schemas for IDE validation.

Pre-DTCG history (useful context):

- [Lona Studio tokens](https://github.com/airbnb/Lona) <!-- needs-research: confirm Lona repo URL and current status --> (Airbnb, historic).
- [Diez / design-token-as-code](https://github.com/diez/diez) <!-- needs-research: confirm Diez repo URL and current status -->. Historic; interesting for the code-first approach.
- [Theo (Salesforce)](https://github.com/salesforce-ux/theo) <!-- needs-research: confirm Theo repo URL and status --> — one of the earliest token build tools.

Related reading:

- [Nathan Curtis — "Tokens in Design Systems"](https://medium.com/eightshapes-llc/tokens-in-design-systems-25dd82d58421) <!-- needs-research: confirm Nathan Curtis tokens-in-design-systems article URL and date -->. The post that popularised the primitive-semantic two-layer discipline.
- [Jina Anne — W3C Design Tokens Community Group chair writings](https://jina.me/) <!-- needs-research: confirm current Jina Anne personal site URL -->.

## Chapter 04 — The Token Pipeline

Token-authoring plugin:

- [Tokens Studio](https://tokens.studio/) <!-- needs-research: confirm current Tokens Studio URL -->. The Figma plugin the chapter is built around.
- [Tokens Studio Documentation](https://docs.tokens.studio/) <!-- needs-research: confirm current Tokens Studio docs URL -->.
- [Tokens Studio GitHub sync docs](https://docs.tokens.studio/sync-providers/github) <!-- needs-research: confirm current Tokens Studio GitHub-sync docs URL -->.

Build tool:

- [Style Dictionary](https://amzn.github.io/style-dictionary/) <!-- needs-research: confirm current Style Dictionary docs URL and current major version -->. Amazon's open-source token-build tool; the chapter's default.
- [Style Dictionary GitHub](https://github.com/amzn/style-dictionary) <!-- needs-research: confirm current Style Dictionary GitHub URL -->.
- [Style Dictionary v4 migration](https://styledictionary.com/version-4/) <!-- needs-research: confirm Style Dictionary v4 page URL and release date -->.

Alternatives (not the chapter default but worth knowing):

- [Terrazzo (née `cobalt-ui`)](https://terrazzo.app/) <!-- needs-research: confirm Terrazzo URL and current name --> — modern DTCG-first build tool.
- [Supernova](https://supernova.io/) <!-- needs-research: confirm current Supernova URL --> — hosted DS platform with its own token pipeline.
- [Zeroheight](https://zeroheight.com/) <!-- needs-research: confirm current Zeroheight URL --> — hosted DS docs + token-sync.
- [Specify / Specifyapp](https://specifyapp.com/) <!-- needs-research: confirm current Specify URL -->.

Target documentation:

- [MDN — CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties).
- [Tailwind CSS — Customising colors](https://tailwindcss.com/docs/customizing-colors) <!-- needs-research: confirm current Tailwind customising-colors URL -->.
- [Tailwind CSS v4 release notes and `@theme` blocks](https://tailwindcss.com/blog/tailwindcss-v4) <!-- needs-research: confirm Tailwind v4 blog / release URL and date -->.
- [Apple — Dark Mode on iOS](https://developer.apple.com/documentation/uikit/supporting_dark_mode_in_your_interface) <!-- needs-research: confirm current Apple dark-mode docs URL -->.
- [Android — Dark theme](https://developer.android.com/develop/ui/views/theming/darktheme) <!-- needs-research: confirm current Android dark-theme docs URL -->.

CI / pre-commit:

- [husky](https://typicode.github.io/husky/) <!-- needs-research: confirm current husky URL -->. Pre-commit hooks for Node projects.
- [lefthook](https://github.com/evilmartians/lefthook) <!-- needs-research: confirm current lefthook URL -->. Alternative pre-commit tool, cross-language.

## Chapter 05 — shadcn + Radix + Tailwind Default Stack

Primary stack:

- [shadcn/ui](https://ui.shadcn.com/). The copy-paste component convention the chapter is built around.
- [shadcn/ui GitHub](https://github.com/shadcn-ui/ui).
- [Radix Primitives](https://www.radix-ui.com/primitives). The accessibility / behaviour layer.
- [Radix Colors](https://www.radix-ui.com/colors). Companion colour-ramp library.
- [Tailwind CSS](https://tailwindcss.com/). The styling layer.
- [class-variance-authority (CVA)](https://cva.style/docs). The variant-definition helper used in shadcn components.
- [tailwind-merge](https://github.com/dcastil/tailwind-merge) <!-- needs-research: confirm current tailwind-merge GitHub URL -->. Handles Tailwind-class merge semantics.
- [clsx](https://github.com/lukeed/clsx) <!-- needs-research: confirm current clsx GitHub URL -->. Conditional class composition.

Alternative stacks (for the deviation-decision discussion):

- [Material UI (MUI)](https://mui.com/) <!-- needs-research: confirm current MUI URL -->.
- [Chakra UI](https://chakra-ui.com/) <!-- needs-research: confirm current Chakra URL -->.
- [Mantine](https://mantine.dev/) <!-- needs-research: confirm current Mantine URL -->.
- [Ant Design](https://ant.design/) <!-- needs-research: confirm current Ant Design URL -->.
- [Headless UI (Tailwind Labs)](https://headlessui.com/) <!-- needs-research: confirm current Headless UI URL -->.
- [Blueprint (Palantir)](https://blueprintjs.com/) <!-- needs-research: confirm current Blueprint URL -->.

Deviation libraries (chapter-05 planned exceptions):

- Rich text: [Tiptap](https://tiptap.dev/) <!-- needs-research: confirm current Tiptap URL -->, [Lexical](https://lexical.dev/) <!-- needs-research: confirm current Lexical URL -->, [Plate](https://platejs.org/) <!-- needs-research: confirm current Plate URL -->.
- Data tables: [TanStack Table](https://tanstack.com/table) <!-- needs-research: confirm current TanStack Table URL -->, [AG Grid](https://www.ag-grid.com/) <!-- needs-research: confirm current AG Grid URL -->, [Material React Table](https://www.material-react-table.com/) <!-- needs-research: confirm current Material React Table URL -->.
- Charts: [Recharts](https://recharts.org/) <!-- needs-research: confirm current Recharts URL -->, [Nivo](https://nivo.rocks/) <!-- needs-research: confirm current Nivo URL -->, [Visx (Airbnb)](https://airbnb.io/visx/) <!-- needs-research: confirm current Visx URL -->, [D3](https://d3js.org/).
- Forms: [React Hook Form](https://react-hook-form.com/), [Zod](https://zod.dev/).
- Date pickers: [React Day Picker](https://daypicker.dev/) <!-- needs-research: confirm current React Day Picker URL -->.
- Drag-and-drop: [dnd-kit](https://dndkit.com/) <!-- needs-research: confirm current dnd-kit URL -->.
- Command palette: [cmdk (paco)](https://cmdk.paco.me/) <!-- needs-research: confirm current cmdk URL -->.
- Icons: [Lucide](https://lucide.dev/) <!-- needs-research: confirm current Lucide URL -->, [Phosphor](https://phosphoricons.com/) <!-- needs-research: confirm current Phosphor URL -->, [SF Symbols (Apple)](https://developer.apple.com/sf-symbols/) <!-- needs-research: confirm current SF Symbols URL -->.

Native-platform stacks:

- [SwiftUI](https://developer.apple.com/xcode/swiftui/) <!-- needs-research: confirm current SwiftUI URL -->.
- [Jetpack Compose (Android)](https://developer.android.com/jetpack/compose) <!-- needs-research: confirm current Jetpack Compose URL -->.
- [Tamagui](https://tamagui.dev/).
- [React Native Paper](https://callstack.github.io/react-native-paper/) <!-- needs-research: confirm current RN Paper URL -->.

Accessibility linters:

- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) <!-- needs-research: confirm current eslint-plugin-jsx-a11y GitHub URL -->.
- [axe-core (Deque)](https://github.com/dequelabs/axe-core) <!-- needs-research: confirm current axe-core GitHub URL -->.
- [axe DevTools](https://www.deque.com/axe/devtools/).

## Chapter 06 — Public Design-System Compare-Points

The seven references:

- [Shopify Polaris](https://polaris.shopify.com/) <!-- needs-research: confirm current Polaris URL -->. Shopify Admin's design system.
  - [Polaris content guidelines](https://polaris.shopify.com/content/) <!-- needs-research: confirm current Polaris content guidelines URL -->.
  - [Polaris GitHub](https://github.com/Shopify/polaris) <!-- needs-research: confirm Polaris GitHub repo URL -->.
- [Atlassian Design System](https://atlassian.design/).
  - [Atlassian design tokens](https://atlassian.design/tokens/design-tokens) <!-- needs-research: confirm current Atlassian tokens URL -->.
  - [Atlassian writing guidelines](https://atlassian.design/content/writing-guidelines) <!-- needs-research: confirm current Atlassian writing-guidelines URL -->.
- [GitLab Pajamas](https://design.gitlab.com/) <!-- needs-research: confirm current Pajamas URL -->.
  - [GitLab Pajamas project on GitLab](https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com) <!-- needs-research: confirm current Pajamas GitLab project URL -->. Issues and MRs are public.
- [Salesforce Lightning Design System (SLDS)](https://www.lightningdesignsystem.com/) <!-- needs-research: confirm current SLDS URL -->.
- [GOV.UK Design System](https://design-system.service.gov.uk/) <!-- needs-research: confirm current GOV.UK Design System URL -->.
  - [GOV.UK Service Manual](https://www.gov.uk/service-manual) <!-- needs-research: confirm current GOV.UK Service Manual URL -->.
  - [GOV.UK Style Guide](https://www.gov.uk/guidance/style-guide).
- [Material Design 3 (M3)](https://m3.material.io/).
  - [M3 Design Tokens overview](https://m3.material.io/foundations/design-tokens/overview).
  - [M3 Motion overview](https://m3.material.io/styles/motion/overview).
  - [M3 Easing and duration](https://m3.material.io/styles/motion/easing-and-duration/applying-easing-and-duration) <!-- needs-research: confirm current M3 easing-and-duration page URL -->.
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).
  - [SF Symbols](https://developer.apple.com/sf-symbols/) <!-- needs-research: confirm current SF Symbols URL -->.
  - [Apple Writing (HIG)](https://developer.apple.com/design/human-interface-guidelines/writing).

Other public design systems worth knowing (not the primary seven):

- [IBM Carbon](https://carbondesignsystem.com/) <!-- needs-research: confirm current Carbon URL -->.
- [Microsoft Fluent 2](https://fluent2.microsoft.design/) <!-- needs-research: confirm current Fluent 2 URL -->.
- [US Web Design System (USWDS)](https://designsystem.digital.gov/) <!-- needs-research: confirm current USWDS URL -->.
- [Primer (GitHub)](https://primer.style/) <!-- needs-research: confirm current Primer URL -->.
- [Spectrum (Adobe)](https://spectrum.adobe.com/) <!-- needs-research: confirm current Adobe Spectrum URL -->.
- [Lightning (Salesforce classic)](https://www.lightningdesignsystem.com/) — same as SLDS above.
- [Base Web (Uber)](https://baseweb.design/) <!-- needs-research: confirm current Base Web URL -->.
- [Clarity (VMware)](https://clarity.design/) <!-- needs-research: confirm current Clarity URL -->.
- [Evergreen (Segment)](https://evergreen.segment.com/) <!-- needs-research: confirm current Evergreen URL -->.

Founding-stage-adjacent public surfaces:

- [Vercel Geist](https://vercel.com/geist/introduction) <!-- needs-research: confirm current Vercel Geist URL -->.
- [Linear Method](https://linear.app/method) <!-- needs-research: confirm current Linear Method URL -->.
- [Resend docs](https://resend.com/docs) <!-- needs-research: confirm current Resend docs URL -->.

## Chapter 07 — Depth Cap and Series-A Handoff

Design-system operations and scale:

- [Nathan Curtis — EightShapes — design-system-as-product posts](https://medium.com/eightshapes-llc) <!-- needs-research: confirm Nathan Curtis / EightShapes current blog URL --> on versioning, release cadence, governance.
- [Brad Frost — Design System Hour](https://bradfrost.com/blog/) <!-- needs-research: confirm current Brad Frost blog URL -->. Running conversations with mature DS teams.
- [Marco Suarez et al. — *Design Systems Handbook* (DesignBetter, InVision)](https://www.designbetter.co/design-systems-handbook) <!-- needs-research: confirm current DesignBetter Design Systems Handbook URL; InVision has had restructuring that may have moved this -->.
- [Diana Mounter — *The State of Design Systems 2023 report*](https://www.sparkbox.com/foundry/design_system_survey_results_2023) <!-- needs-research: confirm current Sparkbox design-system survey URL and most recent year -->.

DS-platform products:

- [Supernova](https://supernova.io/) <!-- needs-research: confirm current Supernova URL -->.
- [Zeroheight](https://zeroheight.com/) <!-- needs-research: confirm current Zeroheight URL -->.
- [Specify](https://specifyapp.com/) <!-- needs-research: confirm current Specify URL -->.
- [Chromatic](https://www.chromatic.com/) <!-- needs-research: confirm current Chromatic URL --> — hosted visual regression + Storybook.

Visual-regression testing (chapter-07 scope-cap item, worth knowing exists):

- [Chromatic](https://www.chromatic.com/).
- [Percy (BrowserStack)](https://percy.io/) <!-- needs-research: confirm current Percy URL and that BrowserStack is still parent -->.
- [Loki](https://loki.js.org/) <!-- needs-research: confirm current Loki URL -->.
- [reg-viz](https://github.com/reg-viz/reg-suit) <!-- needs-research: confirm current reg-viz URL -->.

Documentation hosting (scope-cap item):

- [Storybook](https://storybook.js.org/).
- [Ladle (Uber)](https://ladle.dev/) <!-- needs-research: confirm current Ladle URL -->. Lighter-weight Storybook alternative.
- [Docusaurus (Meta)](https://docusaurus.io/) <!-- needs-research: confirm current Docusaurus URL -->.
- [Nextra](https://nextra.site/) <!-- needs-research: confirm current Nextra URL -->.
- [Mintlify](https://mintlify.com/) <!-- needs-research: confirm current Mintlify URL -->.

## Cross-module references

Related modules and tracks:

- [`mod-106`](../mod-106-founding-stage-brand-identity/) — the brand identity (type, colour, motion) encoded as tokens in this module.
- [`mod-108`](../mod-108-prototyping-with-ai-and-code-handoff/) — prototyping and code handoff; the design-system primitives are the vocabulary prototypes are composed in.
- [`mod-109`](../mod-109-accessibility-and-inclusive-design/) — deeper accessibility treatment beyond the floor baked into shadcn + Radix.
- [`mod-111`](../mod-111-marketing-site-and-content-design/) — the marketing-site variant of the design system; the first second-consumer of the component code.
- [`mod-112`](../mod-112-design-program-leadership/) — design-ops and leadership including the chapter-07 handoff from this module.

## Supplementary — background reading beyond this module

Not required for chapters 01–07 but useful next reads:

- [Dan Mall — *Design That Scales* (Rosenfeld Media)](https://rosenfeldmedia.com/books/design-that-scales/) <!-- needs-research: confirm current Rosenfeld Media URL for Dan Mall's book -->.
- [Jina Anne — *Clarity Conference*](https://www.clarityconf.com/) <!-- needs-research: confirm current Clarity Conference URL and that it is still running -->. The leading design-system conference.
- [DesignOps Assembly](https://www.designopsassembly.com/) <!-- needs-research: confirm current DesignOps Assembly URL -->.

See the track-level [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) <!-- needs-research: confirm JOB_REQUIREMENTS.md exists at track level and lists the authoritative references this curriculum is grounded in --> for the authoritative-references catalog this curriculum is grounded in.
