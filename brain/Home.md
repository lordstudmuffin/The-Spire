---
tags: [home, index]
updated: 2026-12-08
---
# 🗼 The Spire: project brain

The single source of truth for **what we know** about The Spire: Kyle's rules, decisions and why, how each system works, the world, research, and what's next. Code lives in the repo; knowledge lives here.

> **Agents:** read [[_How to use this brain]] first. Every change you make to the game updates this brain in the same PR.

## Start here
- [[Vision]] · [[Kyle's rules]] · [[Working with Kyle]]
- [[Backlog]] · [[Roadmap]] · [[Changelog]]
- [[Architecture]] · [[Testing]] · [[Gotchas]] · [[Git and GitHub]]

## Current state (update this block when it changes)
- **Scope:** Floor 1 only. Floor 2 (Mirewood) is frozen. See [[Floor 1 only]].
- **Build:** `main` has the post-playtest round (wider Floor 1 with hills, dedicated servers, combat rework). Last code commit 2026-10-26.
- **Waiting on:** Kyle's next playtest feedback and FPS numbers on his RTX 5070. See [[Playtest 1 (2026-10-26)]].
- **Next up:** top of [[Backlog]].

## Map of the brain
| Folder | What's in it |
|---|---|
| 00 Overview | [[Vision]], [[Glossary]] |
| 01 Kyle | [[Kyle's rules]], [[Working with Kyle]] |
| 02 Decisions | One dated note per decision, with the why. Index: [[Decisions]] |
| 03 Systems | How each game system works. Index: [[Systems]] |
| 04 World | Floor 1 places, NPCs, monsters, the boss. Index: [[World]] |
| 05 Lore research | [[Aincrad reference]], [[Satisfy reference]], [[IP name rules]] |
| 06 Art and Audio | [[Visual bar and presets]], [[Art pipeline and assets]], [[Audio]], [[Shaders and VFX]] |
| 07 Tech | [[Architecture]], [[Testing]], [[Gotchas]], [[Git and GitHub]], [[Dedicated servers]] |
| 08 Backlog | [[Backlog]], [[Roadmap]] |
| 09 Playtests | [[Playtest 1 (2026-10-26)]] |
| 10 Log | [[Changelog]] |
| Templates | Decision, system and playtest templates |

## Related docs outside the brain
- `HANDOFF.md` (repo root): deep technical handoff, file-level detail and per-round status. The brain links to it rather than copying it.
- `CLAUDE.md` (repo root): the short rule card for Claude Code.
- `docs/` (repo): REALM_DB, HIDDEN_CLASSES, DEDICATED_SERVER, FLOOR1_PRIORITY_FEATURES.
- World bible (Claude Doc): https://claude.ai/artifact/5GsS4qMokDaaVuph1MsvsP
- Engine report: https://claude.ai/artifact/G49mnSfgLgmzKgxSgCRtzg
