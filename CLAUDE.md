# CLAUDE.md

YouTube Decoder is an Express app (ISC) that takes a YouTube URL, fetches the
real captions through a Python helper, and optionally asks Gemini or an
OmniRoute-compatible LLM for timestamped insights. Without an AI key it runs in
transcript-only mode and never invents rows. Exports happen in the browser.
There is no database.

Repo rules, layout and commands live in `AGENTS.md` and are imported below.
Task-level usage lives in `SKILL.md`.

@AGENTS.md

@SKILL.md

## Quick check before you finish

```bash
npm ci
node --test test/api.test.cjs
```
