consists of 
- Lakeflow Connect
- [Declarative pipelines](./DLT)
- [Jobs](./jobs)

# Lakeflow Connect
- formerly known as [Data Ingestion]
## Connectors
- Upload Files
- Standard Connectors: Object Storage, Kafka
  - batch: CTAS
  - incremental batch: `COPY INTO`, `spark.readStream` (auto loader with timed trigger), DLT pipelines
  - streaming: DLT with continuous trigger
- Managed Connectors
  - SaaS App
    - <img width="893" height="299" alt="Image" src="https://github.com/user-attachments/assets/545f227c-ef8a-4c0d-8e14-651b7db38192" />
  - Database: still rely on classic compute
    - <img width="916" height="352" alt="Image" src="https://github.com/user-attachments/assets/74055460-d428-4b60-ae7a-ed37c02cf225" />



  - 