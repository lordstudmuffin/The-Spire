---
tags: [tech, gotchas]
updated: 2026-12-08
---
# Gotchas

Each of these cost real time. Add new ones here.

- A root Control scene needs anchors in the .tscn, not only in _ready, or it renders 0x0.
- Don't put a `var` between an `@rpc(...)` annotation and its `func`.
- Custom shaders: light() shadow band only for LIGHT_IS_DIRECTIONAL; scale point lights by ATTENUATION or night looks like day.
- Moon/SkyFill DirectionalLights need SKY_MODE_LIGHT_ONLY.
- Headless/dedicated must skip VRM and creature models.
- Quaternius FBX scenes have empty helper MeshInstance3Ds: guard `mi.mesh != null`. Outline pass off on skinned meshes.
- Calling a method on a freed typed node segfaults 4.3.
- Anything new outside a flat zone on Floor 1 must use WorldArt.height_at.
- Foliage chunks must sit at their cell centre (visibility range is measured to the node).
- `scripts/asset_lib.gd`: patch additively; it was once overwritten from an old copy.
- Concurrent agents: give each explicit file ownership; another agent's half-edited file shows up as SCRIPT ERROR floods.
- VFX._fire ignores tiny scale_min/max; use star_05 / spark_04 for small embers.
- Git LFS uploads failed from some cloud sessions (S3 "Authorization error", or a proxy 403 when linked to Kyle's PC). Workaround for small files: commit as plain blobs with per-file `-filter -diff -merge binary` lines in .gitattributes.
- Godot would try to scan `brain/`; `brain/.gdignore` stops it.

Back to [[Home]]
