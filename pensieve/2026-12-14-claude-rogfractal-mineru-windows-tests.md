---
source: Claude Code, ROGfractal
date: 2026-12-14
about: pince (projects.md), ROGfractal (machines.md), tower
---

- pince status: MinerU 4.4.6 installed on ROGfractal (conda env `C:\Users\bharg\python\pince`, models in
  `~/.mineru`), but its full-quality VLM does not run natively on Windows with the RTX 2080 Ti: LMDeploy TurboMind
  fails to build (CUDA invalid argument), LMDeploy PyTorch hits a Windows bug, llama.cpp only runs a quantized
  model (rejected: Bhargav wants best quality, no fast modes or tricks). Proposed next: WSL2 + vLLM; Bhargav decides.
  Details: pince README, "Engine tests on ROGfractal".
- ROGfractal: WSL2 is not installed; Docker is not installed (read 2026-12-14).
- Cleanup done 2026-12-14: on ROGfractal triton-windows, the quantized GGUF model, Triton and HF download caches and
  all test files removed. On tower `/boot/config/plugins/madeye/backup-2026-12-14/` (old docker.cfg + container
  lists) and `/tmp/ab-manual-20261214.out` deleted: the docker.img resize is done and checked, so the
  earlier note's mention of that backup folder no longer holds.
