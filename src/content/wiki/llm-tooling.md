---
title: LLM tooling
summary: >-
  The practical layer of software that lets developers run, integrate, and serve
  large language models: local runtimes, context management utilities, MCP
  servers, documentation platforms, and cost-aware infrastructure choices.
sources:
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - 2026-04/2026-04-30t231435-mintlify
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t071908-oobaboogatextgen
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
compiled_at: '2026-12-15T13:54:36.793Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4372
    output_tokens: 970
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
  cost_usd: 0.027666
---
LLM tooling covers the software and conventions that sit between a raw model and a working product. The sources here cluster around four concerns: how to run models locally, how to give models well-shaped context, how to expose model capabilities through standard protocols, and how to manage cost and security at the infrastructure level.

On the local-runtime side, [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) offers a fully offline web UI with OpenAI-compatible API endpoints, GGUF/llama.cpp backend support, tool-calling, and LoRA fine-tuning. [PIYUSH-MISHRA-00/Helply](/reading/2026-05/2026-05-14t222554-piyush-mishra-00helply) illustrates how tools can abstract over both cloud and local backends. The choice of local runtime matters: [a critical history of Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues that Ollama ships inferior inference performance and obscures its llama.cpp dependency, suggesting developers should evaluate backends on their actual inference characteristics rather than convenience.

Context engineering is a recurring theme. [LostWarrior/knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) provides a zero-dependency bash CLI that organizes project context as tiered markdown files with a machine-readable manifest, letting agents navigate without burning excess tokens. [chopratejas/headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs, logs, and RAG chunks before they reach the model, cutting token usage 60-95%. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) takes a different approach, applying wavelet transforms to source code to produce multi-resolution structural views that give LLMs precise, token-efficient context without language-specific parsers. The Reddit guide on [Karpathy's LLM wiki pattern](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) describes having the model itself compile and maintain structured Markdown knowledge bases, querying at scale without RAG.

MCP has emerged as the standard protocol layer. [Databricks AI Dev Kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) packages platform expertise as an MCP server consumable by Claude Code, Cursor, and Gemini CLI. [Anthropic's MCPB guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) describes packaging local MCP servers as single-click bundles for Claude Desktop. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) surfaces documentation through MCP and llms.txt so agents can query it directly.

Security and economics round out the picture. [Running Claude Code inside Docker](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) is recommended to contain credential leaks and accidental production writes while still allowing full auto-approve mode. On cost, [a 75x pricing gap](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) between cheap and premium frontier models makes provider-agnostic architecture essential from day one.
