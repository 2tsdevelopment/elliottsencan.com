---
title: Model Context Protocol (MCP)
summary: >-
  MCP is an open protocol for connecting AI agents to external tools, data
  sources, and APIs; sources show it being used as infrastructure for coding
  assistants, enterprise governance layers, and specialized tool servers.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - 2026-04/2026-04-30t231435-mintlify
  - 2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
aliases:
  - model-context-protocol
compiled_at: '2026-12-15T13:55:02.387Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4518
    output_tokens: 1082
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
  cost_usd: 0.029784
---
MCP (Model Context Protocol) is a protocol that lets AI agents discover and invoke external tools, resources, and services through a standardized interface. Anthropic introduced it, and the ecosystem has grown quickly enough that it now appears across coding assistants, enterprise governance stacks, and domain-specific integrations.

The most direct description of what MCP does in practice comes from [Mad About Code](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis), which frames MCP as a GUI for AI agents: a human-friendly abstraction layer useful for non-developers but costly for agents capable of calling APIs directly. That piece argues agents should prefer raw APIs and scripts to avoid token overhead and composability problems. [Stephane Derosiaux](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees) pushes back on a narrower version of that critique, arguing MCP's real value is not developer convenience but enterprise governance: a policy-aware, auditable proxy between agents and the systems they touch, something a bare CLI cannot provide at scale.

Anthropologists position MCP servers as the right unit of investment for teams building on top of frontier models. [Aiyan](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) argues that shipping MCP tool servers and agent skills beats building custom orchestration frameworks, since Anthropic maintains the agent loop. [Databricks](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) packages this idea as a composable toolkit: an MCP server plus markdown skills and a Python core that extends Claude Code and Cursor with Databricks-specific context.

Several projects show MCP applied to narrower, concrete problems. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) uses an MCP server to deliver wavelet-compressed structural views of source code to LLMs, trading language-specific parsers for a signal-processing approach. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) wraps session-context persistence in an MCP server so coding assistants accumulate knowledge across sessions. [Repowise](/reading/2026-06/2026-06-23t232444-repowise-devrepowise) exposes codebase health scores and architecture tracking through MCP. [CrowdIntel](/reading/2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades) connected Claude Code to a 1.3-billion-row Postgres ledger via a Postgres MCP server and queried it in plain English.

On the infrastructure side, [Speakeasy](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) places MCP within a broader AI control plane: the governance layer that unifies identity, policy, tool routing, and observability across agents. [Radar](/reading/2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui), a Kubernetes UI, bundles MCP support as one feature among several for AI agent access to cluster state.

Anthropologic's own tooling supports packaging: an [official guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) covers bundling local MCP servers as .mcpb files for single-click installation in Claude Desktop. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) adds MCP to its documentation platform so agents can retrieve structured knowledge directly. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) acts as an MCP proxy that compresses tool outputs before they reach the model, cutting token use by 60 to 95 percent.
