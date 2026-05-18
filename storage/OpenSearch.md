# OpenSearch
- ex Elasticsearch
- can be used for search 
- can be used for analytic queries
- requires a cluster of instances
- does not support sql
- integrates good with kinesis and lambda

## TLDR

Amazon OpenSearch Service is for search, log analytics, and near-real-time analysis of indexed data.

## Use When

- You need full-text search.
- You need log analytics and dashboards.
- You need to search semi-structured data quickly.
- You need near-real-time indexing from [[Kinesis]], Lambda, or applications.

## Do Not Use When

- You need relational transactions: use [[RDS]] or [[Aurora]].
- You need a data warehouse: use [[Redshift]].
- You need object storage analytics with SQL directly on S3: use [[Athena]].
- You need key-value lookups at massive scale: use [[DynamoDB]].

## Exam Clues

- "Search application logs" = OpenSearch.
- "Full-text search" = OpenSearch.
- "Dashboard for logs" = OpenSearch dashboards or CloudWatch Logs Insights depending on context.

## Common Pattern

- App or service emits logs/events.
- Data goes through Kinesis Data Firehose or Lambda.
- OpenSearch indexes data.
- Users query and visualize results.
