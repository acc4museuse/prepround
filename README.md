# PrepRound — AI Mock Interviews That Actually Prepare You

**Live:** https://bigfish.kdns.fr

Practice-only AI mock interviews. Voice answers, interviewer follow-ups, and an honest scored report. Positioned against the "live cheating copilot" category: transparent one-time pricing ($39 Job-Season Pass, never auto-renews), no billing traps.

## What's inside

- **Landing + pricing + FAQ** with the full positioning (practice, not cheating)
- **Interview setup**: 8 roles × 4 interview types × experience level, optional job-description tailoring
- **Voice session**: browser speech recognition + TTS, 5 AI-generated questions, one AI follow-up per question when the answer invites probing
- **Feedback report**: per-answer scores + specific feedback + stronger-version rewrites, overall structure/clarity/relevance scores, "fix this first"
- **SEO question bank**: /questions/{software-engineer, product-manager, data-analyst, behavioral} — 10 questions each with interviewer-intent notes
- **Legal**: /privacy, /terms (includes the 7-day no-maze refund promise)
- **Waitlist** capture for the paid launch (early-bird $29), anonymous usage counters

## Stack

Single Cloudflare Worker (no build step) · Workers AI (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`) for questions/follow-ups/feedback · KV for counters + waitlist · Web Speech API client-side. $0/month.

AI failure mode: every AI call has a timeout and a curated fallback (question bank / graceful report), so the product never dead-ends.

## Files

- `index.html` — the full SPA (landing, setup, session, report)
- `worker.js` — generated worker (app + bank pages + legal + API). Source parts: `app_head.html`, `app_body.html`

## Roadmap to full commercial

1. Creem checkout for the $39 pass + license-key unlock (replaces waitlist)
2. Custom .com domain (launch decision, ~$10/yr)
3. Accounts (Clerk) + progress tracking across sessions
4. More roles + company-specific question sets (SEO expansion)
