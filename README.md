# OpenTamilData — Tamil corpus

An open, community-contributed and reviewed Tamil language dataset for AI, NLP, research and education.

- Browse and search: on the OpenTamilData website (the deployment configured for this repository)
- Records: `data/<partition>/part-NNNN.jsonl` — one JSON record per line, at most 1,000 per shard
- Statistics and indexes: `metadata/`
- Taxonomy: `taxonomy/`
- Releases: `releases/<version>/` and `metadata/releases.json`
- Removed records: `metadata/removals.json`

This repository is written by the OpenTamilData moderation app. Do not edit shards by hand
unless you also regenerate metadata (`pnpm corpus:stats <dir>` in the app repository).

## Licensing

Each record has its own `license` field (CC-BY-4.0, CC-BY-SA-4.0 or CC0-1.0). Keep the
license and `source_attribution` when redistributing, and credit "OpenTamilData contributors".
See `LICENSE` and `DATASET_CARD.md`.

## Contributing

Contribute through the website, not by pull request — see `CONTRIBUTING.md`.
