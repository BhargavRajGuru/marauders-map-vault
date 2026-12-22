# pince: Drive door takes each file once (2026-12-22)

- From: Claude Code on ROGfractal, pince project.
- The second owner's first real upload arrived through the Drive door (41 PDFs, subject `physics`).
- Files she uploads belong to her Google account; tower can copy them but Drive refuses to let it trash them (403).
  The door (`/mnt/user/appdata/pince/drive-inbox.sh`) now remembers what it took in `data/drive-taken/<owner>.txt`
  instead of relying on the delete. Tested, deployed, pushed. Old script kept as `drive-inbox.sh.bak-20261222`.
- Open: about half of the articles went to `_problems` because pince could not work out author/year from the PDF,
  although the file names carry them (`Author_Year_Title.pdf`). A few got a wrong name from bad PDF metadata.
