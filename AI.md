> The future of BI is AI ---- Databricks
<img src="https://github.com/user-attachments/assets/93bb550d-90b6-4db1-acac-66e3556294f5" />

> Data Intelligence is enabling Generative BI into AI/BI



## LLM: Dolly
- model created by Databricks
- small: a 12B parameter model
- based on the [EleutherAI](https://www.eleuther.ai/) [pythia](https://arxiv.org/abs/2304.01373)
- Biased towards instruction-following dataset
- [open source](https://github.com/databrickslabs/dolly)
  - [huggingface](https://huggingface.co/collections/databricks/dbrx-6601c0852a0cdd3c59f71962)


## LLM: DBRX
- general-purpose LLM, 132B
- built from scratch
- [open source](https://github.com/databricks/dbrx)
- MOE arch, excels in code, math, and RAG
- [released](https://www.databricks.com/blog/introducing-dbrx-new-state-art-open-llm) in March 27, 2024
<img src="https://github.com/user-attachments/assets/c2327894-b3ed-4910-bb05-0ead24ff50bd" />


# Security Framework (DASF)
<img src="https://github.com/user-attachments/assets/cbeb87c9-5ffb-4281-a357-38d1f8d824a6" />

[white paper v2.0](https://www.databricks.com/sites/default/files/2025-02/databricks-ebook-dasf-2.pdf)

# Data Intelligence Platform
- aka. DatabricksIQ
## AI/BI Genie Space
a conversational interface
- Text2SQL tool
- can learn from human feedback
- aka. Genie, Genie Space, space
- can visualize data

## AI/BI dashboards
- aka. Lakeview dashboards
- They do not require semantic models, data extracts, or additional management services. 

## (Databricks) Assistant <img width="23" height="23" src="https://github.com/user-attachments/assets/64eb3e5a-821c-43c1-a86e-a352d332036b" />

as code copilot
- entrance: Notebook/SQL Editor页面右上角助手图标
- support python, SQL and markdown
- case: Azure databricks based on Azure OpenAI
- case: AWS databricks requires user to configure

## AI functions
`ai_query()` in sql

## Mosaic API Gateway
for AI compliance or reliability
- enforcing access controls, monitoring, and policies on every request
- > organizations can scale model confidently across the business


