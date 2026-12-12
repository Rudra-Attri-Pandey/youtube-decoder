# youtube-decoder - Application guide

Extract available YouTube captions with Python caption tools, then optionally
generate timestamped insights with Gemini or an OmniRoute-compatible model.
Export CSV, TXT, Markdown or JSON from the browser. The app is stateless.

## What this skill does

- Fetches real captions for a YouTube URL.
- Returns transcript segments and, when an AI key is set, five timestamped
  insights.
- Falls back to extractive transcript-only rows when no key is configured.
- Never invents an insight for a video without captions; it returns 422.

## Local usage

```bash
npm install
npm start
```

Default port: 3010, or the first free port in 3010-3099. Express.js backend.
Existing package manifest declares ISC; licensing terms are unchanged.

Real captions need Python 3 with `youtube-transcript-api`:

```bash
pip install youtube-transcript-api
```

`yt-dlp` is the automatic fallback:

```bash
pip install yt-dlp
```

## Environment

| Variable | Effect |
| --- | --- |
| `GEMINI_API_KEY` | AI insights via Gemini, tried first |
| `OMNIROUTE_API_KEY` | Fallback OpenAI-compatible provider |
| `OMNIROUTE_BASE_URL` | Base URL for the OmniRoute provider |
| `OMNIROUTE_MODEL` | Model name, default `default` |
| `PORT` | Preferred port, default 3010 |
| `CORS_ORIGINS` | Comma-separated allowed origins |

## API

- `GET /api/health` -> `{ ok, mode: "ai"|"transcript-only", ai, simulated: false }`
- `POST /api/decode { url }` -> `{ videoId, title, mode, ai, simulated: false,
  insights, segments, segmentCount, notice? }`.
  Accepts `watch?v=`, `youtu.be/`, `/shorts/` and `/embed/`. Missing or invalid
  URLs are 400; a video without captions is 422; rate limiting is 429.
  The URL is capped at 2000 characters.

## Verify

```bash
node --test test/api.test.cjs
```

The suite boots the app on a random port and needs no network, Python or AI
key. It covers health, an empty body and an invalid URL. There is no `npm test`
script yet.
