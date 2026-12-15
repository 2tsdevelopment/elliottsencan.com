---
title: LLM inference
summary: >-
  LLM inference covers the full stack of serving a trained language model:
  memory management, quantization, caching, batching, and routing decisions that
  determine speed, cost, and quality at generation time.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - >-
    2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t071908-oobaboogatextgen
  - 2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt
  - 2026-05/2026-05-10t213609-raiyanyahyahow-to-train-your-gpt
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-15T13:53:49.120Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5814
    output_tokens: 1167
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
  cost_usd: 0.034947
---
Inference is the phase where a trained model actually generates tokens, and the engineering choices made here determine almost everything users experience: latency, throughput, and the per-token cost that shapes business viability. [How LLMs Actually Work](https://www.0xkato.xyz/how-llms-actually-work/) provides a foundation by walking through tokenization, attention, and the KV cache as the core data structure inference revolves around. The KV cache stores computed attention states so the model avoids reprocessing the same context on every forward pass.

The most direct lever on inference cost is what you do with that cache. [How to Cut LLM Inference Costs with KV Caching](https://blog.everpuredata.com/purely-technical/cut-llm-inference-costs-with-kv-caching/) argues for treating the KV cache as a persistent shared asset loaded via RDMA, cutting prefill costs up to 20x. [Maximizing LLM Efficiency: Granular-Prompt Caching with Pure KVA](https://blog.everpuredata.com/purely-technical/llm-efficiency-granular-prompt-caching-pure-kva/) extends this by segmenting prompts into reusable chunks so only changed tokens get processed, reducing time-to-first-token in RAG workloads. [20x Faster Inference with the First KV Cache for S3 and NFS](https://blog.everpuredata.com/purely-technical/20x-faster-inference-first-kv-cache-for-s3-and-nfs/) describes persisting those attention states across sessions on commodity NFS and S3 storage without changing model architecture.

Beyond caching, inference engineering encompasses quantization, speculative decoding, parallelism strategies, and prefill/decode disaggregation. [What is Inference Engineering?](https://newsletter.pragmaticengineer.com/p/what-is-inference-engineering) surveys these techniques and frames inference as a distinct engineering discipline, not just a deployment detail. [Unsloth](https://unsloth.ai/) targets the local end of this spectrum with custom kernels that cut memory 90% versus FlashAttention 2. [CanItRun](https://canitrun.dev/) makes the memory math accessible by calculating whether a given GPU's VRAM can fit a model at various quantization levels, estimating tokens per second from weights, KV cache, and activation overhead.

At scale, Netflix chose vLLM over TensorRT-LLM for its in-house serving stack, citing deployment flexibility, and built OpenAI-compatible APIs with batched constrained decoding on top [In-House LLM Serving at Netflix](https://netflixtechblog.com/in-house-llm-serving-at-netflix-a5a8e799ea2c). The choice of inference backend matters: [Friends Don't Let Friends Use Ollama](https://sleepingrobots.com/dreams/stop-using-ollama/) argues that Ollama ships inferior performance versus llama.cpp directly. [oobabooga/textgen](https://github.com/oobabooga/textgen) offers a local alternative with pluggable backends, OpenAI-compatible API, and LoRA support.

Routing is increasingly part of the inference stack. DigitalOcean's Inference Router uses a 30B MoE model to match requests to the best available model for cost, latency, or quality [How We Built DigitalOcean Inference Router](https://www.digitalocean.com/blog/inference-router-architecture). [Arch-Router](https://arxiv.org/abs/2506.16655) takes a lighter approach, using a 1.5B model to map queries to user-defined domains without retraining when new models are added.

Token count directly controls inference cost, which makes compression a live optimization target. [headroom](https://github.com/chopratejas/headroom) claims 60-95% reductions by compressing tool outputs before they reach the model, though [The Token Compression Illusion](https://mroczek.dev/articles/the-token-compression-illusion-why-im-skeptical-of-rtk/) pushes back on similar claims, noting that stripping output without task-accuracy benchmarks risks silent data loss in agent pipelines. The pricing environment surrounding these decisions has shifted sharply: a 75x spread between the cheapest and most expensive frontier models now exists [The AI Model Pricing War Is Here](https://superframeworks.com/articles/ai-model-pricing-war-indie-hackers), making provider-agnostic design and inference-aware cost modeling baseline engineering hygiene.
