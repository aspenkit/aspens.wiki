# What is a Skill?

## Definition

A skill is a concise markdown file (~35-60 lines) that lives in `.claude/skills/{domain}/skill.md`. Claude Code loads it automatically when you work on files matching its activation patterns.

Skills are the primary output of aspens. They are the documentation.

## Structure

```markdown
---
name: billing
description: Stripe billing integration — subscriptions, usage tracking, webhooks
---

## Activation

This skill triggers when editing billing/payment-related files:
- `**/billing*.ts`
- `**/stripe*.ts`

---

You are working on **billing, Stripe integration, and usage limits**.

## Key Files
- `src/services/billing/stripe.ts` — Stripe SDK wrapper (hub, imported by 8 files)
- `src/services/billing/usage.ts` — Usage counters and limit checks

## Key Types
- **WebhookEvent:** Stripe webhook payload type
- **UsageLimit:** `{ type: string, limit: number, current: number }`

## Critical Rules
- Webhook endpoint has NO auth middleware — verified by Stripe signature only
- Cancel = `cancel_at_period_end: true` (user keeps access until period end)
- Usage counters are eventually consistent — check cache first, DB fallback

## Anti-Patterns
- Don't call Stripe API directly — always use the wrapper in stripe.ts
- Don't check subscription status from the database — use the cached session
- Don't add auth middleware to the webhook route
```

## What Makes a Good Skill

### Good (specific, non-obvious, actionable)
- "Webhook endpoint has NO auth middleware — verified by Stripe signature only"
- "Strategy function signature: `(prices, as_of_date, vix, current_state) -> dict[str, float]`"
- "Close, not Adj Close — split-adjusted only; dividends tracked separately"
- "MIN_LOOKBACK_DAYS = 504 — duplicated in engine.py, compare.py, simulate.py. Must stay in sync."

### Bad (generic, obvious, could apply to any project)
- "Use best practices for error handling"
- "Follow the project's coding conventions"
- "Ensure code quality and test coverage"
- "Use TypeScript for type safety"

Every line in a skill must be something Claude can't figure out by reading the code for 10 seconds. Non-obvious knowledge only.

## How Skills Get Loaded

Claude Code has a built-in feature: it scans `.claude/skills/` and loads relevant skills based on:

1. **File patterns** — the `## Activation` section lists glob patterns. When Claude is editing a file matching `**/billing*.ts`, the billing skill loads.
2. **Always-on** — the base skill (`.claude/skills/base/skill.md`) and `CLAUDE.md` load on every prompt.

No configuration needed. Drop the files in `.claude/skills/` and Claude finds them.

## Skill vs Guideline

| | Skill | Guideline |
|---|---|---|
| Length | ~35-60 lines | 100-300 lines |
| Loading | Auto-triggered by file patterns | On-demand (referenced from skills) |
| Content | Key files, critical rules, anti-patterns | Deep reference (API docs, type inventories, architecture details) |
| When to use | Always (every domain should have one) | Rarely (only when a skill needs overflow) |

Most repos only need skills. Guidelines are for domains with complex APIs or extensive conventions that don't fit in 60 lines.

## The Tiered System

```
CLAUDE.md                    ← orientation hub (always loaded, ~30 lines)
.claude/skills/base/         ← tech stack, commands, conventions (always loaded)
.claude/skills/{domain}/     ← domain-specific patterns (auto-triggered)
.claude/guidelines/{topic}/  ← deep reference (loaded on-demand)
```

Each tier adds specificity. Claude gets the minimum context needed for the current task — not everything at once.
