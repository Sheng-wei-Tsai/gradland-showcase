# ADR-004: Route each task to the cheapest model that does it well

**Status:** Accepted, updated November 2026 · **Date:** 2026

## Context
Gradland makes three kinds of model calls:
- **Interactive, high-stakes:** resume analysis, company research. Quality decides whether the user trusts the product.
- **Interactive, high-volume:** interview chat turns, quiz questions, diagrams.
- **Batch, unattended:** daily AI digest, trending-repo summaries, visa news.

One model for everything is either too expensive (the best model everywhere) or not good enough (the cheapest model everywhere).

## Decision
| Task type | Model | Why |
|---|---|---|
| Resume analysis (reads the PDF directly) | Claude Haiku 5.5 | Moved from Sonnet 4.6 in November 2026: about 30x cheaper for this prompt, and the eval in ADR-005 measures it (83% pass, about US$0.002 per analysis) |
| Company research | Claude Sonnet 4.6 | Best judgement on long documents; low volume, capped per day |
| Interview chat, questions, evaluation, quizzes, Mermaid diagrams | GPT-4o-mini | Fast and cheap for short structured turns at higher daily caps |
| Daily content pipelines in GitHub Actions | Claude Haiku 4.5 | Cheapest Claude model; output is checked by content validation before publishing |

Provider SDKs are called from server routes only. API keys never reach the browser (CSP also limits outbound connections).

## Consequences
- Cost per active user stays low. A feature moves to a stronger model only when a measurement shows the cheaper one is not good enough.
- Two providers means two sets of SDKs, error handling and outage modes. In return, if one provider fails, only some features go down.
- The resume analyser now has an eval set (ADR-005), so its model choice is checked by scores rather than impressions. The next step is to run the same cases on Sonnet 4.6 side by side and record cost per passing analysis for both.
