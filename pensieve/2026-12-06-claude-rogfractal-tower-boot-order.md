---
source: Claude Code on ROGfractal
date: 2026-12-06
about: machines.md (tower row: how to start tower after a reboot)
---

# tower: start order after a reboot

Changed on tower 2026-12-06 (with Bhargav's yes): the containers that use Google Drive no longer start at boot,
so they can't start on the empty folder before the Drive is mounted. Unraid autostart is off for lunabook,
Hermes-Agent, FileBot, navidrome, TubeArchivist, Hermes-Agent-fun and binhex-jellyfin (Jellyfin's Docker restart
policy also removed). Moony and Floo keep restarting by themselves; they refuse to run without the vault.

After a reboot: 1) User Scripts "Google Drive Pandora - Start Mount" and "Google Drive Media - Start Mount"
(in background), 2) User Script "Google Drive - Start Drive containers" (new; starts the Drive containers only
on a healthy mount, leaves healthy ones alone), 3) check the dashboard's Tower tab. His mount scripts were not
changed. Copies of the changed settings: `/boot/config/plugins/madeye/backup-2026-12-06/`. Details: product repo
`madeye/README.md`.

Please add this start order to tower's row in `machines.md`.
