# Azure Retail Incremental Lakehouse

### End-to-End Azure Data Engineering | Incremental Data Processing | Delta Lake | SCD Type 2 | Star Schema

An end-to-end Azure Data Engineering solution built using **Azure Data Lake Storage Gen2, Azure Databricks, PySpark, Delta Lake and Azure Data Factory**. The project implements a scalable Medallion Lakehouse architecture with watermark-based incremental ingestion, incremental transformations, historical data tracking using SCD Type 2, and dimensional modelling using a Star Schema.

The solution is designed to support reliable data ingestion, efficient processing, historical data management, and analytics-ready data delivery.

---

## Architecture Overview

The solution follows an end-to-end Medallion Lakehouse architecture, integrating Azure cloud services with distributed data processing and Delta Lake capabilities.

**Architecture Flow:**

Source Data → Azure Data Factory → Azure Data Lake Storage Gen2 → Azure Databricks → Bronze → Silver → Gold → Analytics

---

## Key Engineering Capabilities

### 1. Azure Cloud Data Engineering
- Azure Data Lake Storage Gen2 for centralized data storage.
- Azure Databricks for distributed data processing.
- Azure Data Factory for pipeline orchestration and scheduling.
- Azure Entra ID-based authentication and secure storage access.
- Unity Catalog for centralized governance and access management.

### 2. Incremental Data Loading
- Implemented watermark-based incremental ingestion.
- Process new and modified records without repeatedly processing the entire dataset.
- Maintain incremental processing across Bronze, Silver and Gold layers.
- Apply Delta Lake MERGE operations for inserts and updates.
- Support reliable and idempotent data processing.

### 3. Medallion Architecture

**Bronze Layer – Raw Data Ingestion**
- Ingest source data into the lakehouse.
- Maintain raw data in Delta format.
- Capture ingestion metadata and load timestamps.
- Support incremental ingestion.

**Silver Layer – Data Transformation**
- Perform data cleansing and validation.
- Handle null values, duplicates and data inconsistencies.
- Implement incremental transformations.
- Apply MERGE-based upsert logic.

**Gold Layer – Business-Ready Data**
- Build analytical fact and dimension tables.
- Implement dimensional modelling using Star Schema.
- Maintain historical dimension changes using SCD Type 2.
- Prepare optimized datasets for analytical consumption.

### 4. Slowly Changing Dimensions (SCD Type 2)
- Track historical changes in dimension records.
- Maintain current and historical versions of records.
- Implement effective date and record-version management.
- Use Delta Lake MERGE operations for controlled historical updates.

### 5. Star Schema Dimensional Modelling
- Design fact and dimension tables.
- Implement business-oriented analytical data models.
- Establish relationships between fact and dimension tables.
- Support efficient analytical querying and reporting.

### 6. Scalability and Reliability
- Leverage Apache Spark distributed processing.
- Use Delta Lake ACID transactions.
- Implement incremental processing to minimize unnecessary computation.
- Maintain data consistency through controlled MERGE operations.
- Organize data into reusable and maintainable processing layers.

### 7. Data Governance and Security
- Unity Catalog-based governance.
- Role-Based Access Control (RBAC).
- Table, view and column-level access management.
- Secure access to analytical datasets.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Data Storage | Azure Data Lake Storage Gen2 |
| Data Processing | Azure Databricks, Apache Spark |
| Programming | Python, PySpark, SQL |
| Data Lakehouse | Delta Lake |
| Orchestration | Azure Data Factory |
| Architecture | Medallion Architecture |
| Data Modelling | Star Schema |
| Historical Tracking | SCD Type 2 |
| Incremental Processing | Watermark-based Loading, Delta MERGE |
| Governance | Unity Catalog |

---

## Repository Structure

```text
azure-retail-incremental-lakehouse/
│
├── README.md
│
├── architecture/
│   └── architecture.png
│
└── notebooks/
    ├── 01_storage_access_and_volume_setup.ipynb
    ├── 02_source_read_and_profiling.ipynb
    ├── 03_bronze_ingestion.ipynb
    ├── 03_bronze_incremental_ingestion.ipynb
    ├── 04_silver_transformations.ipynb
    ├── 04_silver_incremental_transformation.ipynb
    ├── 05_gold_modeling.ipynb
    └── 05_gold_incremental_modeling.ipynb
```

---

## Project Objectives

- Build an end-to-end Azure-based data engineering pipeline.
- Implement incremental data ingestion and transformation.
- Develop a scalable Medallion Lakehouse architecture.
- Maintain historical data using SCD Type 2.
- Design analytical data models using Star Schema.
- Leverage Delta Lake for reliable data management.
- Establish centralized data governance using Unity Catalog.

---

## Project Focus

**Azure Cloud | End-to-End Data Engineering | Incremental ETL | Scalable Lakehouse | Delta Lake | SCD Type 2 | Star Schema | PySpark | Data Governance**

---

*Built to demonstrate modern Azure Data Engineering practices and scalable lakehouse design.*
