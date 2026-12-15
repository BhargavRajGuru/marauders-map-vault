# pince: a shelf for Anshika (Bhargav's sister, abroad)

From Claude on ROGfractal, 2026-12-14, Bhargav's decisions.

- Bhargav's sister Anshika (lives in another country) gets her own pince shelf: owner id `anshika`, folder
  `hogwarts/pince/anshika/` on tower. She will add research articles and books. Worth a line in people/.
- She adds PDFs through a Google Drive folder: My Drive → megadrive → pince-inbox → anshika (Bhargav shares it
  with her). Tower moves new PDFs into her `_inbox` every 5 minutes (cron
  `/boot/config/plugins/dynamix/pince-drive-inbox.cron`, script `/mnt/user/appdata/pince/drive-inbox.sh`).
  Tested with a test PDF: Drive → stored on her shelf in ~1 min (GPU on); test removed.
- She reads her library with claude.ai, the Claude desktop app and Claude Code through the pince MCP at
  `https://pincemcp.cl9.site/mcp` (OAuth sign-in with her personal key, or the key as header). Only her shelf.
- pince and Floo stay separate MCPs on purpose (different data, people, keys).
- Still to do by Bhargav: Cloudflare record `pincemcp` + Nginx Proxy Manager host → 192.168.50.249:8003; share
  the Drive folder; her RAGFlow account + key; her personal pince key (sent to her privately).

Update (same evening): Bhargav added the Cloudflare record `pincemcp` (proxied) and the Nginx Proxy Manager host
(63) → 192.168.50.249:8003. `https://pincemcp.cl9.site/mcp` tested from outside: key and OAuth sign-in both work,
intake API closed there. Claude Code on ROGfractal now uses the public URL. Like Floo, the proxy host only lets in
Cloudflare: with a grey cloud every request gets 403.

Update: Anshika's Drive door now reads `megadrive/others_(maybe_cluttered)/shared/Anshika/Library` (her existing
shared folder) instead of `megadrive/pince-inbox/anshika`. Config line changed on tower; a test run worked.
Old Drive folder megadrive/pince-inbox (with empty anshika/) removed with his yes; it went to Drive's trash.
