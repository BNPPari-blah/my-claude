# Experiment 001 — Opus 4.7 effort-tier bake-off

**Date:** 2026-05-28
**Hypothesis:** A new `xhigh` reasoning-effort tier exists on Opus 4.7 (per third-party release-notes aggregator releasebot.io) and outperforms `high` on CTO-grade planning tasks. We'd switch CTO planning work to `xhigh` if the bake-off shows a quality lift worth the cost.

## Status: DISPUTED upfront

When Jake first ran Claude Code v2.1.137 and asked: *"What model are you running and what effort levels do you support?"* — Claude Code's own answer was:

> I don't have user-facing 'low/medium/high' reasoning effort levels like some other models expose — thinking depth is managed internally.

That contradicts the wiki entry that originally cited releasebot.io. Most likely the aggregator crossed wires with OpenAI's `low/medium/high` effort scheme on the o-series. The model in front of Jake is the authoritative source on its own capabilities.

## Next step

Run `/release-notes` inside Claude Code and copy the actual canonical changelog into this file. If the official changelog confirms no user-facing effort tier on Opus 4.7, mark the wiki entry RETIRED and close this experiment.

If the changelog reveals there IS an effort tier and the model just isn't aware of its own knob (which happens occasionally), reopen with a bake-off setup.

## Verdict

PARKED until ground-truth confirmation via Claude Code release notes.

## Follow-ups

- Replace the wiki's reliance on releasebot.io with primary-source citations (anthropic.com, code.claude.com docs, github changelog).
- Add a standing rule: third-party release-notes aggregators are leads, not facts. Always verify against the official changelog before recording in the wiki.
