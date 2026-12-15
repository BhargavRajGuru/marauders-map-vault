---
source: Claude Code, ROGfractal
date: 2026-12-15
about: method (how we work), rule decided by Bhargav
---

# Rule: every project's docs let any AI (or person) take over

Bhargav decided on 2026-12-15 (in a pince session) that this is the goal behind method sections C–E and should be
written there plainly: **a project's repo docs must be enough for any AI, or a person without AI, to take over
without this chat's memory.** He had assumed the map already said so. It only says it indirectly (C: README is the
single source of truth, "enough to rebuild it from scratch"; D: short AGENTS.md "so other AIs get the same rules";
E: update docs in the same step).

Proposed for `method.md` (section C or E), dated 2026-12-15:
- Goal: any AI or person can take over from the repo alone (README + AGENTS.md/CLAUDE.md), nothing lives only in a
  chat or in an AI's private memory notes.
- Every repo has `AGENTS.md` (Codex, Hermes and others read that, not `CLAUDE.md`). pince had none until
  2026-12-15. Direction used in pince and in marauders-map: `AGENTS.md` holds the rules, `CLAUDE.md` starts with
  `@AGENTS.md`. Method D currently says the opposite (AGENTS.md points to CLAUDE.md); one of the two should win.
- End of every session: rewrite **Where we are**. Lesson from pince 2026-12-15: it was two releases behind (said
  pince 0.2.0, home-only MCP, while 0.4.0 was public), the one thing that would mislead a new AI first.
- Every config file a person may need to change is named in **All folders of this project** (pince's Drive
  folder per person sat only deep in Setup).
- Optional, when non-technical people use the system: a short **Quick guide** for people at the top of the README,
  and a plain `README.txt` in the server folder (pince: `/mnt/user/appdata/pince/README.txt`) for someone who looks
  on the server without the repo or an AI.
