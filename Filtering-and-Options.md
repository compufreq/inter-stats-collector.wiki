# Filtering & Options

## Selecting a Source

```bash
inter-collect --stats <source> <command>
```

| Value | Source |
|-------|--------|
| `all` (default) | All sources sequentially |
| `europe` | Eurostat |
| `switzerland` | Swiss FSO (opendata.swiss) |
| `uk` | UK ONS |
| `unhcr` | UNHCR Refugee Statistics |
| `hdx` | HDX Humanitarian Data Exchange |

## Filtering Datasets

### By category path (`--filter-path`)

Download only datasets under a specific branch of the category tree:

```bash
inter-collect --stats europe collect --filter-path "eurostat/data/economy"
inter-collect --stats europe collect --filter-path "eurostat/data/economy/prc/prc_hicp"
```

Use `inter-collect tree` to discover valid path prefixes.

### By dataset code (`--filter-codes`)

Download specific datasets by their code:

```bash
inter-collect collect --filter-codes "nama_10_gdp,prc_hicp_midx,lfsi_emp_a"
```

### Preview first

Always combine filters with `--dry-run` to see what would be downloaded:

```bash
inter-collect --stats europe collect --filter-path "eurostat/data/transp" --dry-run
```

## Source-Specific Options

### Swiss / HDX: `--scope`

Controls which organization's datasets are included:

```bash
# Swiss: BFS only (default) vs all 288 organizations
inter-collect --stats switzerland --scope bfs collect    # ~1,977 datasets
inter-collect --stats switzerland --scope all collect    # ~6,699 datasets

# HDX: UNHCR only (default) vs all 481 organizations
inter-collect --stats hdx --scope bfs collect            # ~244 datasets
inter-collect --stats hdx --scope all collect            # ~19,000+ datasets
```

### Swiss / HDX: `--formats`

Controls which data formats are downloaded:

```bash
# Default: all formats (csv,xls,ods,json for Swiss; csv,xlsx,xls for HDX)
inter-collect --stats switzerland collect

# CSV only
inter-collect --stats switzerland --formats csv collect

# Multiple specific formats
inter-collect --stats switzerland --formats csv,xls collect
```

### UNHCR: `--year-from` / `--year-to`

Filter the year range for UNHCR data:

```bash
# All years (1951-present, default)
inter-collect --stats unhcr collect

# Recent data only
inter-collect --stats unhcr --year-from 2020 collect

# Specific range
inter-collect --stats unhcr --year-from 2015 --year-to 2020 collect
```

## Verify & Retry

### `--verify`

Re-checks all "completed" datasets to ensure actual data files exist on disk. Resets any that only have metadata files:

```bash
inter-collect --stats uk collect --verify
```

This is useful after a run that suffered rate limiting (429 errors), where datasets may have been marked complete with only `_info.json` and `_meta.json`.

### `--retry-failed`

Re-attempts only datasets recorded as failed in the state file:

```bash
inter-collect collect --retry-failed
```

## Folder Naming

| Style | Flag | Example |
|-------|------|---------|
| `display` (default) | `--folder-style display` | `economy_and_finance/prices/` |
| `code` | `--folder-style code` | `economy/prc/` |

Switch between styles on existing data:

```bash
inter-collect --stats europe rename code      # switch to code names
inter-collect --stats europe rename display   # switch back
```
