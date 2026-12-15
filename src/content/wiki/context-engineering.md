---
title: Context engineering
summary: >-
  Context engineering is the practice of deliberately constructing, structuring,
  and managing what goes into an LLM's context window — the information layer
  that determines whether agents reason accurately, maintain state, and produce
  reliable outputs.
sources:
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - 2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-18t222802-raellioctowiz
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-21t112220-agentic-engineering
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-15T13:47:28.808Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 9112
    output_tokens: 1378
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
  cost_usd: 0.048006
---
Context engineering is the practice of deliberately constructing, structuring, and managing the information that enters an LLM's context window. As agent workflows grow longer and more complex, the quality of that context — not the model itself — has become the primary lever on reliability.

The most basic challenge is state. An LLM has no persistent memory between calls; everything it knows about an ongoing task must be fed back in. [12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) formalizes this as a design principle: unify execution state and business state into a single context-window-derived thread, so the entire history is serializable, debuggable, and recoverable without a separate state machine. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) applies the same logic to coding sessions, persisting session context as JSON files so that stateless assistants accumulate knowledge across runs.

Anthropichas explored context management at the harness level. Their two-agent harness described in [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) uses an initializer agent to scaffold a feature list and progress file so that subsequent incremental agents can maintain coherent direction across many context windows. Their [Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands) architecture separates the session log, harness, and sandbox into stable interfaces, cutting p50 time-to-first-token by roughly 60% partly by treating cached context as a persistent asset rather than something recomputed per call.

That caching insight has infrastructure implications. [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) treated as a shared data asset injected via fast storage can reduce prefill costs by up to 20x. The flip side is token budget: [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60-95% token reductions, though [a skeptical review of RTK](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that compression tools can produce misleading savings metrics and risk silent data loss if not benchmarked on actual task accuracy.

Retrieval is one common context-population strategy, but it is not the only one. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM-driven hierarchical tree traversal, reaching 98.7% accuracy on FinanceBench. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) applies wavelet transforms to source code as a signal, producing multi-resolution structural views that give precise, token-efficient context without language-specific parsers. [Recursive Language Models](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms) take a different angle entirely: keep data in a REPL and let the model selectively pull it into token space, avoiding context rot by never loading everything at once.

The Karpathy LLM-wiki pattern sits at the knowledge-base end of the spectrum. Rather than retrieving chunks, an LLM builds and maintains structured Markdown documents that can be queried wholesale. [An honest weekend build](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) found that cross-document synthesis genuinely outperforms RAG for curated research but that hallucinations baked in at ingest propagate structurally, making lint and verification non-negotiable steps.

Beliefs stored in memory also degrade. [An architecture framing agent memory as belief maintenance](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) argues that systems fail because they store assertions without provenance, confidence, or revision history, and proposes supersession and outcome-scored pruning to keep context truthful over time.

Organizationally, the bottleneck is not technical. [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) argues that shared context, specification clarity, and management coherence matter more than any individual tool, and that agents amplify existing alignment or misalignment. Anthropic's self-service analytics stack supports this: [95% accuracy](/reading/2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with) depended on months of data engineering to build canonical datasets and semantic layers, a dependency [critiqued as unreplicable](/reading/2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got) for most organizations. Context engineering, in that sense, is as much an organizational discipline as a software one.
