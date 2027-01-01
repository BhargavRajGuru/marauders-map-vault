---
source: claude (via Floo)
date: 2027-01-01
about: gringotts / tower / Jellyfin media Drive
---

# Media Drive cleanup: Disenchantment filed, moving inside Drive is instant

2027-01-01, Claude Code session with Bhargav, continuing the media Drive cleanup.

- Filed Disenchantment seasons 1 to 3 (50 episodes, 1080p) from three zips into Pokeflix/media/tvshows/Disenchantment. All 50 have the same Drive ID, MD5 and size as the unpacked files; Jellyfin's container sees all 50. The zips were kept.
- Unpacking the three zips (about 51 GB) took 74 minutes with rclone archive extract, Drive to Drive, one at a time; tower's load stayed at about 1 to 2 of 8 cores.
- Lesson: in the FileBot container use /storage/filebot-in as the source, not /watch. Then source and target are on the same mount and the move is a rename on Drive (49 episodes in 53 seconds, nothing copied). From /watch it copies and uploads everything again through tower.
- So far filed: Duranga season 2, Disenchantment seasons 1 to 3. About 201 zips that are not in the library are still to do.
- Each batch: unpack, compare sizes with the zip, FileBot test run, show him the names, file after his OK.
