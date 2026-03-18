# HDX (Humanitarian Data Exchange)

**CLI flag**: `--stats hdx`
**Datasets**: ~244 (UNHCR) / ~19,000+ (all organizations)
**API**: [HDX CKAN API](https://data.humdata.org/faqs/devs)
**Authentication**: None required for reads

**Contents:** [About HDX](HDX#about-hdx) · [Major Organizations](HDX#major-organizations-on-hdx) · [API Endpoints](HDX#api-endpoints) · [Commands & Usage](HDX#commands--usage) · [Quick Reference](HDX#quick-reference-all-flags) · [--scope](HDX#--scope-organization-filter) · [--formats](HDX#--formats) · [Download](HDX#download-datasets) · [Status](HDX#check-collection-status) · [Tree](HDX#view-category-tree) · [Rename](HDX#rename-folders) · [Organizations Reference](HDX#hdx-organizations-reference) · [Files Per Dataset](HDX#files-per-dataset) · [Output Structure](HDX#output-structure) · [License](HDX#license)

## About HDX

The Humanitarian Data Exchange (HDX) is OCHA's open platform for sharing humanitarian data across crises and organisations. It's built on CKAN and hosts data from **481 organizations** including UN agencies, NGOs, governments, and research institutions.

HDX complements the UNHCR Statistics API by providing **per-country refugee population CSVs**, situation reports, border crossing data, camp locations, and voluntary repatriation statistics — the country-level breakdown data that the UNHCR Statistics API doesn't expose publicly.

## Major Organizations on HDX

| Organization | Datasets | Focus Area |
|---|---|---|
| **World Bank Group** | 4,792 | Development indicators, economics, poverty |
| **Humanitarian OpenStreetMap Team** | 2,612 | Geospatial / mapping data |
| **UNHCR** (default scope) | 1,137 | Refugees, asylum-seekers, IDPs, stateless |
| **FEWS NET** | 847 | Food security & early warning |
| **HeiGIT** | 785 | Geoinformatics for humanitarian action |
| **WHO** | 683 | Health, disease outbreaks, epidemiology |
| **WFP** | 492 | Food assistance, nutrition, logistics |
| **Copernicus** | 478 | Satellite / earth observation |
| **FAO** | 441 | Agriculture, food systems, land use |
| **UNICEF** | 354 | Children, education, health, nutrition |
| **IOM** | 273 | Migration, displacement tracking |
| **UNESCO** | 251 | Education, culture, science |
| **ACLED** | 246 | Armed conflict events & political violence |
| **Meta (AI for Good)** | 223 | Population density maps, connectivity |
| **OCHA** (regional offices) | 300+ | Humanitarian coordination by country |
| ... and 460+ more | | |

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Package Search | `GET /api/3/action/package_search` | Paginated dataset search |
| Package Show | `GET /api/3/action/package_show` | Full metadata and download links |

Base URL: `https://data.humdata.org/api/3/action/`

## Commands & Usage

### Flag Compatibility

| Flag | Supported | Notes |
|------|:---------:|-------|
| `--scope` | ✓ | Organization filter: slug or `all` (default: UNHCR) |
| `--formats` | ✓ | Comma-separated formats (default: csv,xlsx,xls) |
| `--year-from` / `--year-to` | ✗ | Not applicable — UNHCR source only |
| `--concurrency` | ✓ | Default 5; HDX has no documented rate limits |
| `--verify` | ✓ | Checks that data files (CSV/XLSX/XLS) exist on disk |
| `--dry-run` | ✓ | Preview without downloading |
| `--retry-failed` | ✓ | Retry previously failed datasets |
| `--filter-path` | ✓ | Filter by group path |
| `--filter-codes` | ✓ | Filter by CKAN package names |
| `--folder-style` | ✓ | `display` (slugified) or `code` (raw CKAN names) |

### Quick Reference (All Flags)

```bash
# collect — all applicable flags for HDX
inter-collect --stats hdx \
  --scope <ORG_SLUG:str|all> \
  --formats <csv,xlsx,xls> \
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
inter-collect --stats hdx status -o <OUTPUT_DIR>

# tree — display category hierarchy
inter-collect --stats hdx tree --depth <DEPTH:int> -v

# rename — switch folder naming style
inter-collect --stats hdx rename <display|code> -o <OUTPUT_DIR> --dry-run -v
```

> **Not applicable for HDX:** `--year-from`, `--year-to` (silently ignored)

### `--scope` (Organization Filter)

Use `--scope` to select which organization's datasets to download. Accepts any CKAN organization slug from the table below.

- **(default)**: UNHCR datasets only (~244 with downloadable CSV/XLS)
- `--scope all`: All 364+ organizations (~16,390 datasets)
- `--scope ORG_SLUG`: Any specific organization

### `--formats`
- Default: `csv,xlsx,xls` (all downloadable data formats)
- Skips PDF, Web App, KMZ, and other non-data resources

### Download Datasets

```bash
# Download all UNHCR datasets (default)
inter-collect --stats hdx collect

# Preview what would be downloaded
inter-collect --stats hdx collect --dry-run

# Verify completed datasets have actual data files, re-download if missing
inter-collect --stats hdx collect --verify

# World Food Programme
inter-collect --stats hdx --scope wfp collect

# International Organization for Migration
inter-collect --stats hdx --scope international-organization-for-migration collect

# World Health Organization, CSV only
inter-collect --stats hdx --scope world-health-organization --formats csv collect

# All organizations
inter-collect --stats hdx --scope all collect

# Download specific datasets by CKAN package name
inter-collect --stats hdx collect --filter-codes unhcr-population-data-for-afg,unhcr-situations

# Retry previously failed datasets
inter-collect --stats hdx collect --retry-failed
```

### Check Collection Status

```bash
inter-collect --stats hdx status
```

### View Category Tree

```bash
inter-collect --stats hdx tree
inter-collect --stats hdx tree --depth 3
```

### Rename Folders

```bash
inter-collect --stats hdx rename code --dry-run
inter-collect --stats hdx rename display
```

> **Note:** The flags `--year-from` and `--year-to` are silently ignored when used with `--stats hdx`. They only apply to the UNHCR Statistics API source.

## HDX Organizations Reference

Use the **Scope Value** column as the `--scope` argument. 364 organizations have downloadable datasets.

### UN Agencies & Major International Organizations

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `unhcr` | UNHCR - The UN Refugee Agency **(default)** | 1,137 |
| `world-health-organization` | World Health Organization (WHO) | 683 |
| `wfp` | WFP - World Food Programme | 492 |
| `fao` | Food and Agriculture Organization (FAO) | 441 |
| `unicef-data` | UNICEF Data and Analytics (HQ) | 354 |
| `unhabitat-das` | UN Human Settlements Programme (UN-Habitat) | 284 |
| `international-organization-for-migration` | International Organization for Migration (IOM) | 273 |
| `unesco` | UNESCO | 251 |
| `unep-wcmc` | UN Environment Programme WCMC | 239 |
| `undp-human-development-reports-office` | UNDP Human Development Reports Office (HDRO) | 228 |
| `united-nations-office-for-disaster-risk-reduction-unisdr` | UN Office for Disaster Risk Reduction (UNDRR) | 208 |
| `unfpa` | UNFPA | 103 |
| `unosat` | United Nations Satellite Centre (UNOSAT) | 1,454 |

### OCHA Regional Offices

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `ocha-fts` | OCHA Financial Tracking System (FTS) | 239 |
| `ocha-fiss` | OCHA Field Information Services Section (FISS) | 220 |
| `ocha-rolac` | OCHA Latin America and the Caribbean (ROLAC) | 177 |
| `ocha-hpc-tools` | OCHA Humanitarian Programme Cycle Tools (HPC Tools) | 106 |
| `ocha-roap` | OCHA Regional Office for Asia and the Pacific (ROAP) | 106 |
| `ocha-rowca` | OCHA West and Central Africa (ROWCA) | 102 |
| `ocha-rosea` | OCHA Regional Office for Southern and Eastern Africa (ROSEA) | 127 |
| `ocha-sudan` | OCHA Sudan | 96 |
| `ocha-somalia` | OCHA Somalia | 34 |
| `ocha-south-sudan` | OCHA South Sudan | 36 |
| `ocha-venezuela` | OCHA Venezuela | 25 |
| `ocha-syria` | OCHA Syria | 24 |
| `ocha-ukraine` | OCHA Ukraine | 19 |
| `ocha-yemen` | OCHA Yemen | 17 |

### Development & Finance

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `world-bank-group` | World Bank Group | 4,792 |
| `iati` | International Aid Transparency Initiative | 242 |
| `gcf` | Green Climate Fund | 138 |
| `transparencyinternational` | Transparency International | 184 |
| `oxford-poverty-human-development-initiative` | Oxford Poverty & Human Development Initiative | 127 |

### Humanitarian & NGOs

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `ifrc` | International Federation of Red Cross and Red Crescent Societies (IFRC) | 199 |
| `reach-initiative` | REACH Initiative | 134 |
| `immap` | iMMAP Inc. | 185 |
| `acled` | Armed Conflict Location & Event Data Project (ACLED) | 246 |
| `international-displacement-monitoring-centre-idmc` | Internal Displacement Monitoring Centre (IDMC) | 426 |
| `cred` | Centre for Research on the Epidemiology of Disasters | 135 |
| `views` | Violence & Impacts Early-Warning System | 193 |
| `clear` | CLEAR Global | 55 |
| `american-red-cross` | American Red Cross | 42 |
| `british-red-cross` | British Red Cross Maps Team | 18 |

### Geospatial & Data Providers

| Scope Value | Organization | Datasets |
|-------------|-------------|----------|
| `hot` | Humanitarian OpenStreetMap Team (HOT) | 2,612 |
| `worldpop` | WorldPop | 1,569 |
| `heidelberg-institute-for-geoinformation-technology` | HeiGIT | 785 |
| `hdx` | HDX | 609 |
| `kontur` | Kontur | 502 |
| `copernicus` | Copernicus | 478 |
| `fewsnet` | FEWS NET | 847 |
| `climate-trace` | Climate TRACE | 249 |
| `meta` | AI and Data for Good at Meta | 223 |
| `healthsites` | Global Healthsites Mapping Project | 205 |
| `ourairports` | OurAirports | 235 |
| `geoboundaries` | geoBoundaries | 130 |
| `dhs` | The DHS Program | 175 |
| `grid3` | GRID3 | 75 |

*Plus ~250 more smaller organizations. Use `--scope all` to include everything. Browse all organizations with the [HDX Organizations Browser](https://compufreq.github.io/inter-stats-collector/hdx-orgs.html) or query the [HDX Organization API](https://data.humdata.org/api/3/action/organization_list?all_fields=true).*

## Files Per Dataset

| File | Format | Description |
|------|--------|-------------|
| `{code}_info.json` | JSON | Catalog snapshot (organization, license, resource URLs) |
| `{code}.csv` | CSV | Data file (if available) |
| `{code}.xlsx` | Excel | Data file (if available) |
| `{code}.xls` | Excel (legacy) | Data file (if available) |

When multiple resources share the same format, filenames use the sanitised resource name.

## Output Structure

```
stats_data/hdx/
  hdx_tree_index.json
  .hdx_state.json
  hdx/
    refugees/
      unhcr-population-data-for-afg/
        unhcr-population-data-for-afg_info.json
        unhcr-population-data-for-afg.csv
    asylum_seekers/
      ...
```

## License

Varies per dataset. Common licenses on HDX:

| License | Description |
|---------|-------------|
| **CC BY-IGO** | Most UNHCR data — share/adapt with attribution |
| **CC BY** | Share/adapt for any purpose with attribution |
| **CC BY-SA** | Share-alike — derivatives must use same license |
| **ODC-ODbL** | Database-specific — attribution + share-alike |
| **CC0** | Public domain — no restrictions |

Check each dataset's metadata for its specific license. The `_info.json` file includes `license_url` and `license_title` fields.
