---
title: Flaky tests
summary: >-
  Flaky tests are test suite failures that reflect environment, timing, or
  coupling issues rather than real regressions; multiple sources treat
  detection, root-cause analysis, and prevention as distinct problems worth
  solving systematically.
sources:
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231348-testdino
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - >-
    2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-15T13:51:09.490Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 3137
    output_tokens: 710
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
  cost_usd: 0.020061
---
A flaky test is one that produces inconsistent results across runs without any change to the code under test. At scale the problem compounds fast: PostHog runs 575K CI jobs and 33M test executions weekly, and [Mendral's AI triage agent](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) exists specifically because human triagers cannot reliably distinguish flakes from real failures across that volume. TestDino approaches the same problem at smaller scale by [auto-categorizing failures](/reading/2026-04/2026-04-30t231348-testdino) into bugs, flaky tests, or UI changes, claiming the classification alone recovers 6-8 engineer hours per week.

One structural cause of flakiness is coupling tests to implementation details. The Currents team argues that tests which target CSS classes, DOM position, or internal component structure [break whenever the UI is refactored](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors), even when user-visible behavior is unchanged. Tests anchored to semantic roles and accessible names survive the same refactors cleanly. AI-generated tests are particularly prone to this: a documented pattern is that tools write assertions [matching a buggy implementation](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests) rather than intended behavior, producing tests that pass on bad code and fail on correct code.

Environment is a separate axis. Staging environments introduce flakiness through data variability and configuration drift; production testing removes those sources but introduces its own risks around live data and third-party services. Splitting test suites by risk profile [reduces flake from environment mismatch](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production). CI configuration also matters: excessive parallelism without proper worker tuning or browser binary caching [inflates run times and surfaces race conditions](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs) that look like flakes but are scheduling artifacts.

Agentic debugging is an emerging response. Fully adaptive AI agents can re-run failing tests in varied contexts and trace failures to root causes [without a human in the loop](/reading/2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test), though the same source notes that bounded autonomy is usually more appropriate for regression workflows where predictability matters more than exploration.
