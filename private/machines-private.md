# Machines: private details

IPs, logins, keys and ports for the home machines. **Never served by Floo; only for AIs at home.** No passwords or key contents here, ever. Moved from `machines.md` on 2026-12-06.

## tower (Unraid)
- Address: `tower.local` / `192.168.50.249`.
- **Temporary:** ROGfractal's key works for `ssh root@192.168.50.249` since 2026-12-06, for building Moony; remove when the LLM Wiki project ends (README reminder). nobita: password only.
- rclone rc (Google Drive mount) on `127.0.0.1:5574`.
- Floo: container `floo` on port 8790 (Nginx Proxy Manager forwards `floomcp.cl9.site` to it); appdata `/mnt/user/appdata/floo/` (`config/` holds keys and passphrase, `state/` OAuth logins; only on tower).
- Moony token file: `moony.env` in `/mnt/user/appdata/moony/` (root-readable only).

## nobita
- `ssh bhargavrj@nobita` from ROGfractal works with the key in `~/.ssh` (no password).
- LAN `192.168.50.240`, Tailscale `100.102.104.74`.
- gh logged in as `BhargavRajGuru`.

## Hetzner (hostname `pippo`)
- `ssh root@46.62.159.28` + root password ✅ (2026-11-28). Password login works; ROGfractal's key (`~/.ssh/id_ed25519`, no passphrase) was also added to root on 2026-11-28 because **herdr needs a key** (its background connections can't ask for a password). Added to herdr from ROGfractal ✅ 2026-11-28 (label `pippo`; IDs via `herdr machine list`).
- `bhargavrj` works on the Hetzner web console but SSH refuses its password (cause not found) and it is **not in sudoers**. Web console: console.hetzner.com → server → >_
- Dashboard `pangolin.cl9.space`, base domain **cl9.space**. Firewall (ufw) is off.

## raspberrypi (2026-12-16)
- LAN `192.168.50.61` (from ROGfractal's ARP table). `ssh bhargavrj@<address>` with ROGfractal's `id_ed25519` key. Zigbee2MQTT web page: port 8080 (no login); mosquitto 1883 (anonymous).

## tower: app database ports (from the recovery guide, 2026-12-06)
- paperless → postgres 5433 + redis 6380; joplin → postgres 5434; chevereto → mariadb 3306; TubeArchivist → redis 6381 + Elasticsearch 9200.

## tower: pince and RAGFlow ports (2026-12-14, from pince notes)
- Same tower address as above. pince-router 8002 (admin key in `router.env` in its appdata, mode 600); pince 8003 (MCP and intake API; public only as `https://pincemcp.cl9.site/mcp` through Nginx Proxy Manager, host 63); RAGFlow web 8004, API 9380, admin API 9381.
- ROGfractal's gpu-node: port 8000 inside WSL (mirrored networking); a Hyper-V firewall rule `pince-gpu-node` lets only tower reach it. Its parse key is in `D:\projects\pince\gpu-node\.env` (git-ignored); renewed 2026-12-14.
- pince config on tower: `/mnt/user/appdata/pince/config/` (`keys.yaml`, `pince.env`, and `drive-inbox.conf` = which Drive folder belongs to which person).

## RustDesk machine IDs (read 2026-12-18 from ROGfractal RustDesk peers)
- ROGfractal = 114538498, nobita = 11749612, BhargavTUF = 406994991. Two more IDs seen re-registering on pippo: 387472658, 437644419 (not named).
