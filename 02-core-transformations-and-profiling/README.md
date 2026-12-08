# 02 - Lab 1: Load and Profile Medicare Claims (CMS SynPUF)

A hands-on data engineering lab ingesting synthetic Medicare Inpatient Claims and Beneficiary Summary datasets to perform schema enforcement, data quality profiling, joins, and partitioned Parquet storage.

## Dataset Setup

This lab uses public synthetic healthcare data from the **CMS DE-SynPUF (Sample 1)**:
1. Download the **2008 Beneficiary Summary File** and **2008–2010 Inpatient Claims File** from the [CMS SynPUF Sample 1 Portal](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DESample01).
2. Unzip both `.csv` files into a local `data/` directory (not tracked in Git).

## Pipeline & Profiling Steps

* **Explicit Schema Enforcement:** Defining a custom `StructType` for 23 selected inpatient columns instead of relying on slow and error-prone `inferSchema`.
* **Automated Null Profiling:** Dynamically computing null counts across all columns in a single pass to identify sparse fields (e.g., `OT_PHYSN_NPI`).
* **Grain & Duplicate Analysis:** Verifying claim-level uniqueness (`CLM_ID`) and identifying beneficiaries (`DESYNPUF_ID`) with multiple inpatient admissions.
* **Date Integrity Checks:** Validating admission date ranges (`2007–2010`) and checking for anomalous records where discharge date precedes admission date.
* **Healthcare Cost & Utilization Metrics:** Aggregating total reimbursement (`CLM_PMT_AMT`), claim counts, and average Length of Stay (`CLM_UTLZTN_DAY_CNT`) by DRG code (`CLM_DRG_CD`).
* **Multi-Table Joins & Population Prevalence:** Joining 2008 inpatient claims with beneficiary demographics to calculate state-level spend and chronic condition prevalence (Diabetes and CHF).
* **Partitioned Parquet & Partition Pruning:** Writing claims data partitioned by `admit_yr` and verifying `PartitionFilters` in the physical plan via `.explain("formatted")`.
