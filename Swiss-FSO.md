# Swiss FSO (opendata.swiss)

**CLI flag**: `--stats switzerland`
**Datasets**: ~1,977 (BFS) / ~6,699 (all organizations)
**API**: [opendata.swiss CKAN API](https://handbook.opendata.swiss/de/content/nutzen/api-nutzen.html)
**Authentication**: None required

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Package Search | `GET /api/3/action/package_search` | Paginated dataset search |
| Package Show | `GET /api/3/action/package_show` | Single dataset detail |
| Organization List | `GET /api/3/action/organization_list` | 288 government organizations |
| Group List | `GET /api/3/action/group_list` | 14 thematic categories |

Base URL: `https://ckan.opendata.swiss/api/3/action/`

## Source-Specific Options

### `--scope`
- `bfs` (default): ~3,277 datasets from the Federal Statistical Office only
- `all`: ~14,300 datasets from all 288 Swiss government organizations

### `--formats`
- Default: `csv,xls,ods,json` (all downloadable data formats)
- Example: `--formats csv` for CSV only (~308 datasets)
- Skips HTML, SERVICE, PDF, and other non-data resources automatically

### Examples

```bash
# Default: BFS only, all formats
inter-collect --stats switzerland collect

# CSV only
inter-collect --stats switzerland --formats csv collect

# All organizations
inter-collect --stats switzerland --scope all collect

# Combined
inter-collect --stats switzerland --scope all --formats csv,xls collect
```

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
