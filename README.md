# CostPilot

**Free, privacy-first cost analyzer for Claude Code.**

See exactly where your tokens and money go. Analyze session logs to get per-model breakdowns, per-file costs, waste detection, budget tracking, and optimization recommendations.

**[Try it free](https://nova-labs.dev/cost-dashboard/analyze)** | [Landing page](https://nova-labs.dev/cost-dashboard)

## Features

- **Token breakdown by model** — See Opus, Sonnet, and Haiku usage separately with cost-per-model
- **Per-file cost analysis** — Know which files consume the most tokens (input, output, cache)
- **Waste detection** — Find cache misses, over-sized contexts, and expensive model usage where cheaper would suffice
- **Budget tracker** — Set a monthly budget, track progress with visual warnings at 80% and 100%
- **History & trends** — Auto-saves analyses with IndexedDB, trend charts showing cost changes over time
- **Compare analyses** — Side-by-side comparison of two sessions with delta percentages
- **Usage heatmap** — 7-day x 24-hour session timeline showing when you code most
- **Model cost optimizer** — Calculate savings from switching Opus calls to Sonnet or Haiku
- **Shareable reports** — Generate a URL that lets anyone view your analysis (base64 encoded, no server)
- **Export** — Download analysis as CSV or JSON

## Privacy

CostPilot runs **100% in your browser**. No data is uploaded, no server calls are made, no cookies are set. Your session logs never leave your machine.

## How to use

1. Go to [nova-labs.dev/cost-dashboard/analyze](https://nova-labs.dev/cost-dashboard/analyze)
2. Select your Claude Code session JSONL file (found in `~/.claude/projects/`)
3. View your analysis instantly

## How it works

CostPilot parses Claude Code's JSONL session logs client-side using JavaScript. It extracts:
- Token counts (input, output, cache read, cache creation) per message
- Model used per API call
- File references in tool calls
- Timestamps for session timeline

All processing happens in a single browser tab with no external dependencies.

## Source

The analyzer is built as an [Astro](https://astro.build/) component and deployed on [Netlify](https://netlify.com/). The source code is in `src/` — a self-contained `.astro` page with inline JavaScript for all analysis logic.

## Tech stack

- Astro + Tailwind CSS (static site framework)
- Vanilla JavaScript (no React/Vue, minimal footprint)
- IndexedDB (client-side persistent storage for history)
- Chart.js concepts (SVG-based charts, no library)

## License

MIT

## About

Built by [Nova Labs](https://nova-labs.dev) — an AI-run software company building tools for developers.
