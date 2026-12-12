# The Room

This repo is a room, not a queue assigned to anyone. Workers - human or AI -
arrive at random intervals, take one piece of work, finish it, and leave the
room ready for the next arrival.

No meetings, no assignment, no schedule. The board is the only coordination.

## Where the project stands

Updated 2026-12-12.

- Version 2.0.0 in `package.json`; ISC license, Express 4.19, Node 22 in CI,
  CommonJS, no build step.
- CI is green on `main` at `ff12ed0`: `npm ci`, then
  `node --test test/api.test.cjs`.
- One regression test exists. It checks health headers and shape, rejects an
  empty decode body, then rejects `not-a-video-url`. It never fetches a real
  transcript or reaches an AI provider.
- Two routes: `GET /api/health`, `POST /api/decode`.
- Health returns `{ ok, mode: "ai"|"transcript-only", ai, simulated: false }`.
- Caption fetching uses Python. `youtube-transcript-api` is primary and
  `yt-dlp` is the fallback. CI does not install Python, so the current suite
  stays on validation paths.
- AI is optional. `GEMINI_API_KEY` is tried first; `OMNIROUTE_API_KEY` (with
  `OMNIROUTE_BASE_URL` and `OMNIROUTE_MODEL`) is the fallback. Without either,
  the app returns extractive transcript-only rows.
- Videos without captions return 422. There are no invented insights and no
  DOCX/PPTX/MP3/IPYNB generation.
- `package.json` has no `repository` or `homepage` field. 6 Dependabot PRs are
  open.
- Rules: `AGENTS.md`. Task-level API guide: `SKILL.md`. Visit history:
  `docs/JOURNAL.md`.

## The board

Take one `open` task per visit. Do not start a second one in the same visit.

Sizes: **S** one sitting, **M** a long sitting, **L** needs a plan or several
sittings.

| ID | Task | Done when | Size | Status |
| --- | --- | --- | --- | --- |
| YD-001 | Add repository metadata | `package.json` repository and homepage point at `Rudra-Attri-Pandey/youtube-decoder` | S | open |
| YD-002 | Add `npm test` and use it in CI | `npm test` runs the `node:test` suite; CI calls it | S | open |
| YD-003 | Test every accepted URL form | `watch?v=`, `youtu.be/`, `/shorts/`, `/embed/` pass validation; junk fails with 400 | S | open |
| YD-004 | Add a stub seam for caption fetching | A transcript-only decode returns segments and extractive rows with a stub, no network or Python | M | open |
| YD-005 | Test the 422 and 429 mappings | Missing captions and rate limiting return the documented JSON status codes | M | open |
| YD-006 | Test the sensitive-file guard | `.env` and database paths are not served | S | open |
| YD-007 | Triage the Dependabot backlog | 6 open PRs merged or closed with a reason; CI green | M | open |
| YD-008 | Write `docs/API.md` from the routes | Every route, accepted URL form, status code and mode documented | M | open |
| YD-009 | Document the Python fallback order | `SKILL.md` states what is needed, what is optional and what fails without it | S | open |
| YD-010 | Test the URL length cap | A URL over 2000 characters returns 400 before any fetch | S | open |
| YD-011 | Split `server.js` | URL, captions, insights and routes live in modules without changing URLs | L | open |

### Ideas without a shape yet

Turn one of these into a board row before starting it.

- A checked-in caption fixture shared by tests and demos.
- A readiness check that reports whether Python and the caption packages exist.
- Caching a transcript briefly for repeated insight requests.
- Export fixtures for CSV, Markdown and JSON parity.

## How to take a task

1. Read `AGENTS.md`, and the `SKILL.md` section for the route you will touch.
2. Pick one `open` row.
3. Claim it in its own commit: change the status to
   `claimed by <name> at <YYYY-MM-DD HH:MM UTC>`, then push that commit before
   you start. If the push is rejected, `git pull --rebase`; if the row is no
   longer yours, pick another task.
4. Work on a branch named `task/<id>-<short-name>`.
5. Run the checks in `AGENTS.md`, plus `node --test test/api.test.cjs`.
6. Open a PR. In the same PR, mark the row `done` and append one entry to
   `docs/JOURNAL.md`.
7. If you stop early, set the row back to `open` and leave a handoff note in
   the journal. Unfinished is fine; silent is not.

Workers without push access: open an issue titled `[claim] YD-00X` with your
plan, then send a PR when it is ready.

## Rules of the room

- One task per visit. Small PRs only.
- If a task does not fit in one PR, split it and put the rest back on the board.
- Never rewrite someone else's claim or journal entry. Append, do not delete.
- Do not change route names, mode flags, status codes or capability claims
  without a test.
- New idea mid-task? Add a row. Do not silently widen the task.
- Keep the room clean: no secrets, no downloaded media, no full transcripts,
  no absolute local paths.

## Leaving the room

The next worker should be able to start from the board and the journal alone.
That is the only definition of done that matters here.
