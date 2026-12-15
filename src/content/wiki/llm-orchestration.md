---
title: LLM orchestration
summary: >-
  LLM orchestration is the set of architectural patterns and infrastructure for
  coordinating language model calls, agent loops, and tool use; sources
  collectively argue that deterministic structure and environmental constraints
  outperform prompt engineering for reliability.
sources:
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-18t222802-raellioctowiz
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-21t112220-agentic-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
compiled_at: '2026-12-15T13:54:16.945Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6000
    output_tokens: 1120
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
  cost_usd: 0.0348
---
LLM orchestration covers how language model calls are sequenced, routed, and controlled within larger systems, from simple harness loops to multi-agent pipelines with parallel execution and cross-agent coordination.

The foundational tension in orchestration is whether the control logic should live in prompts or in code. [Agents Need Control Flow, Not More Prompts](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) argues the case plainly: deterministic state transitions and validation checkpoints embedded in software outperform elaborate prompt chains that collapse under complexity. A data engineering agent case study in [Don't Prompt Your Agent for Reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) makes the same point empirically, showing that tool design, ID keys, and context visibility moved the needle more than any prompt tuning across three successive architecture generations.

On the structural side, Anthropic's work on harness design captures how orchestration is decomposed in practice. [Scaling Managed Agents](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) separates the agent harness, session log, and sandbox into stable, swappable interfaces so that model improvements don't break clients. [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) adds a two-agent split between an initializer that scaffolds state and an incremental coding agent, letting work span multiple context windows without losing progress. A GAN-inspired planner/generator/evaluator triad described in [Harness Design for Long-Running Application Development](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) addresses context anxiety and self-evaluation bias specifically.

Anthropics's [Dynamic Workflows in Claude Code](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) takes this further by letting Claude itself write the orchestration scripts, spinning up hundreds of parallel subagents for tasks like codebase-wide migrations. The [orchestrator-supaconductor](/reading/2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor) plugin demonstrates the same pattern in the community: a single natural-language command becomes a full planning, execution, and evaluation pipeline.

Routing is a distinct orchestration concern at the infrastructure layer. [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B mixture-of-experts model to match requests to the best-fit model for cost, latency, or quality, while [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a compact 1.5B routing model aligned to human preferences without retraining when new models arrive.

A contrarian position on where to invest appears in [The Orchestrator Isn't Your Moat](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat), which argues teams should skip building custom orchestration frameworks entirely and instead ship MCP tool servers and agent skills that extend frontier agents, letting providers maintain the loop. [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop) raises the corresponding risk: outer harness loops amplify LLMs' tendency toward defensive, opaque code, and can produce codebases that require machine participation to maintain.

[Recursive Language Models](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms) add a memory angle, keeping data in a REPL environment and letting the model pull selectively into token space to avoid context rot. The [harness-forge](/reading/2026-06/2026-06-14t091145-001tmfharness-forge) tool operationalizes this further with a propose/score/Pareto loop that optimizes memory, retrieval, and context construction as first-class harness parameters.
