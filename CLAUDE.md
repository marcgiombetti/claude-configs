# Claude Configs Repo

This repo stores CLAUDE.md templates for use with [Claude Code](https://claude.ai/code).

## What is CLAUDE.md?

CLAUDE.md files give Claude Code persistent, scoped instructions. Claude reads them automatically at startup and during directory traversal. Think of them as a `.cursor_rules` or `.editorconfig` — but for AI behavior.

## How Claude Reads Them

Claude Code loads CLAUDE.md files in this order (all are merged):

1. `~/.claude/CLAUDE.md` — user-level, always applied
2. `<project-root>/CLAUDE.md` — project-level
3. `<subdirectory>/CLAUDE.md` — directory-level (loaded when Claude enters that dir)

## Repo Structure

```
global/CLAUDE.md          # Template for ~/.claude/CLAUDE.md
                          # → Universal tone, safety rules, git hygiene

project/CLAUDE.md         # Generic project-level template
                          # → Commands, code style, PR workflow

project/python/CLAUDE.md  # Python-specific additions (layer on top of project/)
project/typescript/CLAUDE.md  # TypeScript/Node-specific additions
```

## How to Use

- **Global rules**: Copy `global/CLAUDE.md` to `~/.claude/CLAUDE.md`. Edit to taste.
- **New project**: Copy `project/CLAUDE.md` to your project root. Fill in the blanks.
- **Stack-specific**: Copy the relevant stack file into your project alongside `project/CLAUDE.md`, or merge them manually.

## Principles Behind These Templates

- **Minimal over exhaustive** — only what Claude would otherwise get wrong
- **Constraints over preferences** — be explicit about what NOT to do
- **Commands over prose** — tell Claude exact commands to run
- **Scoped** — use directory-level files to avoid polluting global behavior
