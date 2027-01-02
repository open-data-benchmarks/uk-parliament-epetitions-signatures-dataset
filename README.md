> **Upstream Provenance & License Notice**: Original author: **Wehliem Bekar**; original source: https://www.kaggle.com/datasets/wilomentena/uk-government-petitions; original license: **CC BY-NC-SA 4.0**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# UK Parliament E-Petitions & Public Signatures Dataset

> Official UK Government and Parliament e-petitions with signature counts, topics, and government responses — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-579,544-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`579,544` total rows, `51.2 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/uk-parliament-epetitions-signatures-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `petitions_combined.parquet` | 357,469 | 32.18 MB | [Download Parquet](https://github.com/open-data-benchmarks/uk-parliament-epetitions-signat |
| `petitions_all.parquet` | 222,075 | 19.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/uk-parliament-epetitions-signat |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `petitions_combined.parquet` | 357,469 | 32.18 MB | created_at, id, links.self, action, background |
| `petitions_all.parquet` | 222,075 | 19.01 MB | created_at, id, links.self, action, background |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/uk-parliament-epetitions-signatures-dataset/releases/download/v2026.12/petitions_combined.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("petitions_combined.parquet")
```

## Schema Preview (`petitions_combined.parquet`)

| Column | Parquet Type |
| --- | --- |
| `created_at` | `VARCHAR` |
| `id` | `VARCHAR` |
| `links.self` | `VARCHAR` |
| `action` | `VARCHAR` |
| `background` | `VARCHAR` |
| `additional_details` | `VARCHAR` |
| `state` | `VARCHAR` |
| `signature_count` | `VARCHAR` |
| `updated_at` | `VARCHAR` |
| `rejected_at` | `VARCHAR` |
| `opened_at` | `VARCHAR` |
| `closed_at` | `VARCHAR` |
| `moderation_threshold_reached_at` | `VARCHAR` |
| `response_threshold_reached_at` | `VARCHAR` |
| `government_response_at` | `VARCHAR` |
| `debate_threshold_reached_at` | `VARCHAR` |
| `scheduled_debate_date` | `VARCHAR` |
| `debate_outcome_at` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-ukpet-d&utm_source=github&utm_medium=dataset&utm_campaign=uk-parliament-epetitions-signatures-dataset) for structured `news` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset wilomentena/uk-government-petitions and original public platform records) and enriched with reproducible refresh tooling._
