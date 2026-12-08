---
tags: [system]
status: built
updated: 2026-12-08
---
# Death and respawn

**What it is:** What happens when a normal character dies. Decided in [[Death penalty without level loss]].

## How it works
- Polygon-shatter death, grey "YOU ARE DEAD" countdown, respawn. Other players see the shatter.
- Penalty: lose 10% of the current level's EXP requirement (never a level) and 10% durability on equipped gear. Death screen shows "EXP -N · GEAR DURABILITY -10%".
- Server applies it in Net.srv_damage; DEATH_GRACE on the client.

Related: [[Permadeath]], [[Shaders and VFX]] · [[Systems]]
