# International Statistics Data Collector

A Python CLI tool that bulk-downloads **entire statistical and humanitarian databases** from official public sources and organises them on disk mirroring each source's category tree.

## Sources

| Source | CLI Flag | Datasets | API |
|--------|----------|----------|-----|
| [Eurostat](Eurostat) | `--stats europe` | ~10,400 | SDMX 2.1 Dissemination API |
| [Swiss FSO](Swiss-FSO) | `--stats switzerland` | ~1,977 | opendata.swiss CKAN API |
| [UK ONS](UK-ONS) | `--stats uk` | ~337 | CMD API (Beta) |
| [UNHCR](UNHCR) | `--stats unhcr` | ~450 | Population Statistics API |
| [HDX](HDX) | `--stats hdx` | ~244 | Humanitarian Data Exchange CKAN API |
| [Netherlands](Netherlands) | `--stats netherlands` | ~12,245 | data.overheid.nl CKAN API |
| [Germany](Germany) | `--stats germany` | ~92,722 | GovData.de CKAN API |

## Quick Start

```bash
git clone https://github.com/compufreq/inter-stats-collector.git
cd inter-stats-collector
pip install -e .
inter-collect collect              # all sources
inter-collect --stats europe collect   # single source
```

No pre-setup required — all directories, state files, and indexes are created automatically.

## Wiki Pages

- **Sources**: [Eurostat](Eurostat) | [Swiss FSO](Swiss-FSO) | [UK ONS](UK-ONS) | [UNHCR](UNHCR) | [HDX](HDX) | [Netherlands](Netherlands) | [Germany](Germany)
- **Usage**: [CLI Reference](CLI-Reference) | [Filtering & Options](Filtering-and-Options)
- **Technical**: [Architecture](Architecture) | [Adding a New Source](Adding-a-New-Source)
- **Legal**: [Data Licenses & Attribution](Data-Licenses)
