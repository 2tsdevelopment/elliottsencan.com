---
title: API design
summary: >-
  Principles for designing interfaces — between services, components, or
  libraries — that keep surface area small, enforce type safety at boundaries,
  and hide complexity behind clean, predictable contracts.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231709-conductor
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - >-
    2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-17t075738-gunnargray-devunicode-animations
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
compiled_at: '2026-12-15T13:46:02.300Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8208
    output_tokens: 812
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
  cost_usd: 0.036804
---
Good API design consistently centers on one tension: how much do you expose, and how much do you hide. [Go Monk's piece on deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) makes this explicit, arguing that a small interface over a large implementation reduces cognitive load for both human developers and LLMs working with the codebase. Shallow interfaces that expose internals compound complexity; deep interfaces absorb it.

That principle shows up concretely in component design. [Kobi Hari's argument against bloated Angular components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) is essentially a call for deep modules at the UI layer: a component with dozens of inputs has leaked its implementation into its contract. Refactoring toward the Composite Components pattern keeps each sub-concern encapsulated and the public API narrow.

At service boundaries, type safety becomes the primary tool for enforcing contracts. [Daniel Sogl's approach with Zod in Angular](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) uses runtime schema validation to catch backend responses that deviate from the expected shape before they propagate as silent runtime failures. Zod appears again in [Neciu Dan's library tour](/reading/2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about) as a standard tool for this boundary enforcement. The underlying memory cost of that validation has been addressed in Zod 4.5, where [Colin McDonnell's memoizing prototype approach](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude) cuts per-schema heap usage up to 10x.

Data format choices can silently break contracts. The [YAML Norway problem](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem) illustrates how a configuration format's implicit type coercions can corrupt values at parse time, years after the spec was corrected, because library authors lag behind. Explicit, strongly typed schemas avoid this class of failure entirely.

[Conductor's fully-typed API layer over QuickBooks Desktop](/reading/2026-04/2026-04-30t231709-conductor) demonstrates the value of abstracting a hostile legacy protocol behind a clean interface: qbXML and SOAP disappear behind typed Python and Node.js calls, giving developers a surface they can reason about without touching the underlying wire format.

Finally, [Ajeesh Mohan's critique of MCP as a GUI for agents](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) reframes API design as an audience question. MCP's abstraction layer suits human-adjacent tooling but adds token overhead and composability friction when the consumer is an agent that can call raw APIs directly. Interface design choices carry different costs depending on who is on the other side of the contract.
