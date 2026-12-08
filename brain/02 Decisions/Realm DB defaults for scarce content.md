---
tags: [decision]
status: active
date: 2026-10-25
decided_by: Claude (defaults until Kyle says otherwise)
updated: 2026-12-08
---
# Realm DB defaults for scarce content

**Decision:** A realm world DB (Fable-built) holds claims atomically with immediate durable writes. Defaults: unique skill released after 14 days inactive; limited items bound to the character; "per server" means per realm (all floors), not per floor instance.

**Why:** Hard-to-undo data model once players own things, so it was designed once, carefully. The three defaults were open questions for Kyle and are still unconfirmed.

**Rules out / trade-offs:** Trading limited items (for now).

**Affects:** [[Unique skills]], [[Limited content]], [[Multiplayer and server authority]]

Back to [[Decisions]]
