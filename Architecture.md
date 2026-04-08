# Architecture

## Project Structure

```
aspens/
  bin/cli.js              # Entry point — Commander CLI setup
  src/
    commands/
      scan.js             # aspens scan — tech stack + graph display
      doc-init.js         # aspens doc init — 3-layer pipeline
      doc-sync.js         # aspens doc sync — orchestration + refresh mode
      doc-graph.js        # aspens doc graph — standalone graph rebuild
      add.js              # aspens add — templates + custom skills
      customize.js        # aspens customize — inject project context into agents
    lib/
      scanner.js          # Layer 1 — deterministic repo scanner (languages, frameworks, domains, health)
      graph-builder.js    # Layer 1 — import graph construction, file metrics, clustering
      graph-persistence.js # Graph serialization, subgraph extraction, code-map, graph-index
      context-builder.js  # Assembles repo context for generation prompts
      runner.js           # Claude/Codex CLI wrappers, stream parsing, output extraction
      skill-writer.js     # Writes skill files, generates skill-rules.json, merges settings
      skill-reader.js     # Parses skill files, frontmatter, activation patterns, matching
      git-helpers.js      # Git repo detection, diff, log, changed files (execFileSync)
      diff-helpers.js     # Diff prioritization, truncation, file selection
      git-hook.js         # Post-commit hook install/remove
      timeout.js          # Timeout resolution (flag > env var > fallback)
      errors.js           # CliError class
    prompts/
      discover-domains.md      # Layer 2 — domain discovery agent prompt
      discover-architecture.md # Layer 2 — architecture analysis agent prompt
      doc-init.md              # Layer 3 — skill generation prompt
      doc-init-domain.md       # Layer 3 — per-domain skill generation
      doc-init-claudemd.md     # Layer 3 — orientation doc generation
      doc-sync.md              # Doc sync prompt
      customize-agents.md      # Agent customization prompt
      partials/                # Shared format specs (skill-format.md, examples.md)
    templates/
      agents/             # 11 bundled AI agents (plan, execute, code-reviewer, etc.)
      commands/            # Slash commands (dev-docs, dev-docs-update)
      hooks/               # Git hooks (skill-activation, post-tool-use-tracker)
  tests/                   # Vitest test files
```

## Data Flow

```
scanRepo()          → { languages, frameworks, domains, entryPoints, size, health }
     ↓
buildRepoGraph()    → { files, edges, ranked, hubs, clusters, hotspots, stats }
     ↓
runDiscovery()      → discoveryFindings (architecture + domains as structured text)
     ↓
generateChunked()   → skill files (base → domains in parallel → CLAUDE.md)
     ↓
writeSkillFiles()   → .claude/skills/**/*.md + CLAUDE.md
```

## Key Dependencies

| Package | Purpose | Size |
|---------|---------|------|
| `es-module-lexer` | Parse JS/TS import/export statements (WASM) | ~50KB |
| `commander` | CLI framework | ~50KB |
| `@clack/prompts` | Interactive terminal prompts | ~30KB |
| `picocolors` | Terminal color output | ~3KB |

Runtime dependency on either `claude` CLI or `codex` CLI for LLM operations, depending on the selected backend.

## Import Graph Builder

The graph builder (`src/lib/graph-builder.js`) is the core innovation of v0.2.0.

### What it parses

- **JS/TS** — `es-module-lexer` extracts static imports, dynamic imports, re-exports, type-only imports, star exports. Handles `.js`, `.ts`, `.tsx`, `.jsx`, `.mjs`.
- **Python** — Regex-based. Parses `import X`, `from X import Y`, `from .X import Y`, `from ..X import Y`. Strips triple-quoted strings to avoid matching imports in docstrings.

### Import resolution

1. **Relative imports** (`./foo`, `../bar`) — tries extensions (.js, .ts, .tsx, .jsx, .mjs), then index files (./foo/index.ts)
2. **Path aliases** (`@/components/Button`) — reads `tsconfig.json` / `jsconfig.json` `compilerOptions.paths`. Searches repo root AND subdirectories (frontend/, apps/*, packages/*) for tsconfig files. Resolves relative to the tsconfig's directory.
3. **Python relative** (`.utils`, `..models`) — dot-counting for parent traversal, module path to filesystem path
4. **Python absolute** (`app.services.db`) — tries from multiple roots: repo root + detected Python package roots (directories containing pyproject.toml, setup.py, __init__.py, or app/)

### File priority formula

```
priority = fanIn * 3.0          # how many files depend on this one
         + exportCount * 1.5    # how many things it exports
         + isEntryPoint * 10.0  # main.ts, index.ts, etc.
         + gitChurn * 2.0       # changes in last 6 months
         + 1/(depth+1) * 1.0    # shallower = more architectural
```

### Domain clustering

Connected components via BFS on the undirected import graph. Files that import each other (directly or transitively) land in the same cluster. Each cluster is labeled by its primary directory.

Inter-cluster coupling is computed as the count of cross-cluster import edges.

## Parallel Execution

### Layer 2 — Discovery (2 agents)

```javascript
const [domainsResult, archResult] = await Promise.all([
  runClaude(discoverDomainsPrompt, ...),
  runClaude(discoverArchitecturePrompt, ...),
]);
```

Both discovery runs receive the same graph context. Domain discovery is faster (focused task). Architecture analysis is deeper (reads hub files). Results are merged.

### Layer 3 — Skill Generation (batches of 3)

```javascript
const PARALLEL_LIMIT = 3;
for (let i = 0; i < domains.length; i += PARALLEL_LIMIT) {
  const batch = domains.slice(i, i + PARALLEL_LIMIT);
  const results = await Promise.all(batch.map(domain => runClaude(...)));
}
```

Base skill is always sequential (generated first, feeds into domain prompts). The target orientation doc (`CLAUDE.md` or `AGENTS.md`) is always last.

## Runner Architecture

`runner.js` wraps the selected backend CLI:

```
claude -p "prompt" --allowedTools Read,Glob,Grep --output-format stream-json
codex exec --json --sandbox read-only --ask-for-approval never --ephemeral
```

- Streams/parses structured output for token usage and content extraction
- Auto-scales timeout based on repo size (small: 120s, medium: 300s, large: 600s, very-large: 900s)
- Normalizes backend output into a shared `{ text, usage }` interface
- Enforces target-aware path safety for `.claude/`, `.agents/skills/`, `.codex/`, `CLAUDE.md`, and `AGENTS.md`
