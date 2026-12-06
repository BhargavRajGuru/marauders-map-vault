# Machines (home)

Where each home project can run, and how to reach it. **Last checked:** 2026-11-27 (from ROGfractal; nobita and
nobita checked over SSH; Hetzner SSH checked 2026-11-28).

| Machine | What it is | Reach it | This repo lives at | Notes |
|---|---|---|---|---|
| **ROGfractal** | Windows 11 PC (hostname `ROGfractal`). Main home desktop | Local | `D:\projects\marauders-map` | Home project repos live in `D:\projects\` (moved there 2026-11-28). Google Drive account **pandora** is `G:\My Drive\megadrive\pandora`. Miniconda at `C:\Users\bharg\miniconda3`. Shell: PowerShell (Git Bash also present) |
| **tower** (Unraid) | Unraid server, always on. Unraid 7.0.1, x86_64, 8 cores, 62 GB RAM, Docker 27.0.3 (read 2026-12-06) | See `private/machines-private.md` | Not cloned (servers hold no repos). Moony: container `moony`, image `moony:latest`, appdata `/mnt/user/appdata/moony/` (`build/`, `history/`, `home/`), token file (see `private/machines-private.md`). Floo: container `floo`, image `floo:latest`, public address `https://floomcp.cl9.site/mcp` (port, appdata path and keys: `private/machines-private.md`) | Runs the Docker containers: Hermes-Agent, Hermes-Agent-fun, hindsight, OpenClaw, NGINXProxyManager, Nextcloud AIO, … Full details: `D:\projects\hermes-home(unraid)\README.md`. **Mad-Eye** (added 2026-12-06): read-only watcher, PHP, every minute from cron; script `/boot/config/plugins/madeye/madeye.php`, cron file `/boot/config/plugins/dynamix/madeye.cron` (Unraid loads it at boot), output `/mnt/user/appdata/madeye/status.json`; code in product repo `madeye/`; shown in the dashboard's Tower tab. Google Drive pandora mounted by rclone at `/mnt/disks/gdrivepandora` (full VFS cache, write-back 5 s, poll 15 s) |
| **nobita** | Kubuntu VM on tower (Ubuntu 24.04.2 LTS base). **Has its own purpose** (not written down yet; it becomes clear as we work). **Not a helper machine**: don't use it for builds, tests or other projects' jobs, and ask before running anything on it (2026-11-30) | See `private/machines-private.md` | `~/marauders-map` (cloned 2026-11-27); `~/projects/owlery` (cloned 2026-11-30 for a test build; Docker also kept the `python:3.12-slim` image and build cache) | git + **gh logged in** (account in `private/machines-private.md`) (ROGfractal has no gh; creating repos from here only with his yes). Has Docker networks (172.17–172.25.x), so Docker likely runs 🔍. Repos in `~`, `~/projects/`, `~/website/`. **No `D:\` or `G:\` paths and no vault here on purpose.** Claude skill `marauders-map` installed in `~/.claude/skills/` |
| **Hetzner** (hostname `pippo`) | Rented VPS, Ubuntu (OpenSSH 9.6) | See `private/machines-private.md` (password and key login both work ✅ 2026-11-28; herdr label `pippo`) | Not cloned | Runs FreeLLMAPI (Portainer, behind Pangolin HTTPS) for OpenClaw. Details: `D:\projects\openclaw\openclaw-setup\README.md`. Also runs (read 2026-11-28): Pangolin + Traefik + Gerbil, Portainer, Honcho, RustDesk server, **Grocy** + **Grocy-next** + **mcp-grocy** (see `D:\projects\grocy-ai`). Containers reach each other on docker network `pangolin` |

## Paths that differ per machine
| Thing | ROGfractal | nobita |
|---|---|---|
| This repo | `D:\projects\marauders-map` | `~/marauders-map` |
| Project repos | `D:\<repo>` | `~/<repo>`, `~/projects/<repo>`, websites in `~/website/<repo>` |
| GitHub CLI `gh` | not installed | logged in |
| Google Drive (pandora) | `G:\My Drive\megadrive\pandora` | not mounted |
| Unraid sees the Drive at | `/mnt/disks/gdrivepandora` (Hermes: `/opt/data/pandora`) | |

## Not home machines
**BhargavTUF** (work laptop) and the work Hermes/second brain belong to **unibrain**, not here.

## What runs on tower
Read 2026-12-06 with `docker ps -a` and `virsh list --all`. **Docker: 54 containers, 51 running, 3 stopped.** Stopped: OpenClaw (exited 5 weeks ago), nextcloud-aio-borgbackup (8 weeks ago), nextcloud-aio-watchtower (29 h ago, normal for AIO). Unhealthy: authentik-worker.
- AI / home projects: Hermes-Agent, Hermes-Agent-fun, hindsight, openbot, Owlery, lunabook, moony, floo, n8n, MCP-Nextcloud
- Nextcloud AIO: mastercontainer, apache, nextcloud, database, redis, collabora, talk, notify-push, imaginary, fulltextsearch, whiteboard (+ borgbackup, watchtower stopped)
- Proxy / auth: NGINXProxyManager, authentik, authentik-worker, Tinyauth, postgres (12.5), redis (bitnami)
- Docs / notes: paperless-ngx (+ postgresql16-paperless-ngx, redis-paperless-ngx), joplin-server (+ postgresql17-joplin), jotty, bentopdf
- Media: binhex-jellyfin, navidrome, TubeArchivist (+ -ES, -Redis), hometube, FileBot, Chevereto (+ MariaDB-Official-Chevereto)
- Files / sync / backup: binhex-syncthing, duplicati, FileBrowserQuantum, DumbDrop, Quickdrop
- Dashboards / security: homarr, homepage, vaultwarden
- **VMs:** nobita (running), Windows 11 (shut off)
- **Mad-Eye's first run (2026-12-06):** Docker image 90 % full (Unraid alerts up to 96 %); authentik-worker unhealthy; no flash or appdata backup; last parity check 445 days ago.
- **Backups (added 2026-12-06):** Appdata Backup plugin is set up. Nextcloud AIO (13 containers) is skipped entirely: it has its own borg backup, large data, external mounts and WebDAV; to be investigated later (Bhargav's call). "Skip new containers?" is on, because the plugin forgets settings of a container missing at load and AIO recreates containers on updates. The 41 other containers are pinned to "back up". A new container is not backed up until switched on by hand (Skip? = no). Docs: product repo `madeye/README.md` and `plan.md`.
- **Drive mounts:** the two Google Drive mounts (User Scripts "Google Drive Pandora - Start Mount" and "Google Drive Media - Start Mount") have no schedule; started by hand after a reboot. 9 containers use them: floo, moony, lunabook, Hermes-Agent, Hermes-Agent-fun, binhex-jellyfin, FileBot, navidrome, TubeArchivist. An older script "Mount Google Drive for Jellyfin" mounts the same media drive. Plan for the Unraid update: product repo `plan.md`.
- **Before a reboot (added 2026-12-06):** run both User Scripts "Google Drive Pandora - Safe Shutdown Cleanup" (new 2026-12-06; waits for Moony, stops floo, moony, lunabook, Hermes-Agent, waits for uploads, unmounts pandora; dry-run tested) and "Google Drive Media - Safe Shutdown Cleanup". The Media one was fixed in place on 2026-12-06, with Bhargav's yes: it finds rclone by its command line and skips containers without mapped folders. Tested with a throwaway copy: it stops exactly the 5 media containers (binhex-jellyfin, FileBot, navidrome, TubeArchivist, Hermes-Agent-fun). Both scripts now work; run both before a reboot.
- **Start order after a reboot (changed 2026-12-06):** Unraid autostart is off for lunabook, Hermes-Agent, FileBot, navidrome, TubeArchivist, Hermes-Agent-fun and binhex-jellyfin (Jellyfin's Docker restart policy removed too), so they can't start on the empty folder. Moony and Floo still restart by themselves; they refuse to run without the vault. After a reboot: 1) User Scripts "Google Drive Pandora - Start Mount" and "Google Drive Media - Start Mount" (in background), 2) User Script "Google Drive - Start Drive containers" (new; starts the Drive containers only on a healthy mount, leaves healthy ones alone), 3) check the dashboard's Tower tab. The mount scripts were not changed. Copies of the changed settings: `/boot/config/plugins/madeye/backup-2026-12-06/`. Details: product repo `madeye/README.md`.
