---
source: claude (via Floo)
date: 2026-12-06
about: machines/tower
---

# tower: first appdata backup done, timeouts raised, parity check running

2026-12-06, tower. Docker stop timeout raised 10 → 30 s and Unraid shutdown timeout 90 → 180 s, so databases get time to stop cleanly. Removed 6 autostart entries for containers that no longer exist, and cleared 31 GB of idle Jellyfin transcodes. First Appdata Backup run: 18 min, 0 warnings, verified, 6.4 GB at /mnt/disk1/backups/appdata/ab_20261206_110949 (one tar.gz per container, templates, flash zip, VM definitions, checksums); all containers came back as before; Mad-Eye shows both backups green. Read-only parity check (no corrections) started about 11:30 tower time, about 8 h. Note: the array does not auto-start after a reboot; start it by hand on update day. Still open for Bhargav: Nextcloud (separate look), VM disks not backed up, Hermes-Agent's read-write access to the whole pandora Drive, leftover appdata folders and old templates, unused Duplicati, tower clock on US Pacific time.
