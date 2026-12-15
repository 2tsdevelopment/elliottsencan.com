---
title: Production systems
summary: >-
  The engineering concerns that surface when software runs at scale in real
  environments: failure recovery, observability, performance constraints,
  testing strategy, and the operational discipline required to keep systems
  reliable.
sources:
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - 2026-04/2026-04-30t231206-poolday
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t135637-reddit-rdevops
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - >-
    2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code
  - 2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
compiled_at: '2026-12-15T13:56:25.903Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6701
    output_tokens: 1220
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
  cost_usd: 0.038403
---
Production systems expose a category of problems that staging environments and benchmarks rarely surface. The gap between code that works and code that holds up under real load, partial failures, and operational pressure is where most of the hard engineering lives.

Failure recovery is a foundational concern. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications can recover automatically without manual reconciliation. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) takes a similar approach using AWS Lambda durable functions arranged in a two-layer hierarchy, avoiding the need for a long-lived process to manage stateful CI workflows. Jack Vanlightly's taxonomy of durable execution [maps three forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) across a behavior-state continuum and shows how platforms like Temporal, Restate, and DBOS each implement them differently.

Observability is what makes failures legible. Reading distributed traces in unfamiliar codebases requires understanding span anatomy, critical-path analysis, and patterns like N+1 staircases [before the responsible code becomes findable](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code). For agentic systems, traces alone are insufficient; [LangChain's Harrison Chase argues](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) that attaching feedback signals to traces is what turns observability into an actual learning loop.

Performance optimization in production is bounded by constraints that benchmarks obscure. Colin Breck identifies [three structural limits](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter): attention thresholds, discrete capacity increments, and pipeline backpressure, any of which can render an order-of-magnitude speedup irrelevant in practice. At the infrastructure level, Marc Brooker's [case for TCP_NODELAY as default](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) is a concrete example of how legacy defaults silently kill latency in datacenter environments. LLM serving surfaces its own version of this: Everpure's work on [KV cache persistence via RDMA](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) and [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) shows that recomputing attention states on every request is a production anti-pattern at scale. Netflix's decision to [run vLLM over TensorRT-LLM](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) reflects the same operational calculus applied to engine selection.

Testing strategy in production is distinct from pre-deploy testing. The Playwright decision framework [distinguishes which flows belong in staging versus production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) and accounts for the operational costs each environment imposes. Emphere's approach to testing a container security tool [uses red runs that prove loud failure](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) when the system overclaims certainty, treating the test suite itself as a production safety net. The GitHub merge queue incident [documented by Trunk](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) shows the blast radius when deployment infrastructure builds on the wrong base commit and silently deletes code from main.

Operational discipline is the layer underneath all of this. The rule to roll back before debugging, to treat every external dependency as a future outage, and to triage rather than enumerate findings all appear in [Anton Zaides's distillation of production incident lessons](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering). Database layer discipline gets a similar treatment in the [argument for AST-enforced commit ownership](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters), which keeps DB model concerns from leaking across service boundaries and causing subtle production failures.
