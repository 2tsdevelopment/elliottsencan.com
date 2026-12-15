---
title: Benchmarks
summary: >-
  Benchmarks measure AI and software system performance, but sources across MAS
  research, LLM evaluation, and optimization work consistently show that
  benchmark numbers mislead when the metric fails to match what production
  systems actually require.
sources:
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - 2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - 2026-05/2026-05-28t074225-welcome-robot-overlords-please-dont-fire-us
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
compiled_at: '2026-12-15T13:46:51.592Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6938
    output_tokens: 1124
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
  cost_usd: 0.037674
---
A benchmark is only as useful as its correspondence to the problem it claims to measure. That gap between claimed measurement and actual relevance runs through nearly every source tagged here.

The clearest case is multi-agent systems. [Meiklejohn's Part 7](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7) argues that HumanEval and SWE-bench were designed for single-agent code completion and cannot measure coordination quality, communication overhead, or failure recovery. Using them to evaluate multi-agent systems produces numbers that look meaningful but reveal nothing about the properties that distinguish MAS from simpler pipelines. This critique is reinforced by [Part 2](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the), which notes that Chen et al.'s challenge-level taxonomy exposes gaps including missing benchmarks as a structural problem in the field, not just an oversight.

SWE-bench appears again in Imbue's code-review experiment. [Zeng and Ally](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) run an implementer-reviewer-fixer pipeline on SWE-bench Pro and find that weaker fixer agents break correct code rather than improving it. The benchmark provides a task surface for the experiment, but the finding it surfaces is about regression behavior that the benchmark score alone would not capture.

SysMoBench illustrates a different failure mode: high scores on the wrong dimension. [Cheng et al.](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) benchmark LLMs generating TLA+ specifications from real system code and find near-perfect syntax scores alongside only ~46% conformance and ~41% invariant correctness. Models pass the easy sub-metric and fail the hard one, which is precisely what gets obscured when a single aggregate number is reported.

Token-compression tooling faces the same problem in a different domain. [Mroczek](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) critiques RTK's 60-90% token-savings claims as vanity metrics because they measure compression rate rather than task accuracy. Without a benchmark that tracks whether the pipeline still produces correct outputs after compression, the savings figure is uninterpretable.

Not all benchmark findings are negative. [Woodruff et al.](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) measure no-chain-of-thought task completion on frontier models and find GPT-5.5 handles roughly three-minute human tasks at 50% reliability, with capability doubling annually since 2019. The benchmark is narrow by design, which makes the trend legible. Similarly, [stet.sh's Claude Opus 4.7 test](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) on 29 real GraphQL tasks finds a non-monotonic reasoning curve where medium effort beats high, xhigh, and max on both pass rate and cost. That result is only visible because the benchmark used real tasks rather than synthetic ones.

The [AI memory systems comparison](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) includes benchmarks as one of several filterable dimensions across 74 systems, treating benchmark coverage as a feature to compare rather than a verdict to trust. That framing is accurate: benchmark presence signals that someone tried to measure something, not that the measurement answers the right question.

The recurring pattern is that benchmarks mislead most when they were designed for one context and applied to another, or when they optimize for a measurable proxy rather than the underlying capability. Performance improvements measured under the wrong benchmark can look impressive and change nothing, a point [Colin Breck](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) makes about system optimization generally: gains that do not clear attention thresholds or fit discrete capacity increments simply do not propagate into better outcomes.
