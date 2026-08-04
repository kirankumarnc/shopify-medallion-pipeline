# Shopify Medallion Pipeline

A production-shape data pipeline ingesting Shopify e-commerce data, transforming through Bronze → Silver → Gold layers on Snowflake, and serving analytics via Streamlit.

## Stack

- **Ingestion:** Python + Airflow (Docker) → Snowflake internal stage → COPY INTO
- **Transformation:** dbt Core (Bronze → Silver → Gold star schema with SCD Type 2)
- **Storage & compute:** Snowflake
- **Serving:** Streamlit
- **Source:** Shopify Admin API (development store with synthetic order generator)

## Architecture

_(Architecture diagram — coming soon)_

Sources ingested:
- Shopify Orders (every 15 min)
- Shopify Customers (hourly, SCD2)
- Shopify Products (daily, SCD2)
- Shopify Inventory Levels (hourly, snapshot)
- Shopify Locations (weekly)

## Repository structure

```text
shopify_medallion_pipeline/
├── airflow/ Airflow DAGs, plugins, Docker Compose
├── dbt/ dbt project (models, snapshots, tests)
├── generator/ Python order generator (creates orders in dev store)
├── ingestion/ Python API client used by Airflow tasks
├── streamlit/ Analytics dashboard
├── snowflake/ setup.sql, teardown.sql, permissions
├── docs/ Architecture, ADRs, screenshots
└── .github/workflows/ CI (dbt compile + test on PR)
```
## Status

**Phase 0: Setup** — in progress

## Author
Kiran 

## License
MIT
