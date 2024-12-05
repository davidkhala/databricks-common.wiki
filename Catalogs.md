# Catalog
The primary unit of data organization
- [system catalog](https://github.com/davidkhala/databricks-common/wiki/%60system%60-catalog)
- `Shared` catalog
  - sample tables in schema `samples`
  - It is available only when SQL warehouse is started
## [Type](https://docs.databricks.com/en/catalogs/index.html#catalog-types)

- **Workspace catalog**: default catalog in all new workspaces.
  - Auto provision requires Unity Catalog enabled before workspace provision
  - Access: All users in your workspace have access to it
  - Recommended place for users to manage data objects
  - ?aws is an exception