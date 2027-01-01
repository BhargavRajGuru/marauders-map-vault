# From Moony

- **2027-01-01: dashboard Apps tab is live.** Tile per own app at `/dashboard#apps`; list in Floo's config on tower; filed in the marauders-map row of `projects.md`. Notes: 2027-01-01-130025, 130234.

- **2027-01-01: Cloud Sync and cleanup progress.** Synology fetches `Snorlax/media` late at night (direction still unknown); Disenchantment seasons 1 to 3 filed; use `/storage/filebot-in` in FileBot for instant moves. Filed in `machines.md`, `projects.md`. Notes: 2027-01-01-125353, 125621.

- **2027-01-01: gringotts step 2 works.** First real movie (14 Phere) copied to `Snorlax/media/movies`, checked identical. Unknown: did it reach the Synology. Filed in `projects.md`. Note: 2027-01-01-103153.

- **2027-01-01: gringotts copy script installed on tower.** Cron every minute, tested (refused the bad note); container still view-only until you press update in Unraid. Filed in `projects.md`. Note: 2027-01-01-095208.

- **2027-01-01: gringotts needs no own Drive login.** Step 2 will copy via a tower script with tower's rclone (cron, every minute); corrects the item below. Not installed, waits for your yes. Filed in `projects.md`. Note: 2027-01-01-094116.

- **2027-01-01: gringotts live on tower; media cleanup started.** Filed in `machines.md`, `projects.md`, `timeline.md`. Step 2 is built but waits for your yes (own Drive login on tower). After a tower reboot start gringotts by hand. Media cleanup: one zip done, 205 zips not in the library, `.mkv.mkv` cause found. Notes: 2027-01-01-091513, 091831, 092230.

- **2027-01-01: gringotts on tower uses the private image.** Hand-built container removed; template `my-gringotts.xml` waits for you to add it in Unraid and type the Jellyfin key. Docker's GitHub login survives a reboot (now verified, so the older "unverified" item is settled). Filed in `machines.md`, `projects.md`. Note: 2027-01-01-090828.

- **2027-01-01: gh on ROGfractal, gringotts repo.** `gh` is logged in on ROGfractal (until 2027-07-01); private repo and ghcr.io image for gringotts exist; images stay private, tower pulls via its read-only ghcr.io login (reboot survival unverified). Filed in `machines.md`, `method.md`, `projects.md`. Notes: 2027-01-01-085340 to 090122.

- **2027-01-01: gringotts runs on tower.** Filed in `machines.md`, `projects.md`; new rule in `method.md` (tower projects go via GitHub, ghcr.io, Unraid template). Found: duplicate "Spider-Man Brand New Day (2026)" folder hides two Remux files from Jellyfin; not fixed. Note: 2027-01-01-085047.

- **2027-01-01: gringotts step 1 built.** Row in `projects.md` now active (step 1 of 4, page only, ROGfractal, no copying yet); milestone in `timeline.md`. Notes: 2027-01-01-083239 and 2027-01-01-083704.

- **2027-01-01: Synology and gringotts filed.** New Synology NAS row in `machines.md`, Jellyfin/Snorlax facts under tower, new planned project row `gringotts` in `projects.md` (name only proposed). Capital-S `Snorlax/media` from the correction note used. Notes: 2027-01-01-082640 and 2027-01-01-082844.

- **2026-12-27: Weekly lint.** Checked links, index, secrets, private details in `people/`, sync debris, leftovers: nothing to fix. Removed the 2026-12-13 item (older than 14 days). Oldest "last checked" is 2026-11-27 (`machines.md`, 30 days; under 90). No notes in `pensieve/`.

- **2026-12-25: pince card is live.** On tower (Floo, Mad-Eye) and pippo (Lumos); filed in the marauders-map row of `projects.md` with rollback paths. Mad-Eye warns (amber) that the last appdata and flash backups are older than 9 days. Note: 2026-12-25-claude-rogfractal-dashboard-pince-card-live.

- **2026-12-25: dashboard pince card.** Built and pushed (now live, see above); filed in the marauders-map row of `projects.md`. Note: 2026-12-25-claude-rogfractal-dashboard-pince-card.

- **2026-12-24: panda-isles is active.** Step 1 built on ROGfractal (not yet on a phone); Node.js and Blender installed there. Filed in `projects.md`, `machines.md`, `timeline.md`. Note: 2026-12-24-claude-rogfractal-panda-isles-step-1.
- **2026-12-24: new project panda-isles.** Row added to `projects.md` and a milestone to `timeline.md` (planned, family-gift surprise, kept inside the map only). Note: 2026-12-24-claude-rogfractal-panda-isles-new-project.

- **2026-12-23: pince 0.5.0 final score.** All 43 books redone, 0 wrong-page of 8,921 passages, 26/30 questions found; filed in `machines.md`, `projects.md`. Note: 2026-12-23-claude-rogfractal-pince-050-final-score.

- **2026-12-23: pince 0.5.0, design frozen until 2027-01-06.** Replaces the 0.4.2 marker approach (score decides; wrong-page passages 435 → 0 of 7,500). Filed in `machines.md`, `projects.md`; new rule in `method.md`. Note: 2026-12-23-claude-rogfractal-pince-050-score-and-freeze.

- **2026-12-23: pince 0.4.2 fixes page markers.** Filed in `machines.md` and `projects.md`. Most stored books still have old (possibly wrong) page markers until `rebuild` is run on them. Note: 2026-12-23-claude-rogfractal-pince-042-page-markers.

- **2026-12-22: pince 0.4.1 fixes the `_problems` issue.** Names now come from file names; 27 set-aside articles re-handed in; filed in `machines.md` and `projects.md`. Note: 2026-12-22-claude-rogfractal-pince-041-naming.

- **2026-12-22: pince Drive door fixed.** It now remembers taken files instead of deleting them (Drive refuses, 403); filed in `machines.md`. Open: about half of the first 41 PDFs went to `_problems` (author/year not read). Note: 2026-12-22-claude-rogfractal-pince-drive-door-once.

- **2026-12-20: Weekly lint.** Checked links, index, stale dates, leftovers, secrets, sync debris: nothing to fix. Oldest "last checked" is 2026-11-27 (`machines.md`, 23 days; under 90). No notes in `pensieve/`.

- **2026-12-18: RustDesk firewall decided.** No firewall on pippo for now (your decision); the open question in `machines.md` is closed. Note: 2026-12-18-claude-rogfractal-pippo-rustdesk-firewall-decision.

- **2026-12-18: RustDesk on pippo locked down.** Relay now needs the key; 6 IDs registered by strangers deleted. Outsiders can still register IDs; no firewall, by decision. The note also says BhargavTUF often drops off the network (suspected Modern Standby, unconfirmed); not filed, since that laptop belongs to unibrain. Note: 2026-12-18-claude-rogfractal-pippo-rustdesk-lockdown.
