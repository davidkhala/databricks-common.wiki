# Schema
aka. database
- 2 default schemas: `default`, `information_schema`


## schema.table

## schema.view

## schema.model

## ??schema.function


## Use with BI tools
- `Publish to Power BI workspace`
  - `To Enable, choose a Unity Catalog catalog`. Thus it is grey in Shared Catalog
- Similar UI also exist in [Table](https://github.com/davidkhala/databricks-common/wiki/Tables) level

Pre-requisite
- **License**: `**Power BI Premium** is required for publishing data to your Power BI workspace.`
- You need to have existing PowerBI workspace to be listed by Databricks
  - Databricks cannot create new PowerBI workspace inline.
- AuthR
  - Enable `XMLA read/write` in the capacity settings on the Power BI Premium capacity
```
Publish to Power BI failed with the following error: Error code: -1052311469, type: 1.We couldn't deploy this dataset. Please contact a capacity administrator to make sure XMLA read/write support is enabled in the capacity settings on the Power BI Premium capacity, and then try again. For additional information, see 'XMLA read/write support' in the product documentation.Technical Details:RootActivityId: 60d27210-7c4d-41ea-baf4-abe33d7950aaDate (UTC): 12/16/2024 3:18:30 AM
```