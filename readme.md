# End-to-End Data Engineering Pipeline with Databricks (FMCG Domain)

## Project Summary

This repository contains an end-to-end data engineering project that demonstrates how to design a scalable, production-style data pipeline using Databricks Free Edition. The project addresses a real-world post-acquisition data integration challenge by unifying analytics across two companies with different data maturity levels in the FMCG domain.

The solution follows a Medallion Architecture (Bronze, Silver, Gold) and supports both historical backfill and daily incremental processing.

---

## Business Problem

A large sports equipment manufacturer (**Atlon**) acquired a fast-growing nutrition startup (**Sports Bar**). While Atlon operates with a mature ERP-based analytics platform, Sports Bar’s data is fragmented across CSV files and ad-hoc exports.

Leadership required a unified and reliable analytics layer without forcing an immediate ERP migration. The data engineering team was asked to deliver a scalable interim solution capable of supporting consolidated reporting for multiple years.

---

## Solution Overview

- Built a dedicated data pipeline for Sports Bar using Databricks  
- Standardized and cleansed raw data using Bronze and Silver layers  
- Created BI-ready Gold tables aligned with Atlon’s existing schema  
- Merged child-company data into parent-company Gold tables using upsert logic  
- Enabled analytics through dashboards and AI-assisted querying  

---

## Architecture

### Medallion Architecture

#### Bronze Layer
- Raw ingestion from AWS S3 with metadata and audit columns

#### Silver Layer
- Data cleansing, normalization, validation, and enrichment

#### Gold Layer
- BI-ready fact and dimension tables with monthly aggregation

### Integration Strategy

- Atlon’s existing Gold tables were left unchanged  
- Sports Bar Gold tables were merged into Atlon Gold tables  
- Final analytics are performed on consolidated Gold datasets  

---

## Technology Stack

- Databricks Free Edition  
- Python (PySpark)  
- SQL  
- AWS S3  
- Delta Lake  
- Databricks Jobs  
- Databricks Dashboards  
- Databricks Genie  

---

## Data Model

The project uses a star schema optimized for analytics.

### Dimensions
- Customer  
- Product  
- Date  
- Gross Price  

### Fact
- Orders (monthly grain)

Sports Bar data is ingested at daily granularity and aggregated to monthly level before merging with Atlon data.

---

## Data Processing Workflow

### Historical Backfill

- Five months of Sports Bar data processed using batch ingestion  
- Cleansed and standardized in the Silver layer  
- Stored in Gold layer for analytics  

### Incremental Load

- Daily CSV files ingested from AWS S3  
- Staging tables used for incremental processing  
- Monthly aggregations updated automatically  
- Files archived after processing  

---

## Data Quality Handling

The pipeline addresses common real-world data issues:

- Duplicate records  
- Invalid identifiers  
- Inconsistent naming conventions  
- Mixed date formats  
- Negative and unknown pricing values  

Surrogate keys and hashing are used where source keys are unreliable.

---

## Orchestration

- Databricks Jobs orchestrate the pipeline  
- Task dependencies ensure correct execution order  
- Incremental pipelines run on a daily schedule  
- Failures are isolated and easy to debug  

---

## Analytics & Reporting

### Analytics View

A denormalized Gold-layer view joins fact and dimension tables, providing a single analytics-ready dataset for BI and ad-hoc analysis.

### Dashboards

Databricks Dashboards are used to visualize:

- Revenue and quantity sold  
- Sales trends over time  
- Top products and customers  
- Channel and category performance  

### AI-Assisted Insights

Databricks Genie enables natural-language analytics by automatically translating business questions into SQL queries.

---

## Key Outcomes

- Unified analytics across parent and acquired companies  
- Reliable and auditable data pipelines  
- Scalable architecture supporting both batch and incremental processing  
- BI- and AI-ready datasets built entirely using free tools  