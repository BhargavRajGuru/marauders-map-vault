# tower recovery guide

Read in one go when something breaks. Written 2026-12-06 from a full read of tower (source: Claude note). Rule still applies: ask Bhargav before running anything on tower. Database ports: `private/machines-private.md`.

## First look
Dashboard Tower tab (https://floomcp.cl9.site/dashboard#tower): every problem with a "how to fix". It's fed by Mad-Eye every minute; if Mad-Eye goes quiet, the tab turns red.

## After any reboot (in this order)
1. **Start the array by hand** (Main → Start). It does not auto-start (Disk Settings).
2. User Scripts: "Google Drive Pandora - Start Mount" and "Google Drive Media - Start Mount" (run in background).
3. User Script "Google Drive - Start Drive containers": starts the Drive containers only on a healthy mount, restarts any that see an empty folder, leaves healthy ones alone. `DRY_RUN=1` only reports.
4. Tower tab: everything green. Until step 3, the Drive containers show amber "not started".
Moony and Floo start by themselves but refuse to run without the vault; they come up once the pandora mount is there.

## Before a reboot or Unraid update (checklist)
1. Parity check finished, Tower tab green.
2. Utilities → Backup/Restore Appdata → Backup now (about 20 min). Nextcloud has its own backup in its AIO page: check it separately.
3. Plugins → check for updates (all fit Unraid 7).
4. User Scripts: "Google Drive Pandora - Safe Shutdown Cleanup" and "Google Drive Media - Safe Shutdown Cleanup". They wait for Moony and uploads, stop the Drive containers and unmount.
5. Tools → Update OS, reboot. Then "After any reboot".
Timeouts: Docker stop timeout 30 s, Unraid shutdown timeout 180 s, VM shutdown 60 s.

## Common failures
- **Drive container "blind"** (sees the empty folder under the mount; Tower tab says so): it was started before the mount. Check the mount, then run "Start Drive containers" (it restarts blind ones).
- **Mount down or stale:** run its Start Mount script; then "Start Drive containers". Never delete `appdata/rclone/`: it is the Drive cache and can hold files not yet uploaded (57 GB for the media drive).
- **Moony or Floo keep restarting:** the vault isn't reachable (pandora mount). Fix the mount; they recover alone.
- **Container in a restart loop or unhealthy:** `docker logs --tail 50 <name>`. For an app with a database, check the database container first.
- **App can't reach its database:** paperless, joplin, chevereto and TubeArchivist connect through tower's own address and a port, not the container name (ports in `private/machines-private.md`). authentik uses container names `postgres` and `redis` on network `ibranet`.
- **authentik-worker unhealthy** ("hasn't updated heartbeat"): `docker restart authentik-worker` (fixed this way 2026-12-06).
- **Docker image ≥ 85 % full** (Tower tab warns): run the User Script `delete_dangling_images` by hand. To grow it: Settings → Docker, stop Docker, raise the size; growing keeps the containers (done 2026-12-14: 64 → 128 GB). **Never delete or recreate docker.img without a backup**: Nextcloud AIO's volumes and a few anonymous volumes (e.g. Quickdrop's files) live inside it.
- **MCP-Nextcloud exited after a Docker restart:** it started before Nextcloud was ready (502 on its OpenID address). Start it by hand once Nextcloud is healthy: `docker start MCP-Nextcloud` (needed 2026-12-14).
- **openbot.run shows tower "not connected":** openbot repo README, section "If openbot.run shows tower not connected": `docker exec openbot openbot status`; if signed out, Bhargav runs `docker exec -it openbot openbot login` (email code; fixed this way 2026-12-08). After a Docker restart the state cleared by itself on 2026-12-14. The cause of the 2026-12-08 sign-out is unknown 🔍.
- **Cache (NVMe) filling up:** look at Jellyfin transcodes (`appdata/binhex-jellyfin/cache/transcodes`, safe to empty when nothing is playing), the rclone cache, `nextcloud/`, `domains/` (VM disks).
- **Nextcloud problem:** use the AIO interface (container nextcloud-aio-mastercontainer); never stop, update or remove its containers with docker commands.
- **A disk fails:** single parity (parity2 slot empty). Replace the disk and let Unraid rebuild it. The backups sit on disk1, so they are rebuilt too.

## Restore from the Appdata Backup
Backups: `/mnt/disk1/backups/appdata/ab_<date>_<time>/` (one `<container>.tar.gz` each, templates `my-*.xml`, flash zip, `vm_meta.tgz`, `checksums.sha256`). Kept: at least 4 sets; older than 60 days deleted. Manual runs only.
- **One container:** Utilities → Backup/Restore Appdata → Restore. Pick the set, tick the container, restore to the original place: the plugin stops it, unpacks, starts it again. Files created after the backup stay in place; for a clean restore first rename the folder (`appdata/<x>` → `appdata/<x>.broken`), restore, and delete the `.broken` copy once the app works. **For an app with a database, restore the app and its database from the same set.**
- **Try first without touching anything:** the Restore tab has a custom destination; restore there and look.
- **Container deleted entirely:** restore its template (tick it under templates) and its appdata, then Docker → Add Container → pick the template.
- **Flash drive dead:** make a new USB with the Unraid USB Flash Creator from the backup zip (`tower-v<version>-flash-backup-*.zip`), boot it, and move the licence to the new USB (Tools → Registration → Replace key). The zip holds the disk assignments, shares, plugins, User Scripts, Mad-Eye and the Docker templates.
- **Docker image lost:** recreate it, then reinstall containers from Apps → Previous Apps (templates); their appdata is untouched on the cache. Nextcloud would need its AIO borg restore.
- **VM:** only its definition is in the backup (`vm_meta.tgz`); the disks in `domains/` are not backed up.

## Containers: data, dependencies, backup
Appdata = `/mnt/user/appdata/<folder>` (on the cache NVMe). "Backup" = in the Appdata Backup. "Drive" = needs a Google Drive mount (no autostart; started by "Start Drive containers").
- **moony**: appdata `moony/` (history, home) + vault on the pandora Drive. Backup (not stopped). Restarts alone; needs the pandora mount.
- **floo**: appdata `floo/` (state, config) + vault read-only, `pensieve/` writable, Moony's pulse, Mad-Eye's status. Backup (not stopped). Needs the pandora mount.
- **lunabook**: appdata `lunabook/` + pandora Drive `lunabook-test/`. Backup. Drive. Network `pokeproxy`.
- **Hermes-Agent**: appdata `hermes-agent/` + the **whole pandora Drive read-write** (to be narrowed). Backup. Drive. `pokeproxy`.
- **Hermes-Agent-fun**: appdata `hermes-agent-fun/` + media Drive `pandora-fun/`. Backup. Drive. Network `hermes-fun-proxy`.
- **binhex-jellyfin**: appdata `binhex-jellyfin/` (cache excluded from backup) + media Drive (Pokeflix, youtube). Backup. Drive.
- **navidrome**: appdata `navidrome/` + media Drive `music/`. Backup. Drive.
- **FileBot**: appdata `FileBot/` + media Drive. Backup. Drive.
- **TubeArchivist group**: TubeArchivist-Redis (`TubeArchivist/redis`), TubeArchivist-ES (`TubeArchivist/es`), TubeArchivist (`TubeArchivist/` + media Drive `youtube/`; Drive). Backup, stopped together.
- **paperless group**: redis-paperless-ngx, postgresql16-paperless-ngx, paperless-ngx (`paperless-ngx/data`; documents in share `paperless-ngx` on the array, not in the backup). Backup, stopped together.
- **joplin group**: postgresql17-joplin (backup), joplin-server (no folders; only stopped with it).
- **chevereto group**: MariaDB-Official-Chevereto (`mariadb-official-chevereto/`), Chevereto (small appdata; images in share `chevereto` on the array, not in the backup). Backup, stopped together.
- **authentik group**: postgres (`/mnt/cache/appdata/dsmrdb/data`), redis (`redis/`), authentik, authentik-worker (`authentik/`). Network `ibranet`. Backup, stopped together; logins through authentik pause for a few minutes during a backup.
- **hindsight**: `hindsight/`, `hindsight-codex/` (own database inside). Backup. `pokeproxy`.
- **openbot** `openbot/data`, **Owlery** `owlery/`, **n8n** `/mnt/cache/appdata/n8n`, **MCP-Nextcloud** `nextcloudmcp/` (needs Nextcloud), **NGINXProxyManager** `NGINXProxyManager/` (letsencrypt + data), **Tinyauth** `tinyauth/data`, **vaultwarden** `vaultwarden/`, **homarr** `homarr/`, **homepage** `homepage/`, **DumbDrop** `dumbdrop/uploads`, **FileBrowserQuantum** `filebrowserQuantum/` (+ share "FileBrowser Files" on the cache), **binhex-syncthing** `binhex-syncthing/` (+ share `pandora` on the array), **duplicati** `duplicati/` (set up, never backed anything up): all in the backup.
- **Quickdrop**: `quickdrop/` in the backup; its uploaded files are in an anonymous Docker volume inside docker.img (not backed up).
- **OpenClaw**: `openclaw/`, stopped on purpose (later). Backup (not started by it).
- **Not in the backup:** bentopdf (no data), hometube (share `hometube` + a volume), jotty (share `jotty` on the array).
- **Nextcloud AIO** (13 containers, managed by its mastercontainer): volumes inside docker.img; user data in share `nextcloud`, **cache-only on the single NVMe, no parity** (144 GB); own borg backup to share `nextcloud_backup`, last run 9 Oct. Skipped by the Appdata Backup; to be looked at separately.
- **VMs**: nobita (running); its disk in `domains/` on the cache is not backed up. The Windows 11 VM was removed 2026-12-14.
- **pince group** (added 2026-12-14): `pince-router`, `pince`, RAGFlow's six containers and `ragflow-tei-cpu-1`. Appdata `pince-router/`, `pince/`, `ragflow/` (data in `ragflow/data/`). Books live in share `hogwarts` (array, parity). Whether these are in the Appdata Backup is 🔍 (new containers are skipped until switched on by hand). Details: `machines.md`.

## What protects what
Array (disk1, 8 TB) + 1 parity disk: survives one dead disk, not deletion. Cache NVMe (1 TB, single): no redundancy; appdata copies go to disk1 via the Appdata Backup. Google Drive data: Google's copy. Off-site copy of appdata: none yet.
