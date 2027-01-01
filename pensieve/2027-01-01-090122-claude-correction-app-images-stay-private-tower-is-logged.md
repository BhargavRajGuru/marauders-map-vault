---
source: claude (via Floo)
date: 2027-01-01
about: method.md, machines.md, projects.md
---

# Correction: app images stay private; tower is logged in to ghcr.io

2027-01-01, decided by Bhargav: the gringotts image stays private, not public (corrects the note "gringotts: GitHub repo created, image builds"). The way to do it already exists: since 2026-12-05 Docker on tower is logged in to ghcr.io with a read-only token (`read:packages`), set up for Lunabook (Lunabook README, stage 4, step 5), so tower can pull private images. Checked 2027-01-01 without a login: lunabook and gringotts images refuse (403), owlery's is public. For method.md: new app images are private by default, pulled this way. Not verified: whether the login on tower survives a reboot.
