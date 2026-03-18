# Swiss FSO (opendata.swiss)

**CLI flag**: `--stats switzerland`
**Datasets**: ~1,977 (BFS) / ~6,699 (all organizations)
**API**: [opendata.swiss CKAN API](https://handbook.opendata.swiss/de/content/nutzen/api-nutzen.html)
**Authentication**: None required

**Contents:** [API Endpoints](Swiss-FSO#api-endpoints) · [Commands & Usage](Swiss-FSO#commands--usage) · [Quick Reference](Swiss-FSO#quick-reference-all-flags) · [--scope](Swiss-FSO#--scope-organization-filter) · [--formats](Swiss-FSO#--formats) · [Download](Swiss-FSO#download-datasets) · [Status](Swiss-FSO#check-collection-status) · [Tree](Swiss-FSO#view-category-tree) · [Rename](Swiss-FSO#rename-folders) · [Files Per Dataset](Swiss-FSO#files-per-dataset) · [Output Structure](Swiss-FSO#output-structure) · [License](Swiss-FSO#license)

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Package Search | `GET /api/3/action/package_search` | Paginated dataset search |
| Package Show | `GET /api/3/action/package_show` | Single dataset detail |
| Organization List | `GET /api/3/action/organization_list` | 288 government organizations |
| Group List | `GET /api/3/action/group_list` | 14 thematic categories |

Base URL: `https://ckan.opendata.swiss/api/3/action/`

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✓ | Organization filter: slug or `all` (default: BFS) |
| `--formats` | ✓ | Comma-separated formats (default: csv,xls,ods,json) |
| `--year-from` / `--year-to` | ✗ | Not applicable — UNHCR only |
| `--concurrency` | ✓ | Default 5; no aggressive rate limiting |
| `--verify` | ✓ | Checks that data files (CSV/XLS/ODS/JSON) exist on disk |
| `--dry-run` | ✓ | Preview without downloading |
| `--retry-failed` | ✓ | Retry previously failed datasets |
| `--filter-path` | ✓ | Filter by group path |
| `--filter-codes` | ✓ | Filter by CKAN package names |
| `--folder-style` | ✓ | `display` (slugified) or `code` (raw CKAN names) |

### Quick Reference (All Flags)

```bash
# collect — all applicable flags for Swiss FSO
inter-collect --stats switzerland \
  --scope <ORG_SLUG:str|all> \
  --formats <csv,xls,ods,json> \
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
inter-collect --stats switzerland status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats switzerland tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats switzerland rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for Swiss FSO:** `--year-from`, `--year-to` (silently ignored)

### `--scope` (Organization Filter)

Use `--scope` to select which organization's datasets to download. Accepts any opendata.swiss organization slug.

- **(default)**: BFS only — `bundesamt-fur-statistik-bfs` (~3,277 datasets)
- `--scope all`: All 288 organizations (~6,700+ datasets with downloadable resources)
- `--scope ORG_SLUG`: Any specific organization

**Swiss Federal Agencies:**

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `bundesamt-fur-statistik-bfs` | Federal Statistical Office (BFS) **(default)** | 3,277 |
| `agis_service_center` | AGIS Service Center | 740 |
| `amt-fuer-statistik-fl` | Office of Statistics (Liechtenstein) | 459 |
| `amt-geoinformation-sz` | Office for Geoinformation (Schwyz) | 236 |
| `amt-fuer-geoinformation-des-kantons-bern` | Geoinformation Office (Bern) | 205 |
| `amt-fuer-raumentwicklung-und-geoinformation-areg-kanton-st-gallen` | Spatial Development (St. Gallen) | 186 |
| `bundesamt-fur-landestopografie-swisstopo` | Federal Office of Topography (swisstopo) | 180 |
| `bundesamt-fur-energie-bfe` | Federal Office of Energy (BFE) | 124 |
| `bundesamt-fur-kommunikation-bakom` | Federal Office of Communications (BAKOM) | 121 |
| `bundesamt-fur-gesundheit-bag` | Federal Office of Public Health (BAG) | 47 |

*288 organizations total. Use `--scope all` to include everything. Browse all organizations with the [Swiss Organizations Browser](https://compufreq.github.io/inter-stats-collector/swiss-orgs.html) or query the [opendata.swiss Organization API](https://ckan.opendata.swiss/api/3/action/organization_list?all_fields=true).*

### `--formats`
- Default: `csv,xls,ods,json` (all downloadable data formats)
- Example: `--formats csv` for CSV only (~308 datasets)
- Skips HTML, SERVICE, PDF, and other non-data resources automatically

### Download Datasets

```bash
# Download all BFS datasets, all formats (default)
inter-collect --stats switzerland collect

# Preview what would be downloaded
inter-collect --stats switzerland collect --dry-run

# Verify completed datasets have actual data files, re-download if missing
inter-collect --stats switzerland collect --verify

# CSV only
inter-collect --stats switzerland --formats csv collect

# All organizations
inter-collect --stats switzerland --scope all collect

# Specific org: swisstopo
inter-collect --stats switzerland --scope bundesamt-fur-landestopografie-swisstopo collect

# Specific org: Federal Office of Energy, CSV only
inter-collect --stats switzerland --scope bundesamt-fur-energie-bfe --formats csv collect

# Download specific datasets by CKAN package name
inter-collect --stats switzerland collect --filter-codes rohholzbilanz3,erwerbstatige-inlandkonzept

# Retry previously failed datasets
inter-collect --stats switzerland collect --retry-failed
```

### Check Collection Status

```bash
inter-collect --stats switzerland status
```

### View Category Tree

```bash
inter-collect --stats switzerland tree
inter-collect --stats switzerland tree --depth 4
```

### Rename Folders

```bash
inter-collect --stats switzerland rename code --dry-run
inter-collect --stats switzerland rename display
```

> **Note:** The flags `--year-from` and `--year-to` are silently ignored when used with `--stats switzerland`. They only apply to the UNHCR source.

## Files Per Dataset

| File | Format | Description |
|------|--------|-------------|
| `{code}_info.json` | JSON | Catalog snapshot (organization, license, resource URLs) |
| `{code}.csv` | CSV | Data in CSV format (if available) |
| `{code}.xls` | Excel | Data in Excel format (if available) |
| `{code}.ods` | ODS | Data in ODS format (if available) |
| `{code}.json` | JSON | Data in JSON format (if available) |

When multiple resources of the same format exist in different languages, filenames include a language suffix (e.g., `dataset_de.csv`, `dataset_fr.csv`).

## Output Structure

```
stats_data/swiss/
  swiss_tree_index.json
  .swiss_state.json
  swiss_open_data/
    agriculture_fisheries_forestry_food/
      rohholzbilanz3/
        rohholzbilanz3_info.json
        rohholzbilanz3.csv
        rohholzbilanz3.xls
    population_society/
      erwerbstatige-inlandkonzept/
        erwerbstatige-inlandkonzept_info.json
        erwerbstatige-inlandkonzept.csv
        erwerbstatige-inlandkonzept.xls
```

## License

[Opendata.swiss Terms of Use](https://opendata.swiss/en/terms-of-use)

- Commercial use: **Varies by dataset** — some allow free commercial reuse, others require prior authorisation
- Attribution: Always required
- [BFS Terms of Use](https://www.bfs.admin.ch/bfs/en/home/fso/swiss-federal-statistical-office/terms-of-use.html)
