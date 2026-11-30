# ADR-004: Route each task to the cheapest model that does it well

**Status:** Accepted · **Date:** 2026

## Context
Gradland makes three kinds of model calls:
- **Interactive, high-stakes:** resume analysis, company research. Quality decides whether the user trusts the product.
- **Interactive, high-volume:** interview chat turns, quiz questions, diagrams.
- **Batch, unattended:** daily AI digest, trending-repo summaries, visa news.

One model for everything is either too expensive (the best model everywhere) or not good enough (the cheapest model everywhere).

## Decision
| Task type | Model | Why |
|---|---|---|
| Resume analysis (reads the PDF directly), company research | Claude Sonnet 4.6 | Best judgement on long documents; low volume, capped at 10 a day |
| Interview chat, questions, evaluation, quizzes, Mermaid diagrams | GPT-4o-mini | Fast and cheap for short structured turns at higher daily caps |
| Daily content pipelines in GitHub Actions | Claude Haiku 4.5 | Cheapest Claude model; output is checked by content validation before publishing |

Provider SDKs are called from server routes only. API keys never reach the browser (CSP also limits outbound connections).

## Consequences
- Cost per active user stays low while the features users judge the product on use the strongest model.
- Two providers means two sets of SDKs, error handling and outage modes. In return, if one provider fails, only some features go down.
- No measured accuracy comparison between models yet. That is the next step: an eval set for the resume analyser, so model choices are decided by scores rather than impressions.
