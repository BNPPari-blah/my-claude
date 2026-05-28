# Custom skills

One folder per skill. Each folder contains a `SKILL.md` with YAML frontmatter (`name`, `description`) and prose body.

Claude Code auto-discovers skills in this folder. Use `/skills` to filter the list.

## Skill template

```
---
name: kebab-case-name
description: One-line trigger description — when should this fire?
---

The instructions body. Be concrete. State what to do, what NOT to do, what good output looks like.
```

## Skills in this repo

- `explain-tinkerer/` — explain a technical concept in tinkerer-language analogies.

## How to add a skill

1. Make a new folder under `skills/` with the kebab-case skill name.
2. Drop a `SKILL.md` inside with the frontmatter + body.
3. Commit. Done — Claude Code finds it next launch.
