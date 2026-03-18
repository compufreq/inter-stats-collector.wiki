# Architecture

## Project Structure

```
inter_collector/
  __init__.py
  cli.py                # Click CLI entry point
  collector.py          # Generic download orchestrator
  base.py               # DataSource ABC + SourceConfig
  download_utils.py     # Shared download/extract helpers
  renamer.py            # Directory rename utility
  state.py              # Persistent JSON state tracking
  progress.py           # Progress tracking utilities
  sources/
    __init__.py          # SOURCE_REGISTRY + resolve_source()
    eurostat/            # Eurostat SDMX 2.1 API
    ons/                 # UK ONS CMD API
    swiss/               # opendata.swiss CKAN API
    unhcr/               # UNHCR Population Statistics API
    hdx/                 # HDX Humanitarian Data Exchange CKAN API
```

Each source module contains:
- `api.py` — API endpoint constants
- `catalog.py` (or `toc.py`) — Catalog fetcher, entry dataclass, tree builder
- `downloader.py` — Per-dataset file download logic
- `source.py` — `DataSource` implementation tying it all together

## DataSource Interface

Every source implements this ABC from `base.py`:

```python
class DataSource(ABC):
    def config(self) -> SourceConfig: ...
    async def fetch_catalog(self, client, *, output_dir=None): ...
    def collect_datasets(self, catalog) -> list: ...
    async def download_dataset(self, client, entry, output_dir, **kwargs) -> DownloadResult: ...
    def save_tree_index(self, catalog, output_dir) -> Path: ...
```

`SourceConfig` carries source metadata:
- `name`, `display_name` — identification
- `default_output_subdir` — e.g., "eurostat", "swiss"
- `state_filename` — e.g., ".eurostat_state.json"
- `tree_index_filename` — e.g., "eurostat_tree_index.json"
- `file_type_groups` — file extensions for the `status` command
- `data_file_types` — success labels that count as "real data" (not just metadata)
- `recommended_concurrency` — optional cap for rate-limited APIs

## Data Flow

```
cli.py
  |
  +-- --stats option --> resolve_source() --> DataSource instance
  |
  +-- collect command
  |     \--> collector.py run_collection(source, ...)
  |           +-- source.fetch_catalog(client)
  |           +-- source.save_tree_index(catalog, output_dir)
  |           +-- source.collect_datasets(catalog)
  |           +-- filter by path/codes, skip completed (state.py)
  |           +-- optional --verify: check data files on disk
  |           \-- download loop (async, batched, semaphore)
  |                 \--> source.download_dataset(client, entry, ...)
  |
  +-- extract command
  |     \-- scans .gz files, extracts with ThreadPoolExecutor
  |
  +-- status command
  |     \-- reads state file + scans disk by file type
  |
  \-- tree command
        \-- source.fetch_catalog() --> prints hierarchy
```

## Concurrency Model

### Downloads (`collect`)
- Python `asyncio` with `httpx.AsyncClient`
- `asyncio.Semaphore` limits concurrent requests (default: 5)
- Datasets processed in batches of `concurrency * 2` (keeps semaphore saturated)
- Configurable delay between batches
- Rate-limited sources (ONS) get enforced minimum 2s delay
- HTTP 429 triggers exponential backoff with 5x multiplier
- HTTP 5xx retries with standard exponential backoff

### Extraction (`extract`)
- `concurrent.futures.ThreadPoolExecutor` (I/O-bound, GIL released during gzip C-level decompression)
- Default workers: 2x CPU cores (capped at 32)
- Sliding window keeps all workers busy
- Thread-safe counters via `threading.Lock`

## State Management

- Source-specific JSON state files (e.g., `.eurostat_state.json`)
- Tracks completed datasets with their success labels and timestamps
- Tracks failed datasets with error details
- Saved after every dataset (crash-safe)
- `--verify` checks completed datasets against actual files on disk
- `--retry-failed` re-attempts only failed datasets

### Completion Logic

A dataset is only marked "completed" when at least one **data file type** succeeds (defined per source in `data_file_types`). Metadata-only downloads (e.g., just `_info.json`) are recorded as failures.

| Source | Data file types | Metadata types |
|--------|----------------|---------------|
| Eurostat | `tsv`, `sdmx` | `info`, `dsd`, `dataflow`, `metadata`, `constraint` |
| Swiss | `csv`, `xls`, `xlsx`, `ods`, `json` | `info` |
| UK ONS | `csv`, `xlsx`, `csvw` | `info`, `meta` |
| UNHCR | `data` | `info` |
| HDX | `csv`, `xlsx`, `xls` | `info` |
