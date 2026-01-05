
# Databricks Academy
[login](https://www.databricks.com/learn/training/login)
- as [customer](https://customer-academy.databricks.com/learn)
- as [partner](https://partner-academy.databricks.com/learn)
# deprecated [Community Cloud](https://community.cloud.databricks.com/)

Community Edition is a limited, single node version of Databricks

> We are deprecating Community Edition at the end of 2025.
- alt. by Free Edition


## Limit
- No **Workflows**
- cluster will be automatically terminated after 60 minutes of inactivity.
  - terminated: it shows as stopped, but cannot be restarted
  - `Cluster Start feature is currently disabled.`
  - You have to clone the terminated cluster(but **databases in catelog will be cloned along**). Then cleanup the terminated
- No **Git integration** in Linked accounts
- No **personal access token** feature
  - > [Community Edition doesn't support databricks-connect functionality](https://stackoverflow.com/questions/58951081/how-can-i-connect-databricks-community-edition-cluster-from-pycharm)
- with only 1 driver node with 6GB memory
- up to 3 concurrent session

# Free Edition
[my workspace](https://dbc-da1869fe-3bb7.cloud.databricks.com)

[Sign Up page](https://login.databricks.com/signup?provider=DB_FREE_TIER)

Free Edition offers additional features that were not available in Community Edition.
- Build AI agents or train classical ML models
- Visualize data
- Learn Python and SQL through notebooks
- Design and build an ETL workflow
- Collaborate with your peers


## limit
- up to 1 SQL warehouses
  - > You have reached the maximum number of SQL warehouses. Delete an existing warehouse to create a new one.
- You cannot deploy app under **Compute** / [Apps]
  - since it is servermore
  - `**Compute error** \n Failed to create app service principal due to unexpected error.`

# marketplace
> Customers are listing datasets that they are publishing in a private exchange format in external marketplace