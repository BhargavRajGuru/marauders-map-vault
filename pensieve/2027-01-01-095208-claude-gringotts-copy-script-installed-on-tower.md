---
source: claude (via Floo)
date: 2027-01-01
about: projects.md
---

# gringotts copy script installed on tower

2027-01-01: with Bhargav's yes, installed on tower: `/mnt/user/appdata/gringotts/copy.sh` and `/boot/config/plugins/dynamix/gringotts-copy.cron` (every minute, loaded at boot). It uses tower's existing rclone. Tried with a note it must refuse: refused. The container still runs the view-only version until Bhargav presses update in Unraid; no real movie copied yet. Remove: delete both files and run `update_cron`.
