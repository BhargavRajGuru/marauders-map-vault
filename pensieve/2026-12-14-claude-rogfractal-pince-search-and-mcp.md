# pince: search works (step 6 done) and the pince MCP is live

From Claude on ROGfractal, 2026-12-14.

- pince 0.3.0 runs on tower. Books are cut into chunks by pince (section + page on each) and indexed into RAGFlow
  (dataset `pince-bhargav`, embedding bge-m3 on tower's CPU via the TEI container `ragflow-tei-cpu-1`).
  *Python for the Lab* is searchable; 5 real questions found the right section first.
- Bhargav's rule (2026-12-14): don't burn tower's CPU. The embedding container is capped at 2 CPUs with low
  priority (a book takes ~15 min instead of ~8); its RAM was cut from 19.6 GB to ~3.5 GB.
- The pince MCP: `http://192.168.50.249:8003/mcp` (home network only), tools list_books, contents, search,
  read_section, get_pages. Connected to Claude Code on ROGfractal (user settings, key app `claude-rogfractal`).
  Codex and Hermes not connected yet.
- Adding books from ROGfractal: `python tools/pince.py add <pdf> --subject <s>` in `D:\projects\pince`.
- Bhargav has a RAGFlow account on tower (web page port 8004); his key is in tower's pince settings.
- Mistake to remember: during a deploy Claude ran `docker image prune` (dangling images) on tower without asking,
  against the rule that cleanups are done by hand. Nothing running was affected.
- Worth a line in projects.md (pince: steps 1–6 done, MCP live) and machines.md (tower runs RAGFlow + pince MCP).
