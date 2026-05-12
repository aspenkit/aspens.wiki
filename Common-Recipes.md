# Common Recipes

## Refresh all skills (no git diff needed)

Review every skill against the current codebase. Useful after large refactors or when skills have drifted:

```bash
aspens doc sync . --refresh
aspens doc sync . --refresh --dry-run  # preview first
```

Existing repos should run this once after upgrading to `0.8.0` so generated docs pick up the `triggers:` frontmatter migration and the language-agnostic `code-map.md` format.

## Create a custom skill

Scaffold a skill for team conventions, workflows, or processes:

```bash
aspens add skill ui-conventions          # blank scaffold — edit manually
aspens add skill release --from dev/release.md  # generate from a reference doc
aspens add skill --list                  # show existing skills
```

## Regenerate just CLAUDE.md + base skill

If CLAUDE.md didn't generate or you want to refresh the base context:

```bash
aspens doc init . --strategy rewrite --mode base-only
```

For Codex-targeted repos:

```bash
aspens doc init . --strategy rewrite --mode base-only --target codex
```

## Generate skills for a large repo

Use chunked mode to avoid timeouts — generates one domain at a time:

```bash
aspens doc init . --mode chunked --timeout 600
```

Generate for all supported targets in one pass:

```bash
aspens doc init . --mode chunked --target all
```

## Generate skills for specific domains only

Interactive domain picker:

```bash
aspens doc init .
# Select "Pick specific domains" when prompted
```

Or via CLI flags (skips prompts, good for CI):

```bash
aspens doc init . --mode chunked --domains "auth,billing,orders"
```

## Preview without writing files

```bash
aspens doc init . --dry-run
aspens doc sync . --dry-run
```

## Use a cheaper/faster model

```bash
aspens doc init . --model haiku        # cheaper, faster
aspens doc init . --model sonnet       # balanced
aspens doc init . --model opus         # highest quality
```

## Generate Codex-native docs

```bash
aspens doc init . --target codex
aspens doc sync . --target codex
```

This writes Codex-oriented output such as `.agents/skills/` and `AGENTS.md` instead of only Claude-native files.

## Update skills after recent commits

```bash
aspens doc sync .                      # last commit only
aspens doc sync . --commits 5          # last 5 commits
```

## Handle large commits (interactive file picker)

When a commit diff exceeds 80k characters, `doc sync` shows an interactive picker so you can choose which files Claude analyzes. Skill-relevant files are pre-selected — deselect large planning docs or data files to save time and tokens:

```bash
aspens doc sync . --commits 1
# → "Large diff (89k chars) — select which files Claude should analyze:"
# ◉ src/billing/invoice.py     skill-relevant
# ◉ src/billing/payment.py     skill-relevant
# ○ docs/architecture.md
# ○ docs/migration-plan.md
```

The picker only appears in an interactive terminal. The background post-commit hook auto-prioritizes skill-relevant files without prompting.

## Set a persistent timeout (slow connections)

If Claude times out on large syncs, set `ASPENS_TIMEOUT` in your shell profile instead of passing `--timeout` every time:

```bash
# ~/.zshrc or ~/.bashrc
export ASPENS_TIMEOUT=900   # 15 minutes
```

Applies to `doc sync`, `doc init`, and `customize`. The `--timeout` flag still overrides it per run.

## Auto-update on every commit

```bash
aspens doc sync . --install-hook
```

This installs a git post-commit hook. Every commit triggers a skill update automatically.

## Start fresh (ignore existing skills)

```bash
aspens doc init . --strategy rewrite
```

## Keep existing skills, only add new domains

```bash
aspens doc init . --strategy skip
```

## See what aspens detects about your repo

```bash
aspens scan .           # human-readable
aspens scan . --json    # machine-readable
```

## Add AI agents without generating skills

```bash
aspens add agent --list          # browse available agents
aspens add agent all             # add all 11 agents
aspens add agent code-reviewer   # add a specific one
aspens customize agents          # inject your project context into them
```

## Use the plan + execute agents for complex tasks

For structured task breakdown and iterative execution:

```bash
aspens add agent plan      # strategic planning with phased breakdown
aspens add agent execute   # iterative execution with verification
```

The `plan` agent creates actionable plans with phased tasks and acceptance criteria. The `execute` agent carries out the plan iteratively, verifying each phase before proceeding. Works well for large refactors, migrations, or multi-step features.

## Remove graph artifacts from a repo

If you no longer want the import graph cache:

```bash
aspens doc graph --remove
```

Removes `graph.json`, `graph-index.json`, and `code-map.md` from `.claude/`.
