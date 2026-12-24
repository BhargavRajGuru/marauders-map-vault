# Projects (home)

Every home project, where it lives and how it's doing. Each project's own `README.md` is its source of truth;
this list only points there. **Last checked:** 2026-11-28 on ROGfractal (panda-isles row added 2026-12-24, set active 2026-12-24, pince row updated 2026-12-23, marauders-map row 2026-12-15).

Status words: **active** · **paused** · **planned** · **done** · **retired** · **unknown** (not looked at yet).

| Project | What it is | Machine(s) | Folder (ROGfractal) | GitHub (private) | Status | Last checked |
|---|---|---|---|---|---|---|
| **Home Hermes** | Hermes Agent + Hindsight memory on Unraid; Discord/Telegram bots; daily capture | tower | `D:\projects\hermes-home(unraid)` | `BhargavRajGuru/hermes-home-unraid` | active | 2026-11-27 |
| **Home second brain** | Obsidian vault `cluttered-mind` + `/journal` (Claude Code) that turns the inbox into daily pages | ROGfractal, Google Drive | `D:\projects\setup-secondbrain-home-windows` (code); vault `G:\My Drive\megadrive\pandora\cluttered-mind` | `BhargavRajGuru/setup-secondbrain-home-windows` | active, parts untested | 2026-11-27 |
| **Lunabook** | Planned dashboard webapp for the second brain (journal, moods, habits, chat with Hermes). Test on nobita, then a container on tower | nobita → tower | `D:\projects\lunabook`; nobita `~/projects/lunabook` | `BhargavRajGuru/lunabook` | stage 1 done; stage 2's five steps built and pushed 2026-12-01: real files, an index (ten years load in 0.2 s), recent history only, Polaroid thumbnails, a yearly task archive, an outbox so no change is lost, live updates between devices. Two reviews done and fixed. Also built 2026-12-01: Must/Should/Want, Eisenhower Matrix, Plan Your Days, a day timeline with drag and drop, and the small gaps (people rename, habit archive and pauses, feelings editor, Back button, .heic prints). Next: a test with real journal pages, then stage 4 (tower); Hermes last, as the user decided. Container `lunabook` also runs on tower (image `ghcr.io/bhargavrajguru/lunabook:latest`, healthy, read 2026-12-06). Container `lunabook` runs on nobita at `http://100.102.104.74:9130` (Tailscale only). A throwaway Playwright browser image is kept on nobita until the project is finished. `D:\projects\lunabook` last pulled 2026-11-28, so pull it | 2026-12-01 |
| **pince** | Library for AI: physics books and research articles parsed once by MinerU into Markdown (+ LaTeX), kept next to the PDF, indexed by RAGFlow on tower; any AI searches it through the pince MCP and cites book and page. Files are the library, RAGFlow is a rebuildable index. One shelf per person (Bhargav; his sister Anshika, since 2026-12-14). Named after Madam Pince | ROGfractal (MinerU on the RTX 2080 Ti, in WSL) → tower (pince-router, pince, RAGFlow, share `hogwarts`) | `D:\projects\pince` | `BhargavRajGuru/pince` (private, pushed 2026-12-14) | **working**: build steps 1–6 done 2026-12-14 (contracts v1, MinerU GPU node, router, pince service, RAGFlow search); pince 0.5.0 (all 43 books redone, 0 wrong-page of 8,921 passages, 26/30 test questions in top 5; score-based, page-by-page text, `rebuild` command, 2026-12-23; design frozen until 2027-01-06; 0.4.1 read names from file names) has a public MCP at `https://pincemcp.cl9.site/mcp` (Bhargav's Claude Code uses it; Anshika's Drive door and shelf set up); first book *Python for the Lab* searchable. Docs for people and any AI done 2026-12-15 (Quick guide, `AGENTS.md`, `README.txt` on tower). Not yet: GPU node autostart after reboot; Codex and Hermes not connected; Lunabook drop zone (step 9); Telegram alerts. Details: pince README | 2026-12-15 |
| **panda-isles** | A small 3D world in the browser, a family gift. A surprise: not to be mentioned outside the map | ROGfractal; where its server will run is not decided | `D:\projects\panda-isles` | none yet | active: step 1 (small world, walking and sailing) built on branch `step-1-tiny-world`, tested on ROGfractal, not yet on a real phone | 2026-12-24 |
| **Hermes fun** | Separate throwaway Hermes for testing (`Hermes-Agent-fun`). Kept apart from Home Hermes on purpose | tower | `D:\projects\hermes-fun` | 🔍 | active? 🔍 | not read |
| **OpenClaw** | OpenClaw assistant on Unraid with FreeLLMAPI on Hetzner, Telegram, Evernote `/scratch` | tower, Hetzner | `D:\projects\openclaw\openclaw-setup` | none yet (git repo, no commits) | working, last change 2026-10-26 | 2026-11-27 |
| **Nextcloud + MCP** | Nextcloud AIO on Unraid; Nextcloud MCP server at `nextcloudmcp.cl9.site` for Claude/ChatGPT | tower | none | none | unknown (started 2026-10-31) | from old notes only |
| **openbot** | OpenBot ([nightly-labs/openbot](https://github.com/nightly-labs/openbot)) as Docker on Unraid, used via openbot.run/app; learning to build agents. Agents: Dobby (chat, planned), **Mrs. Norris** (work-time watcher via Owlery, working 2026-11-30), **Molly** (Grocy kitchen agent via grocy MCP, working 2026-11-28) | tower | `D:\projects\openbot` | `BhargavRajGuru/openbot` | started; Molly and Mrs. Norris working; Hindsight memory for Molly planned (own bank `openbot`) | 2026-11-30 |
| **D:\hermes** | Not looked at | ? | `D:\hermes`: **not on D: any more** (Claude still keeps its memory under `~/.claude/projects/D--hermes`) | ? | unknown, folder gone | 2026-11-28 |
| **Owlery** | One Docker container for all Telegram bots (buttons, no AI) + one MCP server for all AIs. First module: `timetracker` (Toggl Track timer for Mrs. Norris) | tower | `D:\projects\owlery` | `BhargavRajGuru/owlery` | **running on tower**: Mrs. Norris (Telegram + OpenBot), `owlerymcp.cl9.site` | 2026-11-30 |
| **grocy-ai** | Grocy-next (stock, recipes, shopping) + mcp-grocy MCP server so AI can use it (Claude Code now, phone later) | pippo (Hetzner) | `D:\projects\grocy-ai` | `BhargavRajGuru/grocy-ai` | active, first version working (phone access not yet) | 2026-11-28 |
| **marauders-map** | This map (the vault) and its guard Moony | all; Moony on tower | vault `G:\My Drive\megadrive\pandora\marauders-map` (tower `/mnt/disks/gdrivepandora/marauders-map`); product repo `D:\projects\marauders-map` | `BhargavRajGuru/marauders-map` (product only: Moony's code, templates, skill, plan); vault history backed up off-site to private `BhargavRajGuru/marauders-map-vault` (pushed by Moony, deploy key; push tested 2026-12-06) | active; vault live in Google Drive, Moony running on tower (Docker, `/mnt/user/appdata/moony/`); Floo (MCP door for every AI) live at `https://floomcp.cl9.site/mcp`, connected 2026-12-06: Claude chat, Codex (ROGfractal desktop app, own key), ChatGPT Plus (OAuth); Hermes and OpenClaw have keys, not connected yet. Dashboard live 2026-12-06 at `https://floomcp.cl9.site/dashboard` (brain graph, status light per AI, Moony's health, last backup, log activity, waiting questions, read from `_moony/waiting.md` in both heading and bullet form (fixed 2026-12-06); Floo passphrase login; plain web pages, no MCP tokens; Moony writes heartbeat `pulse.json` outside the vault, Floo reads it). Review light on the Brain tab (live 2026-12-06): green/amber/red; red pauses Moony until Bhargav resumes or undoes on the dashboard (rules in `pensieve/README.md`). Tower tab (`#tower`) shows Mad-Eye, the read-only watcher on tower (code: product repo `madeye/`). Code: product repo `floo/` (`floo/dashboard.py`, `floo/dashboard.html`). Setup kit for a second, separate map (e.g. work) ready 2026-12-06: `SETUP.md` (new map in ~30 min), `vault-template/`, `templates/map-skill/SKILL.md` in the product repo; start by telling an AI on the target machine: "Follow SETUP.md in the marauders-map repo on this machine. Ask me only for the values in step 0." Home values are now settings (Moony `OWNER_NAME=Bhargav`; Floo `FLOO_HOST=tower`, `FLOO_ALIASES`, `FLOO_ABOUT`); Tower tab shows only when Mad-Eye is mounted. Home Moony and Floo rebuilt with them and checked; fresh install tested on tower with throwaway names, then removed. Work map itself not built: check the company's data policy first; if no public address is allowed, run laptop-only. **Dashboard, 2026-12-10 (live, Bhargav's yes):** Tower tab has a Hindsight card (Hindsight 1.3.0 healthy; no requests since 2026-12-06 because he has not used it, not a fault); new Pippo tab (Mad-Eye in Python on pippo, `/opt/madeye/`, every minute from `/etc/cron.d/madeye`; Honcho's token counters off until `METRICS_ENABLED` is set in its stack). **Lumos** (spare status page, Tower and Pippo tabs only) live at `https://status.cl9.space:8443` on pippo (systemd, own passphrase, not through Pangolin) so status stays visible when tower is down; tested 2026-12-10 with tower silent. Next: Lumos files from the GitHub repo, Telegram alerts, delete ROGfractal's SSH key on tower and pippo (herdr uses it for pippo), tighten open ports on pippo; details in product repo `plan.md`, `lumos/README.md` | 2026-12-10 |

### On nobita (read over SSH 2026-11-27; only names, remotes and last commit, contents not read yet)
| Project | Folder on nobita | GitHub | Last commit | Status |
|---|---|---|---|---|
| **profile-archive** | `~/profile-archive` | `BhargavRajGuru/profile-archive` | 2026-11-25 "Record filename suffix verification and deployment" | active? 🔍 |
| **surfer** | `~/projects/surfer` | none (a fork, no `origin`) | 2026-11-22 "Document the fork for people and coding agents" | active? 🔍 |
| **the-three-musketeers** | `~/the-three-musketeers` | `BhargavRajGuru/the-three-musketeers` | 2026-03-17 | unknown 🔍 |
| **academic-cv** (website) | `~/website/academic-cv` | `BhargavRajGuru/academic-cv` | 2026-01-07 | unknown 🔍 |
| **foolish.me** (website) | `~/website/foolish.me` | `BhargavRajGuru/foolish.me` | 2026-01-05 | unknown 🔍 |
| **newfoolish.me** (website) | `~/website/newfoolish.me` (no commits) + `~/website/newfoolish.me_backupandtrash` (`BhargavRajGuru/newfoolish.me`, 2026-01-06) | see left | | unknown 🔍 |
| hugo-theme-academic-cv | `~/website/hugo-theme-academic-cv` | upstream `HugoBlox/…` (not yours) | | theme copy |
| kit (HugoBlox) | `~/website/repo/kit` | upstream `HugoBlox/kit` (not yours) | 2026-01-26 | website tooling copy |

Other folders/scripts in nobita's `~` not looked at yet: `reference-manager`, `crazyforinsta` + `*insta.sh`,
Jupyter launchers (`jupyter_mamba/pftl/pydwf/scarlet/trinket.sh`), Hugo tmux launchers (also `anshikamishra.com`,
`ikigai`), `mount_pinkdrive.sh` / `mount_sdrive.sh`, `backup`, `condaenv`, a RustDesk `.deb` + backup.

## How they connect
```
Home Hermes (tower) ──writes──► Google Drive pandora/inbox ──/journal (ROGfractal)──► vault cluttered-mind
        ▲                                                                                 │
        └──────────────── Lunabook (nobita for testing, later tower) reads/chat ◄─────────┘
Hermes fun · OpenClaw · Nextcloud MCP: separate, share only the Unraid server (and NPM / cl9.site)
grocy-ai: separate, on pippo (Hetzner), behind Pangolin on cl9.space
Owlery (tower, running): Telegram button bots ──MCP──► Mrs. Norris in openbot (and Claude Code, Hermes)
```
Shared pieces: domain **cl9.site** (Cloudflare + Nginx Proxy Manager on tower), the network `pokeproxy`.

## To do
- [ ] Add one line to Home Hermes's and OpenClaw's memory: "only when developing or maintaining a home project,
  read marauders-map first; never for everyday chat" (they don't read Claude skills). Postponed by him 2026-11-27.
- [ ] Read each nobita project's README and fill its row (what it is, status).
- [ ] Decide which nobita scripts/folders are projects of their own.
- [ ] Remove the GitHub token stored inside `foolish.me`'s git remote on nobita (revoke it on GitHub first).
- [ ] Read `D:\projects\hermes-fun` and `D:\hermes`, fill their rows.
- [ ] openbot: record how it runs on tower (image, ports, appdata). (README + repo done 2026-11-30.)
- [ ] OpenClaw: first commit and a private GitHub repo.
- [ ] Nextcloud + MCP: does it need its own repo? Check what's running.
