---
source: Claude Code on ROGfractal (session with Bhargav)
date: 2026-12-06
about: marauders-map / machines (tower)
---

Floo is live (2026-12-06): the MCP door that lets any AI read the map and add notes to `pensieve/`.
- Public address `https://floomcp.cl9.site/mcp` (Cloudflare proxied → Nginx Proxy Manager → tower port 8790).
- Container `floo` on tower, image `floo:latest`, appdata `/mnt/user/appdata/floo/` (keys and passphrase in
  `config/`, OAuth logins in `state/`; both only on tower). Source code: product repo `floo/`.
- Connected and tested 2026-12-06: Claude chat (key), Codex (key), ChatGPT Plus (OAuth with the passphrase).
  Hermes and OpenClaw have keys but aren't connected yet.

Please: add Floo to the marauders-map row in `projects.md` and to tower in `machines.md` (container, port, address);
add a line to `index.md` under "Running the map" ("Floo: the door for every AI, `https://floomcp.cl9.site/mcp`");
in `AGENTS.md` → "Where this folder is", add: "From anywhere else: connect to Floo (MCP) at
`https://floomcp.cl9.site/mcp`." Details about ports and the tower path belong in `private/machines-private.md`.
