---
source: Claude Code, ROGfractal
date: 2026-12-10
about: marauders-map, machines (tower, Hetzner/pippo)
---

# Dashboard: Hindsight card and Pippo tab are live

Newer than the note `2026-12-10-claude-dashboard-ai-services-pippo` (which says "not deployed"). Installed with Bhargav's yes.
- tower: Floo rebuilt and recreated; it now also reads Hindsight. Previous image kept as `floo:before-2026-12-10`.
  `madeye.php` unchanged (PHP, runs on Unraid itself).
- pippo: Mad-Eye (Python) in `/opt/madeye/`, every minute from `/etc/cron.d/madeye`; sends its status to Floo.
  Dashboard tab: `https://floomcp.cl9.site/dashboard#pippo`.
- Open: Honcho's token counters are off until `METRICS_ENABLED` is set in its stack (Portainer).
