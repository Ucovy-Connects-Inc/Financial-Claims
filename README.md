# Financial-Claims
Overview

This project demonstrates the design and implementation of a scalable ETL (Extract, Transform, Load) pipeline for processing financial claims data. The goal was to automate data ingestion, transformation, and loading into a structured format for analytical use. The pipeline leverages Apache Spark for distributed processing and Scala for functional, type-safe transformations.

Architecture Flow
CSV Input
   ↓
Spark Transformations (Schema Definition, Data Cleaning, Normalization)
   ↓
H2 Database (Processed Data Storage)
   ↓
Parquet Output (Analytical Layer)

Key Features

Schema Enforcement: Defined using Scala case classes to ensure type safety.

Data Validation: Invalid records filtered and logged for audit.

Transformation Logic: Cleaned and standardized claim status fields.

Storage: Persisted clean data into H2 in-memory SQL database.

Analytics: Exported APPROVED claims into Parquet format for BI use.

Configuration: Externalized parameters (file paths, DB connection, schema) in a config file.

Error Handling

If any stage fails during transformation or load:

The system retries the operation automatically.

Failures are logged in the monitoring database.

A notification is triggered for manual review and resolution.

Tools & Technologies

Scala, Apache Spark, H2 Database, Parquet, CSV, JDBC, IntelliJ IDEA

Sample Commands
# Run Spark job
spark-submit --class com.company.FinancialClaimsETL target/financial-claims-etl.jar

# Validate output
spark-shell -e "spark.read.parquet('output/claims.parquet').show()"
