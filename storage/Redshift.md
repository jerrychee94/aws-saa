# Amazon Redshift
- petabyte Scale Data warehouse
- large scale data storage and analysis


## Spectrum
- attach S3 without the data being transfered to Redshift

## TLDR

Redshift is a managed data warehouse for analytics at scale.

## Use When

- You need complex analytical SQL over large datasets.
- You need a columnar data warehouse.
- You are building BI/reporting workloads.
- You need high-performance joins and aggregations over structured data.

## Do Not Use When

- You need OLTP transactions: use [[RDS]] or [[Aurora]].
- You need serverless ad hoc SQL directly on S3 with no warehouse cluster: use [[Athena]].
- You need search: use [[OpenSearch]].
- You need key-value millisecond access: use [[DynamoDB]].

## Features

- Columnar storage and massively parallel processing.
- Redshift Spectrum queries data in S3 without loading it into Redshift.
- Can load data from S3, Kinesis, DMS, and Glue workflows.
- Supports snapshots and cross-Region snapshot copy for DR.

## Exam Clues

- "Data warehouse", "OLAP", "petabyte-scale analytics" = Redshift.
- "Query data in S3 from Redshift" = Redshift Spectrum.
- "Serverless SQL directly on S3" = Athena.
