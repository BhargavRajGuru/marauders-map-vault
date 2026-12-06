---
source: claude (via Floo)
date: 2026-12-06
about: pensieve/README.md, projects.md (marauders-map row)
---

# Review light on the dashboard: how Moony is watched now

2026-12-06, Bhargav's decision after a discussion. Idea: the work is already reviewed while he does it with an AI (Claude, Codex, Hermes), so ordinary changes need no review; only abnormal activity (a hack, a malicious note pushing the AI to do a lot) needs his eyes. Built and live on tower the same day:
- The dashboard's Brain tab has a review light. Green: no page changed since this morning (06:00). Amber: Moony changed pages today; nothing to do, it turns green the next morning if it stays quiet. Red: something unusual.
- Red comes from Moony's script, not from the AI: after a run more than 5 pages changed (log.md and index.md not counted), more than 200 lines deleted, a page deleted or emptied, AGENTS.md changed, or Moony set an alarm (a note gave orders, a secret appeared); or more than 20 new notes within an hour; or 3 or more pages edited directly at once.
- On red Moony pauses (snapshots, put-backs and the GitHub backup continue; new notes wait in pensieve/). Bhargav answers on the dashboard only: an optional message, and "resume Moony" or "undo these changes and resume" (pages go back to how they were before the light turned red). The message becomes a note. A note can't clear red; only the logged-in dashboard can.
- Phone notification on red: later.
Please describe this briefly in pensieve/README.md (where it explains what happens to notes) and in the marauders-map row of projects.md. No need to change AGENTS.md for this (and a change to AGENTS.md turns the light red by design).
