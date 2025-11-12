
# Formula 1 Racing Data Engineering Project – Azure Databricks Pipeline

---

## Overview

An Overview of Formula 1 racing can be learned from https://f1chronicle.com/a-beginners-guide-to-formula-1/
This project demonstrates a complete end-to-end data engineering pipeline built on Microsoft Azure using real Formula 1 racing data from the Ergast API.
It shows how raw JSON data can be ingested, transformed, stored, and analyzed using Azure Data Factory, Azure Databricks (PySpark), and Delta Lake.

The goal of this project is to simulate a real-world enterprise data workflow and highlight skills in cloud-based ETL, data modeling, and analytics.

---

## Architecture

**Data Flow Summary:**

1. **Data Ingestion** – Raw Formula 1 data (drivers, constructors, circuits, results, pit stops) is pulled from the Ergast API using Azure Data Factory. The data is stored in Azure Data Lake Storage Gen2 in its raw form.
2. **Data Transformation** – Azure Databricks (PySpark) processes and cleans the raw data, applying schema enforcement and transformations. Data is stored in curated layers (Bronze, Silver, and Gold).
3. **Data Modeling** – The transformed data is modeled for analytics, including driver performance and constructor standings. Delta Lake is used for versioning and incremental data updates.
4. **Data Presentation** – The Gold layer is connected to Power BI to create interactive dashboards for race insights and visual analytics.

![Azure-Databricks-Formula-1-Racing-Data-Engineering](https://drive.google.com/uc?export=view&id=1mjr75PAECBGN78RwEjNJp5hmh7SLpRJm)

---

# Data Source
The data for all the formula 1 races from 1950s onwards is ontained from an open source API called Ergest Developer API (http://ergast.com/mrd/). The API provides the following tables:
![Azure-Databricks-Formula-1-Racing-Data-Engineering](https://drive.google.com/uc?export=view&id=10IybhMmjQB60CJcO4XaQFYFNZv4aBEPY)

---

## Technology Stack

| Category             | Tools and Services           |
| -------------------- | ---------------------------- |
| Cloud Platform       | Microsoft Azure              |
| Orchestration        | Azure Data Factory           |
| Data Processing      | Azure Databricks, PySpark    |
| Storage              | Azure Data Lake Storage Gen2 |
| Data Modeling        | Delta Lake, Parquet          |
| Visualization        | Power BI                     |
| Programming Language | Python                       |
| Version Control      | Git, GitHub                  |

---

## Features

* Built a full Azure-based data pipeline for Formula 1 race analytics
* Designed multi-layer Delta Lake architecture (Bronze, Silver, Gold)
* Implemented PySpark transformations for data cleaning and aggregation
* Added incremental data loading for efficient processing
* Created analytical datasets for insights such as driver performance, constructor dominance, and seasonal comparisons

---

## How to Run

1. Clone this repository

   ```
   git clone https://github.com/sho6000/F1-AzureDataPipeline-Shoun.git
   ```

2. Set up Azure resources

   * Create a Data Lake Storage Gen2 container
   * Configure Azure Data Factory pipelines
   * Create a Databricks workspace and cluster
   * Set up linked services and dataset connections

3. Import notebooks into Azure Databricks and run them in the following order:

   * Ingestion
   * Transformation
   * Aggregation

4. Load the final Delta tables and connect Power BI for visualization

---

## Project Structure

```
Formula1-Azure-Pipeline
 ├── notebooks/
 │    ├── ingestion.py
 │    ├── transformation.py
 │    └── analytics.py
 ├── data/
 │    ├── raw/
 │    └── processed/
 ├── dashboards/
 │    └── PowerBI/
 ├── README.md
 └── architecture_diagram.png
```

---

## Learnings

* Gained practical experience building a production-style Azure data pipeline
* Improved understanding of PySpark, Delta Lake, and data modeling principles
* Learned how to automate ETL workflows and monitor data processes in Azure
* Applied analytical thinking to derive insights from real Formula 1 datasets

---

## Results and Insights

* Identified top-performing drivers and constructors across seasons
* Analyzed race outcomes, lap times, and circuit-based performance trends
* Created Power BI dashboards that display historical performance and rankings

---

## Resources

* [Ergast Developer API (Formula 1 Data)](https://ergast.com/mrd/)
* [Azure Databricks Documentation](https://learn.microsoft.com/en-us/azure/databricks/)
* [Power BI Integration Guide](https://learn.microsoft.com/en-us/power-bi/connect-data/)

