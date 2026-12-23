# China Consumer Product Safety Recalls Dataset (SAMR)

> Structured defect-product recall notices from China's SAMR Recall Center — ZSTD Parquet for supply-chain and compliance analytics.

[![Rows](https://img.shields.io/badge/rows-5,779-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`5,779` total rows, `2.7 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/china-product-recalls-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `china_product_recalls_dataset.parquet` | 5,779 | 2.68 MB | [Download Parquet](https://github.com/everyinfra/china-product-recalls-dataset/releases/do |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `china_product_recalls_dataset.parquet` | 5,779 | 2.68 MB | 类别, 日期, 生产者, 产品, 品牌 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/china-product-recalls-dataset/releases/download/v2026.12/china_product_recalls_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("china_product_recalls_dataset.parquet")
```

## Schema Preview (`china_product_recalls_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `类别` | `VARCHAR` |
| `日期` | `VARCHAR` |
| `生产者` | `VARCHAR` |
| `产品` | `VARCHAR` |
| `品牌` | `VARCHAR` |
| `型号` | `VARCHAR` |
| `数量` | `VARCHAR` |
| `缺陷` | `VARCHAR` |
| `原文` | `VARCHAR` |
| `出处` | `VARCHAR` |
| `链接` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Monitor live product reviews, defect complaints, and e-commerce listings across 156 platforms (1,595 APIs).

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-recall-a&utm_source=github&utm_medium=dataset&utm_campaign=china-product-recalls-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/chinese-product-recalls and original public open records) and enriched with reproducible refresh tooling._
