# Eurostat (EU)

**CLI flag**: `--stats europe`
**Datasets**: ~10,400
**API**: [Eurostat SDMX 2.1 Dissemination API](https://wikis.ec.europa.eu/display/EUROSTATHELP/API+SDMX+2.1+-+data+query)
**Authentication**: None required

## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Catalogue | `/catalogue/toc/xml` | Full Table of Contents (XML) |
| SDMX Data | `/sdmx/2.1/data/{code}` | Statistical data (TSV + SDMX XML) |
| Datastructure | `/sdmx/2.1/datastructure/ESTAT/{code}/latest` | Data Structure Definition |
| Dataflow | `/sdmx/2.1/dataflow/ESTAT/{code}/1.0` | Dataflow with resolved codelists |
| Content Constraint | `/sdmx/2.1/contentconstraint/ESTAT/{code}/latest` | Valid dimension values |
| ESMS Metadata | `ec.europa.eu/eurostat/cache/metadata/en/{ref}_esms.htm` | Methodology, quality reports |

Base URL: `https://ec.europa.eu/eurostat/api/dissemination`

## Files Per Dataset

For a dataset with code `prc_hicp_midx`, up to **9 files** are created:

| File | Format | Description |
|------|--------|-------------|
| `prc_hicp_midx.tsv.gz` | Gzip | Raw TSV data (compressed) |
| `prc_hicp_midx.tsv` | TSV | Extracted tab-separated data |
| `prc_hicp_midx.sdmx.xml.gz` | Gzip | SDMX 2.1 XML data (compressed) |
| `prc_hicp_midx.sdmx.xml` | XML | Extracted SDMX observations |
| `prc_hicp_midx_dsd.xml` | XML | Data Structure Definition |
| `prc_hicp_midx_dataflow.xml` | XML | Dataflow with resolved references |
| `prc_hicp_midx_metadata.html` | HTML | ESMS reference metadata |
| `prc_hicp_midx_constraint.xml` | XML | Content constraint |
| `prc_hicp_midx_info.json` | JSON | TOC entry snapshot |

## Output Structure

```
stats_data/eurostat/
  eurostat_tree_index.json
  .eurostat_state.json
  eurostat/
    database_by_themes/
      general_and_regional_statistics/
        european_and_national_indicators/
          balance_of_payments/
            ei_bpm6ca_q/
              ei_bpm6ca_q.tsv.gz
              ei_bpm6ca_q.tsv
              ei_bpm6ca_q.sdmx.xml.gz
              ...
```

## Disk Space

A full Eurostat collection requires approximately **150-200 GB**:
- Compressed data (`.tsv.gz` + `.sdmx.xml.gz`): ~30-40 GB
- Extracted data (`.tsv` + `.sdmx.xml`): ~100-120 GB
- Structural metadata (DSD + Dataflow + Constraint): ~15-20 GB
- Reference metadata + Info JSON: ~1-2 GB

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

- Commercial use: Allowed
- Attribution: Required — acknowledge Eurostat as the source
- Legal basis: Commission Decision 2011/833/EU
- [Full terms](https://ec.europa.eu/eurostat/help/copyright-notice)
