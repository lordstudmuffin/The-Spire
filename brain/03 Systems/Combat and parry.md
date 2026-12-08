---
tags: [system]
status: built
updated: 2026-12-08
---
# Combat and parry

**What it is:** Real-time third-person sword combat built around reading telegraphs and parrying, after the Roblox game Sword Art Eternity. Decided in [[Parry combat like Sword Art Eternity]].

## How it works
- Left click attacks: 3-hit combo with a server-validated finisher.
- **Parry** (F / RMB, pad R3): tap as a hit lands. PERFECT tier in the first 0.09 s; window 0.22 s plus online latency allowance; server late-press grace RTT + 40 ms (60-260 ms); whiff cooldown 0.7 s.
- **Guard:** hold parry. 30% chip damage, guard bar; 3 blocks = guard break stun.
- Mob strikes have a wind-up (0.42 s, boss 0.6 s). **Gold** telegraph = parryable, **red** = not. A parry staggers (boss after 3); staggered mobs take x1.5 ripostes.
- **Switch:** within 2 s of a parry stagger, a party mate's first hit does x1.3 and extends the stagger.
- **Dash** (Q) has i-frames (server-checked, net_dash).
- Crit hit-stop, delayed HP chip bars, HP colour bands, heartbeat under 25%, HUD callouts.
- Camera boom 3.4 m, wheel zoom 2-7.5 m. Middle mouse locks on.

## Files
- scripts/player.gd (press_parry / defend), scripts/enemy.gd (WINDUP, net_hit, net_parry), scripts/vfx.gd hooks (parry_flash, stagger, windup_glint, switch_flash).

## Status and open items
- Reworked after [[Playtest 1 (2026-10-26)]]. Needs Kyle's feel check. PvP parry in [[Duels]] exists; soak bots parry/guard.

Related: [[Systems]]
