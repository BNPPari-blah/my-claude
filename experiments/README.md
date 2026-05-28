# Experiments

Write-up folder. Each experiment gets one numbered markdown file: `NNN-name.md`.

## Format

```
# Experiment NNN — Name

**Date:** YYYY-MM-DD
**Hypothesis:** what we expected to learn / test
**Setup:** what we built or configured
**Result:** what actually happened (numbers, screenshots, citations)
**Verdict:** ADOPTED / RETIRED / NEEDS-MORE-DATA / PARKED
**Follow-ups:** what's next
```

## Index

Newest first. Add a one-line entry below each new experiment.

- 001 — Opus 4.7 effort-tier bake-off (PARKED — `xhigh` claim disputed by model itself, awaiting ground-truth changelog)

## Source of ideas

Pull next-experiment candidates from the "Worth trying" list in `C:\Users\Jake\Documents\claude-cto\wiki\frontier-capabilities.md`.

Current backlog there:
1. Plugin marketplace audit
2. First custom skill — meta (DONE: `skills/explain-tinkerer/` in this repo is the first one)
3. Subagent verification pattern (DONE in scaffold: `agents/fact-checker.md` is the verifier)
4. Live frontier-briefing artifact (DONE in Cowork: `frontier-briefing` artifact)
5. Long-context experiment — push large corpus into Opus near 1M tokens, measure cost/quality cliff
