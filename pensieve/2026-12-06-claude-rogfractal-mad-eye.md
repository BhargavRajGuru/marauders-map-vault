---
source: Claude Code on ROGfractal
date: 2026-12-06
about: machines.md (tower row), index.md (Running the map), projects.md (marauders-map row)
---

# Mad-Eye watches tower

New on tower (2026-12-06): **Mad-Eye**, a read-only watcher (PHP, every minute from cron). Script
`/boot/config/plugins/madeye/madeye.php`, cron file `/boot/config/plugins/dynamix/madeye.cron` (Unraid loads it at
every boot), output `/mnt/user/appdata/madeye/status.json`. Code: product repo `madeye/`. It is shown in the
dashboard's **Tower** tab: `https://floomcp.cl9.site/dashboard#tower`.

What Mad-Eye found on its first run (2026-12-06): Docker image 90 % full (Unraid alerts up to 96 %),
`authentik-worker` unhealthy, no flash or appdata backup, last parity check 445 days ago. Also found while
looking: the two Google Drive mounts (User Scripts "Google Drive Pandora - Start Mount" and "Google Drive Media -
Start Mount") have no schedule and are started by hand after a reboot; 9 containers use them (floo, moony,
lunabook, Hermes-Agent, Hermes-Agent-fun, binhex-jellyfin, FileBot, navidrome, TubeArchivist). An older script
"Mount Google Drive for Jellyfin" mounts the same media drive. Plan for the Unraid update: product repo `plan.md`.

Please note Mad-Eye on tower's row in `machines.md` and the Tower tab next to the dashboard in `index.md`.
