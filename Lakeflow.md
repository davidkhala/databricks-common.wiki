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
- Managed Connectors: SaaS App, Database