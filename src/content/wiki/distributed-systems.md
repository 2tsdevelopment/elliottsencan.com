---
title: Distributed systems
summary: >-
  Distributed systems thinking spans coordination protocols, durable execution,
  observability, and network behavior — a set of concerns that keep resurfacing
  across cloud infrastructure, multi-agent AI, and CI pipeline design.
sources:
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-05t135637-reddit-rdevops
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-31t164554-jj-vcsjj
  - >-
    2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - 2026-07/2026-07-05t170602-building-a-cloud
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-15T13:50:07.686Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4561
    output_tokens: 971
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
  cost_usd: 0.028248
---
The core problems of distributed systems — consensus, state management, failure recovery, and coordination — appear in almost every layer of modern software. Sources here span Kubernetes operations, durable execution engines, TLA+ verification, latency tuning, and multi-agent AI, and each touches the same underlying tensions.

Durable execution is one concrete expression of these tensions. [Vanlightly's taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps execution frameworks like Temporal and DBOS onto a behavior-state continuum: stateless functions, sessions, and actors. Each form trades off coordination overhead against statefulness. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) makes this practical, using AWS Lambda durable functions to run a checkpointed CI scheduler as a two-layer Lambda hierarchy rather than a long-lived process.

Observability in distributed systems requires its own literacy. [SigNoz's tracing guide](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) explains span anatomy, critical-path analysis, and common trace patterns like N+1 staircases — the tools that make a system's actual execution visible when no single node holds the full picture.

Network behavior sits beneath all of this. [Brooker's post on TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) argues that Nagle's algorithm interacts with delayed ACKs to silently kill latency in datacenter environments, and that application-layer protocols have already solved the problem Nagle was designed for. [Crawshaw's cloud critique](/reading/2026-07/2026-07-05t170602-building-a-cloud) extends this skepticism upward: today's cloud abstractions — VMs tied to fixed resources, slow remote block storage, expensive networking — are structurally wrong for the workloads they serve.

Formal verification offers a check on design correctness before failure. [SysMoBench](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) benchmarks LLMs on generating TLA+ specs from real system code and finds that while syntax scores approach perfection, conformance and invariant scores sit around 46% and 41% respectively — LLMs recite textbook protocols rather than faithfully modeling actual implementations.

The multi-agent AI field is quietly rediscovering distributed systems. [Meiklejohn's series](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate) applies the CALM theorem and coordination theory to multi-agent debate and shared-notebook state, arguing that coordination structure must match task structure. The [concluding post](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) names the open problems directly: topology-to-reliability mappings, CRDTs for shared state, failure recovery, and backpressure protocols — all canonical distributed systems concerns being reinvented without the vocabulary to name them.

[Colin Breck's piece on performance](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) adds a systems-level caution: pipeline backpressure and discrete capacity increments mean that even order-of-magnitude gains in one component often do not change end-to-end outcomes, a point that applies as much to distributed pipelines as to single-node optimizations.
