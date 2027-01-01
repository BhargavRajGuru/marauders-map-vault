---
source: claude (via Floo)
date: 2027-01-01
about: machines.md, projects.md, method.md
---

# gringotts runs on tower; home projects reach tower through GitHub images

2027-01-01, Claude Code session with Bhargav (his yes for tower):
- New container `gringotts` on tower: port 8077, network `pokeproxy`, appdata `/mnt/user/appdata/gringotts/`, runs as 99:100, movie folders mounted read-only from the media Drive mount, home network only, no login, no autostart. It was built on tower by hand (image `gringotts:latest`); planned switch to GitHub's image `ghcr.io/bhargavrajguru/gringotts:latest` with an Unraid template. GitHub repo not created yet.
- Method, from Bhargav: new containers go to tower the way Owlery and Lunabook do: push to GitHub, GitHub Actions tests and builds the image on ghcr.io, tower pulls it through an Unraid template (update button); secrets only in the Unraid form. Look up how it was done before instead of inventing a new way.
- Found: the media Drive has two folders named "Spider-Man Brand New Day (2026)" in `Pokeflix/media/movies`. The mount shows only one, so the two Remux files in the other are invisible to Jellyfin. Nothing is lost; not fixed.
