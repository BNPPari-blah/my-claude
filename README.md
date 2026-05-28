# my-claude

Jake's hands-on playground for Claude Code, MCP, custom skills, and agents.

## What this is

A real, version-controlled lab. Custom skills, subagent definitions, MCP configs, hooks, and experiment write-ups live here. If you're a Claude Code session landing in this repo, read `CLAUDE.md` first — it's the context file.

## Quick start

```
# Install Claude Code (one-time)
npm install -g @anthropic-ai/claude-code

# Clone this repo
git clone https://github.com/BNPPari-blah/my-claude.git
cd my-claude

# Launch Claude Code in the repo
claude
```

Claude Code picks up `CLAUDE.md` automatically on launch.

## Folder map

- `CLAUDE.md` — project context Claude Code reads every launch.
- `.claude/settings.json` — project-scoped settings (permissions, defaults).
- `.mcp.json` — MCP server config for this project.
- `skills/` — custom skills (one folder per skill, each with `SKILL.md`).
- `agents/` — subagent definitions.
- `experiments/` — write-ups of every experiment, numbered.

## The wider CTO workspace

The strategic wiki, weekly digests, and longer references live at `C:\Users\Jake\Documents\claude-cto\`. This repo is the build/experiment layer; that folder is the knowledge layer.

## Standing safety rule

No bugs, no malicious code. Every third-party MCP, skill, or plugin gets a security pass before adoption — publisher, source, permissions, sandbox-first. See `CLAUDE.md` for details.
