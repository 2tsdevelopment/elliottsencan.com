---
title: AI infrastructure
summary: >-
  The hardware, serving systems, caching layers, routing logic, control planes,
  and storage abstractions that make running AI models in production tractable
  at scale.
sources:
  - 2026-04/2026-04-24t162154-he-came-he-saw-he-cooked
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-21t231454-spacex-and-the-sentient-sun
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-07/2026-07-05t170602-building-a-cloud
  - 2026-07/2026-07-09t161342-ai-2040-plan-a
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-15T13:45:16.643Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 7001
    output_tokens: 1233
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
  cost_usd: 0.039498
---
AI infrastructure spans everything below the model weights: the compute, networking, storage, serving engines, routing layers, and governance planes that determine whether an AI system is fast, cheap, and reliable enough to run in production. The sources here cover that stack from silicon-adjacent concerns up through enterprise policy enforcement.

At the hardware and storage layer, the central bottleneck is the KV cache. Recomputing attention states for every request wastes GPU cycles on tokens that haven't changed. [Everpure's KV caching primer](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) argues that treating the KV cache as a persistent shared asset, injected via RDMA from fast storage, can cut prefill costs by up to 20x. Their Pure KVA product extends this further with granular-prompt caching, [segmenting prompts into reusable chunks via metadata pointers](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) so only changed tokens are processed, and [persisting attention states to NFS and S3](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs) without altering the model or deployment stack.

The serving layer has matured into a recognized engineering discipline. [The Pragmatic Engineer's inference engineering overview](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) catalogs the core techniques: quantization, speculative decoding, caching, parallelism, and prefill/decode disaggregation. Netflix operationalizes this in-house, [choosing vLLM over TensorRT-LLM](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) for its OpenAI-compatible API surface, model packaging ergonomics, and batched constrained decoding at scale.

Above the serving engine sits routing. [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match requests to the best-fit provider for cost, latency, or quality. The [Arch-Router paper](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a 1.5B preference-aligned routing model that maps queries to user-defined domains without retraining when new models are added. With a 75x pricing gap across frontier providers, [picking the right model per request is now a margin decision](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on), not just a quality one.

For agent systems, infrastructure concerns multiply. Anthropic's Managed Agents [decouple the agent harness, session log, and sandbox](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) into stable swappable interfaces so the system can evolve without breaking clients. The [AI control plane concept](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) adds a governance layer that unifies identity, policy enforcement, tool routing, and observability across all agents. [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents) addresses the credential injection problem for local agents, keeping tokens encrypted on-device. At the other extreme, [zerostack's file-based memory design](/reading/2026-06/2026-06-11t023157-memory-design-zerostack) deliberately avoids vector stores and daemons, using plain Markdown and regex retrieval for minimal-RAM environments.

Cloud abstractions themselves are under pressure. [David Crawshaw argues](/reading/2026-07/2026-07-05t170602-building-a-cloud) that VMs tied to fixed resources, slow remote block storage, and expensive networking are the wrong foundation for AI workloads, and is building a new cloud from different primitives. At the geopolitical scale, [a16z frames orbital AI data centers](/reading/2026-06/2026-06-21t231454-spacex-and-the-sentient-sun) as a natural extension of SpaceX's cost reductions, while [AI 2040](/reading/2026-07/2026-07-09t161342-ai-2040-plan-a) treats compute infrastructure as a lever for international AI governance, proposing mutually assured compute destruction as a coordination mechanism.
