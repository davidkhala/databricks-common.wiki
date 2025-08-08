# Gen AI
<img width="1009" height="568" alt="image" src="https://github.com/user-attachments/assets/93bb550d-90b6-4db1-acac-66e3556294f5" />




## Dolly
- model created by Databricks
- A 12B parameter model
- based on the [EleutherAI](https://www.eleuther.ai/) [pythia](https://arxiv.org/abs/2304.01373)
- Biased towards instruction-following dataset
- [open source](https://github.com/databrickslabs/dolly)


## AI/BI Genie Space
- aka. Genie, Genie Space, space

Trusted assets
- **verified answers to questions**: Example SQL Queries with parameters and SQL Functions that you add to a space's context (**Configure** > **Context** > **SQL Queries**) are treated as trusted assets.
- When a user submits a question that invokes a trusted asset, it's indicated in the response as a badge <img width="70" height="29" alt="image" src="https://github.com/user-attachments/assets/fa2dd2e7-08eb-4518-8409-824691f2eed8" />


requires
- a SQL warehouse with `CAN USE` permission
- `SELECT` privilieges on Unity Catalog data objects.


Genie knowledge store: the knowledge base
- Edit metadata locally
  - includes table and column metadata descriptions, column-level synonyms, sampled values, and value dictionaries.
  - usecase: to include company-specific information relevant to how the Genie space is used.
- Provide data models: define JOIN relationships between tables. 

