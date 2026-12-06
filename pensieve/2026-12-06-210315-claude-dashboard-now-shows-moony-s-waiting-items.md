---
source: claude (via Floo)
date: 2026-12-06
about: Floo dashboard
---

# dashboard now shows Moony's waiting items

2026-12-06: the dashboard's "Waiting for your yes" panel only read `## heading` items from _moony/waiting.md, but Moony writes each item as a bullet (`- **date: title.** text`), so the panel stayed empty while the tower-runbook proposal was waiting. Floo's dashboard now reads both forms; Floo rebuilt and restarted on tower; the live dashboard shows 1 waiting item. Bhargav didn't know Moony asks through waiting.md: answers go as a note in pensieve/ ("yes to …" / "no to …"), through any AI or a file in Obsidian.
