# SkyPoints - Data Engineering Assessment

## 1\. Project Overview

In this project, I have developed a data pipeline using Snowflake to process member and redemption data for an airline loyalty program.

The member data is received from different countries in CSV and pipe-delimited file formats. I loaded the source files into Snowflake, performed data cleansing and transformations, and distributed the member records into respective country tables.

I have also implemented incremental loading to handle new members, existing member updates and country changes without creating duplicate records.

As part of this project, I processed JSON redemption data using Snowflake LATERAL FLATTEN and joined the transaction details with member information.

## 2\. Technologies Used

* Snowflake
* SQL
* CSV, PSV and JSON file formats
* ChatGPT for SQL query review, validation, troubleshooting and test scenario suggestions

## 3\. Solution Architecture

I have divided the data pipeline into three main layers:

* Raw Layer - Stores the original source data without applying business transformations.
* Staging Layer - Performs data cleansing, date conversions, validation and derived column calculations.
* Target Layer - Stores the latest member information in respective country tables and redemption transactions in the fact table.

Data Flow:

Source Files -> Snowflake Stage -> Raw Tables -> Staging -> Target Tables

## 4\. Source Data

The following source files are used in this project:

* IND.csv - Historical India member data
* USA.csv - Historical USA member data
* AUS.csv - Historical Australia member data, converted from Excel
* MEMBERS\_DAY1.psv - Daily member data
* JSON sample - Member redemption transactions provided in the assessment document

As the source files have different structures and date formats, I applied source-specific transformations before combining the data into a common structure.

## 5\. Data Ingestion

I created an internal stage in Snowflake and uploaded the historical CSV files and daily PSV file.

Using the COPY INTO command and respective file formats, I loaded the source data into the RAW\_MEMBER table.

The raw table also maintains source file name, batch ID and load timestamp for tracking and auditing purposes.

The sample JSON redemption data was loaded into the RAW\_REDEMPTION table using the VARIANT data type.

## 6\. Data Transformations

I performed the following transformations in the staging layer:

* Converted different source date formats into a standard DATE format.
* Standardized country names.
* Converted active member indicators into Boolean values.
* Generated member keys to handle overlapping member IDs across historical country files.
* Calculated member age based on date of birth.
* Identified stale members when the last flight date was more than 90 days ago.
* Identified invalid records and maintained rejection information separately.

After applying these transformations, the valid member records were loaded into the staging and target tables.

## 7\. Incremental Loading

I used the Snowflake MERGE statement to implement incremental loading in the MEMBER\_CURRENT table.

Using ROW\_NUMBER and the member key, I identified the latest record for each member before performing the MERGE operation.

* New members are inserted into the target table.
* Existing members are updated when a newer record is received.
* Older records are ignored to prevent overwriting the latest information.
* Reprocessing the same records does not create duplicates.

Since the source files do not provide a profile update timestamp, I used the load timestamp for version comparison in this assessment. In production, I would use a source-provided event timestamp or sequence number.

## 8\. Country Migration Logic

I created separate target tables for India, USA, Australia, Canada and Philippines.

MEMBER\_CURRENT acts as the central table containing the latest member information.

When a member changes country, the latest information is updated in MEMBER\_CURRENT, the record is removed from the previous country table and loaded into the new country table.

I used transaction management to maintain consistency during country migration.

To validate this scenario, I simulated Elena moving from USA to Canada using temporary tables without modifying the original target data.



## 9\. JSON Redemption Processing

I loaded the sample JSON data into the RAW\_REDEMPTION table using the VARIANT data type.

Using Snowflake LATERAL FLATTEN, I extracted individual redemption transactions from the JSON array and converted them into relational records.

After performing the required data type conversions and validations, I loaded the records into REDEMPTION\_FACT using the MERGE statement.

I used partner name and transaction ID as the composite key to prevent duplicate transactions.

Finally, I created a view using LEFT JOIN between REDEMPTION\_FACT and MEMBER\_CURRENT to retrieve member details along with redemption transactions.

## 10\. Data Quality and Validation

I performed the following data quality checks:

* Mandatory member field validation.
* Invalid date identification.
* Member key uniqueness.
* Duplicate record validation.
* Source and target count reconciliation.
* Country-wise data validation.
* Redemption transaction validation.

During the validation, I identified one Australian member record with an invalid enrollment date (2021-13-13).

This record was excluded from the target load and maintained separately for auditing. The original record was retained in the raw table.

## 11\. Testing and Results

I executed the SQL queries in Snowflake and validated the results at each stage of the pipeline.

### Record Reconciliation

|Description|Record Count|
|-|-:|
|Raw member records|14|
|Valid member records|13|
|Rejected member records|1|
|Target member records|13|
|Unique member keys|13|
|Incorrect country routing|0|
|Raw JSON documents|1|
|Redemption transactions|2|
|Matched redemption transactions|2|

### Country-wise Record Count

|Country|Record Count|
|-|-:|
|India|4|
|USA|4|
|Australia|3|
|Canada|1|
|Philippines|1|
|Total|13|

### Incremental Loading Test Cases

|Test Scenario|Result|
|-|-|
|Initial data loading|Passed|
|Duplicate prevention|Passed|
|Existing member update|Passed|
|Older record rejection|Passed|
|New member insertion|Passed|
|Country migration|Passed|
|Invalid record handling|Passed|
|JSON flattening|Passed|
|Member and redemption join|Passed|

I used temporary test tables to validate incremental updates and country migration without affecting the original member records.

## 12\. Scalability and Performance

The current solution has been developed and tested using the sample data provided in the assessment.

To handle billions of records in a production environment, I would consider the following approaches:

* Use AWS S3 or Azure Blob Storage as the landing layer.
* Use Snowpipe or parallel COPY INTO operations for data ingestion.
* Process incremental data instead of reprocessing the complete dataset.
* Use set-based SQL transformations and MERGE operations.
* Configure Snowflake virtual warehouses based on workload requirements.
* Use clustering where query performance analysis indicates a benefit.
* Automate pipeline execution using Snowflake Streams and Tasks or an external orchestration tool.
* Monitor query performance, warehouse utilization and data processing costs.
* Implement role-based access control and masking policies to protect member information.

Large-volume performance testing has not been performed as part of this assessment.

## 13\. Assumptions and Limitations

* Historical member IDs are unique within their respective countries.
* Daily member IDs are assumed to be globally unique.
* A member identity mapping would be required to link historical and daily records belonging to the same person.
* Source load timestamp is used for latest-record comparison because a profile update timestamp is not available.
* Age and stale member status are calculated based on the processing date and would require periodic refreshing.
* The JSON sample provided in the assessment document is used for redemption processing.
* Additional source sequencing is required to handle conflicting records with identical timestamps.

## 14\. Execution Instructions

1. Log in to the Snowflake account and select an active warehouse.
2. Execute the database, schema, stage and table creation queries.
3. Upload the source member files into the internal stage.
4. Execute the COPY INTO statements to load the raw data.
5. Execute the member transformation and validation queries.
6. Load the staging, current member and country-specific tables.
7. Load and flatten the sample JSON redemption data.
8. Load the redemption fact table and create the member-redemption view.
9. Execute the validation queries to verify the results.
10. Execute the test scenarios using temporary tables to validate incremental processing and country migration.

The original pipeline was tested in Snowflake. The consolidated SQL script requires a fresh-schema execution check before being treated as fully verified.

## 15\. AI Tool Usage

I used ChatGPT to review the requirements, assist with SQL query drafting and validation, troubleshoot errors and identify additional test scenarios.

I executed the SQL queries in my Snowflake environment, reviewed the results and validated the pipeline at each stage.

