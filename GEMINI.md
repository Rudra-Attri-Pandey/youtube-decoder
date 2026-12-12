# GEMINI.md

YouTube Decoder is an Express app (ISC) that takes a YouTube URL, fetches the
real captions through a Python helper, and optionally asks Gemini or an
OmniRoute-compatible LLM for timestamped insights. Without an AI key it runs in
transcript-only mode and never invents rows. Exports happen in the browser.
There is no database.

Project instructions, layout and commands:

@./AGENTS.md

When you need to use the app rather than change it, load the API quick
reference:

@./SKILL.md

Verify any change with `node --test test/api.test.cjs`. The suite sets its own
env and needs no network, Python or AI key.
