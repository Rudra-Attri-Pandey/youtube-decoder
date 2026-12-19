# AGENTS.md

Guidance for AI coding agents working on YouTube Decoder.

## What this is

YouTube Decoder is a single-process Express application (ISC) that takes a
YouTube URL, fetches the real captions through a Python helper, and optionally
asks Gemini or an OmniRoute-compatible LLM for timestamped insights. Without an
AI key it runs in transcript-only mode and returns extractive rows instead of
invented insights. Exports happen in the browser. It is stateless.

## Start here

Contributing at random? `ROOM.md` holds the live board, the claim protocol and
the current state. This file holds the rules you must follow while you work.
Task-level usage lives in `SKILL.md`.

## Hard constraints

- Node 22 is what CI runs. CommonJS (`require`) only, no build step.
- The app must work with no AI key. Transcript-only mode is a supported product
  state. `GET /api/health` reports `mode: "transcript-only"` and `ai: false`.
- Every insight must come from the video's actual transcript. Never invent a
  timestamp, a category, a confidence score or an insight. Videos without
  captions return 422, not fake rows.
- Caption fetching shells out to Python. `youtube-transcript-api` is primary
  and `yt-dlp` is the fallback. Do not add another runtime dependency without a
  board row.
- Exports are CSV, TXT, Markdown and JSON from real data. There is no DOCX,
  PPTX, MP3 or IPYNB generation; do not add or claim one.
- URL validation accepts `watch?v=`, `youtu.be/`, `/shorts/` and `/embed/`.
  Reject everything else with 400. Keep the 2000-character cap.
- Keep the sensitive-file guard for `.env` and database files.
- `server.js` owns the routes. Do not rename or reshape them without updating
  `README.md`, `SKILL.md` and the tests.
- Never commit `.env`, `.env.local`, `data/`, `*.db`, logs, transcripts or
  downloaded media. Use synthetic or public fixtures.
- One Express process and no new frameworks.

## Layout

- `server.js` - Express app, URL validation, caption and insight calls
- `transcript_helper.py` - Python bridge for caption fetching
- `app.js`, `index.html`, `styles.css` - the single-page UI and exports
- `test/api.test.cjs` - `node:test` HTTP regression suite
- `SKILL.md` - task-level API guide; `CLAUDE.md`, `GEMINI.md` and `llms.txt`
  are thin entry points - change this file or `SKILL.md`, not them

## Commands

```bash
npm install
npm start
# http://localhost:3010, or the first free port in 3010-3099

node --test test/api.test.cjs
```

Real caption fetches need Python 3 with `youtube-transcript-api` and/or
`yt-dlp`. There is no `npm test` script yet (board task YD-002). CI runs
`npm ci` and the `node --test` line above on Node 22; it does not install
Python. The suite covers health plus invalid bodies and URLs only.

## Style rules

- CommonJS, two-space indent, single quotes; match the file you edit.
- Validate request bodies at the route boundary and return JSON errors.
- Do not log secrets, API keys, transcripts or full URLs with tokens.
- New routes need a test in `test/api.test.cjs` that boots the app on port 0.
- Keep changes focused. Put follow-up ideas on the board instead of widening
  the task.

## Before committing

- `node --test test/api.test.cjs` passes
- The app starts with no AI key and `GET /api/health` reports
  `mode: "transcript-only"`, `ai: false`, `simulated: false`
- A missing or invalid URL returns 400; no insight is fabricated
- `git status` shows no `.env`, logs, transcripts or `node_modules`
- The board row is updated in `ROOM.md` and an entry is appended to
  `docs/JOURNAL.md`

## Launch remediation (18 Dec 2026)

- Launch remediation (18 Dec 2026): same-origin browser CORS is accepted on any deployment host; `CORS_ORIGINS` is only a cross-origin allowlist and disallowed state-changing requests get HTTP 403 (not 500). The hosted `/api/decode` returning 422 for URLs that work locally is under investigation. Production verification is pending redeploy.
- Run `node --test test/api.test.cjs` before committing API changes; tests set `CORS_ORIGINS` explicitly for the CORS regression test.
