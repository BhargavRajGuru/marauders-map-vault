---
source: Claude Code, ROGfractal
date: 2026-12-14
about: tower (machines.md), pince (projects.md)
---

- tower has a new container `pince` (port 8003, appdata `/mnt/user/appdata/pince/`: `build/`, `run.sh`, `config/`
  with `pince.env` and `keys.yaml` (mode 700), `data/` with the job queue `pince.db` and `status.json`). It writes
  books into share `hogwarts`, `pince/<owner>/<subject>/<book>/`, as nobody:users. Health: `/v1/health`.
- Drop door: `hogwarts/pince/bhargav/_inbox/<subject>/` (problems land in `_inbox/_problems/` with a .txt).
- First book in the library: `pince/bhargav/programming/carattino-2020-pftl-python-for-the-lab/` (Python for the
  Lab, 150 pages, parsed in 4 min 45 s on ROGfractal, all checks passed).
- The gpu-node parse key was renewed on 2026-12-14 (old one no longer works).
- pince build step 5 done; next is step 6, RAGFlow on tower. Alerts only in logs/status.json until an Owlery module
  sends them to Telegram. Appdata Backup has no schedule (backupFrequency disabled).
