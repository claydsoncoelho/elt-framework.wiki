# Master ELT Orchestration
The master pipeline that should be scheduled or ran manually to execute the entire data ingestion process.
This pipeline calls:
1. Ingest Tables
2. Master Level1 Trans

## Ingest Tables
This pipeline connects to a source system and ingests data from tables, views, and queries, supporting both full and delta loads. Data is stored in the OneLake bronze layer as parquet files. The pipeline utilizes metadata from the ELT Framework to manage source queries for both full and incremental loads, as well as file, folder, and partition management of parquet files in the OneLake bronze layer. It also creates the necessary metadata for subsequent transformation pipelines.

## Master Level1 Trans
This pipeline just calls **Level1 Trans** pipeline in a loop for all source tables/files that must be ingested.

### Level1 Trans
Level 1 transformation pipeline is a reusable data factory pipeline that takes data from the OneLake bronze layer, cleanses, enriches, curates, and lands it in the OneLake silver layer while maintaining data granularity. Only one instance of these pipelines is needed in your data platform. Spark notebooks handle the heavy-lifting data transformations and can be switched in and out of this pipeline using metadata from the ELT Framework. This accelerator includes pre-built spark notebooks that can be used with minimal configuration changes in this pipeline. You can also add new spark notebooks and orchestrate them through the ELT Framework configuration.

**Logic:**
1. **Calls ELT.UpdateTransformInstance_L1 Stored Procedure** - This SP updates [ELT].[L1TransformInstance] table, which records the execution of each run of an L1 transform pipeline. 
2. **Calls L1Transform-Generic-Fabric Notebook** - This notebook calls functions from the **Utils_CommonTransforms** notebook to cleanse, enrich, and curate raw data from the OneLake bronze layer. Then it calls functions from the **Utils_DeltaLakeFunctions** notebook to insert, update, or upsert data into the Lakehouse in the OneLake silver layer. The number of rows impacted is returned to the calling Fabric Data Pipeline.
3. **Calls ELT.UpdateTransformInstance_L1 Stored Procedure** - Updates [ELT].[L1TransformInstance] table again with the results of the execution. 