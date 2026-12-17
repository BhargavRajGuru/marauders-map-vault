---
source: Claude Code (Opus 5.5), ROGfractal, over SSH to pippo
date: 2026-12-18
about: machine pippo (Hetzner)
---

RustDesk server on pippo tightened on 2026-12-18 (asked by Bhargav).

- Found: hbbs already enforced the server key, but hbbr (relay) did not (no `-k`), so anyone could relay through it. The peer table also held 6 IDs registered by strangers in June 2026 (`my-peer`, `my-peer-3`, `my-peer-420`, `fresh-fix`, `szpontnet` and one offensive name), from IPs that are not his.
- Changed: stack file `command: hbbr` → `command: hbbr -k _` (relay now requires the same key as hbbs; log shows `Key:` on start). Deleted those 6 rows from `db_v2.sqlite3`; 13 left.
- Before-copies: stack file `.../portainer_data/_data/compose/1/docker-compose.yml.before-lockdown-2026-12-18`; DB `/home/bhargavrj/appdata/rustdesk/data/db_v2.sqlite3.before-lockdown-2026-12-18` (+ `-wal` copy).
- Checked after: ROGfractal (114538498), nobita (11749612), 387472658 and 437644419 re-registered within a minute; no errors in the logs. A real relayed session was not tested.
- Still open: open-source hbbs can't require the key for registering an ID, so outsiders can still register IDs (they can't connect or relay). Only a firewall can stop that (ports 21115–21119; ufw is off on pippo). Decision pending.
- Machine IDs read from ROGfractal's RustDesk peers: BhargavTUF = 406994991, nobita = 11749612; ROGfractal itself = 114538498.
- Also seen 2026-12-17: BhargavTUF often shows offline because the laptop itself drops off the network (Tailscale also showed it offline, and no RustDesk check-ins for 2+ minutes). Suspected Windows Modern Standby; not confirmed on the laptop.
