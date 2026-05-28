# Subagents

Subagent definitions. Each `.md` file is one subagent that can be spawned via Claude Code's Agent tool.

Subagents have their own context window and can run cheaper models (Sonnet, Haiku) to do focused work in parallel with the main Opus session.

## Agent template

```
---
name: kebab-case-name
description: When should this agent be spawned? Be specific.
model: opus | sonnet | haiku
---

The system prompt for this subagent. Describe role, process, output format. Be terse.
```

## Agents in this repo

- `fact-checker.md` — independent fact verification on briefings and digests.

## Pattern: Opus orchestrator + Sonnet verifier

For research/briefing work, the standard pattern is: Opus writes the briefing, a Sonnet subagent independently fact-checks the claims, Opus reviews and resolves. Used to catch hallucinations and stale facts before delivery.
