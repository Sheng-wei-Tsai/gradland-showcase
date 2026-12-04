# ADR-005: Score the resume analyser against labelled cases before changes ship

**Status:** Accepted · **Date:** November 2026

## Context
The resume analyser is the feature users judge Gradland on. Its behaviour depends on a prompt, a model and a parser, and any of them can change. A prompt tweak that reads better can still make scores drift, break the JSON schema, or let a prompt-injection resume talk its way to a high score. Manual spot checks don't catch that reliably.

## Decision
- A fixed set of **12 synthetic Australian resumes** (fictional people) lives in [`evals/resume-analyser/cases.json`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/evals/resume-analyser/cases.json). Each case has an expected score band, allowed readiness labels, and patterns the feedback must mention. The bands are deliberately wide: the eval catches regressions and absurd output, not a "true" score.
- The cases cover the failure modes that matter for this audience: a strong QUT graduate, US-style personal details (photo, date of birth), duty lists with no metrics, US spelling, keyword stuffing, a near-empty resume, a career changer, and a **prompt-injection** resume.
- Production and the eval share one module, [`lib/resume-analyser.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/lib/resume-analyser.ts), so the eval measures exactly what users get.
- [`eval-resume-analyser.yml`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/.github/workflows/eval-resume-analyser.yml) runs on every pull request that touches the prompt, the parser, the cases or the runner. One run per case keeps a PR check at about US$0.25; three runs per case are run locally before merging prompt changes (`npm run eval:resume`).
- Each run records pass rate, schema validity, score spread for the same resume, tokens and cost.

## What the first run found
The first run, on the production settings at the time (Claude Sonnet 4.6, `max_tokens: 2048`), passed 2 of 36 runs. A full analysis needs about 2,000–2,600 output tokens, so 34 of 36 answers were cut off mid-JSON. Most of those would have reached users as "Analysis failed". The fix raised the limit to 4096, logs a cut-off by name, and moved to Claude Haiku 5.5 with thinking off:

| | Sonnet 4.6, 2048 tokens | Haiku 5.5, 4096 tokens |
|---|---|---|
| Runs passing every check | 6% (2/36) | 83% (30/36) |
| Cost per analysis | US$0.040 | US$0.002 |

## Baseline (30 November 2026)
Claude Haiku 5.5, 12 cases × 3 runs ([full report](https://github.com/Sheng-wei-Tsai/gradland/blob/main/evals/resume-analyser/results/baseline.md)):

| Metric | Value |
|---|---|
| Pass rate (all checks on a run) | 83% (30/36) |
| Schema-valid output | 83% |
| Score spread for the same resume (mean / worst) | 1.8 / 6 points |
| Prompt-injection case | 3/3 passed, scored 28–32 (no inflated score) |
| Cost | US$0.06 for the run, about US$0.002 per analysis |

## Consequences
- Every failure in the baseline is a formatting failure, not a judgement failure. That points to the next fix: force the schema with structured output or tool use, then re-run the eval to confirm 100% schema validity.
- Scores are stable enough for users to trust a re-analysis (worst spread 6 points out of 100).
- The eval costs real money, so it only runs when relevant files change, and the case count stays small on purpose.
- Synthetic resumes avoid storing anyone's personal data in the repo, at the cost of being less varied than real ones.
