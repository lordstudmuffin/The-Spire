---
tags: [tech]
updated: 2026-12-08
---
# Architecture

One-screen summary. File-level detail: `HANDOFF.md` → "Architecture in one screen".

- **Boot/menus:** main_menu, character_creator, settings_panel, loading_screen. 3 save slots (SaveSystem format 3, user://save_N.json).
- **Autoloads:** game_state (player state, quests, inventory, apply_patch), net (ENet, auth, records, parties, actions), settings, audio, input_setup (input map, remap, rumble).
- **World:** world.gd (floor build, NPC talk, srv_action), world_art.gd (terrain, sky, materials), world_props.gd, day_night.gd, floor1_landmarks.gd.
- **Characters:** player.gd, vrm_character.gd, npc.gd. Headless never loads VRM.
- **Enemies:** enemy.gd, boss_brain.gd, mob_dress.gd, mesh_merge.gd.
- **Server authority:** Net.request_action → world.srv_action → RecordState → net_apply → GameState.apply_patch. See [[Multiplayer and server authority]].
- **UI:** hud.gd, ui_theme.gd, scripts/ui/*.
- **Life:** scripts/life/*. **Shaders:** shaders/*.
- Everything is built in code; .tscn files are thin.

Back to [[Home]]
