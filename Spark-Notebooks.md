This accelerator includes pre-built Spark Notebooks that can be invoked from data factory pipelines with minimal configuration updates. Our primary design principle is to write reusable code for repeatable data patterns, such as upserts, replacing empty values with defaults, time zone conversions, and so on.

# L1Transform-Generic-Fabric
This notebook exemplifies a typical Level 1 Transformation.

* It calls functions from the CommonTransforms notebook to cleanse, enrich, and curate raw data from the OneLake bronze layer.
* It then calls functions from the DeltaLakeFunctions notebook to insert, update, or upsert data into the Lakehouse in the OneLake silver layer.
* The number of rows impacted is returned to the calling data factory pipeline.

## Utils_CommonTransforms

Utils_CommonTransforms is a Python class that uses PySpark to apply common transformations to a Spark dataframe. While PySpark has built-in capabilities to cleanse and enrich data at the column level, this library extends PySpark's functionality to the dataframe scope. Consequently, common activities like trimming and replacing empty values with defaults can be performed with a single function call for the entire dataframe, rather than calling multiple functions for each column.

Supported functions at the dataframe scope include:

* **trim**: Removes leading and trailing spaces from all string columns in the dataframe. **(Currently using this function)**
* **replaceNull**: Replaces null values in the dataframe with a default value, which can be applied to all columns or a subset of columns specified as a list. The default value can be numeric, string, date, timestamp, boolean, or a dictionary object. When a dictionary object is used, custom default values can be applied to specified columns, but only to columns of the same data type. **(Currently using this function. Replacing null by either 0, NA or 1900-01-01)**
* **deDuplicate**: Deletes duplicate records from the dataframe, with an option to consider a subset of key columns. **(Currently using this function)**
* **utc_to_local**: Converts all or a subset of timestamp columns from UTC to the local timezone.
* **local_to_utc**: Converts all or a subset of timestamp columns from the local timezone to UTC.
* **changeTimezone**: Converts all or selected timestamps in the dataframe from one timezone to another.
* **dropSysColumns**: Drops columns that are either system-related or non-business from the dataframe.
* **addChecksumCol**: Creates a checksum column using all columns of the dataframe.
* **julian_to_calendar**: Converts a 5-digit or 7-digit Julian date to a calendar date.
* **addLitCols**: Adds a set of literal value columns to the dataframe, passed as a dictionary parameter (e.g., adding audit columns to a dataframe).

## Utils_DeltaLakeFunctions
Utils_DeltaLakeFunctions is a collection of functions for common Lakehouse tasks, such as reading, writing, and upserting data to a Lakehouse table.

Supported functions include:

* **readFile**: Reads a data file from OneLake and returns it as a Spark dataframe.
* **insertDelta**: Inserts a dataframe into a Lakehouse table as an append or overwrite. If the table doesn't exist, a new one is created with the schema of the dataframe.
* **upsertDelta**: Inserts or updates a dataframe in a Lakehouse table. Inserts new records and updates existing records if the version is newer than the existing one.
* **optimizeDelta**: Compacts small files and removes unused files beyond the default retention period for a Delta table.
* **getAbfsPath**: Gets the Azure Blob File System (ABFS) path of the OneLake Medallion layer.