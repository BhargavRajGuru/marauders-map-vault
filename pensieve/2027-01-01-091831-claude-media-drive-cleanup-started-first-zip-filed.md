---
source: claude (via Floo)
date: 2027-01-01
about: tower, Jellyfin media Drive, FileBot
---

# media drive cleanup started, first zip filed

Source: Claude Code on ROGfractal, in a session with Bhargav, 2027-01-01. Read from the Drive and from tower over SSH with his yes.

- Job: declutter the Jellyfin media Drive: unpack zips, rename with FileBot, file into `Pokeflix/media`. Status: started; one zip done as a test, the rest not started.
- The media Drive (`gdrivemedialive:` on tower) is also mounted on ROGfractal as `H:\My Drive`, so names and sizes can be read there without using tower.
- Survey: 306 zips at the top level and in `new/`. By exact file size, 98 are fully in the library (2.17 TiB), 205 are not (4.84 TiB), 3 partly. About 590 library files have a doubled extension (`.mkv.mkv`).
- Cause of `.mkv.mkv`: the saved FileBot formats end in `.{ext}`, and FileBot adds the extension itself. The saved formats are not changed yet.
- Unpacking: `rclone archive extract` on tower (rclone 1.75.1) works Drive to Drive without using tower's disk. 5.5 GB took 8 minutes with a 30M limit; load stayed about 1 to 1.7.
- FileBot container: `/watch` and `/storage/filebot-in` are the same Drive folder, but a move from `/watch` to `/storage` was done as copy plus upload through tower. Not tested yet: using `/storage` for both sides.
- Done: Duranga season 2 (8 episodes, 1080p) is in `Pokeflix/media/tvshows/Duranga/Season 02`; checksums equal the unpacked originals; Jellyfin sees it. The zip is kept.
- Found: `movies/Spider-Man Brand New Day (2026)` exists as two Drive folders with the same name; tower's mount shows only one, so its 2160p and 1080p remuxes are not visible to Jellyfin. Not fixed yet.
- Bhargav's wish: when two files would get the same quality label, the higher-quality one gets `HQ` in its name. The exact rule (proposed: at least 15 % more video bitrate, same length) is not decided yet.
