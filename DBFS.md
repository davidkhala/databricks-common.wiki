DBFS is built on cloud object storage
- It is not a fork of HDFS. But it could integrate with HDFS

# FileStore
> The FileStore is a special folder within DBFS where you can save files and have them accessible in your web browser.
- Use the FileStore to save files that are accessible within HTML and JavaScript when you call DisplayHTML.
- Use the FileStore to save output files that you want to download to your local desktop.
- Mountpoint: `/FileStore/`
- exposed base url `https://${workspace_id}/files/outdata/`

# Deprecated
Use volumes in Unity Catalog instead