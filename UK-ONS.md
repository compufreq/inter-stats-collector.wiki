# UK ONS (Office for National Statistics)

**CLI flag**: `--stats uk`
**Datasets**: ~337
**API**: [ONS CMD API](https://api.beta.ons.gov.uk/v1) (Beta)
**Authentication**: None required

**Contents:** [API Endpoints](UK-ONS#api-endpoints) · [Rate Limiting](UK-ONS#rate-limiting) · [Commands & Usage](UK-ONS#commands--usage) · [Quick Reference](UK-ONS#quick-reference-all-flags) · [Download](UK-ONS#download-datasets) · [Status](UK-ONS#check-collection-status) · [Tree](UK-ONS#view-category-tree) · [Rename](UK-ONS#rename-folders) · [Files Per Dataset](UK-ONS#files-per-dataset) · [Output Structure](UK-ONS#output-structure) · [License](UK-ONS#license)

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Dataset listing | `GET /datasets` | Paginated list of all datasets |
| Dataset detail | `GET /datasets/{id}` | Full metadata |
| Edition listing | `GET /datasets/{id}/editions` | Editions (e.g., "time-series") |
| Version detail | `GET /datasets/{id}/editions/{ed}/versions/{ver}` | Download URLs, dimensions |
| Downloads | `download.ons.gov.uk` | CSV, XLSX, and CSV-W files |

Base URL: `https://api.beta.ons.gov.uk/v1`

## Rate Limiting

The ONS API has no documented hard rate limit but returns **429 Too Many Requests** under moderate load. The collector handles this with:

- Sequential batched version resolution (5 per batch, 1s between requests, 2s between batches)
- Exponential backoff on 429: 20s, 40s, 80s, 160s, 320s, 640s
- Retry-After header support
- Recommended concurrency capped at 2

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✗ | Not applicable — ONS is a single source |
| `--formats` | ✗ | Not applicable — always downloads CSV + XLSX + CSV-W |
| `--year-from` / `--year-to` | ✗ | Not applicable — each dataset contains all available years |
| `--concurrency` | ✓ | **Auto-capped at 2** (ONS rate limits aggressively) |
| `--verify` | ✓ | Checks that CSV/XLSX/CSV-W files exist on disk (not just metadata) |
| `--dry-run` | ✓ | Preview without downloading |
| `--retry-failed` | ✓ | Retry datasets that failed due to 429 errors |
| `--filter-path` | ✓ | Filter by taxonomy path (e.g., `economy/inflationandpriceindices`) |
| `--filter-codes` | ✓ | Filter by dataset codes (e.g., `cpih01,mm23`) |
| `--folder-style` | ✓ | `display` (slugified titles) or `code` (raw codes) |

### Quick Reference (All Flags)

```bash
# collect — all applicable flags for UK ONS
inter-collect --stats uk collect \
  -o <OUTPUT_DIR> \
  -c <CONCURRENCY:int> \
  -d <DELAY:seconds> \
  --skip-existing | --no-skip-existing \
  --retry-failed \
  --filter-path <TAXONOMY_PATH:str> \
  --filter-codes <CODE1,CODE2,...> \
  --dry-run \
  --verify \
  --folder-style <display|code> \
  -v

# status — show collection progress
inter-collect --stats uk status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats uk tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats uk rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for UK ONS:** `--scope`, `--formats`, `--year-from`, `--year-to` (silently ignored)
> **Note:** `--concurrency` is auto-capped at **2** regardless of the value passed.

### Download Datasets

```bash
# Download all ~337 ONS datasets
inter-collect --stats uk collect

# Preview what would be downloaded
inter-collect --stats uk collect --dry-run

# Download specific datasets
inter-collect --stats uk collect --filter-codes cpih01,mm23,lms

# Retry previously failed datasets (common after 429 rate limiting)
inter-collect --stats uk collect --retry-failed

# Verify completed datasets have actual data files (not just info/meta JSON)
# This catches datasets that were marked complete but only have metadata
# due to 429 errors during the original download
inter-collect --stats uk collect --verify
```

> **Important:** ONS concurrency is automatically capped at 2 regardless of what you pass with `--concurrency`. This is because the ONS API returns 429 Too Many Requests under even moderate load.

### Check Collection Status

```bash
inter-collect --stats uk status
```

### View Category Tree

```bash
inter-collect --stats uk tree
inter-collect --stats uk tree --depth 4
```

### Rename Folders

```bash
inter-collect --stats uk rename code --dry-run
inter-collect --stats uk rename display
```

> **Note:** The flags `--scope`, `--formats`, `--year-from`, and `--year-to` are silently ignored when used with `--stats uk`. They only apply to Swiss/HDX and UNHCR sources respectively.

## Files Per Dataset

For a dataset with code `cpih01`, up to **5 files** are created:

| File | Format | Description |
|------|--------|-------------|
| `cpih01_info.json` | JSON | Catalog snapshot |
| `cpih01_meta.json` | JSON | Full version metadata (dimensions, release info) |
| `cpih01.csv` | CSV | Data in CSV format |
| `cpih01.xlsx` | XLSX | Data in Excel format |
| `cpih01.csv-metadata.json` | JSON | CSV-W metadata (data dictionary) |

## Output Structure

```
stats_data/ons/
  ons_tree_index.json
  .ons_state.json
  uk_ons/
    economy_inflation_priceindices/
      cpih01/
        cpih01.csv
        cpih01.xlsx
        cpih01.csv-metadata.json
        cpih01_meta.json
        cpih01_info.json
    peoplepopulation_community_wellbeing/
      ...
```

Datasets are organised into taxonomy-based category folders.

## License

[Open Government Licence v3.0 (OGL v3.0)](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)

- Commercial use: Allowed
- Attribution: Required — *"Source: Office for National Statistics licensed under the Open Government Licence v3.0"*
- Compatible with CC BY 4.0
