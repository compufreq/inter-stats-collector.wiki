# Eurostat (EU)

**CLI flag**: `--stats europe`
**Datasets**: ~10,400
**API**: [Eurostat SDMX 2.1 Dissemination API](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access/api-detailed-guidelines/sdmx2-1)
**Authentication**: None required

**Contents:** [API Endpoints](Eurostat#api-endpoints) · [Commands & Usage](Eurostat#commands--usage) · [Quick Reference](Eurostat#quick-reference-all-flags) · [Download](Eurostat#download-datasets) · [Extract](Eurostat#extract-compressed-files) · [Status](Eurostat#check-collection-status) · [Tree](Eurostat#view-category-tree) · [Rename](Eurostat#rename-folders) · [Files Per Dataset](Eurostat#files-per-dataset) · [Output Structure](Eurostat#output-structure) · [Disk Space](Eurostat#disk-space) · [License](Eurostat#license)

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Catalogue | `/catalogue/toc/xml` | Full Table of Contents (XML) |
| SDMX Data | `/sdmx/2.1/data/{code}` | Statistical data (TSV + SDMX XML) |
| Datastructure | `/sdmx/2.1/datastructure/ESTAT/{code}/latest` | Data Structure Definition |
| Dataflow | `/sdmx/2.1/dataflow/ESTAT/{code}/1.0` | Dataflow with resolved codelists |
| Content Constraint | `/sdmx/2.1/contentconstraint/ESTAT/{code}/latest` | Valid dimension values |
| ESMS Metadata | `ec.europa.eu/eurostat/cache/metadata/en/{ref}_esms.htm` | Methodology, quality reports |

Base URL: `https://ec.europa.eu/eurostat/api/dissemination`

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✗ | Not applicable — Eurostat has a single source |
| `--formats` | ✗ | Not applicable — always downloads TSV + SDMX + structural metadata |
| `--year-from` / `--year-to` | ✗ | Not applicable — each dataset contains all available years |
| `--concurrency` | ✓ | Default 5; safe to increase for Eurostat |
| `--verify` | ✓ | Checks that TSV or SDMX data files exist on disk |
| `--dry-run` | ✓ | Preview without downloading |
| `--retry-failed` | ✓ | Retry datasets that failed in a previous run |
| `--filter-path` | ✓ | Filter by catalog path (e.g., `database_by_themes/economy`) |
| `--filter-codes` | ✓ | Filter by dataset codes (e.g., `prc_hicp_midx,ei_bsin_q_r2`) |
| `--folder-style` | ✓ | `display` (human-readable) or `code` (raw codes) |

### Quick Reference (All Flags)

```bash
# collect — all applicable flags for Eurostat
inter-collect --stats europe collect \
  -o <OUTPUT_DIR> \
  -c <CONCURRENCY:int> \
  -d <DELAY:seconds> \
  --skip-existing | --no-skip-existing \
  --retry-failed \
  --filter-path <CATALOG_PATH:str> \
  --filter-codes <CODE1,CODE2,...> \
  --dry-run \
  --verify \
  --folder-style <display|code> \
  -v

# extract — decompress .tsv.gz and .sdmx.xml.gz files
inter-collect --stats europe extract \
  -o <OUTPUT_DIR> \
  -c <WORKERS:int> \
  -b <BUFFER_MB:int> \
  --force \
  -v

# status — show collection progress
inter-collect --stats europe status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats europe tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats europe rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for Eurostat:** `--scope`, `--formats`, `--year-from`, `--year-to` (silently ignored)

### Download Datasets

```bash
# Download all ~10,400 datasets (default)
inter-collect --stats europe collect

# Preview what would be downloaded
inter-collect --stats europe collect --dry-run

# Download with higher concurrency
inter-collect --stats europe collect --concurrency 10

# Download specific datasets only
inter-collect --stats europe collect --filter-codes prc_hicp_midx,nama_10_gdp

# Download only datasets under a category path
inter-collect --stats europe collect --filter-path database_by_themes/economy

# Retry previously failed datasets
inter-collect --stats europe collect --retry-failed

# Verify completed datasets have actual data files, re-download if missing
inter-collect --stats europe collect --verify
```

### Extract Compressed Files

Eurostat delivers data as `.tsv.gz` and `.sdmx.xml.gz`. After collection, extract them:

```bash
# Extract all .gz files (auto-detects CPU cores for parallelism)
inter-collect --stats europe extract

# Extract with specific worker count and buffer size
inter-collect --stats europe extract --concurrency 8 --buffer 128

# Re-extract already extracted files
inter-collect --stats europe extract --force
```

### Check Collection Status

```bash
inter-collect --stats europe status
```

### View Category Tree

```bash
# Show category tree (default depth 3)
inter-collect --stats europe tree

# Show deeper nesting
inter-collect --stats europe tree --depth 5
```

### Rename Folders

```bash
# Switch from display names to raw codes
inter-collect --stats europe rename code --dry-run
inter-collect --stats europe rename code

# Switch back to display names
inter-collect --stats europe rename display
```

> **Note:** The flags `--scope`, `--formats`, `--year-from`, and `--year-to` are silently ignored when used with `--stats europe`. They only apply to Swiss/HDX and UNHCR sources respectively.

## Files Per Dataset

For a dataset with code `prc_hicp_midx`, up to **9 files** are created:

| File | Format | Description |
|------|--------|-------------|
| `prc_hicp_midx.tsv.gz` | Gzip | Raw TSV data (compressed) |
| `prc_hicp_midx.tsv` | TSV | Extracted tab-separated data |
| `prc_hicp_midx.sdmx.xml.gz` | Gzip | SDMX 2.1 XML data (compressed) |
| `prc_hicp_midx.sdmx.xml` | XML | Extracted SDMX observations |
| `prc_hicp_midx_dsd.xml` | XML | Data Structure Definition |
| `prc_hicp_midx_dataflow.xml` | XML | Dataflow with resolved references |
| `prc_hicp_midx_metadata.html` | HTML | ESMS reference metadata |
| `prc_hicp_midx_constraint.xml` | XML | Content constraint |
| `prc_hicp_midx_info.json` | JSON | TOC entry snapshot |

## Output Structure

```
stats_data/eurostat/
  eurostat_tree_index.json
  .eurostat_state.json
  eurostat/
    database_by_themes/
      general_and_regional_statistics/
        european_and_national_indicators/
          balance_of_payments/
            ei_bpm6ca_q/
              ei_bpm6ca_q.tsv.gz
              ei_bpm6ca_q.tsv
              ei_bpm6ca_q.sdmx.xml.gz
              ...
```

## Disk Space

A full Eurostat collection requires approximately **150-200 GB**:
- Compressed data (`.tsv.gz` + `.sdmx.xml.gz`): ~30-40 GB
- Extracted data (`.tsv` + `.sdmx.xml`): ~100-120 GB
- Structural metadata (DSD + Dataflow + Constraint): ~15-20 GB
- Reference metadata + Info JSON: ~1-2 GB

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

- Commercial use: Allowed
- Attribution: Required — acknowledge Eurostat as the source
- Legal basis: Commission Decision 2011/833/EU
- [Full terms](https://ec.europa.eu/eurostat/help/copyright-notice)
