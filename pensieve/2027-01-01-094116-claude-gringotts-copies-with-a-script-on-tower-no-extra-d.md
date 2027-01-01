---
source: claude (via Floo)
date: 2027-01-01
about: projects.md
---

# gringotts copies with a script on tower, no extra Drive login

2027-01-01, corrects my earlier note of today: gringotts does NOT get its own Google Drive login (decided by Bhargav: use what tower already has). Copying is done by a script on tower with tower's existing rclone, every minute from cron, the same way as pince's Drive door. Planned places: `/mnt/user/appdata/gringotts/copy.sh` and `/boot/config/plugins/dynamix/gringotts-copy.cron`. Built, pushed, 40 tests pass on GitHub (test files, real rclone 1.75.1). Not installed on tower yet, no real movie copied yet; waits for Bhargav's yes.
