---
title: Developer tools
summary: >-
  Practical software that reduces friction in building, running, and maintaining
  systems, spanning LLM fine-tuning rigs, CI orchestrators, documentation
  platforms, security scanners, and UI calculators.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - 2026-04/2026-04-30t231027-munificentcraftinginterpreters
  - 2026-04/2026-04-30t231206-poolday
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231435-mintlify
  - 2026-04/2026-04-30t231511-temporal
  - >-
    2026-04/2026-04-30t231634-supply-chain-attack-using-invisible-code-hits-github-and
  - 2026-04/2026-04-30t231745-optimal-vs-usertesting
  - 2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-07/2026-07-05t170602-building-a-cloud
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
  - 2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale
compiled_at: '2026-12-15T13:49:45.753Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5065
    output_tokens: 1016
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
  cost_usd: 0.030435
---
Developer tools are the artifacts that sit between intention and execution: they compress feedback loops, surface hidden constraints, and make complex infrastructure legible. The sources here span a wide range of that category, from local ML tooling to cloud-native dashboards.

On the LLM side, [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) offers fine-tuning and local inference with custom kernels that reach up to 30x faster training and 90% less memory than FlashAttention 2. Before committing to any model, [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) lets developers check VRAM headroom and expected throughput against their specific GPU, surfacing compatible quantization levels before a training job or inference server ever starts.

Framework-level tooling shows up in Angular's Signal Forms docs [form-model-design](/reading/2026-04/2026-04-30t231412-form-model-design-angular-signal-forms), which treats the form model as an explicit design artifact with its own type discipline, and in [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify), which treats documentation as infrastructure rather than afterthought, serving knowledge to both humans and LLMs via llms.txt and MCP.

Infrastructure-layer tools address failure modes rather than happy paths. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed systems recover without manual reconciliation. [Depot CI](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) takes a structurally similar approach, using AWS Lambda durable functions to run a stateful, checkpointed CI scheduler without a long-lived process. [Radar](/reading/2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui) consolidates Kubernetes topology, Helm, GitOps, live traffic, and security checks into one open-source binary with no cloud account required.

Security tooling surfaces a less comfortable truth: static analysis and code review miss attacks encoded in invisible Unicode variation-selector characters, as documented in a supply-chain campaign that planted 151 malicious npm and GitHub packages [supply-chain-attack](/reading/2026-04/2026-04-30t231634-supply-chain-attack-using-invisible-code-hits-github-and). Anthropic's [defending-code-reference-harness](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) shows an agentic pipeline for autonomous vulnerability discovery and patching as one partial answer.

Smaller-scope tools address specific pain points: a [CSS clamp calculator](/reading/2026-11/2026-11-26t125554-css-clamp-calculator-fluid-typography-type-scale) generates fluid type scale values with WCAG zoom checks and multi-format export; [Helply](/reading/2026-05/2026-05-14t222554-piyush-mishra-00helply) brings real-time transcription and AI answers into meetings via an Electron desktop app; and a [Claude Code plugin](/reading/2026-08/2026-08-10t220951-gvzdvclaudish-to-english) rewrites assistant output into plain English using a local LLM. [Crafting Interpreters](/reading/2026-04/2026-04-30t231027-munificentcraftinginterpreters) sits at the craft end of the spectrum, its build system weaving code and prose into a single publishable artifact that is itself a kind of tool for understanding language internals.

Running through most of these is a preference for local or self-hostable deployment, transparency over black-box SaaS, and tools that expose rather than hide system constraints.
