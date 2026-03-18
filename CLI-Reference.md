# CLI Reference

## Global Options

These options go **before** the subcommand:

```bash
inter-collect [global options] <command> [command options]
```

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| `--stats` | `all`, `europe`, `uk`, `switzerland`, `unhcr`, `hdx` | `all` | Data source to use |
| `--scope` | `bfs`, `all` | `bfs` | Swiss/HDX: organization scope |
| `--formats` | comma-separated | all | Swiss/HDX: data formats to download |
| `--year-from` | integer | 1951 | UNHCR: start year |
| `--year-to` | integer | latest | UNHCR: end year |

## Commands

### `collect` — Download datasets

```bash
inter-collect collect [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-o`, `--output` | `./stats_data` | Root output directory |
| `-c`, `--concurrency` | `5` | Maximum parallel downloads |
| `-d`, `--delay` | `0.5` | Seconds between batches |
| `--skip-existing` / `--no-skip-existing` | `true` | Skip files already on disk |
| `--retry-failed` | `false` | Re-attempt previously failed datasets |
| `--filter-path` | — | Only datasets under this catalog path |
| `--filter-codes` | — | Comma-separated dataset codes |
| `--dry-run` | `false` | Show plan without downloading |
| `--verify` | `false` | Check completed datasets for missing data files |
| `--folder-style` | `display` | `display` for readable names, `code` for raw codes |
| `-v`, `--verbose` | `false` | Debug-level logging |

### `extract` — Decompress `.gz` files

```bash
inter-collect extract [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-o`, `--output` | `./stats_data` | Directory containing `.gz` files |
| `-c`, `--concurrency` | auto (2x cores) | Parallel workers |
| `-b`, `--buffer` | `64` | I/O buffer in MB per worker |
| `--force` | `false` | Re-extract even if decompressed file exists |
| `-v`, `--verbose` | `false` | Verbose logging |

### `rename` — Switch folder naming style

```bash
inter-collect rename <display|code> [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-o`, `--output` | `./stats_data` | Directory containing data |
| `--dry-run` | `false` | Preview without applying |

### `status` — Show collection progress

```bash
inter-collect status [options]
```

Shows state file summary, disk statistics by file type, extraction status, and dataset folder count.

### `tree` — Browse category hierarchy

```bash
inter-collect tree [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--depth` | `3` | Maximum tree depth to display |

## Common Patterns

```bash
# Download everything from all sources
inter-collect collect

# Preview what would be downloaded
inter-collect collect --dry-run

# Download only Swiss CSV data
inter-collect --stats switzerland --formats csv collect

# Download UNHCR data for 2020-2023
inter-collect --stats unhcr --year-from 2020 --year-to 2023 collect

# Re-check and fix incomplete downloads
inter-collect --stats uk collect --verify

# Retry failed datasets
inter-collect collect --retry-failed

# Check progress across all sources
inter-collect status
```
