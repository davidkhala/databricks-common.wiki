


# [Limit](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage#limitations)
- Lineage is computed on a one-year rolling window
- Lineage is not captured when:
  - table/view, schema or catalog is renamed
  - you use Spark SQL dataset checkpointing
  - you want to cover [Global temp views](https://github.com/davidkhala/databricks-common/wiki/views), Stack function
  - you want to cover tables under `system.information_schema`
- Column lineage is not captured when:
  - either source or target is not referenced by table name. such as `select * from delta."s3://<bucket>/<path>"`