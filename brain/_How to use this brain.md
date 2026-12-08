---
tags: [meta, rules]
updated: 2026-12-08
---
# How to use this brain (rules for every agent)

Kyle's rule (2026-12-08): **every thread, the coordinator and local Claude Code use this vault as the project brain and keep it updated as work happens.** See [[Obsidian brain in the repo]].

## Before you work
1. `git pull`, then read [[Home]], [[Kyle's rules]] and the notes for the area you're touching (system, world, tech).
2. Trust the brain over memory or old thread summaries. If the code disagrees with a note, fix the note.

## As part of every change (same PR as the code)
- **Decision made** (by Kyle, or a design call): new note in `02 Decisions/` from [[Decision template]], named by a short title (the date goes in frontmatter and in the [[Decisions]] index). Say who decided, what, why, and what it rules out. Link it from [[Decisions]] and the affected system note.
- **System built or changed:** update its note in `03 Systems/` (what it does, key numbers, files, status). New system → [[System template]] + a line in [[Systems]].
- **World content** (place, NPC, mob, quest): update the right `04 World/` note.
- **Backlog:** tick off or add items in [[Backlog]]. Tag each item Opus or Fable-level with the reason.
- **Changelog:** add one line at the top of [[Changelog]]: `- YYYY-MM-DD: area: what changed (PR #n)`.
- **Playtest feedback from Kyle:** a note in `09 Playtests/` from [[Playtest template]], quoting his words.
- **Home:** keep the "Current state" block true.

## Style
- Short bullets, plain words. Facts and decisions, not essays.
- Quote Kyle's own words for his rules and requests, with the date.
- Use double-bracket wikilinks between notes; every note links back to its index or [[Home]].
- Frontmatter on every note: `tags` and `updated: YYYY-MM-DD`.
- Don't duplicate HANDOFF.md's file-level detail; link to it (`HANDOFF.md`, section name).
- Don't delete history. Mark old decisions `status: superseded` and link the new one.
- No secrets, tokens, passwords or keys. No ripped assets in `attachments/`.
- Keep IP names out of the game, but they are fine here in research notes (they never ship).

## Mechanics
- The vault is `brain/` in the repo. Cloud threads edit it through git; Kyle opens `Documents\the-spire\brain` in Obsidian ("Open folder as vault").
- `brain/.gdignore` keeps Godot from importing it. Obsidian's workspace and cache files are git-ignored.
- Images go in `brain/attachments/` (Obsidian puts pasted images there).
- Kyle's personal vault (Robert's Vault) has a short "The Spire" project note that points here. When his PC is reachable, also add a line to that vault's `Log.md`.
