---
tags: [tech, testing]
updated: 2026-12-08
---
# Testing

```
# after a fresh clone or a new class_name file (slow: 20-30 min with all packs)
godot --headless --path . --import

# logic smoke test: expect "== Done: 0 failure(s)" and no "SCRIPT ERROR"
godot --headless --path . res://scenes/smoke_test.tscn
#   SMOKE_ONLY=boss|labyrinth|classes|duels|permadeath runs one block

# multiplayer soak
godot --headless --path . -- --server --port 4381 --report
godot --headless --path . -- --join 127.0.0.1 --port 4381 --name BotA --bot [--party] [--cheat] --report
```
- Smoke had 819 checks, 0 failures at the playtest build (3e543aa).
- Screenshot harness: `scenes/screenshot.tscn` with `--shot`, `--scene`, `--open`, `--combat-demo`, `--preset` (full flag list in HANDOFF.md). Shots go to /mnt/project-files/anime-rpg-shots/.
- Harmless headless noise: "Parameter m is null", ALSA errors, "resources still in use".
- On Windows, run the smoke with Start-Process and a timeout (a parse error makes it hang).

Back to [[Home]]
