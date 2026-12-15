---
title: Engineering craft
summary: >-
  Engineering craft is the set of habits, judgment, and tacit skills that
  separate software that works from software that endures — present in code
  structure, tooling choices, communication, and the discipline to understand
  what you ship.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp
  - >-
    2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work
  - 2026-04/2026-04-30t231027-munificentcraftinginterpreters
  - >-
    2026-04/2026-04-30t231815-shell-tricks-that-actually-make-life-easier-and-save-your
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - 2026-05/2026-05-05t091632-building-websites-with-llms
  - >-
    2026-05/2026-05-08t112608-your-onboarding-is-a-hazing-ritual-and-you-call-it-agile
  - >-
    2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - >-
    2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - >-
    2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you
  - 2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter
  - 2026-05/2026-05-30t210309-90percent-of-the-t-distribution
  - 2026-05/2026-05-31t164252-reviewing-large-changes-with-jujutsu
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - >-
    2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - 2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-06/2026-06-22t000701-the-idiot-index-for-code
  - 2026-06/2026-06-22t001042-how-to-leave
  - 2026-06/2026-06-22t170134-if-your-product-is-great-it-doesnt-need-to-be-good
  - 2026-06/2026-06-22t182141-the-systemic-decay-of-tech-hiring
  - >-
    2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests
  - 2026-06/2026-06-30t173037-a-return-to-two-pizza-culture
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - 2026-07/2026-07-03t044356-project-gutenberg-document-33283
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - 2026-07/2026-07-07t170607-the-software-engineering-war
  - 2026-07/2026-07-09t070315-the-submarine
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - 2026-07/2026-07-16t043206-i-stopped-destructuring-everything
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
  - 2026-08/2026-08-03t025839-dont-be-a-meat-proxy
  - >-
    2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
  - 2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic
compiled_at: '2026-12-15T13:50:52.745Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10087
    output_tokens: 1746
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
  cost_usd: 0.056451
---
Engineering craft resists a clean definition because it lives in the gap between what a compiler accepts and what a system actually needs. Several threads run through the sources here: structural discipline, the irreducibility of human judgment, the cost of cognitive shortcuts, and the gap between producing code and owning it.

Structural discipline shows up at every scale. At the module level, [deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) — small interfaces hiding large implementations — keep complexity manageable for both humans and language models. At the component level, Angular components bloated with dozens of inputs should give way to composition and encapsulation so each concern stays bounded [a-better-way-to-build-angular-components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to). Codebase organization follows the same logic: collocating code by domain vertical rather than technical layer improves cohesion and discoverability [the-vertical-codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase). The Single Responsibility Principle, correctly understood, is not about doing only one thing but about cohesive grouping under a single accountable concern — over-granularizing classes violates the very cognitive simplicity SRP is meant to provide [single-responsibility](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle).

Judgment about what matters and what does not is equally foundational. Impressive performance gains frequently change nothing in practice because attention thresholds, discrete capacity increments, and pipeline backpressure absorb the improvement before it reaches an outcome [when-impressive-performance-gains-do-not-matter](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter). That does not make optimization worthless — a step-by-step reduction of Rust's image-rs blur function achieved a 5.9× speedup by replacing float arithmetic with integer accumulators and reciprocal multiplication [5x-faster-fastblur](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) — but it does mean craft includes knowing when a gain is worth pursuing. Similarly, the "idiot index" framing applied to code argues that bloated, over-engineered implementations signal low-value work, just as inflated manufacturing costs do [idiot-index-for-code](/reading/2026-06/2026-06-22t000701-the-idiot-index-for-code).

Production wisdom is partly tacit and partly transmissible. Hard-won rules like rolling back before debugging and treating every external dependency as a future outage [unwritten-laws](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) are expressible, but the deeper layer — pattern recognition, design intuition, knowing what a codebase is afraid of — cannot be extracted into documentation. Drawing on Michael Polanyi's concept of tacit knowledge, the most valuable engineering expertise is structurally inaccessible to AI and can only be transmitted through apprenticeship [tacit-dimension](/reading/2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you). Git history can partially reconstruct what a codebase knows: churn hotspots, bus factor, and bug clusters diagnose risk before reading a single file [git-commands-before-reading-code](/reading/2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code), and a week-one Rails audit starts with stakeholder interviews to surface fear and knowledge gaps before running any tools [audit-legacy-rails](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week).

The cheapening of code production has made craft harder to defend, not easier to ignore. AI lowers the cost of generating code but not the cost of owning it — taste and bounded prompting still matter because LLMs can produce polished technical debt faster than any individual engineer [when-code-is-cheap](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter). Engineers who let AI write code without understanding it are surrendering cognitive ownership [i-dont-know-claude-wrote-this](/reading/2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic), and relaying raw AI output without validating it shifts the cognitive burden onto whoever receives it [dont-be-a-meat-proxy](/reading/2026-08/2026-08-03t025839-dont-be-a-meat-proxy). Vibe coding — shipping AI-generated code without review or testing — is incompatible with safety-critical systems [perils-of-ai](/reading/2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession). Despite powerful AI-assisted static analysis, there is no measurable sign yet that open-source projects are approaching zero latent bugs [approaching-zero-bugs](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs).

Craft also lives in the small. Reflexive JavaScript destructuring optimizes for writing rather than reading, and keeping the original object reference preserves context that scattered variable names lose [i-stopped-destructuring](/reading/2026-07/2026-07-16t043206-i-stopped-destructuring-everything). Shell shortcuts and scripting safeguards — history search, brace expansion, process substitution, and safety flags — reduce friction without adding complexity [shell-tricks](/reading/2026-04/2026-04-30t231027-munificentcraftinginterpreters). Algorithm interviews test a narrow, trainable skill that weakly correlates with production performance; real engineering requires reading tradeoffs, shipping incrementally, and handling messy unbounded inputs [learn-algorithms-for-interviews](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work).

Finally, craft includes communication. Senior developers communicate in terms of complexity management while the rest of the business thinks in terms of uncertainty reduction — bridging that gap is itself a core engineering skill [why-senior-developers-fail](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise). Architecture diagrams carry the same obligation: unlabeled resources, overloaded master diagrams, and AI-generated visuals without review all erode the shared understanding that good diagrams are supposed to build [architecture-diagram-mistakes](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams).
