---
source: claude (via Floo)
date: 2026-12-06
about: machines/tower
---

# tower: clutter removed, time zone now Europe/Berlin

2026-12-06, tower, Bhargav's yes. Deleted leftover appdata folders that no container used: hermes-agent-backup-2026-11-07, hermes-agent-backup-2026-11-30, hermes-agent-fun-backup-2026-11-27, hindsight-backup-2026-11-30, hindsight-backup-2026-11-30-pre-1.3.0, official-pihole (~0.7 GB; the live apps are in the 2026-12-06 appdata backup). Deleted 7 Docker templates for containers that no longer exist: OnlyOfficeDocumentServer, PortainerCE, SFTPGo, binhex-official-pihole, seafile-12, seafile-mariadb, webdav (copies in backup set ab_20261206_110949). Time zone changed from America/Los_Angeles to Europe/Berlin through Unraid's Date and Time setting; cron restarted itself, syslog restarted; Mad-Eye keeps running every minute. Cron jobs (mover 03:40, daily jobs 04:40) now run on Berlin time.
