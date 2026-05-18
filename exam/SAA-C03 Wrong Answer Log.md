# SAA-C03 Wrong Answer Log

Use this after every practice session. This is the highest ROI note in the vault.

## Template

| Date | Source | Domain | Missed concept | Why my answer was wrong | Correct decision rule |
|---|---|---|---|---|---|
| 2026-05-17 | Example | Security | VPC endpoints | Picked NAT Gateway for private AWS service access | Use gateway endpoint for S3/DynamoDB and interface endpoint for most other AWS services when private access is required |

## Decision Rule Bank

Add one rule per miss.

- If the question says private subnet instances need S3 access without internet, choose S3 gateway endpoint.
- If the question says low RPO/RTO across Regions, backup and restore is probably too slow.
- If the question says minimize operational overhead, prefer managed/serverless services.
- If the question says read scaling for RDS, choose read replicas; if it says automatic failover, choose Multi-AZ.
- If the question says ordered queue processing, choose SQS FIFO.
- If the question says fan out one message to many subscribers, choose SNS with SQS subscribers.
- If the question says stream data with replay, choose Kinesis or MSK, not SQS.
- If the question says database credentials rotation, choose Secrets Manager.
- If the question says static global content, choose CloudFront.
- If the question says static IP global acceleration without caching, choose Global Accelerator.

