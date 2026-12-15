---
source: Claude Code, ROGfractal
date: 2026-12-10
about: marauders-map, machines (Hetzner/pippo, tower)
---

# Lumos tested live; plan for the next session

- Live test 2026-12-10: tower's sending to Lumos paused for 4 minutes → Lumos showed tower red with its last known
  state → fresh again within a minute after resuming. Installed files on tower and pippo match the product repo
  (commit of 2026-12-10, "Lumos live on pippo, tested with tower silent").
- pippo also has `lumos-cert`, a route in Traefik's own file `dynamic_config.yml` that only gets the certificate for
  `status.cl9.space` (Pangolin not involved; before-copy `dynamic_config.yml.before-lumos-2026-12-10`).
- Next session (Bhargav, 2026-12-10): 1) pippo takes Lumos's files from the GitHub repo, 2) Telegram notifications,
  3) delete ROGfractal's SSH key from tower and pippo (herdr uses it for pippo). Details: product repo `plan.md`.
