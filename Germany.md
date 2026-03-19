# Germany GovData (govdata.de)

**CLI flag**: `--stats germany`
**Datasets**: ~92,722 (with downloadable resources) / ~149,342 total
**API**: [GovData CKAN API](https://www.govdata.de)
**Authentication**: None required

**Contents:** [API Endpoints](#api-endpoints) · [Commands & Usage](#commands--usage) · [Quick Reference](#quick-reference-all-flags) · [--scope](#--scope-organization-filter) · [--formats](#--formats) · [Download](#download-datasets) · [Status](#check-collection-status) · [Tree](#view-category-tree) · [Rename](#rename-folders) · [Files Per Dataset](#files-per-dataset) · [Output Structure](#output-structure) · [License](#license)

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Package Search | `GET /ckan/api/3/action/package_search` | Paginated dataset search |
| Package Show | `GET /ckan/api/3/action/package_show` | Single dataset detail |
| Organization List | `GET /ckan/api/3/action/organization_list` | Federal, state, and municipal organizations |

Base URL: `https://www.govdata.de/ckan/api/3/action/`

**Note**: GovData uses EU authority URIs for format labels (e.g., `http://publications.europa.eu/resource/authority/file-type/CSV`) and IANA media type URIs (e.g., `https://www.iana.org/assignments/media-types/text/csv`). The collector normalises both automatically.

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✓ | Organization filter: slug or `all` (default: all) |
| `--formats` | ✓ | Comma-separated formats (default: csv,xls,xlsx,json,xml,zip,gml,geojson,shp,netcdf) |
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
# collect — all applicable flags for Germany
inter-collect --stats germany \
  --scope <ORG_SLUG:str|all> \
  --formats <csv,xls,xlsx,json,xml,zip,gml,geojson,shp,netcdf> \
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
inter-collect --stats germany status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats germany tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats germany rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for Germany:** `--year-from`, `--year-to` (silently ignored)

### `--scope` (Organization Filter)

Use `--scope` to select which organization's datasets to download.

- **(default)**: All organizations (no filter)
- `--scope ORG_SLUG`: Any specific organization

**Example organizations:**

| Scope Value | Organization | Notes |
|-------------|-------------|-------|
| `bundesministerium-fur-gesundheit` | Federal Ministry of Health | |
| `umweltbundesamt` | Federal Environment Agency | Large geospatial datasets |
| `statistisches-bundesamt-destatis` | Federal Statistical Office (Destatis) | Germany's main statistics agency |
| `bundesamt-fur-kartographie-und-geodasie` | Federal Agency for Cartography | |

### `--formats`
- Default: `csv,xls,xlsx,json,xml,zip,gml,geojson,shp,netcdf` (all data formats)
- Example: `--formats csv,xlsx` for tabular data only
- Skips HTML, WMS, WFS, PDF, Atom Feed, and non-data services automatically

**Available formats and approximate counts:**

| Format | Datasets | Description |
|--------|----------|-------------|
| CSV | ~50,000 | Tabular data |
| XLS/XLSX | ~17,000 | Excel spreadsheets |
| JSON | ~9,100 | Structured data |
| XML | ~14,000 | Structured markup |
| ZIP | ~10,300 | Archived data packages |
| GML | ~7,000 | Geographic Markup Language |
| GeoJSON | ~2,500 | Geographic JSON |
| SHP | ~2,200 | ESRI Shapefiles |
| NetCDF | ~1,600 | Scientific climate/environment data |

### Download Datasets

```bash
# Download all datasets, all formats (default)
inter-collect --stats germany collect

# Preview what would be downloaded
inter-collect --stats germany collect --dry-run

# Verify completed datasets have actual data files
inter-collect --stats germany collect --verify

# CSV and Excel only (tabular data)
inter-collect --stats germany --formats csv,xls,xlsx collect

# Geospatial data only
inter-collect --stats germany --formats gml,geojson,shp collect

# Specific org: Destatis (Federal Statistical Office)
inter-collect --stats germany --scope statistisches-bundesamt-destatis collect

# Specific org, CSV only
inter-collect --stats germany --scope umweltbundesamt --formats csv collect

# Retry previously failed datasets
inter-collect --stats germany collect --retry-failed
```

### Check Collection Status

```bash
inter-collect --stats germany status
```

### View Category Tree

```bash
inter-collect --stats germany tree
inter-collect --stats germany tree --depth 3
```

### Rename Folders

```bash
inter-collect --stats germany rename code --dry-run
inter-collect --stats germany rename display
```

> **Note:** The flags `--year-from` and `--year-to` are silently ignored when used with `--stats germany`. They only apply to the UNHCR source.

## Files Per Dataset

| File | Format | Description |
|------|--------|-------------|
| `{code}_info.json` | JSON | Catalog snapshot (organization, license, resource URLs) |
| `{code}.csv` | CSV | Tabular data (if available) |
| `{code}.xls` | Excel | Legacy Excel (if available) |
| `{code}.xlsx` | Excel | Modern Excel (if available) |
| `{code}.json` | JSON | Structured data (if available) |
| `{code}.xml` | XML | Structured markup (if available) |
| `{code}.zip` | ZIP | Archive (if available) |
| `{code}.gml` | GML | Geospatial markup (if available) |
| `{code}.geojson` | GeoJSON | Geospatial data (if available) |
| `{code}.shp` | Shapefile | ESRI Shapefile (if available) |
| `{code}.netcdf` | NetCDF | Scientific data (if available) |

## Output Structure

```
stats_data/germany/
  germany_tree_index.json
  .germany_state.json
  de/
    group_name/
      dataset-name/
        dataset-name_info.json
        dataset-name.csv
        dataset-name.json
```

## Disk Space

With 92,722 datasets and 10 formats, a full download could be very large (100+ GB). Consider using `--formats csv` to limit to tabular data, or `--scope` to target specific organizations.

## License

[Datenlizenz Deutschland 2.0](https://www.govdata.de/dl-de/by-2-0) / [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (varies per dataset)

- Commercial use: **Yes** — both DL-DE-BY-2.0 and CC BY 4.0 allow commercial reuse
- Attribution: Required — cite the source and date of access
- The Datenlizenz Deutschland is equivalent to CC BY in practice
