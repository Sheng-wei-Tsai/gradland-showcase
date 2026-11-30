# ADR-002: Treat every LLM call as untrusted input and untrusted output

**Status:** Accepted · **Date:** 2026

## Context
Users paste free text (resumes, job descriptions, interview answers) that goes into prompts. Some model output is rendered as HTML (Markdown, Mermaid diagrams) or stored. That gives three attack surfaces:
- prompt injection through user text
- unsafe or broken model output reaching the page
- cross-site requests that trigger paid AI calls on a signed-in user's behalf

## Decision
One shared safety module (`lib/safety.ts`) sits between every AI route and the model:

1. **Input:** `sanitizeUserText` length-limits the text and strips the role markers that major model families use (`<|im_start|>`, `[INST]`, `<<SYS>>`, fake `<system>` tags). `wrapUserContent` then wraps it in labelled delimiters, so the prompt says plainly where user data starts and ends.
2. **Output:** model output is validated before use. Generated Mermaid is size-capped and syntax-checked before rendering, and Markdown is filtered before public rendering.
3. **Origin:** `assertSameOrigin` rejects cross-origin state-changing requests to AI routes.

The app also sends a Content-Security-Policy from `proxy.ts`. It allows scripts only from self, Stripe and Vercel; outbound connections only to Supabase, Stripe and the model APIs; and blocks framing (`frame-ancestors 'none'`).

## Consequences
- Every new AI route uses the same three calls, so the safe path is also the easy path.
- Stripping markers is a mitigation, not a guarantee. Output validation is the second line of defence, because a successful injection still has to get past it.
- CSP trade-off: cached, prerendered pages can't carry a per-request nonce, so `script-src` still allows `'unsafe-inline'`. This is written down in `proxy.ts`, and fixing it is on the roadmap.
