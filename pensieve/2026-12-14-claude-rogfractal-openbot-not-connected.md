---
source: Claude Code, ROGfractal (read over SSH on tower)
date: 2026-12-14
about: openbot (projects.md row, tower-runbook.md)
---

- When openbot.run shows tower "not connected": the fix steps are now in the openbot repo README, section
  "If openbot.run shows tower not connected" (commit 0add4e2). In short: `docker exec openbot openbot status`;
  if signed out, Bhargav runs `docker exec -it openbot openbot login` (email code). That fixed it on 2026-12-08;
  it had not been written down until now.
- 2026-12-14: openbot restarted twice (Appdata Backup, Docker restart for the docker.img resize) and stayed
  signed in (`Server: Tower-Unraid (online)`). So a restart alone does not sign it out; the 2026-12-08 sign-out
  cause is unknown (🔍).
- Suggested runbook line (Common failures): "openbot.run shows tower not connected → openbot README, that section."
- openbot container (read 2026-12-14): image `ghcr.io/nightly-labs/openbot:0.80.0`, appdata
  `/mnt/user/appdata/openbot/data`, network bridge.
