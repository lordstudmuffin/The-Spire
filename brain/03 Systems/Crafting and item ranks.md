---
tags: [system]
status: built
updated: 2026-12-08
---
# Crafting and item ranks

**What it is:** Satisfy-style blacksmithing. Every forge rolls a rank. See [[Tower of floors with Satisfy crafting]].

## How it works
- Ranks: **Normal, Rare, Epic, Unique, Legendary, Myth**. Item windows read "RATING: X".
- Smithing level shifts the odds; Forgeborn ([[Hidden classes]]) rolls better.
- **Forging minigame:** weapons and armour take 3 hammer strikes (4 at base ≥ 12) on a heat bar: Perfect / Good / Glance / Miss. Quality (0-100) shifts the rank roll by up to ±3 smithing levels, narrows stats, adds up to +50% smithing EXP; a flawless run is never Normal. The server grades each strike with a ping-bounded window.
- **Durability:** weapons 80, armour 100, +30 per rank. Wear per swing, parry and hit taken. Broken gear adds nothing. Repair at an anvil for Col (3% off per smithing level, max 45%).
- **Request-driven smithing:** Smith Kesra's commission board in Hollowbrook Forge (3 per 6 h shift, cap 3 smiths each, first smith +50%). See [[Life sim]].
- Materials: Iron Ore from veins, hides from boars/wolves, Spirit Shards, Stag Horn etc.

## Open items
- Rank VFX on items (Fable-level shader work).

## Files
- scripts/crafting.gd, forging.gd, durability.gd, ui/forge_widget.gd, life/smithy.gd.

Related: [[Satisfy reference]] · [[Systems]]
