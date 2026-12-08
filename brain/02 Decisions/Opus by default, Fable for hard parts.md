---
tags: [decision]
status: active
date: 2026-10-25
decided_by: Kyle
updated: 2026-12-08
---
# Opus by default, Fable for hard parts

**Decision:** Opus does most work. Fable only for new core architecture, netcode/server authority, stubborn bugs after a real Opus attempt, unexplained perf/leak hunts, major shader overhauls, and costly-to-undo design calls. Split mixed tasks: Fable designs the core, Opus builds out. Backlog items are tagged.

**Why:** Cost matters (Kyle 20:23Z). Re-stated in project instructions 2026-10-25.

**Rules out / trade-offs:** Running everything on the most expensive model.

**Affects:** [[Backlog]]

Back to [[Decisions]]
