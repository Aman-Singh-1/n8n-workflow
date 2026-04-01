
# 🧠 AI Workflow Automation for Healthcare & Research

This repository contains a collection of **n8n-based AI workflows** designed for:

- Automated data ingestion & preprocessing
- Biomedical data aggregation
- Vector database construction (RAG pipelines)
- Multi-agent AI systems for drug intelligence

Each workflow demonstrates **real-world system design**, integrating APIs, LLMs, and vector databases into production-style pipelines.

# Demo video Link:
https://drive.google.com/file/d/1OH9CMJ16ycV0BwmE9LURxF52BZaAnYAV/view?usp=sharing


# CLinical Trials:
![Image](https://github.com/user-attachments/assets/12ae3b4d-ec76-48e6-98bb-c9db9362d7ba)
⚙️ Pipeline Flow
Fetch data from ClinicalTrials.gov API
Process and normalize raw JSON responses
Call secondary biomedical APIs (e.g., EBI)
Merge datasets into unified schema
Aggregate and structure final output


# Data Ingestion :
![Image](https://github.com/user-attachments/assets/4b37de60-18d9-4676-8bd8-d10a7fbdeecb)
End-to-end pipeline for converting raw documents into vector embeddings stored in a vector database.

⚙️ Pipeline Flow
Upload file from AWS S3
Extract text content from documents (PDF parsing)
Chunk text using recursive splitting
Generate embeddings using HuggingFace models
Store embeddings in Pinecone vector DB

# FDA Drug Info :
![Image](https://github.com/user-attachments/assets/125ed00d-9dd9-4824-955b-35708b0f4979)
⚙️ Pipeline Flow
User query triggers agent execution
Agent routes query to:
FDA Guidelines tool
Drugs.com data source
Research database
Uses LLM (OpenAI / Bedrock) for reasoning
Combines responses into structured output


# pubmed:
![Image](https://github.com/user-attachments/assets/6400749b-91b3-4d39-97ab-16446eaf8e4e)

⚙️ Pipeline Flow
Trigger execution via manual or webhook
Preprocess input data using custom code nodes
Iterate over datasets using loop nodes
Fetch external data via HTTP requests
Transform responses into structured format
Aggregate results into a unified output
