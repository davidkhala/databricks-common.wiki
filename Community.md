
# Databricks Academy
[login](https://www.databricks.com/learn/training/login)
- as [customer](https://customer-academy.databricks.com/learn)
- as [partner](https://partner-academy.databricks.com/learn)
# [Community Cloud](https://community.cloud.databricks.com/)

Community Edition is a limited, single node version of Databricks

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

# marketplace
> Customers are listing datasets that they are publishing in a private exchange format in external marketplace