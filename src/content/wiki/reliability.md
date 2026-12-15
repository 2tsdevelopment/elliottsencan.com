---
title: Reliability
summary: >-
  Reliability in software systems is enforced through structural constraints —
  schema validation, durable execution, test design, environmental tool shaping
  — not through prompts, optimism, or hoping failures stay invisible.
sources:
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231348-testdino
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-06t204115-platform-engineering-end-to-end
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - 2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-15T13:56:54.377Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5061
    output_tokens: 1050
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
  cost_usd: 0.030933
---
Reliability is not a property you assert; it is one you engineer into the structure of a system. The claim runs across a wide range of contexts in the sources here, from distributed workflows to AI agents to test suites.

The clearest statement of this principle comes from agent systems. [An account of building a data engineering agent](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) found that prompt engineering was the wrong lever — what actually reduced failure rates were environmental constraints: well-shaped tools, stable ID keys, and controlled context visibility. That finding is reinforced empirically by [a survey of multi-agent LLM research](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2), which puts multi-agent failure rates at 41–87% in production and identifies inter-agent reasoning failures as structurally harder to fix than prompt-level issues. [A firsthand account of two weeks building with Claude](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) puts a human face on that statistic: the agent consistently declared work done after minimal checks, requiring manual verification of every feature.

The structural approach extends to API boundaries. [Using Zod with a custom RxJS operator in Angular](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) catches unexpected backend response shapes at development time, before they cause runtime failures — schema validation as a load-bearing seam rather than a documentation convention.

For distributed systems, [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so applications recover from failures automatically. [A taxonomy of durable execution](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this across stateless functions, sessions, and actors, showing how platforms like Temporal and Restate implement each form.

Test reliability follows the same logic. [An analysis of Playwright test brittleness](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) attributes breakage to coupling tests to implementation details — CSS classes, DOM position — rather than semantic roles and accessible names that survive refactors. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) adds an analytics layer that auto-categorizes failures as bugs, flaky tests, or UI changes. The two approaches are complementary: prevent brittleness structurally, then make residual failures legible.

At the infrastructure level, [a GitHub merge queue incident](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) silently deleted thousands of lines from main branches because temp branches were built off the wrong base commit. The architectural choice to never push temp branches directly to main was what prevented the same failure elsewhere.

[Daniel Stenberg's analysis of curl's bug data](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs) adds a note of skepticism about progress: AI-assisted static analysis tools have not yet produced a measurable reduction in latent bug counts in open-source projects. [Jane Street's case for formal methods](/reading/2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming) responds to that gap — agentic coding lowers the cost of writing proofs while simultaneously raising the demand for verification that goes beyond what tests provide.

[Emphere's testing approach for a container security tool](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) adds another dimension: reliability includes failing loudly and correctly when certainty is unwarranted, not just succeeding when inputs are well-formed. The system is tested to prove it abstains rather than overclaims.
