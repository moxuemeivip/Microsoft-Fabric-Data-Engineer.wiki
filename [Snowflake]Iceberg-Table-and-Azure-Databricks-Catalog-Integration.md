# Snowflake Iceberg Tables & Azure Databricks Delta UniForm

**Cross‑Engine Lakehouse Integration (Azure + ADLS)**

---

## 1. Purpose & Scope

This document explains how **Snowflake queries Apache Iceberg tables that are backed by Azure Databricks Delta tables using Delta UniForm**, including:

- Object model on **Snowflake** and **Databricks**
- Physical storage layout on **ADLS**
- **Delta UniForm (Iceberg compatibility)** fundamentals
- **Catalog integration & SQL examples**
- **Query execution flow across engines**
- Governance and ownership boundaries

This pattern enables **single‑copy data access** across multiple analytics engines without data duplication.

---

## 2. Key Architecture Overview

```
Azure Databricks (Writer)
  |
  |  Delta Lake writes
  v
ADLS Gen2 (Single copy of Parquet data)
  |
  |-- _delta_log/
  |-- metadata/        (Iceberg)
       ^
       | Iceberg REST API
       |
Snowflake (Reader)
```

- **Databricks**: primary writer, ACID owner
- **Snowflake**: read‑only Iceberg query engine
- **ADLS**: shared storage
- **Unity Catalog**: Iceberg REST Catalog

Delta UniForm generates Iceberg metadata **without rewriting Parquet data files**.

---

## 3. Core Concepts

### Delta UniForm (formerly Universal Format)

- A **Delta Lake feature** that auto‑generates **Iceberg metadata**
- Allows **Iceberg readers** (Snowflake, Trino, Athena) to query Delta tables
- **No data duplication**
- **Delta remains the source of truth**

---

## 4. Snowflake Objects Involved

| Object | Purpose |
|------|-------|
| **CATALOG INTEGRATION** | Connect Snowflake to Databricks Unity Catalog (Iceberg REST) |
| **ICEBERG TABLE** | Logical Iceberg table queried by Snowflake |
| **EXTERNAL VOLUME** (Azure) | Secure reference to ADLS storage |
| **Virtual Warehouse** | Executes query |

Snowflake **never reads** `_delta_log`; it only consumes **Iceberg metadata + Parquet data files**.

---

## 5. Azure Databricks Objects Involved

| Object | Purpose |
|------|--------|
| **Delta Table** | Primary storage format |
| **Unity Catalog** | Governance + Iceberg REST Catalog |
| **Delta UniForm metadata** | Iceberg compatibility layer |
| **Databricks Runtime ≥ 14.3** | Required for IcebergCompatV2 |

---

## 6. Physical ADLS Storage Structure

```
abfss://container@storageacct.dfs.core.windows.net/table_path/
|
|-- data/
|   |-- part-00000-*.parquet
|   |-- part-00001-*.parquet
|
|-- _delta_log/
|   |-- 00000000000000000258.json
|   |-- checkpoint.parquet
|
|-- metadata/
    |-- v1.metadata.json
    |-- manifest-list.avro
    |-- manifests/
```

- **Parquet files**: shared by all engines
- **Delta log**: used only by Delta readers
- **Iceberg metadata**: used by Snowflake

---

## 7. Databricks: Enable Delta UniForm (Iceberg)

### Create or Alter Delta Table

```sql
ALTER TABLE main.sales.orders
SET TBLPROPERTIES (
  'delta.columnMapping.mode' = 'name',
  'delta.enableIcebergCompatV2' = 'true',
  'delta.universalFormat.enabledFormats' = 'iceberg'
);
```

**Requirements**

- Unity Catalog–managed table
- Column mapping in `name` mode
- Deletion vectors disabled
- Databricks Runtime 14.3+

---

## 8. Snowflake: Catalog Integration (Iceberg REST)

```sql
CREATE OR REPLACE CATALOG INTEGRATION uc_iceberg_int
CATALOG_SOURCE = ICEBERG_REST
TABLE_FORMAT = ICEBERG
CATALOG_NAMESPACE = 'main'
REST_CONFIG = (
  CATALOG_URI = 'https://<databricks-workspace>/api/2.1/unity-catalog/iceberg'
)
REST_AUTHENTICATION = (
  TYPE = OAUTH,
  OAUTH_CLIENT_ID = '<client-id>',
  OAUTH_CLIENT_SECRET = '<secret>',
  OAUTH_TOKEN_URI = 'https://<databricks-workspace>/oidc/v1/token'
)
ENABLED = TRUE;
```

---

## 9. Snowflake: Create Iceberg Table

```sql
CREATE OR REPLACE ICEBERG TABLE orders_iceberg
CATALOG = uc_iceberg_int
CATALOG_NAMESPACE = 'main.sales'
CATALOG_TABLE_NAME = 'orders'
AUTO_REFRESH = TRUE;
```

---

## 10. Cross‑Engine Query Execution Flow

1. Snowflake SQL is submitted
2. Snowflake queries **Unity Catalog Iceberg REST**
3. Iceberg metadata snapshot is returned
4. Snowflake reads **Parquet files directly from ADLS**
5. Query executes inside Snowflake warehouse

✅ Databricks compute **NOT used**  
✅ No Spark execution  
✅ No Delta log reads

---

## 11. Responsibility & Ownership Model

| Layer | Owner |
|-----|------|
| Data writes | Databricks |
| ACID consistency | Delta Lake |
| Iceberg metadata | Unity Catalog |
| Query planning | Snowflake |
| File scanning | Snowflake |
| Compute billing | Snowflake |
| Governance | Shared (Unity Catalog + Snowflake RBAC) |

---

## 12. Databricks UniForm vs Snowflake Delta Direct

| Aspect | UniForm | Delta Direct |
|-----|--------|-------------|
| Metadata owner | Databricks | Snowflake |
| Preferred when | Databricks is system‑of‑record | Snowflake is primary |
| Governance | Unity Catalog | Snowflake |
| Multi‑engine | ✅ Excellent | ⚠️ Snowflake‑centric |

---

## 13. Microsoft Fabric Lakehouse

- **Fabric does NOT use Databricks UniForm**
- Fabric implements its own **Delta ↔ Iceberg metadata virtualization in OneLake**
- Same idea, different implementation and ownership

---

## 14. Best‑Practice Guidelines

✅ Use **Delta** as the single write format  
✅ Enable **Iceberg** only for cross‑engine read access  
✅ Choose **one metadata authority per table**  
❌ Do not mix **UniForm** and **Delta Direct** on the same dataset

---

## 15. Executive Summary

> **Snowflake queries Databricks Delta tables as Iceberg via Delta UniForm by consuming Iceberg metadata from Unity Catalog and reading Parquet data directly from ADLS, while Databricks remains the sole writer and ACID owner.**
