# ADR-001: Per-endpoint daily AI caps, enforced in Postgres

**Status:** Accepted · **Date:** 2026

## Context
Every AI feature costs real money per call, and a solo product can't absorb a scripted user hammering the most expensive endpoint. The cost per call varies more than 10x between endpoints (a Claude PDF resume analysis vs a GPT-4o-mini quiz question).

Gradland runs on Vercel Fluid Compute. Instances are reused and recycled unpredictably, so an in-memory counter (a `Map`) resets whenever a new instance starts. That makes it useless as a limit.

## Decision
- Every route that calls a model must register a daily limit in one table, `ENDPOINT_LIMITS`, priced from its estimated cost per call. Examples: resume analysis (Claude, estimated at about US$0.03 per call) is capped at 10 a day; interview chat (GPT-4o-mini) at 40 a day; a rules-only endpoint with no AI at 50 a day, purely as an abuse guard.
- On top of that, Pro users have a global cap of 100 AI calls per rolling 24 hours.
- Counters live in Postgres and are incremented atomically by an `increment_rate_limit` RPC, keyed by resource and time bucket. That survives cold starts and is shared across instances.

## Consequences
- A worst-case day of AI spend per user is known and bounded.
- The limiter **fails open**: if the database is unavailable, requests are allowed rather than blocked. I chose availability for paying users over strictness. The per-endpoint and per-user caps still apply whenever the database is up.
- Adding an AI route without registering it is a review failure, which keeps cost visible in code review.
- Each check adds one database round trip, acceptable next to a multi-second model call.
