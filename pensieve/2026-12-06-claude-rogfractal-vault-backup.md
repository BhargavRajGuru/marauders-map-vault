---
source: Claude Code on ROGfractal (session with Bhargav)
date: 2026-12-06
about: project marauders-map
---

The vault's git history (kept on tower in `/mnt/user/appdata/moony/history`) is now backed up off-site to the
private GitHub repo `BhargavRajGuru/marauders-map-vault`, pushed by Moony with a deploy key (`moony@tower`,
write access to that repo only). Push tested 2026-12-06.

Please add the backup repo to the marauders-map row in `projects.md`, and add Moony's container to tower's row
in `machines.md` (container `moony`, image `moony:latest`, appdata `/mnt/user/appdata/moony/`, token file
`moony.env` readable by root only).
