# Gradland: engineering showcase

[![Deploy](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/deploy.yml/badge.svg)](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/deploy.yml)
[![CodeQL](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/codeql.yml/badge.svg)](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/codeql.yml)
[![Resume Analyser Eval](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/eval-resume-analyser.yml/badge.svg)](https://github.com/Sheng-wei-Tsai/gradland/actions/workflows/eval-resume-analyser.yml)

**Live product:** [gradland.au](https://gradland.au) · **Source:** [Sheng-wei-Tsai/gradland](https://github.com/Sheng-wei-Tsai/gradland) · **Built by:** Henry (Sheng-Wei) Tsai, solo · **Since:** March 2026

Gradland gives international IT graduates in Australia an AI resume analyser, an interview mentor, a visa tracker, live AU job search and market insights, in English and Traditional Chinese.

The full source is public. The main repo is large, so this page is a guided tour: how it is built, why, and which files to open first.

![Gradland home page](docs/images/home.jpg)

---

## At a glance

| | |
|---|---|
| Stack | Next.js 16 (App Router), React 19, TypeScript (strict), Supabase (PostgreSQL, Auth, Row-Level Security), Stripe, Vercel |
| AI | Claude Haiku 5.5 for resume analysis, Claude Sonnet 4.6 for long-document research, Claude Haiku 4.5 for batch content pipelines, GPT-4o-mini for cheap high-volume calls |
| Quality gates | 80 Vitest test files, `npm audit`, lockfile sync check, content validation and `next build` before every deploy; CodeQL scanning; Sentry in production |
| Evals | Resume analyser scored against 12 labelled cases on every PR that touches its prompt or parser. The first run caught a token-limit bug failing 34 of 36 runs; the fix took the pass rate from 6% to 83% at 95% lower cost ([ADR-005](docs/adr/005-resume-analyser-evals.md)) |
| Automation | 21 GitHub Actions workflows: deploys, a daily AU IT job scraper, content pipelines, and a weekly dependency-audit fix that opens its own tested PR |
| Data | 34 numbered SQL migrations with Row-Level Security policies |
| History | 1,350+ commits between March and November 2026 |
| i18n | English and Traditional Chinese with `next-intl` |

![Career tools](docs/images/career-tools.jpg)

---

## Architecture

```mermaid
flowchart LR
  U[Browser] -->|HTTPS| P[proxy.ts<br/>CSP + auth session]
  P --> R[Next.js App Router<br/>pages + API routes]
  R --> G{Guards<br/>same-origin check<br/>auth + plan<br/>per-endpoint daily cap}
  G -->|sanitised + wrapped input| AI[(Claude / OpenAI)]
  AI -->|validated output| R
  R <--> DB[(Supabase Postgres<br/>Row-Level Security)]
  S[Stripe] -->|signed webhook| W[/api/stripe/webhook<br/>idempotent by event id/]
  W --> DB
  C[GitHub Actions cron] --> J[AU job scraper +<br/>content pipelines]
  J --> DB
  E[PR touching the prompt] --> EV[Resume analyser eval<br/>12 labelled cases]
  R -. errors .-> SE[Sentry]
```

Every route that calls a model goes through the same three steps, in this order:

1. **Guard:** reject cross-origin state-changing requests, check the session and plan, then check that endpoint's daily cap.
2. **Contain the input:** strip prompt-injection role markers (`<|im_start|>`, `[INST]`, `<<SYS>>` and similar) and wrap user text in labelled delimiters, so the model treats it as data rather than instructions.
3. **Validate the output:** model output is checked before it reaches the browser or the database. For example, generated Mermaid diagrams are size-limited and syntax-checked before rendering.

---

## Code tour: start here

| What | File | Why it's worth a look |
|---|---|---|
| LLM safety boundary | [`lib/safety.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/lib/safety.ts) | Input sanitising, delimiter wrapping and the same-origin check every AI route uses |
| Rate limits in Postgres | [`lib/rate-limit-db.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/lib/rate-limit-db.ts), [`supabase/029_rate_limits.sql`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/supabase/029_rate_limits.sql) | Atomic counters that survive serverless cold starts |
| Resume analyser | [`lib/resume-analyser.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/lib/resume-analyser.ts) | Prompt, model call, parsing and schema validation, shared by the API route and the eval |
| Eval harness | [`scripts/eval-resume-analyser.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/scripts/eval-resume-analyser.ts), [`evals/resume-analyser/`](https://github.com/Sheng-wei-Tsai/gradland/tree/main/evals/resume-analyser) | Labelled cases, graders and the [baseline report](https://github.com/Sheng-wei-Tsai/gradland/blob/main/evals/resume-analyser/results/baseline.md) |
| Stripe webhooks | [`app/api/stripe/webhook/route.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/app/api/stripe/webhook/route.ts) and its `route.test.ts` | Signature check and idempotency by event id |
| Security headers | [`proxy.ts`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/proxy.ts) | CSP, session refresh, and the written-down CSP trade-off |
| Deploy gate | [`.github/workflows/deploy.yml`](https://github.com/Sheng-wei-Tsai/gradland/blob/main/.github/workflows/deploy.yml) | Lockfile check, audit, tests and build must all pass before Vercel deploys |
| Tests | [`__tests__/`](https://github.com/Sheng-wei-Tsai/gradland/tree/main/__tests__) | API, component, library and script tests with Vitest |

---

## Design decisions

Short records of the decisions that mattered, with the trade-offs I accepted.

| ADR | Decision |
|---|---|
| [001](docs/adr/001-ai-cost-control.md) | Daily cap per AI endpoint, priced per call, enforced in Postgres rather than in memory |
| [002](docs/adr/002-llm-safety-boundaries.md) | Treat every LLM call as untrusted input and untrusted output |
| [003](docs/adr/003-idempotent-stripe-webhooks.md) | Signed, idempotent Stripe webhooks as the only source of subscription state |
| [004](docs/adr/004-model-routing.md) | Route each task to the cheapest model that does it well |
| [005](docs/adr/005-resume-analyser-evals.md) | Score the resume analyser against labelled cases before any prompt or model change ships |

---

## How I work with AI coding agents

Much of Gradland was written with AI coding agents (Claude Code and GitHub Copilot) running in GitHub Actions. I set the architecture, write the specs, and review and merge every change. What keeps that safe is the same deploy gate a human change goes through: tests, audit, type-checked build and CodeQL. Agents speed up the typing. The gates, reviews and decisions are mine.

---

## What I'd improve next

- **Schema-valid output from 83% to 100%:** every eval failure so far is a formatting failure (invalid JSON or an out-of-range `interviewReadiness` value), not bad advice. Forcing the schema through structured output or tool use should remove that whole class of failure.
- **Compare models on the same eval:** run the 12 cases on Haiku 5.5 and Sonnet 4.6 side by side, so the routing in ADR-004 is backed by scores and cost per pass.
- **Per-user cost dashboards:** the per-call estimates in ADR-001 are set by hand; logging actual token usage per call would replace them with measured numbers.
- **Stricter CSP:** move to per-request nonces once the cached pages are dynamic. The current trade-off is written up in `proxy.ts`.

---

Contact: henrytsaiqut@gmail.com · [LinkedIn](https://www.linkedin.com/in/henry-tsai-973438294) · [GitHub](https://github.com/Sheng-wei-Tsai)
