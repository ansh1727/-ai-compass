# AI Compass

AI Model Comparison and Evaluation Platform

## Problem Statement

Different AI models provide different answers to the same question. Comparing their accuracy, speed, reliability and cost is difficult without a common evaluation platform.

## Solution

AI Compass compares AI models using historical human preferences, factual benchmark questions and actual API responses.

## Data Sources

- Arena Human Preference
- Chatbot Arena Conversations
- OpenAI SimpleQA
- Live AI API responses

## Technology Stack

- Python, Pandas and NumPy
- PySpark and SQL
- Databricks Free Edition
- Delta Lake and Unity Catalog
- Spark Structured Streaming
- Free AI APIs
- Streamlit and Plotly
- GitHub

## Architecture

Data Sources → Bronze → Silver → Gold → Dashboard

## Planned Features

- Multi-model AI playground
- Historical human preference analysis
- Factual accuracy evaluation
- API performance monitoring
- Token and cost analysis
- Model recommendations

## Project Rules

- Use genuine datasets and actual AI responses.
- Do not fabricate performance metrics.
- Keep historical and live results separate.
- Store API credentials securely.
- Use only free resources.


## Day 2 - Dataset Acquisition

- Acquired three genuine AI evaluation datasets.
- Stored raw datasets in Unity Catalog.
- Loaded datasets using PySpark.
- Inspected schemas and performed quality checks.
- Generated dataset summary.
- Documented data governance requirements.

## Day 3 - Data Processing

- Implemented Bronze and Silver layers.
- Created six Delta tables.
- Performed data cleaning using PySpark.
- Generated a data quality report.
- Prepared datasets for model performance analysis.
