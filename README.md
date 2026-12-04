# nyc-taxi-data-engineering-pipeline
End-to-end data engineering pipeline analyzing NYC TLC trip data
# NYC Taxi Data Engineering Pipeline

**An end-to-end data engineering project building an automated data ingestion, transformation, warehousing, and orchestration pipeline using real-world NYC taxi trip data.**

<p align="center">
  <strong>Python · PostgreSQL · Apache Airflow · dbt · Docker · GitHub Actions</strong>
</p>

---

## 1. Project Overview

This project aims to build a production-oriented batch data pipeline using publicly available New York City Taxi and Limousine Commission (TLC) trip records.

The pipeline will ingest raw Parquet datasets, validate incoming records, store raw data in PostgreSQL, transform it into analytical models using dbt, and orchestrate the entire workflow using Apache Airflow.

The primary objective is to develop practical experience with real-world data engineering workflows, including incremental ingestion, data quality, warehouse modeling, workflow orchestration, error handling, and automation.

**Project status:** 🚧 In Development

## 2. Problem Statement

Large-scale transportation datasets contain valuable information about passenger demand, travel patterns, fares, and payment behavior.

However, raw datasets cannot be directly used for reliable business analytics without proper ingestion, cleaning, transformation, and organization.

This project addresses that problem by designing an automated data pipeline that converts raw transportation records into structured, queryable analytical datasets.

## 3. Architecture

The proposed architecture follows a layered data processing approach.

```text
             NYC TLC DATA SOURCE
                     |
                     v
              PARQUET FILES
                     |
                     v
          PYTHON DATA INGESTION
                     |
                     v
             DATA VALIDATION
                     |
                     v
            POSTGRESQL WAREHOUSE
                     |
                     v
              BRONZE LAYER
                     |
                     v
              DBT TRANSFORMATIONS
                     |
                     v
               SILVER LAYER
                     |
                     v
             BUSINESS AGGREGATIONS
                     |
                     v
                GOLD LAYER
                     |
                     v
             ANALYTICAL QUERIES
```

**Workflow orchestration:** Apache Airflow

**Containerization:** Docker and Docker Compose

**Automated testing:** GitHub Actions

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data ingestion and processing |
| PyArrow | Reading and processing Parquet files |
| PostgreSQL | Relational data warehouse |
| SQL | Data transformation and analytics |
| dbt | Transformation, modeling, and testing |
| Apache Airflow | Workflow orchestration |
| Docker | Containerization |
| Git & GitHub | Version control |
| GitHub Actions | Continuous integration |

## 5. Data Source

**New York City Taxi and Limousine Commission (TLC)**

Official dataset:

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

The datasets contain information such as:

- Pickup and drop-off timestamps
- Trip distances
- Pickup and drop-off location identifiers
- Passenger counts
- Fare amounts
- Payment types
- Trip-related charges

The initial implementation will focus on Yellow Taxi trip records, with the possibility of expanding to additional datasets later.

The source organization notes that the records are submitted by authorized technology providers and that it does not guarantee their complete accuracy.

## 6. Planned Pipeline Components

### A. Data Ingestion

- Download monthly Parquet datasets.
- Inspect schemas and data types.
- Process large files efficiently.
- Validate incoming records.
- Load data into PostgreSQL.
- Track ingestion history.

### B. Data Warehouse

Implement a three-layer architecture:

**Bronze Layer**
- Store ingested raw records.
- Preserve source information.
- Track ingestion metadata.

**Silver Layer**
- Handle missing and invalid values.
- Normalize data types.
- Apply data-cleaning rules.
- Remove duplicates according to defined business rules.

**Gold Layer**
- Create analytical fact and dimension models.
- Aggregate trip and revenue metrics.
- Prepare datasets for business reporting.

### C. Data Transformation

Use dbt to develop:

- SQL transformation models.
- Staging models.
- Fact and dimension tables.
- Schema tests.
- Data quality checks.
- Model documentation.

### D. Workflow Orchestration

Use Apache Airflow to manage:

- Automated ingestion workflows.
- Task dependencies.
- Scheduled execution.
- Retry mechanisms.
- Failure handling.
- Pipeline monitoring.

### E. Data Quality and Reliability

Implement checks for:

- Missing critical values.
- Invalid timestamps.
- Negative trip distances.
- Invalid fare amounts.
- Duplicate records.
- Unexpected schema changes.

### F. Automation and Deployment

Use Docker to create a reproducible development environment and GitHub Actions to automate code checks and tests.

## 7. Analytical Questions

The final warehouse should support questions such as:

1. Which hours have the highest taxi demand?
2. Which pickup locations generate the most trips?
3. What is the average fare by trip distance?
4. How does trip demand change by day of the week?
5. What are the most common payment methods?
6. How does revenue vary across different time periods?
7. Which locations have the highest average trip distances?

These questions will be answered using SQL queries against the Gold layer.

## 8. Repository Structure

The following is the planned repository organization. It will evolve as implementation progresses.

```text
nyc-taxi-data-engineering/
│
├── dags/
│   └── taxi_pipeline.py
│
├── ingestion/
│   ├── extract.py
│   ├── validate.py
│   └── load.py
│
├── dbt/
│   ├── models/
│   │   ├── staging/
│   │   ├── intermediate/
│   │   └── marts/
│   ├── tests/
│   └── dbt_project.yml
│
├── sql/
│   └── init.sql
│
├── tests/
│   ├── test_ingestion.py
│   └── test_validation.py
│
├── config/
│   └── config.example.env
│
├── docker-compose.yml
├── requirements.txt
├── .gitignore
├── README.md
└── .github/
    └── workflows/
        └── ci.yml
```

## 9. Engineering Challenges

The project will specifically address practical engineering challenges:

- **Idempotency:** Re-running an ingestion workflow should not create duplicate loads.
- **Incremental ingestion:** Process newly available datasets without unnecessarily reprocessing previously completed files.
- **Data validation:** Detect invalid records before they enter downstream analytical models.
- **Failure recovery:** Recover from failed ingestion and transformation tasks.
- **Schema changes:** Detect unexpected changes in incoming datasets.
- **Resource management:** Process larger Parquet files within limited local machine resources.
- **Reproducibility:** Allow another developer to reproduce the environment and run the pipeline.

## 10. Implementation Roadmap

- [ ] Environment and dependency setup
- [ ] Explore and understand the TLC dataset
- [ ] Build Python ingestion pipeline
- [ ] Implement PostgreSQL warehouse
- [ ] Develop Bronze layer
- [ ] Develop Silver layer
- [ ] Build dbt transformation models
- [ ] Develop Gold analytical models
- [ ] Implement data quality tests
- [ ] Integrate Apache Airflow
- [ ] Implement retries and failure recovery
- [ ] Containerize services with Docker
- [ ] Configure GitHub Actions
- [ ] Write documentation and architecture diagrams
- [ ] Perform end-to-end pipeline testing

## 11. Expected Outcomes

Upon completion, this project aims to demonstrate practical understanding of:

- ETL and ELT pipeline development.
- Python-based data ingestion.
- Parquet data processing.
- Relational database design.
- Data warehouse architecture.
- SQL transformations and dimensional modeling.
- Workflow orchestration.
- Data quality and testing.
- Docker-based development environments.
- CI/CD fundamentals.

## 12. Disclaimer

This is an independent educational project using publicly available NYC TLC data. It is not affiliated with or endorsed by the New York City Taxi and Limousine Commission.

The architecture and features described above represent the intended implementation, not a claim that all components have already been completed.

---

**Project:** NYC Taxi Data Engineering Pipeline  
**Category:** Data Engineering / ETL / Data Warehousing  
**Status:** In Development
