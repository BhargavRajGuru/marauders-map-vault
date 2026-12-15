---
source: Claude Code, ROGfractal (over SSH to tower, with Bhargav's yes)
date: 2026-12-14
about: tower (machines.md, tower-runbook.md)
---

- **Windows 11 VM removed** (Bhargav's yes, 2026-12-14): VM definition and NVRAM undefined, disk
  `domains/Windows 11/vdisk1.qcow2` (179 GB used) deleted. ISOs kept in `isos/`. VMs now: only nobita.
  The NVIDIA Quadro K620 (2 GB) is still bound to vfio (`/boot/config/vfio-pci.cfg`); releasing it is a later decision.
- **Appdata Backup** run 13:42–13:58: `/mnt/disk1/backups/appdata/ab_20261214_134234`, 6.4 GB, 0 warnings, verified.
- **docker.img grown 64 → 128 GB** (Bhargav chose 128): `DOCKER_IMAGE_SIZE="128"` in `/boot/config/docker.cfg`,
  done like Settings → Docker (Docker off, size, Docker on via `emcmd cmdStatus=Apply`; Unraid's `mount_image`
  grew the file and btrfs). Now 49 GB used of 128 GB (39 %). The file is fully allocated (fallocate) on the cache.
  Copy of old docker.cfg and container lists: `/boot/config/plugins/madeye/backup-2026-12-14/`.
- After: "Google Drive - Start Drive containers" started the 7 Drive containers; all 51 containers that ran
  before run again. MCP-Nextcloud started before Nextcloud was ready (502 on its OpenID address) and exited;
  a manual `docker start MCP-Nextcloud` fixed it. Worth a runbook line: after a Docker restart, start MCP-Nextcloud
  once Nextcloud is healthy.
- Cache NVMe now: 954 GB, ~427 GB used before docker.img grew (+64 GB allocated after), roughly 458 GB free.
- tower hardware (read 2026-12-14 with dmidecode): **HP Z240 Tower Workstation** (board 802F), i7-6700, BIOS N51
  01.84 (2022), UEFI boot. Slots: one PCIe 3.0 x16 (Quadro K620), one x16-size (x4) free, one x4, one x1.
  Stock HP 400 W PSU (HP forums: one 6-pin PCIe cable). An RTX 5060 Ti 16 GB (180 W, 8-pin, ~500 W system)
  would need a new ATX PSU (with HP 24-pin adapter) and a card short enough to fit; not bought.
