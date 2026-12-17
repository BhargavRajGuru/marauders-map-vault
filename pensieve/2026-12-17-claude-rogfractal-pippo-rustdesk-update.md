---
source: Claude Code (Opus 5.5), ROGfractal, over SSH to pippo
date: 2026-12-17
about: machine pippo (Hetzner)
---

RustDesk server on pippo updated from 1.1.15 to 1.1.16 on 2026-12-17 (asked by Bhargav).

- Runs as Portainer stack `rustdesk` (stack file in Portainer's volume: `/var/lib/docker/volumes/portainer_data/_data/compose/1/docker-compose.yml`), containers `hbbs` + `hbbr`, image `rustdesk/rustdesk-server:latest`, host network, data `/home/bhargavrj/appdata/rustdesk/data`.
- How it was updated: `docker pull`, then `docker compose -p rustdesk -f <stack file> up -d` (same project name, so Portainer still owns it). Old image removed.
- Before-copy of the data folder (holds the server key): `/home/bhargavrj/appdata/rustdesk/data.before-1.1.16-2026-12-17.tgz`.
- Checked after: both containers run 1.1.16; the server public key is unchanged (clients need no change); listening on 21115–21119.
