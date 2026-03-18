# UK ONS (Office for National Statistics)

**CLI flag**: `--stats uk`
**Datasets**: ~337
**API**: [ONS CMD API](https://api.beta.ons.gov.uk/v1) (Beta)
**Authentication**: None required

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
