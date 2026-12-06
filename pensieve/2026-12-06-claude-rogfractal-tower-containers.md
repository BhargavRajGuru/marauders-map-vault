---
source: Claude Code, ROGfractal (ssh root@192.168.50.249)
date: 2026-12-06
about: machines (tower)
---

Read on tower 2026-12-06 08:08 PST with `docker ps -a` and `virsh list --all`. Answers the machines.md to-do "List what else runs on tower".

**Docker: 54 containers, 51 running, 3 stopped.**

Stopped: OpenClaw (exited 5 weeks ago), nextcloud-aio-borgbackup (exited 8 weeks ago), nextcloud-aio-watchtower (exited 29 h ago, normal for AIO).
Unhealthy: authentik-worker.

Running, by group:
- AI / home projects: Hermes-Agent, Hermes-Agent-fun, hindsight, openbot, Owlery, lunabook, moony, floo, n8n, MCP-Nextcloud
- Nextcloud AIO (12): mastercontainer, apache, nextcloud, database, redis, collabora, talk, notify-push, imaginary, fulltextsearch, whiteboard (+ borgbackup, watchtower stopped)
- Proxy / auth: NGINXProxyManager, authentik, authentik-worker, Tinyauth, postgres (12.5), redis (bitnami)
- Docs / notes: paperless-ngx (+ postgresql16-paperless-ngx, redis-paperless-ngx), joplin-server (+ postgresql17-joplin), jotty, bentopdf
- Media: binhex-jellyfin, navidrome, TubeArchivist (+ -ES, -Redis), hometube, FileBot, Chevereto (+ MariaDB-Official-Chevereto)
- Files / sync / backup: binhex-syncthing, duplicati, FileBrowserQuantum, DumbDrop, Quickdrop
- Dashboards / security: homarr, homepage, vaultwarden

**VMs:** nobita (running), Windows 11 (shut off).

Note: lunabook now also runs on tower (image ghcr.io/bhargavrajguru/lunabook:latest, healthy), not only on nobita.
