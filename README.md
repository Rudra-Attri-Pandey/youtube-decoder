# YouTube Video Decoder (real backend)

[![CI](https://github.com/Rudra-Attri-Pandey/youtube-decoder/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rudra-Attri-Pandey/youtube-decoder/actions/workflows/ci.yml)

**YouTube transcript extraction and AI-assisted content analysis with structured insights and CSV, Markdown, and JSON exports.**

> **[Open the live app →](https://youtube-decoder.vercel.app)**
>
> Free to use, no signup. This repo is the source; the deployment runs on Vercel's free tier.

Paste a YouTube URL → the server fetches its **real captions**, optionally
asks an LLM for **5 timestamped insights**, and the browser exports the real
data as **CSV / TXT / Markdown / JSON** (plus copy-to-clipboard).

No fake data: every insight row comes from the video's actual transcript.
Without an API key the app runs in **transcript-only mode** and says so.

---

## Working on this repo (humans and agents)

This repo is a room: take one task from the board, finish it, and leave the
journal entry that helps the next worker.

- [`AGENTS.md`](AGENTS.md) - rules, layout and commands
- [`SKILL.md`](SKILL.md) - task-level API and usage guide
- [`ROOM.md`](ROOM.md) - current state, board and claim protocol
- [`docs/JOURNAL.md`](docs/JOURNAL.md) - append-only visit history

Verify a change with `node --test test/api.test.cjs`. Claude Code and Gemini
CLI/Antigravity load `CLAUDE.md` and `GEMINI.md`; other agents can start from
`llms.txt`.

---

## Run

```bash
npm install
npm start        # http://localhost:3010 (or first free 3010-3099)
```

Python 3 with `youtube-transcript-api` is used for captions
(`pip install youtube-transcript-api`); `yt-dlp` (`pip install yt-dlp`)
is the automatic fallback. No API key needed for transcript mode.

Optional AI insights — copy `.env.example` to `.env` and set one:

| Var | Effect |
| --- | ------ |
| `GEMINI_API_KEY` | AI insights via Gemini 2.0 Flash (tried first) |
| `OMNIROUTE_API_KEY` | Fallback LLM via OpenAI-compatible `OMNIROUTE_BASE_URL/chat/completions` (`OMNIROUTE_MODEL`, default `default`) |
| `PORT` | Preferred port (default `3010`) |
| `CORS_ORIGINS` | Comma-separated allowed origins (default `http://localhost:3010`) |

## API

`POST /api/decode` with `{ "url": "<youtube url>" }`
(supports `watch?v=`, `youtu.be/`, `/shorts/`, `/embed/`).

| Status | Meaning |
| ------ | ------- |
| 200 | `{ videoId, title, mode: "ai" \| "transcript-only", ai, simulated: false, insights[{time,text,cat,conf}], segments[{start,dur,text}], segmentCount, notice? }` |
| 400 | Not a YouTube URL (or missing/oversize `url`) |
| 422 | Video has no captions / is private / unavailable — no insights invented |
| 429 | Rate-limited |

`GET /api/health` → `{ ok, mode, ai, simulated: false }`.

## Honest capability list

- ✅ Real caption fetching (`youtube-transcript-api`, `yt-dlp` fallback)
- ✅ Strict YouTube URL validation (`watch`, `youtu.be`, `shorts`, `embed`)
- ✅ Real AI insights when `GEMINI_API_KEY`/`OMNIROUTE_API_KEY` is set
- ✅ Transcript-only mode with extractive (non-AI) rows when no key
- ✅ Real CSV / TXT / MD / JSON exports + copy-to-clipboard, all from live data
- ✅ Helmet, CORS allowlist, rate limiting, `.env`/`*.db` file guard
- ❌ No DOCX / PPTX / MP3 / IPYNB generation (removed — they were fake plaintext)
- ❌ No insights for videos without captions (returns 422 instead of inventing)

---

## Launch readiness check (18 Dec 2026)

- **Live app:** https://youtube-decoder.vercel.app
- **Source:** https://github.com/Rudra-Attri-Pandey/youtube-decoder
- **Screenshots:** ![Dashboard](docs/screenshots/dashboard.png)

  _Genuine capture of this app running against synthetic data during the launch audit on 18 Dec 2026; not a mockup. Promotional graphics are stored separately and labeled as promotional._
- **Tests:** `npm install` then `node --test test/api.test.cjs`. The same command runs in CI on every push.
- **Deployment status:** the CORS/auth remediation in this branch is **not yet deployed to production**. Local and CI results are local evidence only; hosted verification is pending a redeploy.

- **Verified locally:** keyless transcript-only decode (`POST /api/decode`) returned real transcript segments and insights for a public YouTube URL; export generation works; synthetic-data UI flow captured end to end.
- **Requires key:** AI mode is only active when `GEMINI_API_KEY` (or `OMNIROUTE_API_KEY`) is set; keyless mode is deterministic and does not fabricate AI output.
- **Known limitations:** the hosted `/api/decode` returned `422 "No transcript or captions found"` for URLs that succeed locally through `transcript_helper.py`; this production discrepancy is under investigation after redeploy.
- **Fixed in this change:** mobile horizontal overflow at 360/390/768 px across dashboard and results states (grid items constrained, tracker text wraps; regression test added). Hosted verification is pending redeploy.
