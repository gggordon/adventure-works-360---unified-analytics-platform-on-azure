# AdventureWorks360 – Unified Analytics Platform on Azure

**@author:** [gggordon](https://github.com/gggordon)

This project demonstrates practical, end-to-end use of core Azure Data Engineering services by integrating batch and streaming data pipelines. It improves visibility into daily product category sales, enables faster responses to sales events through real-time processing, and enhances data accuracy using Cosmos DB and MDM. Additionally, it supports cost optimization through effective monitoring and orchestration, showcasing a cloud-native approach to building scalable, insights-driven data solutions.

This demo shows how AdventureWorks, a traditional relational dataset, can be modernized into a 360° analytics platform on Azure. By combining:

- Data Factory for orchestration,
- Data Lake for raw/curated storage,
- Stream Analytics + Event Hub for real-time ingestion,
- SQL & Synapse for analytics,
- Cosmos DB for flexible JSON views,
- Cost Analysis for governance,

thereby achieving a scalable, flexible architecture that addresses both batch reporting and real-time analytics use cases.

---

## Project Goals

- Increase visibility into enterprise data by unifying different data sources.  
- Decrease latency in reporting by introducing real-time streaming pipelines.  
- Maximize data quality and governance with master data management.  
- Enable flexible, scalable analytics across both structured (SQL) and semi-structured (JSON) data.  
- Provide a cost-conscious architecture with clear monitoring of usage and spend.  

---

## Architecture Overview

```mermaid
flowchart TD

    subgraph Ingestion
        SQLDB[Azure SQL Database - AdventureWorks]
        ADF1[Azure Data Factory Pipeline: SQL ➝ Blob]
        ADF2[Azure Data Factory Pipeline: Blob ➝ ADLS]
        EventHub[Azure Event Hubs - Sales Stream]
    end

    subgraph Storage
        Blob[Azure Blob Storage - Landing]
        ADLSRaw[ADLS Gen2 - Raw Zone]
        ADLSCurated[ADLS Gen2 - Curated Zone]
        Cosmos[Azure Cosmos DB]
    end

    subgraph Processing
        StreamAnalytics[Azure Stream Analytics Jobs]
        Databricks[Azure Databricks - Optional Enrichment]
    end

    subgraph Analytics
        Synapse[Azure Synapse Analytics - Views/Reports]
        SQLMDM[SQL Database - Master Data Mgmt]
    end

    subgraph Monitoring
        Cost[Azure Cost Analysis]
    end

    SQLDB -->|ADF Pipeline| Blob
    Blob -->|ADF Pipeline| ADLSRaw --> ADLSCurated
    EventHub --> StreamAnalytics --> ADLSCurated
    ADLSCurated --> Synapse
    ADLSCurated --> Cosmos
    SQLDB --> SQLMDM --> Synapse
    Synapse -->|BI/Reports| EndUsers[(Business Users)]
    Cost --> EndUsers
```
-----



## Resource Group Overview
![Azure Resource Group](resources/images/azure__resource_group_view.png)

## Data Ingestion
AdventureWorks sales data is ingested using **Azure Data Factory** pipelines.

- **SQL → Blob**  
  ![ADF SQL to Blob](resources/images/azure_data_factory__sql_to_blob_pipeline.png)

- **Blob → Data Lake Gen2**  
  ![ADF Blob to ADLS](resources/images/azure_data_factory__blob_to_adls_pipeline.png)

## Data Lake Structure
- **Raw Layer**  
  ![ADLS Raw](resources/images/azure_data_lake__raw_folder_view.png)

- **Curated Layer**  
  ![ADLS Curated](resources/images/azure_data_lake__curated_folder_view.png)

## Master Data Management
Product categories consolidated in **Azure SQL Database**:  
![MDM Product Category](resources/images/azure_sql_database__mdm.ProductCategory.png)

## Streaming Analytics
- Streamed data from **Event Hubs**:  
  ![Event Hub Resource Usage](resources/images/azure__event_hub__resource_usage.png)  
  ![Event Hub Explorer](resources/images/azure_event_hub__sales_stream_data_explorer_view.png)

- Stream Processing with **Azure Stream Analytics**:  
  ![ASA Query](resources/images/azure_stream_analytics__job__query_view.png)  
  ![ASA Resource Usage](resources/images/azure_stream_analytics__job__resource_usage.png)

## Analytics & Reporting
- Sales by category/day in **Azure Synapse Analytics**:  
  ![Synapse View](resources/images/azure_synapse_analytics__vw_sales_by_category_by_day.png)

## Cosmos DB
Consolidated JSON view for customer analytics:  
![Cosmos DB Explorer](resources/images/comos_db___data_explorer.png)

## Cost Analysis
Mointoring spend:  
![Cost Analysis](resources/images/costanalysis_charts.png)

**NB:** Even though the project didn't require this much time, it shows how expensive breaks can be and how activities and costs should be monitored around that. Furthermore this view does not include alerts and scheduled activities which can be used to monitor and manage costs.


## A few additional notes

A few additional notes for Real-World Deployments

- Security & Authentication: Use Managed Identities and Role-Based Access Control instead of SAS tokens in production.

- Data Governance: Establish naming conventions, metadata tracking, and data lineage for the Data Lake.

- Performance Tuning: Scale Stream Analytics and Synapse queries based on data volume.

- Cost Management: Regularly review Azure Cost Analysis to avoid unused resources consuming budget.

- Monitoring & Alerting: Implement Azure Monitor and Log Analytics for proactive monitoring of data pipelines and jobs.