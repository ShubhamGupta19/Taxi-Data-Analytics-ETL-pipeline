# 🚕 NYC Taxi Trip Analytics

![Python](https://img.shields.io/badge/Python-pandas-075B65) ![Storage](https://img.shields.io/badge/Input-Parquet-075B65) ![Warehouse](https://img.shields.io/badge/SQL-BigQuery-185C9E)

[Example](#try-the-example) · [Architecture](#from-raw-trips-to-reporting) · [Setup](#run-the-notebook-locally) · [Trade-offs](#trade-offs)

## Project overview

**How do fares vary by pickup hour and payment type?** This project turns yellow taxi records into a trip-level dataset for exploring that question. The [notebook](Taxi%20Data%20Pipeline.ipynb) builds the model in pandas. The [warehouse query](analytics_query.sql) joins seven dimensions into a single reporting table.

## Results and demonstration

### Try the example

Start with one batch of yellow taxi trips. Use the reporting query below to compare average fare by pickup hour and payment method, then reconcile the result with the input trip count.

### Explore the results

Set your BigQuery default dataset to the destination dataset. This query compares the average base fare by hour and payment method.

```sql
SELECT
  EXTRACT(HOUR FROM tpep_pickup_datetime) AS pickup_hour,
  payment_type_name,
  COUNT(*) AS trips,
  ROUND(AVG(fare_amount), 2) AS average_fare
FROM tbl_analytics
GROUP BY pickup_hour, payment_type_name
ORDER BY pickup_hour, trips DESC;
```

Compare the output table's row count and distinct trip count with the source count. Each should match for a single batch. Missing dimension rows can remove trips through inner joins.

[Field definitions](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf) · [Cloud architecture concept](architecture.jpg) · [Original data model](data_model.jpeg)

## System architecture

#### From raw trips to reporting

```mermaid
flowchart TD
    A["TLC yellow taxi Parquet"] --> B["pandas · assign trip IDs"]
    B --> C["Fact · fares, taxes, tips and tolls"]
    B --> D["Dimensions · time, passengers, distance, rate, payment and two zones"]
    C --> E["Load eight tables into BigQuery"]
    D --> E
    E --> F["analytics_query.sql"]
    F --> G["tbl_analytics · one row per trip"]
```

Each dimension currently has one row per input trip. The location keys identify rows in this batch. The separate **PULocationID** and **DOLocationID** fields identify TLC zones, so two pickups in the same zone can join independently. Batch-local IDs start over on each run.

### Original project diagrams

![Original cloud architecture concept](architecture.jpg)

![Original taxi trip dimensional model](data_model.jpeg)

## Technology stack

### Tech stack flow

![Tech stack flow](docs/tech-stack-flow.svg)

## Data quality and reliability

The reporting grain is one row per trip. Before relying on totals, compare the joined row count and distinct trip count with the source batch. Missing dimension keys can drop trips through inner joins.

## Getting started

### Run the notebook locally

From the repository root, create an isolated Python environment and start Jupyter.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pandas pyarrow jupyterlab
mkdir -p Data
python -m jupyter lab
```

1. Download one month of [yellow taxi trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) in Parquet format. Save it as `Data/uber_data.parquet`. Use a sample first if memory is limited.
2. Open **Taxi Data Pipeline.ipynb** and run all cells. The last check verifies that each input row produces a unique trip ID in the fact table.
3. For warehouse analysis, load `fact_table` and the seven `*_dim` DataFrames into one BigQuery dataset using the variable names as table names. This is a separate upload step. Replace the project and dataset prefix throughout the SQL file before running it. The query replaces `tbl_analytics`.

## Limitations and future enhancements

### Trade-offs

The reporting table is designed for trip-level analysis. Check dimension coverage before expanding to more batches because inner joins can drop unmatched trips.
