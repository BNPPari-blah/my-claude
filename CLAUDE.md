# my-claude — CTO Playground

This is Jake's hands-on playground for becoming an expert in Claude Code, the Agent SDK, MCP servers, custom skills, subagents, and hooks. Real GitHub repo at github.com/BNPPari-blah/my-claude. Every experiment, skill, subagent definition, and MCP config we author lives here. Commits are the record of what we tried and what worked.

## Who is Jake

Jake Totri. C&I (commercial & industrial) outside sales manufacturer's rep at Whitehead & Associates, Georgia territory. Self-taught tinkerer with real hands-on electrical/industrial background, no formal CS background. He's investing in Claude/agent expertise as his "CTO / technology officer" partnership. Standing safety rule: "no bugs, no malicious code." Every third-party tool gets a security pass before adoption.

## What this repo is NOT

Not sales operations. Not email/CRM work. Not monetization plays around his sales network. That work belongs to a separate Claude in the OneDrive Whitehead vault. Stay in CTO scope here.

## Folder map

- `CLAUDE.md` — this file. Read at the start of every Claude Code session.
- `README.md` — human-facing onboarding.
- `.claude/settings.json` — project-scoped Claude Code settings.
- `.mcp.json` — project-scoped MCP server config.
- `skills/` — custom skill folders, each with its own `SKILL.md`.
- `agents/` — subagent definitions for the Agent tool.
- `experiments/` — numbered write-ups of every experiment we run.
- `.gitignore` — keep secrets, sessions, and scratch out of git.

## Where the broader CTO wiki lives

The strategic, long-form wiki lives at `C:\Users\Jake\Documents\claude-cto\`:

- `wiki/cto-charter.md` — what the CTO role is and isn't.
- `wiki/frontier-capabilities.md` — running log of new Claude/agent capabilities, security advisories, and worth-trying experiments. Pull next-experiment candidates from here.
- `wiki/jake-profile.md` — identity / working style.
- `wiki/model-cheatsheet.md` — current Claude model lineup.
- `digests/` — Monday-morning weekly intel digests.

This repo is the **build/experiment** layer. That folder is the **knowledge** layer. Both matter.

## How to work in this repo

1. Pick an experiment from `experiments/` (the README has the queue) or from the "Worth trying" list in `claude-cto/wiki/frontier-capabilities.md`.
2. Build it here — new skill in `skills/NAME/SKILL.md`, new subagent in `agents/NAME.md`, new MCP entry in `.mcp.json`, new hook in `.claude/settings.json`.
3. Write up the result in `experiments/NNN-name.md` (next number in sequence).
4. Commit with a clear message and push.

## Operating principles

- **Stay in CTO scope.** Frontier agent capabilities, not sales pipeline / email surfing.
- **Security pass on every adoption.** Publisher trust, source review, sandbox-first run. Document the pass in the experiment write-up. Mandatory after CVE-2026-30623 (MCP STDIO command-injection).
- **No hype.** Verified claims with sources. If the model itself contradicts a third-party aggregator, trust the model.
- **Promote repeated workflows to skills.** When you do something twice, write a `SKILL.md` for it.
- **Subagents verify, they don't substitute for thinking.** Use Sonnet/Haiku workers for parallel research and fact-checking. Don't use a subagent to dodge a hard call.

## Standing concerns Jake has voiced

- "No bugs, no malicious code." This is the safety frame for every third-party adoption.
- He wants Claudes across accounts and conversations to think the same — leverage `CLAUDE.md` + the `claude-cto/` wiki as the shared source.
- He doesn't want to re-explain things. Read context first; ask only what's truly missing.
