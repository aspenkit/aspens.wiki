# How Aspens Works

## The Problem

Claude Code doesn't understand your codebase. It writes code that ignores your patterns, builds components from scratch instead of reusing existing ones, and burns through tokens searching for files. The bigger your codebase gets, the worse it gets.

The manual fix — writing a CLAUDE.md file — works for a while. Then the codebase grows, the file gets too long or goes stale, and you're back to correcting Claude on every prompt.

## The Solution: Skills

Skills are concise markdown files (~35 lines) that live in `.claude/skills/` and auto-trigger when Claude works in specific parts of your codebase. They give Claude exactly the context it needs — key files, patterns, conventions, critical rules — scoped to the feature being worked on.

```
.claude/
  skills/
    base/skill.md       ← always loaded (tech stack, commands, conventions)
    auth/skill.md       ← loaded when editing auth files
    billing/skill.md    ← loaded when editing billing files
    courses/skill.md    ← loaded when editing course files
CLAUDE.md               ← orientation hub (always loaded)
```

Claude Code discovers these natively — no configuration needed. For Codex, aspens writes equivalent target-specific artifacts under `.agents/skills/` plus `AGENTS.md`.

## The Three Layers

Aspens generates docs through a three-layer pipeline:

### Layer 1: Graph Builder (deterministic, <10 seconds, zero LLM cost)

The scanner analyzes your repo without calling any AI:

1. **File discovery** — walks the source tree, skips vendored/generated code
2. **Import graph** — parses every import statement (es-module-lexer for JS/TS, regex for Python), resolves relative imports and path aliases (`@/` from tsconfig), builds a dependency adjacency list
3. **File metrics** — fan-in (how many files depend on this one), fan-out, export count, line count
4. **Priority ranking** — scores every file by architectural importance (fan-in × 3 + exports × 1.5 + is-entry-point × 10 + git-churn × 2)
5. **Domain clustering** — connected components on the import graph group files that actually depend on each other (not just files that share a directory name)
6. **Git intelligence** — file churn over 6 months, hotspot detection (high churn × high complexity)

The output is a structured "repo graph" — Claude's map of the codebase.

### Layer 2: Agentic Discovery (2 parallel LLM calls, 1-3 minutes)

Two guided model runs explore the codebase simultaneously, guided by the graph:

- **Agent 1 (Domain Discovery)** — finds the real feature domains. Not directory names — actual product features. Looks inside large directories, reads hub files, follows import patterns.
- **Agent 2 (Architecture Analysis)** — reads the top hub files, maps the request/data flow, identifies patterns (error handling, config, state management), discovers critical rules and anti-patterns.

Both agents receive the import graph, hub file rankings, and Read/Glob/Grep tools. Their findings are merged into structured output — NOT skill files yet. Understanding first, writing second.

### Layer 3: Skill Generation (up to 3 parallel generation calls, 1-2 minutes)

Using the graph data + discovery findings:

1. **Base skill** — generated first (sequential). Covers tech stack, commands, project-wide conventions.
2. **Domain skills** — generated in parallel batches of 3. Each domain skill gets the base skill for context + domain-specific graph data + relevant discovery findings.
3. **CLAUDE.md** — generated last (sequential). Summarizes all skills as an orientation hub.

## The Flow

```
aspens doc init .

  Step 1: Scan + Graph       (~1 second, free)
    Parse 287 files, build 470 import edges
    Rank files by importance, detect domain clusters
    Analyze git churn, find hotspots

  Step 2: Discovery           (~1-2 minutes, 2 parallel model calls)
    Agent 1: "This repo has 12 feature domains: auth, courses, billing..."
    Agent 2: "Layered Next.js App Router, FastAPI backend, Stripe webhooks..."

  Step 3: Generation          (~2-3 minutes, batches of 3 parallel generation calls)
    Base skill → auth, courses, billing (parallel) → profile, settings, onboarding (parallel) → CLAUDE.md

  Result: target-specific skills + orientation docs written to .claude/ and/or .agents/
```

## How Doc Sync Works

After the initial generation, skills need to stay current. `aspens doc sync` handles this:

1. Reads the git diff (last N commits)
2. Rebuilds the import graph (keeps `.claude/graph.json` fresh)
3. Maps changed files to affected domains (using activation matching + graph)
4. Prioritizes the diff — skill-relevant files get 60k of the 80k char budget
5. For large diffs (>80k chars), offers an interactive file picker
6. Sends the diff + affected skills to the selected backend
7. The backend updates only the files that need changes
8. Writes the updated files + regenerates `skill-rules.json` where applicable

Install as a git hook for zero-maintenance:

```bash
aspens doc sync --install-hook
```

Every commit triggers a sync. The hook runs in the background — your commit goes through immediately. It includes a 5-minute cooldown, skips aspens-only commits, and rotates its logs.

### Refresh Mode

For periodic full reviews (not tied to a git diff):

```bash
aspens doc sync --refresh
```

This reviews every skill against the current codebase state — base skill first, then domain skills in parallel batches, then CLAUDE.md. Useful after large refactors or when skills have drifted.

## Why This Architecture

| Approach | Problem |
|----------|---------|
| Single LLM call with raw files | Too much noise. Random file samples. No understanding of what matters. |
| Pure deterministic analysis | Extracts structure but can't understand semantics. Knows "file exports processOrder()" but not "this is the critical order fulfillment pipeline." |
| Pure agentic exploration | Slow and expensive. The model spends half its effort on exploration the graph can answer instantly. |
| **Graph → Discover → Generate** | Graph handles structural questions instantly. The model focuses on semantic questions and target-specific output. |
