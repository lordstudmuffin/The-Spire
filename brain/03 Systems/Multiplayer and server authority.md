---
tags: [system]
status: built
updated: 2026-12-08
---
# Multiplayer and server authority

**What it is:** Server-authoritative ENet multiplayer, one server per floor, dedicated servers only.

## How it works
- Client calls `Net.request_action(kind, payload)` → server validates and runs it on the character's record → patch back to the client. The client never writes progress.
- Server owns level/XP/stats, Col, items, crafting rolls, quests, HP/death, loot, life actions, realm claims. Movement validated with a token bucket (kick after 6 corrections in 10 s). Snapshots are audit only.
- Join handshake: version check (Net.GAME_VERSION), character sanitising, per-character token.
- Records: user://server_db/<hash>.json per character. Realm DB for shared claims ([[Realm DB defaults for scarce content]]).
- Players never host: [[Dedicated servers only]]. Realm browser on the main menu.
- Cheat bot (`--cheat`) gets its forged requests refused.

## Open items
- Accounts and floor transfer between servers (Fable-level).
- Join race seen once, not reproduced (watch soaks).
- Fully server-simulated movement.

## Files
- autoload/net.gd, scripts/record_state.gd, scripts/realm_db.gd. See [[Dedicated servers]], [[Architecture]].

Related: [[Systems]]
