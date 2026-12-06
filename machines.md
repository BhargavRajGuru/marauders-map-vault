# Machines (home)

Where each home project can run, and how to reach it. **Last checked:** 2026-11-27 (from ROGfractal; nobita and
nobita checked over SSH; Hetzner SSH checked 2026-11-28).

| Machine | What it is | Reach it | This repo lives at | Notes |
|---|---|---|---|---|
| **ROGfractal** | Windows 11 PC (hostname `ROGfractal`). Main home desktop | Local | `D:\projects\marauders-map` | Home project repos live in `D:\projects\` (moved there 2026-11-28). Google Drive account **pandora** is `G:\My Drive\megadrive\pandora`. Miniconda at `C:\Users\bharg\miniconda3`. Shell: PowerShell (Git Bash also present) |
| **tower** (Unraid) | Unraid server, always on. Unraid 7.0.1, x86_64, 8 cores, 62 GB RAM, Docker 27.0.3 (read 2026-12-06) | `tower.local` / `192.168.50.249`. **Temporary:** ROGfractal's key works for `ssh root@192.168.50.249` since 2026-12-06, for building Moony; remove when the LLM Wiki project ends (README reminder). nobita: password only | Not cloned (servers hold no repos). Moony: container `moony`, image `moony:latest`, appdata `/mnt/user/appdata/moony/` (`build/`, `history/`, `home/`), token file `moony.env` (root-readable only) | Runs the Docker containers: Hermes-Agent, Hermes-Agent-fun, hindsight, OpenClaw, NGINXProxyManager, Nextcloud AIO, … Full details: `D:\projects\hermes-home(unraid)\README.md`. Google Drive pandora mounted by rclone at `/mnt/disks/gdrivepandora` (full VFS cache, write-back 5 s, poll 15 s, rc on `127.0.0.1:5574`) |
| **nobita** | Kubuntu VM on tower (Ubuntu 24.04.2 LTS base). **Has its own purpose** (not written down yet; it becomes clear as we work). **Not a helper machine**: don't use it for builds, tests or other projects' jobs, and ask before running anything on it (2026-11-30) | `ssh bhargavrj@nobita` from ROGfractal works with the key in `~/.ssh` (no password). LAN `192.168.50.240`, Tailscale `100.102.104.74` | `~/marauders-map` (cloned 2026-11-27); `~/projects/owlery` (cloned 2026-11-30 for a test build; Docker also kept the `python:3.12-slim` image and build cache) | git + **gh logged in as `BhargavRajGuru`** (ROGfractal has no gh; creating repos from here only with his yes). Has Docker networks (172.17–172.25.x), so Docker likely runs 🔍. Repos in `~`, `~/projects/`, `~/website/`. **No `D:\` or `G:\` paths and no vault here on purpose.** Claude skill `marauders-map` installed in `~/.claude/skills/` |
| **Hetzner** (hostname `pippo`) | Rented VPS, Ubuntu (OpenSSH 9.6) | `ssh root@46.62.159.28` + root password ✅ (2026-11-28). Password login works; ROGfractal's key (`~/.ssh/id_ed25519`, no passphrase) was also added to root on 2026-11-28 because **herdr needs a key** (its background connections can't ask for a password). Added to herdr from ROGfractal ✅ 2026-11-28 (label `pippo`; IDs via `herdr machine list`). `bhargavrj` works on the Hetzner web console but SSH refuses its password (cause not found) and it is **not in sudoers**. Web console: console.hetzner.com → server → >_ | Not cloned | Runs FreeLLMAPI (Portainer, behind Pangolin HTTPS) for OpenClaw. Details: `D:\projects\openclaw\openclaw-setup\README.md`. Also runs (read 2026-11-28): Pangolin + Traefik + Gerbil (dashboard `pangolin.cl9.space`, base domain **cl9.space**), Portainer, Honcho, RustDesk server, **Grocy** + **Grocy-next** + **mcp-grocy** (see `D:\projects\grocy-ai`). Containers reach each other on docker network `pangolin`. Firewall (ufw) is off |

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

## To do
- [ ] List what else runs on tower (all containers and VMs) with the date read.
