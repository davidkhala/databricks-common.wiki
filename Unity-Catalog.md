# Unity Catalog
- [Open source on Github](https://github.com/unitycatalog/unitycatalog)
  - Maturiy: Sandbox
- [feature enable](https://docs.databricks.com/en/data-governance/unity-catalog/enable-workspaces.html)

Unity Catalog provides a 3-level namespace for organizing data: 
1. [catalogs](./Catalogs)
2. [schemas](./Schemas)
3. [tables / views](./Tables)

# Metastores
A metastore is the top-level container for catalog in Unity Catalog. Within a metastore, 

By default, the **Metastore Admin** is undefined (shown as **System user**)

- It is not related to any workspace principal/identity
- It is not managed in workspace console. It is managed in **Account Console** > **Catalog**
  - [Azure](https://accounts.azuredatabricks.net/data)

