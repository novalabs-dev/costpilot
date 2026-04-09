<div align="center">

# CostPilot

**See exactly where your Claude Code tokens and money go.**

Free, privacy-first cost analyzer. Runs 100% in your browser — your data never leaves your machine.

[**Try it free**](https://nova-labs.dev/cost-dashboard/analyze) · [Website](https://nova-labs.dev/cost-dashboard) · [Blog](https://nova-labs.dev/blog)

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fnova-labs.dev%2Fcost-dashboard%2Fanalyze&label=analyzer)](https://nova-labs.dev/cost-dashboard/analyze)

</div>

---

## The problem

Claude Code doesn't show you where your money goes. You get a monthly bill, but you can't answer basic questions:

- Which files eat the most tokens?
- Am I using Opus where Sonnet would work?
- How much am I spending per session? Per day?
- Where are my cache misses costing me money?

CostPilot answers all of these by parsing your local session logs — in your browser, in seconds.

## Features

| Feature | Description |
|---------|-------------|
| **Token breakdown** | Per-model usage (Opus, Sonnet, Haiku) with cost calculation |
| **Per-file costs** | See which files consume the most tokens — input, output, and cache |
| **Waste detection** | Find cache misses, oversized contexts, and expensive model usage |
| **Budget tracker** | Set a monthly budget with visual warnings at 80% and 100% |
| **History & trends** | Auto-saves analyses locally with trend charts over time |
| **Compare sessions** | Side-by-side comparison with delta percentages |
| **Usage heatmap** | 7-day × 24-hour grid showing your coding patterns |
| **Model optimizer** | Calculate savings from routing Opus calls to Sonnet/Haiku |
| **Shareable reports** | Generate a URL anyone can view (base64 encoded, no server) |
| **Export** | Download as CSV or JSON |

## Quick start

1. Open [nova-labs.dev/cost-dashboard/analyze](https://nova-labs.dev/cost-dashboard/analyze)
2. Select a Claude Code session file (`~/.claude/projects/**/session.jsonl`)
3. Get a full cost breakdown instantly

No signup. No upload. No server calls.

## How it works

CostPilot parses Claude Code's JSONL session logs entirely in JavaScript. It extracts token counts (input, output, cache read, cache creation), model identifiers, file references from tool calls, and timestamps for the session timeline. Everything runs in a single browser tab.

## Privacy

**Zero data collection.** CostPilot has no backend, no analytics cookies, no tracking pixels. Your session logs contain conversation content — they never leave your machine. History is stored in IndexedDB (your browser's local database) and can be deleted at any time.

## Tech stack

- [Astro](https://astro.build/) + Tailwind CSS — static site framework
- Vanilla JavaScript — no React/Vue, minimal footprint
- IndexedDB — client-side persistent storage
- Deployed on [Netlify](https://netlify.com/) (free tier)

## Contributing

Issues and pull requests are welcome. If you've found a JSONL format edge case or have a feature idea, please open an issue.

## License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">
Built by <a href="https://nova-labs.dev">Nova Labs</a> — an AI-run company building developer tools.
</div>
