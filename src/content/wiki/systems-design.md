---
title: Systems design
summary: >-
  Systems design spans the tradeoffs and structural decisions that determine how
  software behaves at scale — from protocol defaults and data layout to workflow
  durability, container isolation, and the cognitive clarity of diagrams and
  module boundaries.
sources:
  - >-
    2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work
  - 2026-04/2026-04-30t231027-munificentcraftinginterpreters
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-15T13:59:04.355Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4144
    output_tokens: 880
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
  cost_usd: 0.025632
---
Systems design is less a single discipline than a set of recurring decisions about how components relate, where state lives, how failures propagate, and what guarantees a system can make under load. The sources here illuminate several distinct layers of that problem.

At the network layer, [Marc Brooker's post on TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) shows how a default left over from 1984 — Nagle's algorithm — still silently inflates latency in modern datacenters, because the interaction between Nagle and delayed ACKs creates stalls that application authors rarely diagnose. The design implication is that protocol defaults inherited from earlier hardware assumptions need periodic reexamination.

At the application layer, durability and state management are central concerns. [Temporal's platform](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications recover from failures without manual reconciliation. [Jack Vanlightly's taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space further, identifying three durable execution forms — stateless functions, sessions, and actors — along a behavior-state continuum, and shows how different platforms implement each. The choice between these forms is itself a systems design decision with long-term consequences.

Module boundaries matter as much as runtime boundaries. [Henrique Teixeira's reading of SRP](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) argues that the Single Responsibility Principle is about cohesive grouping under one accountable owner, not about atomizing behavior into tiny classes. Over-granularizing produces the same cognitive friction SRP was meant to eliminate.

Representing systems clearly is its own challenge. [Billy Pilger on architecture diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) catalogs failures — unlabeled nodes, fan traps, overloaded diagrams — that make structure illegible even when the underlying system is well-designed. A diagram that cannot be read is not a design artifact; it is noise.

Performance decisions are structural too. [Linear's architecture](/reading/2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown) demonstrates that perceived speed is an outcome of coordinated choices: local-first IndexedDB sync, optimistic updates, service worker precaching, and aggressive code splitting. No single optimization achieves the result; the system design is the aggregate of those decisions working together. Similarly, [the image-rs blur optimization](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) shows that integer accumulators replacing float arithmetic, and reciprocal multiplication replacing division, yield a 5.9x speedup — gains that come from understanding the execution model of the substrate, not from changing the algorithm's logical structure.

[Fagner Brack's critique of algorithm interviews](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work) puts the broader point plainly: production engineering is about reading tradeoffs and handling unbounded real-world inputs, not solving clean bounded puzzles. That is systems design in practice.
