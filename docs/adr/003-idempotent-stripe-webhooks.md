# ADR-003: Signed, idempotent Stripe webhooks as the source of subscription state

**Status:** Accepted · **Date:** 2026

## Context
Subscriptions decide who can use paid AI features. Stripe tells us about payments through webhooks. Stripe can deliver the same event more than once and out of order. A redirect back from Checkout is not proof of payment, because a user can open the success URL directly.

## Decision
- Subscription state changes **only** in `/api/stripe/webhook`, never on the Checkout success page.
- Every request is verified with `stripe.webhooks.constructEvent` against the signing secret. Unsigned or tampered requests are rejected.
- Each event id is recorded with an `upsert ... on conflict (event_id) do nothing`. If the row already existed, the event is a duplicate and is skipped, so a retried delivery can't apply twice.
- Handled events include checkout completed, subscription updated or deleted, and payment failed. Plan changes go through one `updateSubscription(user, plan, expiresAt, eventId)` function.
- The handler has its own test file (`route.test.ts`).

## Consequences
- Plan state is correct even with duplicate or retried deliveries.
- A user may wait a few seconds after paying before Pro unlocks (webhook latency). That's the cost of not trusting the redirect.
- Errors are logged with the event id, so any failure can be traced to the exact Stripe event and replayed from the Stripe dashboard.
