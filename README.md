# Azure SQL to Snowflake Data Migration & Validation Framework

## Project Overview
This project demonstrates the migration of data from Azure SQL Database to Snowflake using Fivetran, along with Python-based data validation to verify migration accuracy.

## Architecture
Azure SQL Database → Fivetran → Snowflake → Python Validation

## Technologies Used
- Azure SQL Database
- Fivetran
- Snowflake
- Python
- SQL
- Git & GitHub

## Implementation

### 1. Source Database
- Created an Azure SQL Database with five tables: Employees, Customers, Products, Orders, and Payments.
- Loaded 100,000 records into each table.

### 2. Data Migration
- Configured Fivetran to replicate data from Azure SQL Database to Snowflake.
- Used Change Data Capture (CDC) to support incremental data synchronization.

### 3. Data Validation
- Developed a Python validation script to compare source and target data.
- Performed row-count validation.
- Implemented hash-based comparison on sample records to identify data mismatches.

## Validation Results
- Five tables migrated successfully.
- 100,000 records per table.
- CDC synchronization tested successfully.
- Sample-based hash validation performed across 100 records and 10 columns.

## Key Learning Outcomes
- Database migration and replication.
- Change Data Capture (CDC).
- Snowflake data warehousing.
- Python-based data validation.
- Data consistency and integrity checks.
