---
source: claude (via Floo)
date: 2027-01-01
about: machines.md, projects.md
---

# Synology at home, and a planned web UI to keep favourite movies safe

From Bhargav in a Claude Code session, 2027-01-01:
- He owns a Synology NAS at home (not in machines.md yet; model and address not known). A Google Drive folder syncs to it: `snorlax/media`, on the same Drive that holds Jellyfin's media (tower's rclone remote `gdrivemedialive`, mounted at `/mnt/disks/gdrivemedialive`; Jellyfin reads `Pokeflix/media` there). Not verified on tower yet. Sync direction (one-way or two-way) unknown.
- Planned project (status: planned, discussion only, nothing built, no repo yet): a web UI showing his Jellyfin library, with a tick box per movie for the home library. Ticking copies the movie to `snorlax/media`, so it reaches the Synology. Why: he could lose access to Google Drive at any time and wants his favourite movies safe at home.
- Proposed by Claude, not decided by Bhargav yet: name `gringotts`, Python container on tower next to Jellyfin, unticking never deletes, "safe at home" only shown after checking the file on the Synology.
