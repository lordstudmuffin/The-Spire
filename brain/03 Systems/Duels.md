---
tags: [system]
status: built
updated: 2026-12-08
---
# Duels

**What it is:** Consensual PvP, modelled on the source's duel modes.

## How it works
- `/duel Name [first|half|full]`: First Strike / Half Loss / Total Loss. Accept / decline / yield.
- 60 s countdown, then server-validated hits with a 0.25 s PvP telegraph; parry and guard work.
- Allowed anywhere, including Inner Areas (the one way to deal damage in town).
- Forfeit at 40 m, disconnect, death to a mob or yield. Permadeath characters are forced to First Strike.

## Files
- scripts/duels.gd. Smoke: SMOKE_ONLY=duels.

Related: [[Combat and parry]] · [[Systems]]
