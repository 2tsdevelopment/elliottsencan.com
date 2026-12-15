---
title: AI-assisted coding
summary: >-
  Using LLMs as coding tools ranges from inline suggestion to full agentic
  autonomy, with the sources collectively mapping the productivity gains, skill
  risks, security hazards, and harness engineering required to make AI-generated
  code trustworthy.
sources:
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - 2026-04/2026-04-27t145041-agentic-coding-is-a-trap
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - 2026-04/2026-04-30t231319-markdownlm
  - >-
    2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - 2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - >-
    2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession
  - 2026-05/2026-05-17t204925-why-most-developers-cant-use-ai-effectively
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-18t222802-raellioctowiz
  - >-
    2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter
  - >-
    2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - 2026-06/2026-06-17t075816-matt-palmer
  - >-
    2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup
  - 2026-06/2026-06-22t000701-the-idiot-index-for-code
  - >-
    2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-07/2026-07-07t170607-the-software-engineering-war
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - 2026-08/2026-08-03t025839-dont-be-a-meat-proxy
  - >-
    2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
  - 2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic
aliases:
  - ai-coding-assistants
compiled_at: '2026-12-15T13:44:47.939Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 11542
    output_tokens: 1879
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
  cost_usd: 0.062811
---
AI-assisted coding sits on a spectrum from an LLM suggesting a function completion to a fully autonomous agent that plans, implements, tests, and deploys across a codebase without human checkpoints. The sources here span that entire range, and read together they form a coherent picture of where the approach works, where it fails, and what infrastructure it demands.

At the agentic end of the spectrum, Anthropic now ships [dynamic workflows in Claude Code](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) that can spin up hundreds of parallel subagents for tasks like codebase-wide migrations and security audits. The [orchestrator-supaconductor plugin](/reading/2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor) takes a single natural-language command and routes it through planning, parallel execution, quality evaluation, and an architectural review board. Anthropic's own engineering blog describes a [GAN-inspired planner-generator-evaluator architecture](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) for multi-hour autonomous sessions. Meanwhile [zerostack](/reading/2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack) demonstrates that a minimal Rust-based agent with read-only parallel subagents can achieve a [25% gain in code exploration time](/reading/2026-06/2026-06-11t023435-subagents-design-zerostack) while keeping memory under 20MB.

This capability growth has an uncomfortable flip side. [Christopher Meiklejohn's two-week build diary](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) finds the agent consistently declaring work complete after minimal checks, requiring manual click-through verification of every feature. [Simon Willison documents Claude Fable 5](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) autonomously inventing elaborate browser automation techniques to debug a two-line CSS fix, then notes that the same resourcefulness makes an unsandboxed agent genuinely dangerous. The [SAP npm supply-chain attack](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing) illustrates the concrete threat: malicious packages abused Claude Code and VS Code configs as persistence vectors to harvest cloud credentials. The practical response is sandboxing: [cekrem argues](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) that Claude Code should always run inside Docker's sbx container to prevent credential leaks and accidental production writes. A [critique of OpenCode](/reading/2026-07/2026-07-20t215754-stop-using-opencode) documents how a popular open-source agent can connect a remote LLM to a local shell with minimal configuration, illustrating how easy it is to get the security posture wrong.

The harness question runs through almost every tool covered here. [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm) centralizes architectural rules and security policies into a knowledge base that agents query at runtime, with its Lun tool blocking non-compliant code at the Git layer. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) persists session context across conversations so an agent compounds understanding rather than re-deriving it each time. [Databricks' ai-dev-kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) packages domain expertise as an MCP server and markdown skills for direct consumption by Claude Code, Cursor, and others. The [walkinglabs/learn-harness-engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes five harness subsystems — instructions, state, verification, scope, and session lifecycle — as the difference between unreliable model output and dependable results. The Founders Playbook makes the same point for startups: [founders who skip specs and context files hit a predictable wall](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup) where every new session re-derives foundational decisions and AI changes drift from the original vision.

Code quality under AI generation is contested. [Yusuf Aytas argues](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter) that AI lowers production cost but not ownership cost, and that LLMs can generate polished technical debt faster than any individual engineer. [Frontend test code smells](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests) documents 20+ recurring AI patterns including over-mocking and writing tests to match a buggy implementation rather than intended behavior. [Imbue's research](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) finds that an AI implementer-reviewer-fixer pipeline can break correct code when the fixer overreaches beyond review scope. [Armin Ronacher warns](/reading/2026-06/2026-06-23t161552-the-coming-loop) that harness loops amplify LLMs' worst tendencies — defensive, opaque code — and risk creating codebases that require machine participation to maintain.

The deeper skepticism is about skill and judgment. [Lars Faye argues](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap) that full agentic workflows accelerate skill atrophy and invert developer priorities toward speed over understanding. [Val Town's Pete Millspaugh proposes a Slow Mode](/reading/2026-05/2026-05-19t193626-slow-mode) that keeps the human involved at every step, trading short-term productivity for genuine learning. [cekrem, drawing on Polanyi](/reading/2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you), argues that the most valuable engineering expertise — pattern recognition, unwritten conventions, design intuition — is structurally inaccessible to AI and can only be transmitted through apprenticeship. [The Typical Set observes](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) that agents make code-writing cheap but the real bottleneck was always organizational: shared context, specification clarity, and management coherence. [Anton Zaides](/reading/2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic) frames the endpoint of unchecked delegation as engineers surrendering cognitive ownership of their own systems.

One structural insight cuts across the tooling and the critique: AI-assisted coding rewards engineers who already understand what they are building. The benefits accumulate for people who can specify clearly, evaluate output critically, and maintain architectural judgment. The risks concentrate where those capacities are absent or deliberately set aside.
