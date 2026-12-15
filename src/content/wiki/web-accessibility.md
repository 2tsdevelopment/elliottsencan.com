---
title: Web accessibility
summary: >-
  Web accessibility spans technical decisions in CSS typography, layout, and
  HTML structure that determine whether content remains usable across devices,
  zoom levels, assistive technologies, and user preferences.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp
  - 2026-04/2026-04-30t230919-dmytro-mezhenskyi-udmezhenskyi-on-reddit
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231909-the-great-css-expansion
  - 2026-04/2026-04-30t231931-50-best-font-combinations-for-graphic-design
  - 2026-05/2026-05-05t091632-building-websites-with-llms
  - 2026-05/2026-05-05t183935-type-scale-graphs
  - 2026-05/2026-05-06t163329-multi-stroke-text-effect-in-css
  - >-
    2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - 2026-07/2026-07-16t052353-boundary-aware-styling-in-css
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale
compiled_at: '2026-12-15T13:59:27.658Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5047
    output_tokens: 689
    cache_creation_input_tokens: 0
    cache_read_input_tokens: 0
  model: claude-sonnet-4-6
  pricing:
    model: claude-sonnet-4-6
    input_per_million: 3
    output_per_million: 15
    cache_read_per_million: 0.3
    cache_write_5m_per_million: 3.75
    priced_at: '2026-04-30'
  cost_usd: 0.025476
---
Accessibility in web development is not a single feature but a property that emerges from many lower-level decisions. Among the most consequential are those around typography and zoom behavior.

CSS `clamp()` enables fluid type scales that resize continuously between viewport bounds, but this introduces an accessibility risk: if font sizes are set in `px` rather than `rem`, browser-level text zoom is bypassed. [Adrian Bece's guide to fluid typography](/reading/2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp) covers this explicitly, recommending `rem`-based values so that user zoom preferences are respected. The CSS Clamp Calculator by [Maniruzzaman Jubayer](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) includes live WCAG 1.4.4 zoom checks alongside its output, treating zoom compliance as a first-class concern in tooling rather than an afterthought.

Layout structure matters too. [Amit Sheen's argument for breakpoint-free UIs](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) reserves media queries for device capabilities and user preferences rather than viewport width alone. That framing implicitly covers accessibility-relevant media features like `prefers-reduced-motion`, `prefers-contrast`, and `forced-colors`, which adapt content for users who have set those preferences at the OS level.

On the HTML side, [Jim Nielsen's case for multi-page architecture](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) and [Dan Q's reversal of an unnecessary native app](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) both point toward a broader principle: semantic HTML delivered directly to browsers carries inherent accessibility benefits that JavaScript-heavy equivalents must laboriously reconstruct. Native links, headings, and form elements expose document structure to assistive technologies without additional work.

The `::checkmark` pseudo-element discussed by [Sunkanmi Fafowora](/reading/2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with) is a concrete example of the platform closing a gap where developers previously had to build custom dropdown indicators entirely in JavaScript, often at the cost of keyboard navigation and screen reader compatibility. The progressive enhancement framing of that article is itself accessibility-adjacent: build on what the browser provides natively, and layer enhancements only where support exists.
