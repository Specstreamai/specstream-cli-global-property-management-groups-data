# Global Property Management Groups Data CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Real Estate and Construction v2 Directory** (5,058,291 total rows across global verified real estate, architecture, and construction lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=global-real-estate-construction-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global Property Management Groups Data"
```

## Sample Schema

Columns: `name`, `category`, `sector_label`, `website`, `city`, `region`, `country`, `web_label`, `conf_label`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/global-real-estate-construction-v2-lists/contractors-united-states
* Browse the complete family catalog: https://specstream.ai/data/global-real-estate-construction-v2-lists
* Pricing comparison (Dodge ConstructConnect Alternative Data Pricing 2026): https://specstream.ai/dodge-constructconnect-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
