---
tags: [system]
status: built
updated: 2026-12-08
---
# Last Attack

**What it is:** The player who lands the final blow on a boss or elite gets a bonus, as in Aincrad.

## How it works
- World._grant_last_attack(killer, la, foe). A limited item while its slots last (see [[Limited content]]), otherwise fallback EXP/Col/mats.
- Floor 1 bonuses: Guardian → **Mantle of the First Floor** (cap 1, realm-announced); Kobold Sergeant → Sergeant's Cleaver (cap 3); Greytusk the Old Boar → Greytusk Hide Vest (cap 3).
- Any mob data with "la" gets it. Told to the killer's party; LastAttackBanner on the HUD.

Related: [[Vargash the Kobold Warlord]], [[Monsters]] · [[Systems]]
