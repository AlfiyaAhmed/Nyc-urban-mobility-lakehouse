# NYC Urban Mobility Lakehouse

> 🚧 **Work in progress.** This project is being built step by step. The progress checklist below shows what is complete.

An end-to-end data engineering project that ingests, cleans and analyses real NYC taxi trip data using **Azure Databricks, PySpark, Delta Lake and SQL**, following the Bronze, Silver and Gold (medallion) architecture.

## Table of contents
- [Project goal](#project-goal)
- [Business questions](#business-questions)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Dataset](#dataset)
- [Pipeline layers](#pipeline-layers)
- [Data quality checks](#data-quality-checks)
- [Progress](#progress)
- [Repository structure](#repository-structure)
- [How to reproduce](#how-to-reproduce)
- [Key learnings](#key-learnings)
- [Author](#author)

## Project goal
Build a lakehouse pipeline that turns raw taxi trip records into clean, analytics-ready tables, and use them to understand urban mobility patterns in New York City.

## Business questions
- Which pickup and drop-off zones have the highest demand?
- How does demand change by hour of day and day of week?
- What are the typical trip distance, duration and fare patterns?
- How do payment types and tipping behaviour vary?

## Architecture
Raw files → **Bronze** (raw Delta tables) → **Silver** (cleaned, validated) → **Gold** (aggregated, analytics-ready) → SQL analysis and dashboard

An architecture diagram will be added to `documentation/` once the pipeline is complete.

## Tech stack
| Area | Tools |
|---|---|
| Platform | Azure Databricks |
| Processing | PySpark |
| Storage | Delta Lake, Unity Catalog Volumes |
| Analytics | SQL, Databricks dashboards |
| Version control | Git, GitHub |

## Dataset
Official NYC Taxi & Limousine Commission (TLC) trip record data:
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

| Dataset | Format | Period |
|---|---|---|
| Yellow Taxi Trip Records | Parquet | January 2025 |
| Taxi Zone Lookup Table | CSV | Static reference |

The raw data is not stored in this repository because of file size. See [`data/README.md`](data/README.md) for download instructions.

## Pipeline layers
| Layer | Purpose |
|---|---|
| Bronze | Raw data stored as Delta tables with minimal changes |
| Silver | Cleaned data: correct data types, invalid records removed, zone names joined |
| Gold | Aggregated tables for demand, time patterns and revenue analysis |

## Data quality checks
Planned checks in the Silver layer:
- Null checks on key columns
- Invalid timestamps (drop-off before pickup)
- Negative or zero fares and distances
- Unrealistic trip durations and passenger counts
- Records outside the expected date range
- Row counts before and after cleaning

## Progress
- [x] Databricks workspace and volume set up
- [x] Raw data uploaded
- [ ] Data ingestion with PySpark
- [ ] Schema exploration and data profiling
- [ ] Bronze layer
- [ ] Silver layer
- [ ] Gold layer
- [ ] SQL analytics
- [ ] Dashboard and insights

## Repository structure
```text
nyc-urban-mobility-lakehouse/
├── README.md
├── notebooks/        Databricks notebooks for each stage
├── data/             Data download instructions
├── sql/              Analytics queries
└── documentation/    Diagrams and notes
```

## How to reproduce
1. Create an Azure Databricks workspace.
2. Create a Unity Catalog volume and upload the datasets (see `data/README.md`).
3. Import the notebooks from `notebooks/` and run them in numbered order.

## Key learnings
*To be added as the project progresses.*

## Author
**Alfiya Ahmed**
[LinkedIn](https://www.linkedin.com/in/alfiyaahmed/) · [Portfolio](https://alfiyaahmed.github.io)
