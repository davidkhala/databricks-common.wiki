## Lakehouse federation
- [definition in Azure](https://learn.microsoft.com/en-us/azure/databricks/query-federation/)
- enable users and systems to run queries against multiple data sources without needing to migrate all data to a unified system.

## query federation
Unity Catalog queries are pushed down to the foreign database using JDBC. 
- The query is run both in Databricks and using remote compute.
- Use case: ad hoc reporting or proof-of-concept access to operational data stored in external databases.

Supported
- [MySQL](https://docs.databricks.com/aws/en/query-federation/mysql)
- [PostgreSQL](https://docs.databricks.com/aws/en/query-federation/postgresql)
- [Teradata](https://docs.databricks.com/aws/en/query-federation/teradata)
- [Oracle](https://docs.databricks.com/aws/en/query-federation/oracle)
- [Amazon Redshift](https://docs.databricks.com/aws/en/query-federation/redshift)
- [Salesforce Data Cloud](https://docs.databricks.com/aws/en/query-federation/salesforce-data-cloud)
- [Snowflake](https://docs.databricks.com/aws/en/query-federation/snowflake#query-federation)
- [Microsoft SQL Server](https://docs.databricks.com/aws/en/query-federation/sql-server)
- [Azure Synapse (SQL Data Warehouse)](https://docs.databricks.com/aws/en/query-federation/sqldw)
- [Google BigQuery](https://docs.databricks.com/aws/en/query-federation/bigquery)
- [Databricks](https://docs.databricks.com/aws/en/query-federation/databricks)


# catalog federation
- Queries directly access the foreign table in object storage.
- Catalog federation is available for platforms that support direct access to their catalog and support open table formats
- The query is only run on Databricks compute
  - more cost-effective and performance-optimized than query federation.
- usecases:
  - migrate to Unity Catalog: need to incrementally phase in data managed from a foreign catalog.
  - a long-term co-exist hybrid model


## Supported 
- [External Hive metastore](https://docs.databricks.com/aws/en/query-federation/hms-federation-external)
- [AWS Glue metastore](https://docs.databricks.com/aws/en/query-federation/hms-federation-glue)
  - Please note that corresponding page in Azure does not exist
  - Fall back to External Hive metastore case.
- [Salesforce Data Cloud](https://docs.databricks.com/aws/en/query-federation/salesforce-data-cloud-file-sharing)
- [Snowflake](https://docs.databricks.com/aws/en/query-federation/snowflake#catalog-federation)