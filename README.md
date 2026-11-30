# Gradland: engineering showcase

**Live product:** [gradland.au](https://gradland.au) · **Built by:** Henry (Sheng-Wei) Tsai, solo · **Since:** March 2026

Gradland gives international IT graduates in Australia an AI resume analyser, an interview mentor, a visa tracker, live AU job search and market insights, in English and Traditional Chinese.

The product source is private because it is a paid product. This repo explains how it is built and why: the architecture, the trade-offs, and how AI features are kept safe, affordable and tested. I'm happy to walk through the private code in an interview.

![Gradland home page](docs/images/home.jpg)

---

## At a glance

| | |
|---|---|
| Stack | Next.js 16 (App Router), React, TypeScript (strict), Supabase (PostgreSQL, Auth, Row-Level Security), Stripe, Vercel |
| AI | Claude Sonnet 4.6 for interactive analysis, Claude Haiku 4.5 for batch content pipelines, GPT-4o-mini for cheap high-volume calls |
| Quality gates | 77 Vitest test files, `npm audit`, lockfile sync check, content validation and `next build` before every deploy; CodeQL scanning; Sentry in production |
| Automation | 20 GitHub Actions workflows: deploys, a daily AU IT job scraper, content pipelines, and a weekly dependency-audit fix that opens its own tested PR |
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
  R -. errors .-> SE[Sentry]
```

Every route that calls a model goes through the same three steps, in this order:

1. **Guard:** reject cross-origin state-changing requests, check the session and plan, then check that endpoint's daily cap.
2. **Contain the input:** strip prompt-injection role markers (`<|im_start|>`, `[INST]`, `<<SYS>>` and similar) and wrap user text in labelled delimiters, so the model treats it as data rather than instructions.
3. **Validate the output:** model output is checked before it reaches the browser or the database. For example, generated Mermaid diagrams are size-limited and syntax-checked before rendering.

---

## Design decisions

Short records of the decisions that mattered, with the trade-offs I accepted.

| ADR | Decision |
|---|---|
| [001](docs/adr/001-ai-cost-control.md) | Daily cap per AI endpoint, priced per call, enforced in Postgres rather than in memory |
| [002](docs/adr/002-llm-safety-boundaries.md) | Treat every LLM call as untrusted input and untrusted output |
| [003](docs/adr/003-idempotent-stripe-webhooks.md) | Signed, idempotent Stripe webhooks as the only source of subscription state |
| [004](docs/adr/004-model-routing.md) | Route each task to the cheapest model that does it well |

---

## How I work with AI coding agents

Much of Gradland was written with AI coding agents (Claude Code and GitHub Copilot) running in GitHub Actions. I set the architecture, write the specs, and review and merge every change. What keeps that safe is the same deploy gate a human change goes through: tests, audit, type-checked build and CodeQL. Agents speed up the typing. The gates, reviews and decisions are mine.

---

## What I'd improve next

- **Evals for the resume analyser:** a labelled set of real resumes with expected scores, scored in CI, so a prompt or model change can't quietly make the advice worse.
- **Per-user cost dashboards:** the per-call estimates in ADR-001 are currently set by hand; logging actual token usage per call would replace them with measured numbers.
- **Stricter CSP:** move to per-request nonces once the cached pages are dynamic. The current trade-off is written up in `proxy.ts`.

---

Contact: henrytsaiqut@gmail.com · [LinkedIn](https://www.linkedin.com/in/henry-tsai-973438294) · [GitHub](https://github.com/Sheng-wei-Tsai)
