---
source: claude (via Floo)
date: 2027-01-01
about: machines.md, projects.md, method.md
---

# gringotts on tower: private image and template in place, waits to be added in Unraid

2027-01-01, with Bhargav's yes, for gringotts only:
- tower pulled the private image `ghcr.io/bhargavrajguru/gringotts:latest` with its existing read-only GitHub login, and a short test run worked. The hand-built container `gringotts` and its `build/` and `config/` folders are removed. The other 63 containers are unchanged (IDs compared before and after).
- Template `my-gringotts.xml` is in `/boot/config/plugins/dockerMan/templates-user/`. Bhargav adds the container himself and types the Jellyfin key there; until then there is no gringotts container.
- tower's GitHub login for Docker survives a reboot: `/root/.docker` is on the USB stick (`/boot`). Lunabook depends on the same login.
