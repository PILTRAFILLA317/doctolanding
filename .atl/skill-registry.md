# Skill Registry — doctolanding

Generated: 2026-03-31

## User Skills

| Skill | Trigger |
|-------|---------|
| `go-testing` | Writing Go tests, Bubbletea TUI testing, teatest, adding test coverage |
| `skill-creator` | Creating new AI skills, add agent instructions, document patterns for AI |
| `judgment-day` | "judgment day", "judgment-day", "dual review", "doble review", "juzgar" |
| `branch-pr` | Creating a pull request, opening a PR, preparing changes for review |
| `issue-creation` | Creating a GitHub issue, reporting a bug, requesting a feature |

## Project Conventions

No project-level CLAUDE.md or agents.md found in project root.

## Compact Rules

### go-testing
- Apply Go table-driven test patterns
- Use teatest for Bubbletea TUI components
- Golden file testing for snapshots

### judgment-day
- Launch two independent blind judge sub-agents simultaneously
- Synthesize findings, apply fixes, re-judge until both pass (max 2 iterations)

### branch-pr
- Follow issue-first enforcement: PR must reference an existing issue
- Use conventional commits in PR title

### issue-creation
- Create issue before any PR
- Include reproduction steps for bugs, acceptance criteria for features
