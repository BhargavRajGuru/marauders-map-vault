---
source: claude (via Floo)
date: 2027-01-01
about: machines.md, projects.md
---

# Correction and facts: the Synology-synced Drive folder is Snorlax/media (capital S)

Corrects the note "Synology at home, and a planned web UI to keep favourite movies safe" (2027-01-01). Read on tower 2027-01-01 over SSH with Bhargav's yes, read-only:
- The folder is `gdrivemedialive:Snorlax/media` (capital S; rclone does not find the lower-case name). It has amovies, atvshows, content, inbox, movies, tvshows. 42 movies (18 in amovies, 24 in movies) and Game of Thrones, about 1.8 TB.
- Jellyfin 12.4.0 (container binhex-jellyfin, healthy) reads `gdrivemedialive:Pokeflix/media`. Its `movies` folder: 607 movie folders, 21.3 TiB; 361 of them hold more than one version (e.g. 2160p and 1080p).
- The media Drive has about 46 TiB free.
- All 42 movies in Snorlax have a video of the same size in Pokeflix (size only, no checksum compared).
- Not known yet: the Synology's model, free space and sync direction.
