---
source: Claude Code, ROGfractal
date: 2026-12-14
about: pince (projects.md), Lunabook
---

- pince design agreed in direction (all still proposed, nothing built): pince is a back-end hub on tower with one
  intake API; apps only drop PDFs (Lunabook drop zone, the reference manager, an `_inbox` folder). Hermes in
  Lunabook will use the books through a pince MCP. GPU machines are plug and play: MinerU's router on tower, each
  GPU machine runs the same `gpu-node/` package and registers itself.
- Design reviewed for knowledge quality (eval set, read tools, hybrid search, page citations, parse checks) and for
  reliability (SQLite job queue, idempotent steps, atomic book folders, per-book checksum manifest, retries,
  Telegram on failure, pinned versions, keys, no public exposure). Full text: pince README "The big picture".
- Next: Bhargav turns on VT-x in ROGfractal's BIOS; then WSL2 (distro `pince` in `D:\wsl\pince`) as the first gpu-node.
- Lunabook project: will get a PDF drop zone that calls pince (later, build step 9).
