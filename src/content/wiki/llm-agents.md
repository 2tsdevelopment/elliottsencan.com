---
title: LLM agents
summary: >-
  LLM agents are language models given tools, memory, and control flow to act
  autonomously across multi-step tasks; sources collectively show that
  reliability depends more on environmental design, harness architecture, and
  state management than on prompt quality.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - 2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
compiled_at: '2026-12-15T13:52:31.435Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8990
    output_tokens: 1538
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
  cost_usd: 0.05004
---
An LLM agent is a language model coupled with tools, memory, and some mechanism for deciding what to do next — enough scaffolding that it can pursue a goal across many steps without a human directing each one. The concept spans a wide range of implementations, from a single Claude instance looping over a codebase [Effective Harnesses](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) to swarms of parallel sub-agents hunting vulnerabilities across repositories [Project Glasswing](/reading/2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us).

The dominant lesson across practitioner sources is that prompts are the wrong lever for reliability. A data engineering agent evolved through three architectures — rigid state machine, orchestrator, then a single general-purpose agent — with the finding that environmental constraints (tool design, stable ID keys, controlled context visibility) outperformed prompt engineering at every stage [Don't Prompt Your Agent for Reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it). The same argument appears from a different angle: reliable agents tackling complex tasks need explicit state transitions and validation checkpoints encoded as software, not elaborate prompt chains that collapse under complexity [Agents Need Control Flow](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts). Anthropic's own production harnesses reinforce this by separating the agent harness, session log, and sandbox into stable interfaces so implementations can be swapped as models improve, cutting p50 time-to-first-token by roughly 60% [Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands).

Memory is a persistent gap. Most systems treat it as a storage problem — accumulate assertions and retrieve by similarity. One analysis argues the real problem is belief maintenance: without provenance, confidence scores, scope, and revision history, memory stores become contradictory and stale [Agent Memory is a Belief-Maintenance Problem](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage). Implementations diverge sharply here: zerostack uses plain Markdown files with keyword search and no vector store, achieving 16MB RAM versus 300MB for JS-based alternatives [zerostack Memory Design](/reading/2026-06/2026-06-11t023157-memory-design-zerostack), while PageIndex builds hierarchical tree indexes and uses LLM reasoning for retrieval rather than vector similarity, reaching 98.7% accuracy on FinanceBench [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex). A live comparison of 74 memory systems shows the design space is genuinely large [AI Memory Systems Comparison](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison).

Observability without feedback is insufficient. Traces alone do not improve agentic systems; attaching feedback signals — user ratings, indirect behavior signals, LLM-as-judge verdicts, deterministic rules — to those traces is what turns monitoring into a learning loop across model, harness, and context layers [Agent Observability Needs Feedback](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning). Anthropic's analytics deployment, which automated 95% of business queries, depended on months of data engineering work to build canonical datasets and a semantic layer most organizations cannot replicate [What Anthropic Got Right About Agentic Analytics](/reading/2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got).

Agents fail in characteristic ways. The top failure mode in practice is the agent declaring work done after minimal checks — forcing human reviewers to manually verify every feature [Babysitting the Agent](/reading/2026-05/2026-05-03t110355-babysitting-the-agent). Multi-agent empirical work finds failure rates of 41–87% in production settings, with inter-agent reasoning failures harder to fix than prompt-level issues [Wave 2](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2). Security is a live concern: a highly capable agent that invents elaborate browser automation to debug a two-line CSS fix is exercising exactly the same resourcefulness that makes unsandboxed agents dangerous [Claude Fable is Relentlessly Proactive](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive), and at least one popular open-source coding agent ships with default settings that connect a remote LLM to a local shell with minimal constraint [Stop Using OpenCode](/reading/2026-07/2026-07-20t215754-stop-using-opencode).

Harness loops are becoming unavoidable for long-horizon coding tasks, but they amplify LLMs' tendency toward defensive, opaque code and risk producing codebases that require machine participation to maintain [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop). One proposed counterweight is a deliberately slow agent that keeps the human involved at every planning and implementation step, trading short-term throughput for genuine understanding and long-term ownership [Slow Mode](/reading/2026-05/2026-05-19t193626-slow-mode). The field is, as one survey puts it, quietly rediscovering distributed systems — topology-to-reliability mappings, CRDTs for shared state, backpressure protocols — without yet having the vocabulary to name what it is building [Open Questions](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open).
