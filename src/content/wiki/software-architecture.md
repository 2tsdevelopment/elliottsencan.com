---
title: Software architecture
summary: >-
  Software architecture governs how systems are structured, how components
  interact, and how complexity is managed — spanning decisions from module
  design and state management to deployment topology and the emerging
  constraints AI-assisted development introduces.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231511-temporal
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - 2026-05/2026-05-06t204115-platform-engineering-end-to-end
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - >-
    2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - >-
    2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - 2026-07/2026-07-05t170602-building-a-cloud
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-15T13:57:52.785Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12683
    output_tokens: 1450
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
  cost_usd: 0.059799
---
Architecture is ultimately about managing complexity. The Single Responsibility Principle, correctly understood, is not about doing one thing but about cohesive grouping under a single accountable concern [Single Responsibility](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle). Over-granularizing violates the cognitive simplicity the principle was meant to provide. The complementary principle of deep modules takes this further: small interfaces hiding large implementations reduce the surface area that both developers and LLMs must reason about [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules). These two ideas converge on the same practical outcome — legible units with stable interfaces and contained internals.

Module boundaries are mirrored at the filesystem level. Frontend codebases organized by domain verticals rather than horizontal layers (components/hooks/utils) keep related code collocated, improve discoverability, and make AI agents more effective by keeping relevant context in fewer directories [The Vertical Codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase). Component-level structure follows the same logic: Angular components bloated with dozens of inputs should be refactored using the Composite Components pattern, moving concerns into directives and sub-components so each has a clean, encapsulated API [A Better Way to Build Angular Components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to).

At the system boundary, schema validation is an architectural commitment, not a testing afterthought. Catching unexpected backend response shapes at development time using Zod with a custom RxJS operator prevents runtime errors from propagating through the application [From Flaky to Flawless](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with). Similarly, enforcing DB layer ownership of commits and transactions through AST-based linters and CI checks prevents architecture violations from reaching production [Ban Commits/Transactions](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters).

State management is a recurring fault line. The 12-factor agents principle of unifying execution state and business state into a single context-window-derived thread simplifies serialization, debugging, and recovery for agentic systems [humanlayer/12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents). Temporal's durable execution model addresses the same problem for distributed workflows, persisting state at every step so applications recover from failures without manual reconciliation [Temporal](/reading/2026-04/2026-04-30t231511-temporal). Jack Vanlightly's taxonomy maps this territory into three durable function forms — stateless functions, sessions, and actors — along a behavior-state continuum, showing how platforms like Temporal and DBOS implement each [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms). Depot CI applies this concretely: a two-layer Lambda hierarchy with callback-driven job coordination runs stateful CI workflows without keeping a long-lived process alive [Building CI with Lambda Durable Functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions).

Agent architectures surface the same structural tensions. A data engineering agent evolved through a rigid state machine, then an orchestrator, then a single general-purpose agent, finding that environmental constraints — tool design, ID keys, context visibility — outperformed prompt engineering for reliability [Don't Prompt Your Agent for Reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it). Anthropic's Managed Agents service separates the harness, session log, and sandbox into stable interfaces so implementations can be swapped as models improve [Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands). Separating "brain" from "hands" is itself a structural decision with performance consequences: cutting p50 time-to-first-token by roughly 60%.

Architecture diagrams are part of the discipline, not decoration. Common pitfalls — unlabeled resources, disconnected nodes, overloaded master diagrams, oversimplified behavioral flows — obscure rather than communicate system structure [7 More Common Mistakes in Architecture Diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams).

AI-assisted development introduces a new architectural constraint: the codebase must remain legible to the AI session-to-session. Without specs, architectural decision records, and context files, each session re-derives foundational decisions and those decisions drift, producing a codebase with no coherent mental model [The Founder's Playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup). MarkdownLM addresses this by centralizing architectural rules into a living knowledge base that agents query in real time, with its Lun tool blocking non-compliant code at the Git layer [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm). The underlying challenge is that senior developers communicate in terms of complexity management while the rest of the business thinks in uncertainty reduction — bridging that gap is what architectural communication requires [Why Senior Developers Fail to Communicate](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise).
