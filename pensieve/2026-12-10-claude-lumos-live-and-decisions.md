---
source: Claude Code, ROGfractal
date: 2026-12-10
about: marauders-map, machines (Hetzner/pippo, tower), profile
---

# Lumos is live; Bhargav's decisions on the remaining gaps

Newer than `2026-12-10-claude-lumos-built` (which says "not installed").
- Lumos, the spare status page, is live: `https://status.cl9.space:8443` (own passphrase, root-only in
  `/etc/lumos/passphrase` on pippo). Tower and Pippo tabs only. Runs as a systemd service on pippo, not in Docker,
  not through Pangolin. Certificate from a Traefik route of its own (`lumos-cert` in pippo's Traefik
  `dynamic_config.yml`), copied hourly. Tower sends its status every minute from Unraid's own cron.
- Profile: Bhargav wants new code in Python ("we always use python", 2026-12-10). `madeye.php` stays PHP because it
  runs on Unraid itself.

Bhargav's decisions on the gaps found (2026-12-10):
1. Alerts: notifications on Telegram (to build).
2. ROGfractal's SSH key on tower and pippo: may be deleted (after the Telegram alert; herdr uses it for pippo).
3. Lumos's files should come from the GitHub repo, so both servers run the same version (to build).
4. Lumos's certificate route vanishing: covered by the Telegram alert.
5. Cloudflare DNS for both addresses: trusted, accepted.
6. pippo does nothing automatically (no automatic updates) - fact; to decide later.
7. Open ports on pippo: tighten later.
8. Hindsight has no requests since 2026-12-06 because Bhargav has not used it; not a fault.
