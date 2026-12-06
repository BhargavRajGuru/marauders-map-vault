---
source: Claude Code on ROGfractal
date: 2026-12-06
about: machines.md (tower row: before a reboot)
---

# tower: pandora safe shutdown

New User Script on tower (2026-12-06): **Google Drive Pandora - Safe Shutdown Cleanup**. Run it before a reboot
or Unraid update: it waits for Moony to finish, stops the containers that use pandora (floo, moony, lunabook,
Hermes-Agent), waits for uploads to finish and unmounts the pandora Drive safely. Dry-run tested.

Found while building it: the existing "Google Drive Media - Safe Shutdown Cleanup" can't finish today (rclone
1.75 refuses `core/pid` without rc auth; its log shows it never succeeded) and would also stop containers that
have no mapped folders (e.g. Nextcloud's). Not changed yet; waiting for Bhargav's yes.

Please add "before a reboot: run both Safe Shutdown scripts" to tower's row in `machines.md`.
