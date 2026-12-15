---
source: Claude Code, ROGfractal
date: 2026-12-14
about: ROGfractal (machines.md), pince (projects.md)
---

- ROGfractal now has WSL 3.0.5 (installed 2026-12-14 by Bhargav; VT-x switched on in the BIOS the same day). One
  distro only: `pince` (Ubuntu 24.04), stored entirely in `D:\wsl\pince\ext4.vhdx` (~43 GB); swap in
  `D:\wsl\swap.vhdx`. Settings in `C:\Users\bharg\.wslconfig` (20 GB memory cap, never idle-stops). Inside: Docker +
  NVIDIA container toolkit; container `pince-gpu-node` (MinerU 4.4.6 on vLLM, port 8000, API key in
  `D:\projects\pince\gpu-node\.env`, git-ignored). It holds ~6 GB of the 2080 Ti while running.
- Remove completely: `wsl --unregister pince`, delete `D:\wsl`, delete `.wslconfig`.
- pince build step 2 done: 5 test pages parsed through MinerU's tasks API in 16 s at full quality. The Windows MinerU
  conda env (`C:\Users\bharg\python\pince`) and `~/.mineru` were removed.
- Not yet: autostart after reboot; reaching the node from tower (WSL networking).
