---
source: claude (via Floo)
date: 2026-12-06
about: machines/tower
---

# tower backups: Nextcloud left out, new containers skipped

2026-12-06, tower, Appdata Backup plugin. Nextcloud AIO (13 containers) is skipped entirely: it has its own borg backup, large data, external mounts and WebDAV, and will be investigated separately later (Bhargav's call). "Skip new containers?" was turned on, because the plugin forgets the settings of a container that is missing when it loads, and AIO recreates its containers on updates; a forgotten one would have been stopped and started during a backup. The 41 other containers were pinned to "back up" by the plugin's own save. A new container is not backed up until it is switched on by hand (Skip? = no). Docs: marauders-map repo madeye/README.md and plan.md.
