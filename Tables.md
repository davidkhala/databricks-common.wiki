> [It is not possible to use renaming in order to move table from one catalog (or schema) to another.](https://stackoverflow.com/questions/77431921/how-can-i-change-the-schema-name-and-table-name-of-a-table-in-databricks-with-un)
- You have to deep clone for that purpose
- Renaming table in same schema is allowed

Next Layer: [Table columns](https://github.com/davidkhala/databricks-common/wiki/columns)

# Delta table
[Table types](https://docs.databricks.com/en/tables/index.html#differences-between-delta-tables-streaming-tables-and-materialized-views)

## Streaming table
> Does not support the "update" output mode for streaming queries. 
  - You should use the "append" or "complete" output mode instead.
- Only the pipeline that defines the streaming table can update it.


## Online table
Online tables provide lower latency and higher QPS access to data from Delta tables

## Use with BI tools
- `Publish to Power BI workspace`
  - `To Enable, choose a Unity Catalog catalog`. Thus it is grey in Shared Catalog