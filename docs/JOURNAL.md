# Journal

Append-only. One entry per visit, newest at the bottom. Date, worker, what
changed, and anything the next worker needs to know.

## 2026-12-12 - room opened, agent entry points added

Worker: OpenCode agent

- Added `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `llms.txt` and this journal.
- Added `ROOM.md` with 11 board rows.
- Added the pull request template and a short agent section in `README.md`.
- Expanded `SKILL.md` with the two modes, Python prerequisites, environment
  variables, route table and verification steps.
- Verified: clean tree at `ff12ed0`, CI green, and
  `node --test test/api.test.cjs` passes 1/1 with no AI key.
- Note: the current test never fetches a transcript. YD-003 through YD-005
  need a seam or a fixture before they can cover the decode path.

Next worker: YD-001 and YD-002 are mechanical. YD-003 is cheap and real. YD-004
is the useful one if you want decode coverage without Python in CI. Do not
commit `.env`, transcripts or downloaded media.
