---
tags: [tech, git]
updated: 2026-12-08
---
# Git and GitHub

- Repo: https://github.com/lordstudmuffin/The-Spire (private). `main` is the trunk.
- Threads work on their own `claude/*` branch and open PRs into main. Small, focused commits; push soon.
- `git pull` before starting. On conflicts keep both sides' intent and re-run the smoke test.
- **Authorship:** commit as Kyle, no Claude trailers, no model names:
  `git -c user.name=lordstudmuffin -c user.email=289346469+lordstudmuffin@users.noreply.github.com commit`
- PR bodies carry only the required project attribution block, no Claude lines.
- LFS tracks glb, bin, fbx, vrm, png, jpg, hdr, exr, ogg, wav, mp3, ttf, otf, zip. Clone needs `git lfs install`; after clone run the import.
- Not committed: `.godot/`, builds, Obsidian workspace/cache.
- Decision: [[GitHub repo with Kyle-only authorship]].

Back to [[Home]]
