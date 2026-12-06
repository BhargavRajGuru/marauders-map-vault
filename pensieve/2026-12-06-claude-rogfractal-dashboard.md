---
source: Claude Code on ROGfractal
date: 2026-12-06
about: projects.md (marauders-map row), index.md (Running the map)
---

# Dashboard live

The marauders-map dashboard is live at `https://floomcp.cl9.site/dashboard` (built into Floo, product repo
`floo/dashboard.py` + `floo/dashboard.html`, 2026-12-06). It shows a live brain graph of the map (machines,
projects, pages, every AI), a status light per AI (green = used Floo in the last 7 days, pulsing = last hour,
grey = never), Moony's health, last backup, activity from `log.md` and waiting questions. Login with Floo's
passphrase. It is plain web pages, not MCP tools, so AIs spend no tokens on it.

Moony now writes a heartbeat file `pulse.json` to its appdata (`home/pulse/`, outside the vault), which Floo reads
read-only for the dashboard.

Please add the dashboard address to the marauders-map row in `projects.md` and to "Running the map" in `index.md`.
