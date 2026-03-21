# Origin Story

## The Problem Journey

### Stage 1: CLAUDE.md

Started by writing CLAUDE.md files. Worked for a while, then the codebase grew, the file got too long, and it went stale constantly. Claude would ignore conventions, build components from scratch instead of reusing existing ones, and burn through tokens searching for files.

### Stage 2: Granular guidelines per feature

Broke the monolithic CLAUDE.md into granular guidelines per feature, with agents aligned to the tech stack. Better results, but maintaining all those files became cumbersome. Every few PRs, the docs would drift from the actual code.

### Stage 3: Separate orchestrator repo

The breakthrough: put all documentation in a separate repo from the app codebase and symlink agents, skills, and docs. This became the [orchestrator](https://github.com/boardkit/orchestrator) — an open-source framework for managing shared Claude Code config across repos.

### Stage 4: Auto-updating agent

Built an agent that crawls through commits and updates stale documentation. Better, but still required manually running it. Sometimes forgot to do it until a big PR landed, so documentation still drifted for a while.

### Stage 5: aspens (npm package)

Final breakthrough: automated everything into an npm package. A git hook triggers `aspens doc sync` after every commit. The diff is right there, an agent updates the docs automatically. No discipline required, no context window pressure, no forgetting.

## From Orchestrator to Aspens

The orchestrator had the right ideas but the wrong delivery mechanism:

**What the orchestrator required:**
- Clone the repo
- Run a 30-minute wizard
- Create symlinks manually
- Edit SETUP_CONFIG.json
- Multi-step validation
- Explicit Task tool invocation for agents

**What aspens replaced it with:**
```bash
npx aspens doc init .           # 5 minutes, zero configuration
npx aspens doc sync --install-hook  # never think about it again
```

The orchestrator's skill architecture, quality bar, agent library, and hook system all survived into aspens. The manual ceremony didn't.

## Three Related Projects

- **BoardKit** — Private product org (Whiteboard AI tool). Not open-source.
- **BoardKit/orchestrator → aspenkit/orchestrator** — Open-source framework. The template/reference implementation. Skills, agents, hooks, guidelines structure.
- **TutorKit** — Private project (AI tutoring platform) that uses the orchestrator in production via symlinks. The most battle-tested applied version. TutorKit's orchestrator quality is the benchmark aspens aims to match autonomously.

## The Core Insight

TutorKit's orchestrator produced skills like:
```
courses — creation dialog, async generation, progress tracking
billing — Stripe subscriptions, usage tracking, webhook handling
auth — NextAuth providers, session management, role system
```

The difference: a human built that understanding into the orchestrator over weeks. Aspens needs to build the same understanding in under 5 minutes, with zero human input.

The solution: build a structural graph first (import dependencies, file importance, domain clusters), then let Claude reason over that graph agentically. Graph handles "what's connected to what" instantly. Claude handles "what does this mean" intelligently.
