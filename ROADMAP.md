# Knexa AI: product roadmap

Implementation order, infrastructure and cost notes. Cost figures are estimates and have NOT been checked against current vendor pricing pages. Verify before budgeting.

## Order of build

| # | Feature | Depends on | Effort (est.) | Notes |
|---|---|---|---|---|
| 1 | Personal student dashboard (live) | Results log | Done | Real stats, recent results, subject breakdown |
| 2 | My progress (per-topic history) | Results log | 1–2 weeks | Chart by subject over time; reuse stats endpoint |
| 3 | Learning notebook | Auth, storage | 2–3 weeks | Notes per user in Redis hashes or a small Postgres table; size limits |
| 4 | Advanced CBT | Exam engine | 2–3 weeks | Timed mock sets, weak-topic filters, review mode |
| 5 | Adaptive learning paths | Results log, CBT | 3–4 weeks | Rules first (repeat weak topics), model later |
| 6 | AI personal tutor | Groq or Gemini, rate limits | 3–4 weeks | Grounded on the student's own results; follow-up suggestions after each answer (the "continued chat with suggestions" item, to be confirmed) |
| 7 | AI document assistant | Upload pipeline, storage | 4–6 weeks | Needs file-size limits, virus scanning and a retention policy before launch |
| 8 | Smart study planner | Adaptive paths | 2–3 weeks | Calendar-style plan from exam date and weak topics |

## Infrastructure

- Current: Vercel (static front end), Render (FastAPI), Upstash Redis (REST), Groq and Gemini (AI), Paystack (payments).
- Items 3 and 7 may need durable storage beyond Redis. Upstash is fine for small records; large documents belong in object storage.
- Each AI feature needs a per-user daily quota. The existing `quota_gate` can be reused.

## Cost drivers (qualitative; verify prices)

- AI tokens (tutor and document assistant) are the largest variable cost. Cap context size and cache repeated prompts.
- Redis request volume grows with heartbeats and rate limits. The 5-minute device heartbeat keeps this low.
- Object storage and bandwidth for item 7.

## Not included

- No subscription price changes.
- No new third-party services until approved.
