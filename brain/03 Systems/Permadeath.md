---
tags: [system]
status: built
updated: 2026-12-08
---
# Permadeath

**What it is:** An optional one-life character, like SAO's death game. Decided in [[Permadeath slot]].

## How it works
- Each account: 2 standard slots + 1 permadeath slot. The creator's "Life" card sets it; a second "Begin with one life?" press confirms.
- The server decides falls (Net._srv_fall): writes `fallen`, saves first, releases realm claims and guild roles, announces. The name is refused forever; the slot becomes a memorial; the Monument strikes the name.
- Leaving mid-fight (hit within 10 s) leaves a lingering body for 20 s, so you can't dodge death by disconnecting.
- **Boosts:** more XP, drops, LA fallback, Monument marks. **Penalties:** pricier crystals, faster wear, stall trade split, duels forced to First Strike.

## Open items
- Legacy reward to the account's other characters, party-share bonus split, Hardcore cosmetics, guild-storage split.

## Files
- scripts/permadeath.gd (rules and numbers in its header). Smoke: SMOKE_ONLY=permadeath.

Related: [[Death and respawn]] · [[Systems]]
