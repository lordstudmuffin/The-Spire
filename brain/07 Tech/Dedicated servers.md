---
tags: [tech, multiplayer]
updated: 2026-12-08
---
# Dedicated servers

Decision: [[Dedicated servers only]]. Full guide: `docs/DEDICATED_SERVER.md`.

- Run: `godot --headless --path . -- --server --port 4381 --report` (default port 4433 UDP). `tools/server/` has run scripts with auto-restart, systemd and Docker.
- Clients: Play Online → realm browser (config/servers.json, overridable in user://servers.json); "Local Test Realm" for a local server.
- One server = one floor (`--floor N`). Version handshake refuses mismatched clients.

Back to [[Home]]
