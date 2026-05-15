# [Project Name]

[One-line description]

## Quick Start

1. Replace `[Project Name]` in `CLAUDE.md` and this README.
2. Add project-specific sections to `CLAUDE.md` below the boilerplate.
3. Start a Claude Code session — it will default to Auto mode.

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI agent instructions (Boris Cherny principles) |
| `.claude/settings.json` | Auto mode + safe allowlist |
| `docs/CLAUDE_LESSONS.md` | Lesson capture for AI workflow improvements |
| `docs/tasks/todo.md` | Active task backlog |

## Claude Code Modes

- **Auto** (default): Safe actions proceed without prompts. Destructive actions still blocked.
- **Plan**: Required for 3+ step tasks or architectural changes.
- **Ask**: Manual fallback for one-off dangerous operations.

Press `Shift+Tab` during a session to cycle modes.

## Customization Checklist

- [ ] Replace `[Project Name]` and `[One-line description]` in `CLAUDE.md`
- [ ] Replace `[Project Name]` and `[One-line description]` in `README.md`
- [ ] Add tech stack notes to `CLAUDE.md` Section 4+
- [ ] Add project-specific conventions or architecture rules to `CLAUDE.md`
- [ ] Review and expand `.claude/settings.json` allowlist for your tools
