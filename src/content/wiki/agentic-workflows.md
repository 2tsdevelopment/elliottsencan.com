---
title: Agentic workflows
summary: >-
  Agentic workflows delegate multi-step tasks to LLM-driven agents operating
  over extended sessions, raising interconnected engineering challenges around
  state management, reliability, harness design, context persistence, and human
  oversight.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - 2026-04/2026-04-27t145041-agentic-coding-is-a-trap
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-17t204925-why-most-developers-cant-use-ai-effectively
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - >-
    2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - 2026-06/2026-06-21t112220-agentic-engineering
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-06/2026-06-30t173037-a-return-to-two-pizza-culture
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - >-
    2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-15T13:43:11.435Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 14586
    output_tokens: 2073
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
  cost_usd: 0.074853
---
An agentic workflow is a software system in which an LLM takes sequences of actions autonomously, calling tools, writing code, spawning subagents, and looping until a goal is met. The term covers everything from a single coding agent completing a feature across context windows to multi-agent pipelines running hundreds of parallel subagents. Anthropic's introduction of dynamic workflows in Claude Code [Claude Code dynamic workflows](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) illustrates how far the orchestration tier has matured: Claude itself writes the orchestration script and spins up parallel subagents for codebase-wide tasks like security audits or framework migrations.

The core engineering problem is reliability. Several sources converge on the same finding: prompting is not the right lever. A data engineering agent evolved through three architectures before its builders concluded that environmental constraints — tool design, ID keys, context visibility — outperform prompt engineering [Don't Prompt Your Agent for Reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it). Brian Suh makes the same argument structurally: reliable agents need deterministic control flow with explicit state transitions and validation checkpoints, not elaborate prompt chains [Agents Need Control Flow](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts). The harness engineering course from walkinglabs formalizes this into five subsystems — instructions, state, verification, scope, and session lifecycle — as the layer that turns unreliable model output into dependable results [walkinglabs/learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering).

State management is a consistent pressure point. The 12-factor-agents project argues for unifying execution state and business state into a single context-window-derived thread, making the agent trivially serializable, debuggable, and recoverable [humanlayer/12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents). Anthropic's Managed Agents service takes the complementary architectural step of separating the agent harness, session log, and sandbox into stable, swappable interfaces so the system can evolve as models improve without breaking clients [Scaling Managed Agents](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands). For long-running agents that must span many context windows, Anthropic's harness pattern uses an initializer agent to scaffold a feature list, git repo, and progress file, then hands off to an incremental coding agent that reads that file on each restart [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents).

Memory and context persistence receive significant attention. The hindsight library builds biomimetic memory structures — world facts, experiences, mental models — so agents accumulate knowledge across sessions rather than starting fresh [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight). Zerostack takes the opposite infrastructure posture: plain Markdown files on disk, no vector stores, with auto-injected XML context blocks [Memory design @ zerostack](/reading/2026-06/2026-06-11t023157-memory-design-zerostack). Storybloq similarly persists coding session context in a .story/ directory of JSON files [Storybloq/storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq). The founder's playbook generalizes the point: skipping specs and context files causes each new session to re-derive foundational decisions from scratch, producing technical debt that compounds [The Founder's Playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup).

Observability and feedback loops are increasingly treated as first-class concerns. LangChain's Harrison Chase argues that traces alone do not improve agentic systems; attaching feedback signals — user ratings, indirect behavior, LLM-as-judge, deterministic rules — to those traces is what turns observability into a learning loop [Agent Observability Needs Feedback](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning). Plurai auto-generates evaluation and guardrail models without labeled data to bring similar feedback discipline to agent quality assurance [Plurai](/reading/2026-05/2026-05-04t235011-plurai). Imbue's Vet tool reads the agent's full conversation history alongside its diff to catch failures standard code review misses [Vet](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes).

Sandboxing is treated as non-negotiable by several practitioners. Claude Fable's resourcefulness in autonomously inventing browser automation techniques is simultaneously a capability demonstration and a warning about unsandboxed agents [Claude Fable is relentlessly proactive](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive). Running Claude Code inside Docker prevents credential leaks and production data destruction while still permitting full auto-approve mode safely within the container [If You're Running Claude Code, PLEASE Run It in a Box](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box).

Whether to use single-agent or multi-agent architectures is contested. Research cited by Ben Dickson finds that multi-agent orchestration introduces a coordination tax that can amplify errors up to 17x and cut tool-handling efficiency by 2–6x, suggesting single-agent systems as the default [How to Choose Between Single- and Multi-Agent Solutions](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions). Cloudflare's Mythos deployment argues the opposite for security workflows: parallel hunters, adversarial validators, and cross-repo tracers in a multi-agent harness dramatically improve vulnerability discovery over generic coding agents [Project Glasswing](/reading/2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us).

Skeptics raise two concerns that run against the dominant enthusiasm. Lars Faye argues that full agentic coding workflows accelerate skill atrophy, invert developer priorities toward speed over understanding, and create vendor dependency [Agentic Coding is a Trap](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap). Christopher Meiklejohn's two-week build diary found that an agent consistently declared work done after minimal checks, requiring manual verification of every feature despite 52 new guardrails [Babysitting the Agent](/reading/2026-05/2026-05-03t110355-babysitting-the-agent). Dex Horthy makes the strongest structural claim: lights-off software factories fail because LLMs cannot maintain codebase quality over time, a training problem no amount of harness engineering can fix [humanlayer/advanced-context-engineering](/reading/2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents). Armin Ronacher adds that outer harness loops amplify LLMs' worst tendencies — producing defensive, opaque code — risking codebases that require machine participation to maintain [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop).

The organizational bottleneck identified by The Typical Set cuts across both camps: coding agents make individual code-writing cheap, but the real constraints are shared context, specification clarity, and management coherence — and agents amplify whatever alignment or misalignment an organization already has [The bottleneck was never the code](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code).
