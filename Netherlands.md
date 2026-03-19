# Netherlands Open Data (data.overheid.nl)

**CLI flag**: `--stats netherlands`
**Datasets**: ~12,245 (with downloadable resources) / ~18,975 total
**API**: [data.overheid.nl CKAN API](https://data.overheid.nl/en)
**Authentication**: None required

**Contents:** [API Endpoints](#api-endpoints) · [Commands & Usage](#commands--usage) · [Quick Reference](#quick-reference-all-flags) · [--scope](#--scope-organization-filter) · [--formats](#--formats) · [Download](#download-datasets) · [Status](#check-collection-status) · [Tree](#view-category-tree) · [Rename](#rename-folders) · [Files Per Dataset](#files-per-dataset) · [Output Structure](#output-structure) · [License](#license)

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Package Search | `GET /data/api/3/action/package_search` | Paginated dataset search |
| Package Show | `GET /data/api/3/action/package_show` | Single dataset detail |
| Organization List | `GET /data/api/3/action/organization_list` | All government organizations |

Base URL: `https://data.overheid.nl/data/api/3/action/`

**Note**: The Netherlands portal uses EU authority URIs for format labels (e.g., `http://publications.europa.eu/resource/authority/file-type/CSV`). The collector normalises these automatically.

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✓ | Organization filter: slug or `all` (default: all) |
| `--formats` | ✓ | Comma-separated formats (default: csv,xls,xlsx,json,xml,zip,geojson) |
| `--year-from` / `--year-to` | ✗ | Not applicable — UNHCR only |
| `--concurrency` | ✓ | Default 5 |
| `--verify` | ✓ | Checks that data files exist on disk |
| `--dry-run` | ✓ | Preview without downloading |
| `--retry-failed` | ✓ | Retry previously failed datasets |
| `--filter-path` | ✓ | Filter by group path |
| `--filter-codes` | ✓ | Filter by CKAN package names |
| `--folder-style` | ✓ | `display` (slugified) or `code` (raw CKAN names) |

### Quick Reference (All Flags)

```bash
# collect — all applicable flags for Netherlands
inter-collect --stats netherlands \
  --scope <ORG_SLUG:str|all> \
  --formats <csv,xls,xlsx,json,xml,zip,geojson> \
  collect \
  -o <OUTPUT_DIR> \
  -c <CONCURRENCY:int> \
  -d <DELAY:seconds> \
  --skip-existing | --no-skip-existing \
  --retry-failed \
  --filter-path <GROUP_PATH:str> \
  --filter-codes <PACKAGE1,PACKAGE2,...> \
  --dry-run \
  --verify \
  --folder-style <display|code> \
  -v

# status — show collection progress
inter-collect --stats netherlands status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats netherlands tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats netherlands rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for Netherlands:** `--year-from`, `--year-to` (silently ignored)

### `--scope` (Organization Filter)

Use `--scope` to select which organization's datasets to download.

- **(default)**: All organizations (no filter)
- `--scope ORG_SLUG`: Any specific organization

### `--formats`
- Default: `csv,xls,xlsx,json,xml,zip,geojson` (all downloadable data formats)
- Example: `--formats csv` for CSV only
- Skips HTML, WMS, WFS, PDF, and other non-data resources automatically

### Download Datasets

```bash
# Download all datasets, all formats (default)
inter-collect --stats netherlands collect

# Preview what would be downloaded
inter-collect --stats netherlands collect --dry-run

# Verify completed datasets have actual data files
inter-collect --stats netherlands collect --verify

# CSV only
inter-collect --stats netherlands --formats csv collect

# Specific organization
inter-collect --stats netherlands --scope rijkswaterstaat collect

# Retry previously failed datasets
inter-collect --stats netherlands collect --retry-failed
```

### Check Collection Status

```bash
inter-collect --stats netherlands status
```

### View Category Tree

```bash
inter-collect --stats netherlands tree
inter-collect --stats netherlands tree --depth 3
```

### Rename Folders

```bash
inter-collect --stats netherlands rename code --dry-run
inter-collect --stats netherlands rename display
```

> **Note:** The flags `--year-from` and `--year-to` are silently ignored when used with `--stats netherlands`. They only apply to the UNHCR source.

## Files Per Dataset

| File | Format | Description |
|------|--------|-------------|
| `{code}_info.json` | JSON | Catalog snapshot (organization, license, resource URLs) |
| `{code}.csv` | CSV | Data in CSV format (if available) |
| `{code}.xls` | Excel | Data in Excel format (if available) |
| `{code}.xlsx` | Excel | Data in XLSX format (if available) |
| `{code}.json` | JSON | Data in JSON format (if available) |
| `{code}.xml` | XML | Data in XML format (if available) |
| `{code}.zip` | ZIP | Archived data (if available) |
| `{code}.geojson` | GeoJSON | Geospatial data (if available) |

## Output Structure

```
stats_data/netherlands/
  netherlands_tree_index.json
  .netherlands_state.json
  nl/
    group_name/
      dataset-name/
        dataset-name_info.json
        dataset-name.csv
        dataset-name.json
```

## License

[CC0 / CC BY](https://data.overheid.nl/en) (varies per dataset)

- Commercial use: **Yes** — most datasets allow commercial reuse
- Attribution: Required on CC BY datasets; not required on CC0 datasets
