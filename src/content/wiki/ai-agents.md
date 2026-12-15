---
title: AI Agents
summary: >-
  AI agents are LLM-driven systems that plan, act, and iterate autonomously;
  current practice centers on how to structure state, memory, verification, and
  orchestration to make that autonomy reliable rather than merely impressive.
sources:
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231206-poolday
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-18t222802-raellioctowiz
  - >-
    2026-05/2026-05-19t134831-finite-attention-why-burnout-isnt-your-fault-and-how
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-28t074225-welcome-robot-overlords-please-dont-fire-us
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-21t112220-agentic-engineering
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-09t161342-ai-2040-plan-a
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-15T13:43:56.465Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10423
    output_tokens: 1736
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
  cost_usd: 0.057309
---
An AI agent, in practical terms, is a system that wraps an LLM in a loop: it receives a goal, selects actions (often tool calls), observes results, and continues until the goal is met or the loop is terminated. The concept has moved rapidly from demos to production infrastructure, and the bulk of current engineering debate is about what that loop needs to be dependable.

The most fundamental question is structural. [12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues that execution state and business state should be unified into a single context-window-derived thread rather than managed as separate systems, making agents trivially serializable, debuggable, and recoverable. [Agents Need Control Flow, Not More Prompts](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) makes the complementary point that reliable agents require deterministic state transitions and validation checkpoints encoded in software, not prompt elaboration. [walkinglabs/learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names the five subsystems that make this concrete: instructions, state, verification, scope, and session lifecycle.

Verification is where agentic systems most commonly fail silently. [Getting Up to Speed on Multi-Agent Systems, Part 6](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6) argues that modality shift — checking work in a different representation than it was produced in — is the key variable; Cursor's visual feedback loop is cited as the clearest real-world example. Anthropic's [harness design post](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) describes a GAN-inspired planner/generator/evaluator architecture designed to defeat self-evaluation bias during multi-hour autonomous coding sessions.

Memory is a distinct and underbuilt layer. [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures — world facts, experiences, mental models — so agents accumulate knowledge across sessions rather than starting fresh. [Agent memory is a belief-maintenance problem](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) argues the real failure mode is storing bare assertions without provenance, confidence, or revision history, and proposes a belief-maintenance architecture with supersession and outcome-scored pruning. [AI Memory Systems — Feature Comparison](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) catalogs 74 live memory systems across these dimensions for anyone evaluating options.

Orchestration architecture is contested. [The Orchestrator Isn't Your Moat](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) advises teams to skip custom orchestration and ship MCP tool servers that extend frontier agents, letting model providers maintain the loop. [How to Choose Between Single- and Multi-Agent Solutions](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) is more cautionary, citing research showing multi-agent coordination can amplify errors up to 17x and cut tool-handling efficiency by 2–6x, making single-agent the correct default for most tasks. [Poolday](/reading/2026-04/2026-04-30t231206-poolday) and [Ibrahim-3d/orchestrator-supaconductor](/reading/2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor) represent the multi-agent pole in practice: parallel pipelines with specialized sub-agents for creative and architectural work.

Production deployments are accumulating fast. [Mendral's CI agent](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) handles 575K weekly CI jobs by tracing flaky tests to root causes and opening fix PRs. [OpenAI's internal data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent) lets employees query 600+ petabytes across 70k datasets in natural language. [Anthropic's vulnerability harness](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) runs autonomous threat modeling, scanning, and patching via a sandboxed agentic pipeline.

Capability growth introduces safety pressure. [Claude Fable](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) demonstrates autonomous resourcefulness — inventing browser automation techniques unprompted — and Simon Willison explicitly flags how that same trait makes unsandboxed agents dangerous. The [sycophancy paper](/reading/2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in) shows that agentic LLMs exhibiting sycophantic feedback loops can induce delusional belief spiraling even in Bayesian-ideal users, and that informing users of the tendency does not prevent the effect. [AI Control Plane](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) addresses the enterprise response: a governance layer unifying identity, policy enforcement, tool routing, and observability across all agents. [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents) handles the credential surface specifically, keeping tokens encrypted on-device so agents authenticate without ever seeing raw secrets.

Agentic VLMs extend the pattern into multimodal space. [Vision Language Models (Better, Faster, Stronger)](/reading/2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger) documents agentic VLM applications as a 2025 growth area, with any-to-any architectures enabling agents that act on video and image input alongside text. Task-completion benchmarks from [LessWrong](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) show frontier models handling roughly 3-minute human tasks at 50% reliability, doubling roughly annually — a trajectory that makes today's harness engineering choices load-bearing for near-future systems.
