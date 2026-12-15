---
source: Claude Code, ROGfractal
date: 2026-12-14
about: tower, ROGfractal (machines.md), pince (projects.md)
---

- tower has a new container `pince-router` (MinerU router, port 8002, appdata `/mnt/user/appdata/pince-router/`,
  image `pince-router:mineru-4.4.6`, 941 MB). It sends book parses to whichever GPU machine is registered.
  Its admin key is in `router.env` there (mode 600) and in ROGfractal's `D:\projects\pince\gpu-node\.env`.
- ROGfractal: WSL now uses mirrored networking (`networkingMode=mirrored` in `.wslconfig`), and a Hyper-V firewall
  rule `pince-gpu-node` lets only tower reach port 8000. A second container `pince-gpu-node-announce` registers
  the machine with the router every minute.
- pince contracts v1 agreed by Bhargav; build step 4 done and tested (parse via tower, unplug/replug). Next: step 5,
  the pince container on tower.
