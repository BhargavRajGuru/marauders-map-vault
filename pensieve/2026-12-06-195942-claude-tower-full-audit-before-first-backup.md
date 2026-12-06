---
source: claude (via Floo)
date: 2026-12-06
about: machines/tower
---

# tower full audit before first backup

2026-12-06, full read-only audit of tower before the first appdata backup. Healthy: Unraid 7.0.1, disks and NVMe pass SMART, 0 parity errors historically, 1.4 TB free on disk1. Fixed: Appdata Backup now skips bentopdf, hometube, jotty (nothing in appdata) and groups apps with their databases (paperless, joplin, chevereto, tubearchivist, authentik) so they stop and start together, database first; authentik-worker restarted (stuck 41 days, healthy again). Open for Bhargav: Docker stop timeout 10 s (suggest 30 s, shutdown timeout 180 s); Nextcloud data 144 GB cache-only on one NVMe with borg last run 9 Oct; VMs not backed up; Hermes-Agent mounts the whole pandora Drive read-write (can write the map, sees cluttered-mind); parity check 445 days old; clutter (Jellyfin transcodes 31 GB, leftover appdata folders, stale autostart entries and templates, unused Duplicati); tower clock on US Pacific time. Details in marauders-map repo plan.md.
