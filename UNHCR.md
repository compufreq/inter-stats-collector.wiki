# UNHCR Refugee Statistics

**CLI flag**: `--stats unhcr`
**Datasets**: ~450 (6 endpoints x 75 years)
**API**: [UNHCR Population Statistics API](https://api.unhcr.org/docs/refugee-statistics.html)
**Authentication**: None required

## API Endpoints

| Endpoint | Path | Data |
|----------|------|------|
| Population | `/population/` | Stock figures: refugees, asylum-seekers, IDPs, stateless |
| Asylum Applications | `/asylum-applications/` | Individual asylum applications by country |
| Asylum Decisions | `/asylum-decisions/` | Decisions: recognized, rejected, closed |
| Solutions | `/solutions/` | Durable solutions: return, resettlement, naturalisation |
| Demographics | `/demographics/` | Age/gender breakdown of displaced populations |
| UNRWA | `/unrwa/` | UNRWA-registered Palestine refugees |

Base URL: `https://api.unhcr.org/population/v1`

Reference endpoints: `/countries/` (249 countries), `/regions/` (6 regions), `/years/` (1951-present)

## Source-Specific Options

### `--year-from` / `--year-to`

```bash
# All years (default: 1951-present)
inter-collect --stats unhcr collect

# Specific range
inter-collect --stats unhcr --year-from 2020 --year-to 2023 collect

# From a year onward
inter-collect --stats unhcr --year-from 2015 collect
```

## Files Per Dataset

For each endpoint+year combination (e.g., `population_2023`), **2 files** are created:

| File | Format | Description |
|------|--------|-------------|
| `population_2023_info.json` | JSON | Catalog snapshot (endpoint, year, page count) |
| `population_2023_data.json` | JSON | Complete paginated data with all rows |

The `_data.json` file contains all rows across all API pages, merged into a single JSON array with aggregate totals.

## Rate Limiting

The UNHCR API has undocumented rate limits. The collector uses:
- Sequential requests (concurrency: 1)
- 2-second delay between requests
- Exponential backoff on 429/5xx: 15s, 30s, 60s, 120s

## Output Structure

```
stats_data/unhcr/
  unhcr_tree_index.json
  .unhcr_state.json
  unhcr/
    population/
      population_2023/
        population_2023_info.json
        population_2023_data.json
    asylum_applications/
      asylum-applications_2023/
        ...
    demographics/
      ...
```

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

- Commercial use: Allowed
- Attribution: Required — *"UNHCR Refugee Population Statistics Database"*
- [UNHCR Terms of Use for Datasets](https://www.unhcr.org/what-we-do/data-and-publications/data-and-statistics/terms-use-datasets)
