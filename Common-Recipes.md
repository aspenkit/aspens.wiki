# Common Recipes

## Regenerate just CLAUDE.md + base skill

If CLAUDE.md didn't generate or you want to refresh the base context:

```bash
aspens doc init . --strategy rewrite --mode base-only
```

## Generate skills for a large repo

Use chunked mode to avoid timeouts — generates one domain at a time:

```bash
aspens doc init . --mode chunked --timeout 600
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

## Update skills after recent commits

```bash
aspens doc sync .                      # last commit only
aspens doc sync . --commits 5          # last 5 commits
```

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
aspens add agent all             # add all 9 agents
aspens add agent code-reviewer   # add a specific one
aspens customize agents          # inject your project context into them
```
