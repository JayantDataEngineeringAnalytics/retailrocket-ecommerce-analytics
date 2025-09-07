# RetailRocket E-commerce Analytics (Databricks + Power BI)

Production-style retail analytics on Databricks using the RetailRocket Kaggle dataset.
- **Kafka in production**; demo uses files in a UC Volume with identical Bronze→Silver→Gold contracts.
- **Power BI is thin**: all aggregations live in **Gold** SQL (views/tables). DAX = ratios/slicers only.

## Naming (consistent across our demos)
- **Catalog:** `retailrocket_demo`
- **Schemas:** `landing`, `bronze`, `silver`, `gold`
- **UC Volume:** `retailrocket_demo.landing.source_raw`
- **Volume path in notebooks:** `/Volumes/retailrocket_demo/landing/source_raw`

## Dataset
[Kaggle: RetailRocket e-commerce](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset/)
Files used:
- `events.csv`
- `item_properties_part1.csv` + `item_properties_part2.csv` (merged into `item_properties.csv`)
- `category_tree.csv`

## Notebooks (to be added next)
```
notebooks/
├─ 00_uc_setup.sql          # UC catalog/schemas/volume creation + verify
├─ 01_bronze_from_source.py # Read from UC Volume → Bronze (per-entity)
├─ 02_silver_model.sql      # Conformed dims + clean fact (sessionization/SCD2 later)
├─ 03_gold_views.sql        # BI marts as views (funnel, merch, RFM, cohorts)
└─ 04_quality_gates.sql     # Counts, domains, RI probes, parity checks

