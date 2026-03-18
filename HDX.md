# HDX (Humanitarian Data Exchange)

**CLI flag**: `--stats hdx`
**Datasets**: ~244 (UNHCR) / ~19,000+ (all organizations)
**API**: [HDX CKAN API](https://data.humdata.org/faqs/devs)
**Authentication**: None required for reads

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

## Source-Specific Options

### `--scope`
- `bfs` (default): UNHCR datasets only (~244 with downloadable CSV/XLS)
- `all`: All 481 organizations

### `--formats`
- Default: `csv,xlsx,xls` (all downloadable data formats)
- Skips PDF, Web App, KMZ, and other non-data resources

### Examples

```bash
# Default: UNHCR only
inter-collect --stats hdx collect

# All organizations
inter-collect --stats hdx --scope all collect

# CSV only
inter-collect --stats hdx --formats csv collect
```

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
