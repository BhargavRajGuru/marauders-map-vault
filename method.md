# How we work on home projects

Learned from the home repos that work well (`hermes-home-unraid`, `setup-secondbrain-home-windows`, `lunabook`,
`openclaw-setup`). Written 2026-11-27. New rule learned → add it here, dated.

## A. Talking
- **One thing at a time.** Short, plain answers; he reads the docs too, so no jargon walls. When guiding him
  through a fix: **one step per reply**, then wait for his result. No "Step 1 / Step 2", no "if that fails" backups up front.
  Still do the full research and thinking behind each step; only the *output* is short. Less to read = focus, no
  overwhelm, and fewer tokens.
- **Discuss first, then execute.** Planned projects stay docs-only until he says "build".
- **Ask before using any other machine** (nobita, tower, pippo), every time, even for something read-only,
  temporary or that the method suggests (creating a repo with `gh`, a test build, an SSH check). Say which
  machine and exactly what will run or be left behind; wait for his yes. "Build" or "go ahead" covers only
  the machine he is working on. Learned 2026-11-30: an AI used nobita for repos, a clone and a Docker test build
  without asking.
- **Verify before claiming.** Read the real file, run the real command. "Working" means confirmed; anything else is
  marked 🔍 unverified.
- When he says something is wrong: check first, report what you found, then ask.
- Name things so more of the same kind fit later (e.g. `nextcloudmcp.cl9.site`, not `mcp.cl9.site`). (2026-10-31)
- Dates always YYYY-MM-DD.
- **Finish the project first.** Things not needed to make it work (backups, nice-to-haves) are not done now, but
  written in the project README under **To-do → Later** so they aren't forgotten. (2026-11-30)
- **Decide by a measured score, not by guessing rules.** Ask the source data before writing a guessing rule. A fix
  that needs a second fix means the design is wrong. Learned from pince (2026-12-23): adding and removing rules went
  in loops until a score (`pince score`) decided; wrong-page passages went from 435 to 0 of 7,500.

## B. One project = one repo
- Every home project has **one git repo**, backed up to a **private GitHub repo** under `BhargavRajGuru/`.
- On ROGfractal it's `D:\projects\<repo>`; on nobita `~/<repo>`. Clone the same repo on every machine that needs it.
- **No secrets** in any repo, ever. Keys/passwords/tokens live on the server (Unraid templates, `.env`) and in his
  password manager. Record only the **names** of secret variables.
- Separate projects stay separate, even if they look alike (Home Hermes vs Hermes fun).

## C. The project's README.md is the single source of truth
Written so **a human can read all of it and an AI only needs a small part** (saves tokens).
Start from `templates/README.md`. Sections, in this order (leave out what doesn't apply):
1. Title + one paragraph: what it is, for whom.
2. **Where we are** (≤ 15 lines, always at the top): status + date, last done, next step, open problems,
   big warnings. Rewritten (not appended to) after every session.
   Then a **Contents** list with links, so an AI can jump to one section.
3. **All folders of this project** (when it spans more than one place): folder, backup, what's in it.
4. **What works / tested?** table: part · ✅/❌ · evidence and date.
5. **The big picture**: a small text diagram + a table of key values.
6. **Setup / what's installed**: exact values *read from the real system*, with "read on YYYY-MM-DD".
   Enough to rebuild it from scratch.
7. **Looking after it**: update routine, backup, recovery, lessons learned.
8. **To-do and ideas**: checkboxes. For plans: labels ✅ decided · 💡 proposed · ❓ open · 🔍 unverified.
9. **Change log**: one row per change, absolute date.

### How an AI reads (token budget)
0. Does the request touch the home setup (projects, machines, how we work, his profile, people or topics in the
   map)? If not, read nothing here. (2026-12-06; replaces "project work only" from 2026-11-27)
1. `marauders-map/AGENTS.md` → `index.md` → `projects.md` (one line per project). Stop if that answers the question.
2. The project's **Where we are** block + Contents. Stop if that answers it.
3. Only the one section the task needs (search for its heading; don't load the whole file).
4. The whole README only for a review or a docs audit, or when he asks.

### One fact, one place
`projects.md` holds a one-line status and a date, nothing more. Details live only in the project's README.
`timeline.md` holds dates of milestones only. If a fact would go in two places, write it in one and link it.

## D. The project's CLAUDE.md (and AGENTS.md) is short
Start from `templates/CLAUDE.md`: read the README first; the repo's own rules; and the closing line
"after any change: update README (section, to-dos, change log), commit, push".
**Since 2026-12-15 (Bhargav's decision):** every repo has `AGENTS.md`, which holds the rules (Codex, Hermes and
others read that, not `CLAUDE.md`); `CLAUDE.md` starts with `@AGENTS.md`. This is how pince and marauders-map
are done; it replaces the older "AGENTS.md points to CLAUDE.md".

## E. Keeping it alive
- **Goal (Bhargav, 2026-12-15): a project's repo docs are enough for any AI, or a person without AI, to take over
  without this chat's memory.** Nothing lives only in a chat or in an AI's private memory notes.
- At the end of every session rewrite **Where we are** (lesson from pince, 2026-12-15: it was two releases behind
  and would have misled a new AI first).
- Every config file a person may need to change is named in **All folders of this project**, not only deep in Setup.
- Optional, when non-technical people use the system: a short **Quick guide** for people at the top of the README,
  and a plain `README.txt` in the server folder (pince: `/mnt/user/appdata/pince/README.txt`) for someone who looks
  on the server without the repo or an AI.
- Update docs **in the same step** as the work, never "at the end".
- After every change: README (Where we are + change log) → commit → **push**. Then, if anything about *where*
  changed, drop a note in marauders-map's `pensieve/` (Moony updates the map); add a milestone for `timeline.md` to
  the same note if something was reached.
- Now and then (and whenever we touch the map): run `scripts/census.sh` on each machine; every repo it reports as
  missing gets a row in `projects.md` (or goes in its "ignored" list).
- Facts change: re-read them from the system and update the date, don't patch from memory.
- If he works on another machine, `git pull` first.

## F. Starting a new project
1. Ask what it is and which machine it runs on. Pick a short, extendable repo name.
2. Make the folder (`D:\projects\<repo>` or `~/<repo>`), `git init`, copy both templates, fill the title and status (planned).
3. Drop a note in marauders-map's `pensieve/` with the new project's row for `projects.md` (and `machines.md` if a
   new machine appears); Moony files it.
4. Create the private GitHub repo and push. `gh` is logged in on ROGfractal (since 2027-01-01); **ask him first**, or let him create the repo on
   github.com. With his yes, from ROGfractal:
   ```bash
   gh repo create BhargavRajGuru/<repo> --private
   git remote add origin https://github.com/BhargavRajGuru/<repo>.git
   git push -u origin main
   ```
   Run git yourself when you have a shell; give him the commands only when you can't.
5. **Projects that run on tower** (Bhargav, 2027-01-01): do it the way Owlery and Lunabook do: push to GitHub, GitHub Actions tests and builds the image on ghcr.io, tower pulls it through an Unraid template (update button); secrets only in the Unraid form. Look up how it was done before instead of inventing a new way. App images are private by default (Bhargav, 2027-01-01); tower pulls them with its read-only ghcr.io login (see `machines.md`).
   Never put a token inside a remote URL.
5. Brainstorm into the README first (decisions, open questions). Build only when he says so.

## G. The second brain
Its layout and AI permissions live in the vault: `cluttered-mind/MAP.md` and `SKILLS.md` win over any repo.
`ME.md` is his alone, never edit it. The vault has no git; undo is Obsidian File recovery + Drive versions.
