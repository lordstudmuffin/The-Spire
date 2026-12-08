# The Spire

Standalone 3D multiplayer anime life RPG in Godot 4 (target 4.3, also green on 4.7.2). Not Roblox. Players create a character and live in a floating tower of floors: combat with parry, Sword Arts, bosses with Last Attack bonuses, forging (ranks Normal to Myth, hidden classes), and a life sim (fishing, cooking, farming, stalls, guilds, a cottage, a tavern, a village forge). Multiplayer is server-authoritative ENet, with one server per floor. Inspired by Peroxide (Roblox), Aincrad-style floors and Satisfy-style crafting.

**Project brain: `brain/` (an Obsidian vault) is the source of truth for project knowledge**: Kyle's rules, decisions and why, how each system works, the world, research, backlog and changelog. Start at `brain/Home.md`, then read `brain/_How to use this brain.md`. **HANDOFF.md** stays as the deep technical handoff (file-level architecture, gotchas, harness flags, per-round status).

## Brain rule (Kyle, 2026-12-08)
Every thread, the coordinator and local Claude Code use the brain and keep it updated as work happens:
- **Before working:** read `brain/Home.md`, `brain/01 Kyle/Kyle's rules.md` and the notes for the area you're touching.
- **As part of every change, in the same PR:** record decisions in `brain/02 Decisions/` (and its index), update the affected `brain/03 Systems/` or `brain/04 World/` note, tick or add items in `brain/08 Backlog/Backlog.md`, and add one line to `brain/10 Log/Changelog.md`. Kyle's playtest feedback goes in `brain/09 Playtests/`. Keep the "Current state" block on Home true.
- On Kyle's PC, also add a line to his personal vault's `Log.md` (Documents\Robert's Vault) when you change the brain.

## Standing rules from Kyle (the owner)
- **Floor 1 only** until Kyle says it is complete. Floor 2 (Mirewood) is frozen.
- **Accuracy:** follow Aincrad (floors, Sword Arts, Last Attack, permadeath) and Satisfy (crafting ranks, hidden classes, request-driven smithing) as closely as is reasonable. Never use their IP names (SAO, Aincrad, Kirito, Asuna, Overgeared, Satisfy, Grid, Pagma) in code, assets or screenshots. Use only original, synthesized or CC0 art and sound; never ripped assets.
- **Visual bar:** it must look like a professionally made game. Placeholder-looking UI is not accepted. Use the Low/Medium/High/Ultra presets, with Ultra tuned for an RTX 5070.
- **Self-sufficiency:** don't bother Kyle with things you can solve. Check, retry and work around problems first. Ask only when a decision is genuinely his.
- **Model routing:** Opus does most of the work. Use Fable only for the hard, high-stakes parts (new netcode or architecture, anti-cheat designs, hard-to-undo data formats). These are marked "Fable-level" in the HANDOFF backlog. Cost matters.
- **Git:** commits are authored as Kyle, with no Claude co-author trailers and no model names:
  `git -c user.name=lordstudmuffin -c user.email=289346469+lordstudmuffin@users.noreply.github.com commit`

## Sync rule (cloud threads push to this repo too)
1. `git pull` before you start working.
2. Make small, focused commits and push them soon. Don't sit on a big local diff.
3. If a pull conflicts, keep both sides' intent and re-run the smoke test before you push.
4. scripts/asset_lib.gd: patch it additively only.

## Run and test
```
# after a fresh clone, or after adding a class_name file (slow the first time)
godot --headless --path . --import

# logic smoke test: expect "== Done: 0 failure(s)" and no "SCRIPT ERROR"
godot --headless --path . res://scenes/smoke_test.tscn
#   SMOKE_ONLY=boss|labyrinth|classes|duels|permadeath runs one block

# play: open project.godot in the Godot 4.3 editor and press F5 (main menu)

# multiplayer is dedicated-server only (players can't host): run a headless server,
# then Play Online -> "Local Test Realm" (config/servers.json). See docs/DEDICATED_SERVER.md.
godot --headless --path . -- --server --port 4381 --report
godot --path . -- --join 127.0.0.1 --port 4381 --name Someone
```
"Parameter m is null" spam, ALSA errors and "resources still in use" at exit are harmless headless noise.
