# AWS Cost and Usage Report

## TLDR

AWS Cost and Usage Report, often called CUR, is the most detailed billing dataset for AWS costs and usage.

## Use When

- You need detailed line-item billing data.
- You want to query cost data with [[Athena]].
- You need account, tag, service, resource, pricing, and usage-level analysis.
- You are building custom chargeback/showback reporting.

## Do Not Use When

- You only need dashboard exploration: use [[CostExplorer]].
- You only need alerts: use [[Budgets]].

## Exam Clues

- "Most granular cost and usage data" = Cost and Usage Report.
- "Query billing data in S3 with Athena" = CUR delivered to S3 plus Athena.

## Related

- Use cost allocation tags for meaningful grouping.
- Use AWS Organizations consolidated billing for multi-account visibility.

