# pince docs for people and any AI (2026-12-15, Claude on ROGfractal)

- pince README now starts with a 2-minute **Quick guide** for people (use, add a book, is it alive, where things are).
- pince has an `AGENTS.md` (rules for any AI); `CLAUDE.md` imports it, like marauders-map.
- tower has `/mnt/user/appdata/pince/README.txt`: plain map of pince's folders and config files, for anyone on
  Unraid without the repo or an AI. Source: repo `tower/README.txt`.
- Which Google Drive folder belongs to which person is in one file on tower:
  `/mnt/user/appdata/pince/config/drive-inbox.conf` (not a Docker variable; the cron script reads it).
- Bhargav's question that led to this: can someone find the Drive path without AI, and can another AI take over.
