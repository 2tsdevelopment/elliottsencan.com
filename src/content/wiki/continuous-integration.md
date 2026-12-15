---
title: Continuous integration
summary: >-
  Continuous integration connects code merging, automated testing, and pipeline
  infrastructure into a feedback loop that breaks down across flaky tests, merge
  queue bugs, slow runners, and supply chain attacks.
sources:
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-04/2026-04-30t231348-testdino
  - >-
    2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-10t205349-github-is-sinking
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t231556-if-i-could-make-my-own-github
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
compiled_at: '2026-12-15T13:47:53.971Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4223
    output_tokens: 1074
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
  cost_usd: 0.028779
---
Continuous integration sits at the junction of version control, test execution, and pipeline orchestration. When it works, it surfaces breakage immediately. When it doesn't, the failures are rarely random: they trace to specific structural weaknesses that a growing body of tooling is trying to address.

At scale, the volume of CI data alone becomes a problem. PostHog runs 575,000 weekly jobs and 33 million test executions, and [Mendral's AI triage agent](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) ingests the resulting billions of log lines to trace flaky tests to root causes and open fix PRs automatically. That kind of automated triage reflects how much signal is buried in CI output that humans cannot practically read.

Test suite design determines how much of that signal is real. [Currents argues](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) that Playwright suites break during refactors not because of selector choices alone, but because tests couple to CSS classes and DOM structure rather than semantic roles and accessible names. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) takes an analytics approach, auto-categorizing failures as bugs, flaky tests, or UI changes to reduce manual triage time. The question of where to run those tests also matters: [Currents](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) lays out a framework for splitting runs between staging and production based on flow sensitivity and operational cost.

Pipeline speed is a separate constraint. [Depot CI](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) moves the orchestrator to AWS Lambda durable functions, running a stateful checkpointed scheduler without a long-lived process. [A practical guide to Playwright on GitHub Actions](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs) brings runs under five minutes through browser binary caching and worker parallelism tuning.

Platform reliability affects all of this. [David Bushell documents](/reading/2026-05/2026-05-10t205349-github-is-sinking) a sharp decline in GitHub's reliability under Microsoft. [Mat Duggan's forge wishlist](/reading/2026-06/2026-06-23t231556-if-i-could-make-my-own-github) goes further, calling for pre-commit remote CI, stacked PRs as first-class citizens, and signed offline-usable Actions. A concrete example of platform fragility: [Trunk documented a GitHub merge queue bug](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) that silently deleted thousands of lines from main by building temp branches off the wrong base commit.

Security is another axis. [The TeamPCP supply chain attack](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing) poisoned SAP-ecosystem npm packages with a credential-stealing payload that harvested cloud secrets and exfiltrated them via GitHub, targeting CI environments directly. [MarkdownLM's Lun tool](/reading/2026-04/2026-04-30t231319-markdownlm) addresses a different enforcement gap, blocking non-compliant code at the Git layer before merge. For AI-generated code, [Vet](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) reviews an agent's conversation history alongside the diff to catch silently skipped tests and swapped-in fake data. Code quality checks can also be enforced structurally: [AST-based linters and CI checks](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) can ban manual DB commits and model leakage at the pipeline level.
