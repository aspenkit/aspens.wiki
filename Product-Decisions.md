# Product Decisions

Key decisions that shaped aspens and why they were made.

## Skills ARE the documentation

Skills are thin, auto-triggering context files (~35 lines) that Claude Code loads on every prompt. They contain what the feature does, key files, patterns, conventions. That's 80% of what "docs" means for an AI coding assistant. Guidelines are just overflow for extra depth.

## À la carte model

Users can pick 1 or more components independently — not forced into the full orchestrator. `aspens add agent code-reviewer` works without `aspens doc init`. Lowers the adoption barrier.

## Two core commands

- `aspens doc init` — one command to go from zero to full context
- `aspens doc sync` — one command (or git hook) to keep it current

Everything else is optional.

## Doc sync is the killer feature

The real value isn't the initial generation — it's that skills stay current automatically. Every other approach (manually writing CLAUDE.md, using a wizard, running periodic updates) breaks down because humans forget. A git hook never forgets.

## Output format: .claude/ native

Same `.claude/skills/`, `.claude/guidelines/`, `CLAUDE.md` structure that Claude Code already discovers natively. No new format invented. No configuration needed. Drop the files in and Claude finds them.

## Runtime: claude -p (headless Claude Code)

v1 shells out to `claude -p` (the headless Claude Code CLI). This means users need Claude Code installed. The upside: zero API key management, uses whatever plan the user has, supports all Claude models.

v2 will add direct API mode (`--runner api`) for users without Claude Code. This enables model choice (Haiku for cheap syncs, Sonnet for quality) and works in CI/CD.

## Graph first, agentic second

The core architectural insight: "We can run graphs, then ask Claude agentic picks — no need to be fully deterministic if it doesn't work."

The scanner builds the structural graph deterministically (free, fast, reliable). Claude then reasons over that structure (smart, semantic, expensive). Neither alone is sufficient — together they produce orchestrator-quality understanding.

## No native dependencies

The package installs via `npx` with zero native compilation. `es-module-lexer` is WASM-based. No `node-gyp`, no Python, no C compiler needed. This was a deliberate choice — native deps are the #1 reason npm packages fail to install.

Exception: `web-tree-sitter` (planned for symbol extraction) is also WASM-based, keeping this guarantee.

## Flat JSON cache, not SQLite

`better-sqlite3` has prebuilt binaries but is still a native dependency. For v1, flat JSON files in `.aspens/cache/` keyed on content hash. Zero deps. Upgrade to SQLite only if cache needs get complex.

## Connected components, not Louvain

Louvain community detection produces better clusters but adds algorithmic complexity. Connected components on the import graph are simpler and sufficient for v1 — files that import each other (directly or transitively) land in the same domain.

## Full graph as context, not a tool

Aider sends the full repo map as context. A `QueryGraph` tool would add agent loop overhead. For doc generation (batch processing all domains), including the graph JSON directly in the prompt is simpler and validated by Aider's approach.
