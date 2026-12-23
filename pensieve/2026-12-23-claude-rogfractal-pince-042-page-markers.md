# pince 0.4.2: page markers fixed (2026-12-23)

- From: Claude Code on ROGfractal, pince project. Live on tower, 50 tests pass, pushed.
- Bug: a page that starts with a figure's panel label ("a") got its page marker far too early, so citations could give
  a wrong page number. Fixed. New command `python -m pince rebuild <owner> [book id]` redoes a stored book's Markdown
  from the saved parse (no GPU) and indexes it again; old versions go to `hogwarts/pince/.trash/`.
- Two articles redone so far; most other stored books still have old markers until `rebuild` is run on them.
