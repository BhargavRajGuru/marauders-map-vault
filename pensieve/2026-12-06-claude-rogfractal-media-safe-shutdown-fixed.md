---
source: Claude Code on ROGfractal
date: 2026-12-06
about: machines.md (tower row)
---

# tower: media safe shutdown fixed

With Bhargav's yes (2026-12-06), "Google Drive Media - Safe Shutdown Cleanup" on tower was fixed in place (no
copy kept, his choice): it now finds rclone by its command line and skips containers without mapped folders.
Tested with a throwaway copy: it would stop exactly the 5 media containers (binhex-jellyfin, FileBot, navidrome,
TubeArchivist, Hermes-Agent-fun). Both safe-shutdown scripts (pandora and media) now work; run both before a
reboot. This replaces the "waiting for his yes" in the pandora safe-shutdown note.
