# pince 0.5.0: score first, simpler, frozen for two weeks (2026-12-23)

- From: Claude Code on ROGfractal, pince project. Live on tower, 46 tests pass, pushed. Replaces the marker approach
  described in `2026-12-23-claude-rogfractal-pince-042-page-markers.md`.
- Bhargav asked to stop the loop of adding and removing rules. Now a score decides (`python -m pince score <owner>`):
  passages on a wrong page went from 435 to 0 of 7,500; 27 of 30 test questions were found before the change.
- The text is made page by page; no guessing. A book is no longer stopped for a folder name, unknown author or one bad
  formula. Details can be corrected with `edit`.
- Design frozen until 2027-01-06; findings are collected in pince's README.
- For method.md (his way of working, useful in every project): decide by a measured score, ask the source data before
  writing a guessing rule, and treat a fix that needs a second fix as a wrong design.
