# US H1B Marketing Manager Sponsors 2026

Structured zero PII sample of United States employers sponsoring H1B visas for marketing managers, enriched with city, state, salary scale band, timing status, and official DOL source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **302 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (302 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/procurement-compliance-signal-lists/h1b-visa-sponsor-11-2021-marketing-managers-in-united-states
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/procurement-compliance-signal-lists/h1b-visa-sponsor-11-2021-marketing-managers-in-united-states.md
* **Browse all slices in this family:** https://specstream.ai/data/procurement-compliance-signal-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `entity_name` | Verified field from SpecStream |
| `signal_type` | Verified field from SpecStream |
| `category` | Verified field from SpecStream |
| `city` | Verified field from SpecStream |
| `state_name` | Verified field from SpecStream |
| `scale_label` | Verified field from SpecStream |
| `timing_status` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
