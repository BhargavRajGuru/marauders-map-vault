---
source: Claude Code, ROGfractal (over SSH to tower, Bhargav's choice)
date: 2026-12-14
about: tower shares (machines.md), pince (projects.md)
---

- New tower share **hogwarts** (2026-12-14): family knowledge, one folder per person; pince books go in `hogwarts/<user>/<subject>/<book>/` (first: `hogwarts/bhargav/`). Array only (disk1, parity), SMB private, read-write for bhargavrj only, NFS off. Replaces the earlier notes about a share `pince` with `<user>/library/`: that share was created and removed the same day (empty).
- Lesson: `mkdir /mnt/user/<new>` makes Unraid add a cache-only share; create the folder on a disk and apply settings like the Shares page instead.
- MinerU 4.4.6 on ROGfractal: conda env `C:\Users\bharg\python\pince`, CUDA torch, models 3.1 GB in `~/.mineru`.
