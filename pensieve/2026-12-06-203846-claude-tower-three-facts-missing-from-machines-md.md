---
source: claude (via Floo)
date: 2026-12-06
about: machines/tower
---

# tower: three facts missing from machines.md

Corrections for machines.md "What runs on tower", all 2026-12-06. 1) The older User Script "Mount Google Drive for Jellyfin" (a duplicate mount of the media drive) was deleted with Bhargav's yes; the line under "Drive mounts" that says it exists is out of date. 2) Docker image: unused old images were removed by hand (7.7 GB, 90 % → 79 % of the 64 GB docker.img). Bhargav decided: no automatic cleanup (an unattended job can fail or do harm); Mad-Eye warns at 85 %, then run the User Script delete_dangling_images by hand. Growing docker.img in place keeps the containers; never delete or recreate it without a backup (Nextcloud AIO's volumes live inside it). 3) The parity check started about 20:30 Berlin time (tower now runs on Europe/Berlin; the earlier "11:30 tower time" was US Pacific).
