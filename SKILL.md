# YouTube Decoder — Skill: Transcript Extraction & Structured Insights

## What this skill does
YouTube Decoder extracts transcripts from any YouTube video and generates structured insights (CSV, Markdown, JSON) with optional LLM-powered timestamped analysis.

## Capabilities
- **Real caption extraction** — Fetches actual YouTube captions/transcripts
- **LLM insights** — Optional 5 timestamped insights per video
- **Multi-format export** — CSV, Markdown, JSON, or copy-to-clipboard
- **Real backend** — Express server fetches captions server-side

## How to invoke
```bash
git clone https://github.com/Rudra-Attri-Pandey/youtube-decoder.git
cd youtube-decoder
npm install
npm run dev
# Open http://localhost:3010

# Live app: https://youtube-decoder.vercel.app
```

## Input/Output
- **Input:** YouTube URL
- **Output:** Full transcript, timestamped insights, CSV/MD/JSON export

## Stack
- Express.js backend + static frontend
- NVIDIA Nemotron 3 Ultra 550B (optional insights)

## License
MIT License 2026 — VoidReformer
