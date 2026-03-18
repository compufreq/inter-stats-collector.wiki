# Adding a New Source

The collector is designed to be extensible. Each data source is a self-contained module that implements the `DataSource` interface.

## Steps

### 1. Create the source module

Create a new directory under `inter_collector/sources/`:

```
inter_collector/sources/newsource/
  __init__.py          # empty
  api.py               # API endpoint constants
  catalog.py           # Entry dataclass + catalog fetcher
  downloader.py        # Per-dataset download logic
  source.py            # DataSource implementation
```

### 2. Define API constants (`api.py`)

```python
BASE_URL = "https://api.example.org/v1"
DATASETS_ENDPOINT = f"{BASE_URL}/datasets"
PAGE_SIZE = 100
```

### 3. Create the entry dataclass (`catalog.py`)

Follow the pattern from existing sources. Every entry needs these properties:

```python
@dataclass
class NewEntry:
    code: str
    title: str
    entry_type: str              # "root", "group"/"category", "dataset"
    parent_path: str = ""
    parent_folder_path: str = ""
    children: list[NewEntry] = field(default_factory=list)

    @property
    def display_name(self) -> str: ...
    @property
    def full_path(self) -> str: ...
    @property
    def is_dataset(self) -> bool: ...
    @property
    def folder_path(self) -> Path: ...
    @property
    def folder_path_code(self) -> Path: ...
    def get_folder_path(self, style: str) -> Path: ...
```

Plus `fetch_catalog()` and `collect_datasets()` functions.

### 4. Write the downloader (`downloader.py`)

```python
async def download_dataset(
    client: httpx.AsyncClient,
    entry: NewEntry,
    output_dir: Path,
    *,
    skip_existing: bool = True,
    on_bytes: BytesCallback | None = None,
    folder_style: str = "display",
) -> DownloadResult:
    # 1. Create destination directory
    # 2. Save _info.json
    # 3. Download data files
    # 4. Return DownloadResult with successes/failures
```

Use `_download_file` from `download_utils.py` for HTTP downloads with progress tracking.

### 5. Implement the source (`source.py`)

```python
class NewSource(DataSource):
    def config(self) -> SourceConfig:
        return SourceConfig(
            name="newsource",
            display_name="New Data Source",
            default_output_subdir="newsource",
            state_filename=".newsource_state.json",
            tree_index_filename="newsource_tree_index.json",
            file_type_groups={".csv": "CSV data", "_info.json": "Info"},
            data_file_types={"csv"},  # what counts as "real data"
        )

    async def fetch_catalog(self, client, *, output_dir=None): ...
    def collect_datasets(self, catalog): ...
    async def download_dataset(self, client, entry, output_dir, **kw): ...
    def save_tree_index(self, catalog, output_dir): ...
```

### 6. Register the source

Add to `sources/__init__.py`:

```python
SOURCE_REGISTRY = {
    ...
    "newsource": ("inter_collector.sources.newsource.source", "NewSource"),
}
```

Add to `cli.py` `--stats` choices:

```python
@click.option("--stats", type=click.Choice([..., "newsource"]))
```

### 7. Done

All CLI commands (`collect`, `extract`, `status`, `rename`, `tree`) work automatically for the new source. No changes needed to `collector.py`, `state.py`, or `download_utils.py`.
