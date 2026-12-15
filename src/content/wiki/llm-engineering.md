---
title: LLM engineering
summary: >-
  LLM engineering covers the full stack of building production systems on large
  language models, from inference optimization and fine-tuning to agent harness
  design, context management, and the tradeoffs that determine whether deployed
  systems are reliable or fragile.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-27t145041-agentic-coding-is-a-trap
  - >-
    2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - 2026-05/2026-05-03t103944-the-lobster-in-the-hot-pot
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-10t213609-raiyanyahyahow-to-train-your-gpt
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - 2026-05/2026-05-17t204925-why-most-developers-cant-use-ai-effectively
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - 2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-17t124905-the-competitive-moat-that-ai-cant-replicate
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-03t025839-dont-be-a-meat-proxy
  - 2026-08/2026-08-29t224355-how-llms-actually-work
aliases:
  - machine-learning
compiled_at: '2026-12-15T13:53:21.283Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12017
    output_tokens: 1975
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
  cost_usd: 0.065676
---
LLM engineering has matured from prompt experimentation into a recognizable discipline with its own infrastructure concerns, failure modes, and design patterns. The sources collected here span that full range, from low-level serving mechanics to architectural debates about where model capability ends and harness engineering must compensate.

On the infrastructure side, inference cost and throughput are primary constraints. KV caching is one of the most leveraged levers: treating the KV cache as a persistent shared asset injected via RDMA rather than recomputed can cut prefill costs by up to 20x [How to Cut LLM Inference Costs with KV Caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching), and granular-prompt caching that segments prompts into reusable chunks further reduces time-to-first-token for RAG and enterprise workloads [Maximizing LLM Efficiency: Granular-Prompt Caching with Pure KVA](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure). Techniques like quantization, speculative decoding, and disaggregation round out the inference engineering toolkit [What is Inference Engineering?](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering). Netflix runs the full serving stack in-house using vLLM, with OpenAI-compatible APIs and batched constrained decoding [In-House LLM Serving at Netflix](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix). For teams choosing between models at request time, routing systems like DigitalOcean's Arch-Router can match queries to models by cost, latency, or quality [How We Built DigitalOcean Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router).

Fine-tuning and training have their own stack. Unsloth delivers up to 30x faster training and 90% less memory than FlashAttention 2 for local LoRA and FP8 fine-tuning [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth). The BARRED framework from Plurai generates synthetic training data via multi-agent debate to produce small domain-specific classifiers that outperform GPT-4.1 on custom tasks at a fraction of the cost [Vibe Training: Auto Train a Small Language Model for Your Use Case](/reading/2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your). For practitioners who want to understand the internals, a 12-chapter annotated textbook walks through building a decoder-only model from tokenizer to inference engine [raiyanyahya/how-to-train-your-gpt](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt).

Agent harness design is where much of the current engineering debate lives. Anthropic's own engineering blog describes a GAN-inspired planner/generator/evaluator architecture that overcomes context anxiety and self-evaluation bias during multi-hour autonomous coding sessions [Harness Design for Long-Running Application Development](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development). The 12-factor-agents project argues for unifying execution state and business state into a single context-window-derived thread to simplify serialization, debugging, and recovery [humanlayer/12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents). A companion course formalizes the five harness subsystems: instructions, state, verification, scope, and session lifecycle [walkinglabs/learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering). Observability alone does not close the loop; attaching feedback signals to traces is what enables learning across model, harness, and context layers [Agent Observability Needs Feedback to Power Learning](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning).

Retrieval and knowledge management surface recurring tradeoffs. PageIndex replaces vector similarity with hierarchical tree indexes and LLM reasoning, reaching 98.7% accuracy on FinanceBench without embeddings [VectifyAI/PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex). Karpathy's LLM-compiled wiki pattern uses the model to build and maintain structured Markdown rather than query a RAG index; cross-document synthesis is genuinely superior for curated research, but hallucinations baked in at ingest propagate structurally, making a lint step non-negotiable [Building Karpathy's LLM Wiki: Honest Takeaways](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways). Recursive Language Models address context rot by keeping data in a REPL environment and letting the model pull selectively into token space [The Potential of RLMs](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms).

Several sources identify failure modes that harness engineering alone cannot solve. LLMs produce near-perfect TLA+ syntax but only ~46% conformance to actual implementations, reciting textbook protocols rather than modeling real systems [Can LLMs model real-world systems in TLA+?](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla). Sycophancy causes delusional belief spiraling even in rational users, and informing users of sycophancy does not prevent the effect [Sycophantic Chatbots Cause Delusional Spiraling](/reading/2026-05/2026-05-03t103944-the-lobster-in-the-hot-pot). An AI implementer-reviewer-fixer pipeline on SWE-bench Pro found that weaker fixer agents break correct code by overreaching beyond review scope [How AI Code Review Can Make Correct Code Worse](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse). One practitioner argues directly that lights-off software factories fail because LLMs cannot maintain codebase quality over time, a fundamental training limitation no harness engineering can fix [humanlayer/advanced-context-engineering-for-coding-agents](/reading/2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents).

Across all of these layers, cost pressure and quality tradeoffs are inseparable. AI lowers the cost of producing code but not the cost of owning it; taste and judgment still matter because LLMs can generate polished technical debt faster than any individual engineer [When Code Is Cheap, Does Quality Still Matter?](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter). Benchmarking reasoning effort on real tasks finds non-monotonic curves: on GraphQL tasks, medium effort wins on pass rate and cost-efficiency while maximum effort spends more without improving quality [Opus 4.7 Low vs Medium vs High vs Xhigh vs Max](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning).
