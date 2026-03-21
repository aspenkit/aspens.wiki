# How Aspens Saves Tokens

## The Problem

Without context, Claude Code burns through tokens in three ways:

1. **Searching** — Bash/Grep calls to find relevant files, drilling through directories, reading file after file trying to understand the codebase structure
2. **Reading** — opening files that turn out to be irrelevant, reading entire files when only the function signature mattered
3. **Rebuilding** — writing new components from scratch because it didn't know an existing one already does the same thing, duplicating utilities, creating inconsistent patterns

On a large codebase, a significant portion of Claude's tool calls are pure exploration — not writing code.

## How Aspens Fixes This

### Skills eliminate searching

When Claude has a billing skill that says "Stripe wrapper is at `src/services/billing/stripe.ts`, usage checker is at `src/services/billing/usage.ts`," it doesn't need to Grep the codebase looking for Stripe-related code. It already knows.

### The import graph prioritizes what to read

Instead of Claude randomly opening files, the graph tells it which files are architecturally important (high fan-in = many dependents). Claude reads the 5 files that matter instead of skimming 20.

### Critical rules prevent rebuilding

"Don't call Stripe API directly — always use the wrapper in stripe.ts" prevents Claude from writing a new Stripe integration when one already exists. "Usage counters use cache first, DB fallback" prevents Claude from writing a direct DB query.

### Scoped context = less context loaded

Skills auto-trigger based on file patterns. When Claude is editing billing code, it loads the billing skill (~35 lines). It doesn't load the auth skill, the courses skill, or the onboarding skill. Less context loaded = fewer tokens consumed per prompt.

## The Math

Without aspens, a typical Claude Code session on a medium codebase (~200 files) might look like:

- 10-15 Glob/Grep calls to find relevant files
- 8-12 Read calls to understand the codebase
- 2-3 rewrites when Claude realizes it duplicated something

With aspens:

- 0 search calls (skills point directly to key files)
- 2-3 targeted Read calls (graph ranking tells Claude what to read first)
- 0 rewrites (anti-patterns section prevents common mistakes)

The token savings compound across sessions. Every session without aspens starts from zero. Every session with aspens starts informed.

## Doc Sync Keeps It Current

The savings only work if skills are accurate. Stale skills are worse than no skills — they point Claude at wrong files and outdated patterns.

`aspens doc sync` runs after every commit (via git hook), reads the diff, and updates affected skills. The cost of one sync (~0.02-0.30 per commit depending on model) is trivially small compared to the tokens wasted when Claude operates without context.
