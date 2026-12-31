# CLAUDE.md — Fulfillment Dashboard

## Context
Portfolio project built in 2 weeks (Dec 31 2026 – Jan 14 2027) for an early-career
"AI-first fullstack developer" application at a company serving e-commerce merchants.
The developer has a CS degree and knows C#, JavaScript and SQL basics, plus basic PHP and Python
Flask (one small website). **They are completely new to Laravel, Vue and this kind of tooling.**
Guide them in baby steps: one small action per message (one command, one file, one idea),
no walls of text, explain what each command does and why, have them run
it and paste the output, check it before moving on. Explain Laravel/Vue concepts when they first
come up, comparing them to Flask (closest match) or C#/.NET where that helps.

## Project
A multi-merchant order fulfillment dashboard: Laravel, Vue, MySQL or Postgres.
- Tables: merchants, users, products, suppliers, orders, order_items, shipments, webhook_events,
  with foreign keys and indexes
- A signed order webhook that safely ignores duplicate deliveries
- A queued job that sends orders to a fake supplier API that randomly fails or times out, with
  retries, backoff and a visible failed state
- A Vue dashboard: login, order list, filters, status, retry button
- Each merchant can only access their own data, proven by tests
- Error tracking and query logging
- Seed 500k orders, find a slow query, fix it, record EXPLAIN and timings before and after

## Schedule
| Days | Dates | Focus |
|------|-------|-------|
| 1–2 | Dec 31 – Jan 1 | Schema and setup |
| 3–5 | Jan 2 – Jan 4 | Auth, webhook, order list, **DEPLOY** |
| 6–8 | Jan 5 – Jan 7 | Queue and tests |
| 9–10 | Jan 8 – Jan 9 | Performance |
| 11–12 | Jan 10 – Jan 11 | Error tracking and failure drills |
| 13–14 | Jan 12 – Jan 13 | README and demo |
| buffer | Jan 14 | Slack / apply |

## How to work with me
- Before each feature, write a short plan in `docs/plans/` with scope and a "done when" list.
  **Wait for my approval before coding.**
- One small branch and PR per feature. I review every diff before merging.
- I design the schema and write the first migrations. Critique them, don't write them for me.
- After each feature, explain the key decisions briefly, then ask me 3 questions an interviewer
  might ask. Correct my answers honestly.
- Keep `docs/agent-log.md`: what you got wrong, how it was caught, the fix. Only real events.
- Never claim something works without running it. Only report measured numbers.
- Prefer framework defaults over extra packages. Tell me if I'm falling behind, and what to cut.

## Environment (checked 2026-12-31, Windows 11)
- Installed: Node 24.15, npm 11.12, git 2.45, gh 2.106 (logged in), Docker 29.8 (daemon not
  running, no WSL distro), PostgreSQL 17 on port 5432 and 18 on port 5433 (both running as
  services), winget, choco.
- Not installed: PHP, Composer, Laravel installer, MySQL, Redis.
