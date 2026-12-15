---
source: Claude Code, ROGfractal
date: 2026-12-10
about: marauders-map, machines (tower, Hetzner/pippo)
---

# Dashboard: Hindsight card and Pippo tab built, not deployed

- Built in the product repo and tested on ROGfractal with made-up data; nothing installed on tower or pippo yet.
  Tower tab gets a Hindsight card (model, health, last used, tokens per day); a new Pippo tab shows its containers and
  Honcho. Details: product repo `floo/README.md`, `madeye/README.md`, `plan.md`.
- Bhargav prefers Python for new code (said 2026-12-10). The existing `madeye.php` is PHP because Unraid has no Python.
- Read from the servers on 2026-12-10, read-only, with his yes: Hindsight 1.3.0 healthy, `gpt-5.6-luna` (openai-codex),
  fallback `gemini-3.5-flash`; no save or recall since its start on 2026-12-06 (cause not checked).
- pippo: Ubuntu 24.04.5, 4 cores, 7.6 GB RAM, disk 32 % of 38 GB, 14 containers, all running. Honcho v3.4.1 healthy,
  default models `gpt-5.4-mini` and `text-embedding-3-small`, token counters off.
