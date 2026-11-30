# Fivetran Setup and Data Replication

## Overview
Fivetran was used to replicate data from Azure SQL Database to Snowflake.

## Source
- Database: Azure SQL Database
- Schema: SCH001
- Tables: Employees, Customers, Products, Orders, Payments

## Destination
- Data warehouse: Snowflake
- Database: DS001
- Schema: SCH001

## Replication Process
1. Connected Azure SQL Database as the source.
2. Configured Snowflake as the destination.
3. Selected the required source tables.
4. Configured Change Data Capture (CDC) for incremental data synchronization.
5. Monitored synchronization status through the Fivetran dashboard.

## Validation
After replication, Python scripts were used to compare source and destination data through row counts and hash-based validation.

## Security
Credentials, private keys, server details, and other sensitive connection information are intentionally excluded from this documentation.
