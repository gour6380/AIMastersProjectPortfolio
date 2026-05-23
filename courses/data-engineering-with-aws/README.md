# Data Engineering with AWS

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects cover cloud data engineering patterns for analytics and machine learning readiness, including Cassandra data modeling, Redshift warehouse ETL, an AWS Glue lakehouse for STEDI sensor data, and an Airflow pipeline from S3 into Redshift. Together, the repositories demonstrate query-driven schema design, staging and transformation workflows, orchestration, data quality checks, and AWS-based batch processing.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/SparkifyCassandraDataModeling) | Models music-streaming event data for Cassandra analytics queries. |
| Project 2 | [Repository](https://github.com/gour6380/SparkifyRedshiftWarehouse) | Loads S3 song and event data into a Redshift star schema. |
| Project 3 | [Repository](https://github.com/gour6380/StediHumanBalanceLakehouse) | Curates consent-aware sensor data into ML-ready lakehouse tables. |
| Project 4 | [Repository](https://github.com/gour6380/SparkifyAirflowRedshiftETL) | Orchestrates scheduled S3-to-Redshift ETL with Airflow. |

### Project Details

#### Project 1: Sparkify Cassandra Data Modeling

**High-level goal:** Design Apache Cassandra tables around specific Sparkify listening-history queries so session, user, and song-listener lookups can be served without filtering scans.

**Technologies used:** Python, Jupyter Notebook, Apache Cassandra, CQL, pandas, partitioned CSV event logs, denormalized `event_data_new.csv`, query-first schema design

**Scope:** The notebook reads partitioned Sparkify event logs, creates a consolidated denormalized CSV, and builds separate Cassandra tables for the required analytical questions instead of using relational-style normalization. It selects primary keys for each read pattern, loads records, runs validation queries, and avoids `ALLOW FILTERING`.

#### Project 2: Sparkify Redshift Warehouse

**High-level goal:** Move Sparkify song metadata and user activity logs from S3 into an analytics-ready Amazon Redshift warehouse for song-play analysis.

**Technologies used:** Python, SQL, Amazon Redshift, Amazon S3, IAM role-based COPY commands, psycopg2, configparser, staging tables, star schema design

**Scope:** The repository defines `staging_songs` and `staging_events`, then transforms staged JSON into the `songplays` fact table and `users`, `songs`, `artists`, and `time` dimensions. It uses Redshift physical design choices such as identity keys, distribution style, distribution keys, and sort keys, with scripts for table creation, ETL execution, and row-count verification.

#### Project 3: STEDI Human Balance Lakehouse

**High-level goal:** Build a privacy-aware AWS lakehouse that curates STEDI customer, accelerometer, and step-trainer sensor data into trusted and machine-learning-ready outputs.

**Technologies used:** AWS Glue, Amazon S3, Athena, Glue Data Catalog, SQL DDL, JSON landing data, customer-consent filtering, lakehouse zones

**Scope:** The project defines landing-zone Athena tables for customer, accelerometer, and step-trainer JSON records, then applies consent-aware filtering before joining downstream sensor data. The README documents the cleaned and reduced project workflow, including row-count differences from rubric defaults and ML-ready output construction.

#### Project 4: Sparkify Airflow Redshift ETL

**High-level goal:** Automate Sparkify warehouse loading with an hourly Airflow DAG that stages raw S3 data into Redshift, builds star-schema tables, and blocks completion when quality checks fail.

**Technologies used:** Python, Apache Airflow 2.6.0, Docker Compose, PostgreSQL, Redis, Amazon S3, Amazon Redshift, custom Airflow operators, SQL quality assertions

**Scope:** The repository defines the `sparkify_dwh_etl` DAG in `dags/final_project.py`, with custom operators for S3-to-Redshift staging, fact loading, dimension loading, and data quality validation. It includes Docker Compose for a local CeleryExecutor stack, Redshift table DDL, SQL helper queries, DAG graph assets, and checks for non-null key columns before the stop task can succeed.

## Certificate

![Certificate](../../certificates/images/data-engineering-with-aws.png)
