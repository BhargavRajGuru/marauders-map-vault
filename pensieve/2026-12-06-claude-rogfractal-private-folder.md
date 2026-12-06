---
source: Claude Code on ROGfractal (session with Bhargav)
date: 2026-12-06
about: machines / vault structure
---

Bhargav decided in this session (2026-12-06), as part of step 2 (Floo, the web address for all AIs):
a new folder `private/` in the vault holds details that must never leave home: IP addresses, SSH and login
notes, which key works where, ports. **Floo will never serve `private/`**, so AIs reaching the map from outside
can't read it.

Proposed change (needs his yes, so it belongs in `_moony/waiting.md` until he answers):
1. New page `private/machines-private.md` with every IP address, SSH/login note, key note and port that is now
   in `machines.md` (today 3 lines contain such details: tower, nobita, Hetzner/pippo rows).
2. In `machines.md`, replace those details with "see `private/machines-private.md`".
3. Add `private/` to `index.md` with the note "never served by Floo; only for AIs at home".
4. Add one line to `AGENTS.md` → Write: "IPs, logins, keys and ports go in `private/`, never in other pages."
