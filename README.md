# safe-git-operations

Operational-safety supplement for Claude Code and pi coding agents. Covers four git pitfalls that general workflow skills (e.g., `netresearch/git-workflow-skill`) don't address directly but that cause cascading recovery cycles in agent sessions.

## What it covers

1. **Pre-reset state check** — run `git log --oneline` before any `git reset` (prevents `HEAD~3` ambiguous-argument errors)
2. **No catchall staging without verification** — `git status --short` before `git add -A`/`.`/`-a` (prevents committing build artifacts)
3. **`git check-ignore -v` for gitignore debugging** — replaces trial-and-error toggling of trailing slashes (the actual bug is usually path placement, not slash syntax)
4. **Bulk git commands for bulk situations** — `git rm -r --cached <dir>` once, not per-file (prevents O(n) cleanup loops)

## Origin

Derived from observed failure patterns in a real pi coding-agent session on 2026-04-22 (a 4-hour session that stalled on git cleanup) and validated against an Opus 4.7 gold-standard analysis. See `pi-watchdog` project for the analysis.

## Install (pi)

Add the skills path to `~/.pi/agent/settings.json`:

```json
"skills": [
  ...,
  "/Users/kjetilge/Developer/claude-plugins/safe-git-operations/skills"
]
```

Restart pi.

## Install (Claude Code)

Via marketplace (once published):

```
/plugin marketplace add Paretofilm/claude-marketplace
/plugin install safe-git-operations@paretofilm-plugins
```

Or during development — add to the plugins registry your platform uses.

## Complements

- [`netresearch/git-workflow-skill`](https://github.com/netresearch/git-workflow-skill) — broader workflow skill (branching, commits, PR flow, CI/CD)

Install both for the full picture: `git-workflow` for how to work professionally with git, `safe-git-operations` for what not to do when it's risky.

## License

MIT
