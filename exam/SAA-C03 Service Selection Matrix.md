# SAA-C03 Service Selection Matrix

This note is for fast revision. Read the requirement, pick the service, then check the tradeoff.

## Compute

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Event-driven code, short tasks, no server management | [[Lambda]] | 15-minute runtime limit, cold starts, package limits |
| Long-running containers with low ops | [[ECS]] on Fargate | EC2 launch type unless you need host control |
| Kubernetes ecosystem required | [[EKS]] | Higher operational complexity |
| Full VM control, custom agents, legacy apps | [[EC2]] | More patching and scaling responsibility |
| Simple web app deployment with less control | [[ElasticBeanstalk]] | Not for fine-grained architecture control |
| Batch jobs at scale | [[Batch]] | Lambda for jobs over 15 minutes |
| Massive data processing | [[EMR]] | Self-managed Hadoop |

## Storage

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Object storage, static assets, data lake | [[S3]] | Not a mounted file system |
| Shared POSIX file system for Linux | [[EFS]] | Higher cost than S3, throughput mode matters |
| Block storage for one EC2 instance | [[EBS]] | AZ scoped; snapshots for durability |
| Temporary high IOPS local disk | [[InstanceStore]] | Data lost on stop/terminate |
| Windows file shares | [[FSxWindowsFileServer]] | EFS is Linux/NFS |
| Lustre/HPC file processing | [[FSxLustre]] | Not general object storage |
| On-prem file gateway / cached cloud storage | [[StorageGateway]] | Direct S3 API apps may not need it |

## Databases

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Managed relational database | [[RDS]] | No OS access, except RDS Custom |
| MySQL/PostgreSQL compatible, high performance, cloud-native | [[Aurora]] | Standard RDS when Aurora features are not needed |
| Key-value, serverless, massive scale | [[DynamoDB]] | Relational joins and complex ad hoc queries |
| Read-heavy relational workload | RDS/Aurora read replicas | Multi-AZ is for HA, not read scaling |
| Failover for relational production DB | RDS/Aurora Multi-AZ | Read replica alone is not automatic HA |
| Cache hot reads / sessions | [[ElastiCache]] | Not durable primary database |
| Search and log analytics | [[OpenSearch]] | Not OLTP database |
| Data warehouse analytics | [[Redshift]] | RDS for analytics at scale |
| Time series data | [[Timestream]] | Generic relational schema when time-series native fits |

## Networking

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Internet access for public subnets | Internet Gateway | NAT Gateway is outbound-only for private subnets |
| Outbound internet for private subnets | [[NAT]] Gateway | NAT instance unless cost/control is key |
| Private access to S3/DynamoDB | Gateway VPC endpoint | NAT Gateway data processing charges |
| Private access to most AWS services | Interface VPC endpoint / PrivateLink | Public internet path |
| Connect many VPCs and on-prem networks | Transit Gateway | Full mesh VPC peering |
| Two VPCs only | VPC peering | Transitive routing does not work |
| Dedicated private link to on-prem | [[DirectConnect]] | VPN if cost or speed-to-deploy matters more |
| Encrypted quick hybrid connection | [[VPN]] | Lower consistency than Direct Connect |
| Global static IP and fast routing to app | [[GlobalAccelerator]] | CloudFront when content caching is the need |
| CDN for static/dynamic content | [[Cloudfront]] | Global Accelerator if no caching and static IP is key |

## Messaging And Integration

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Decouple producers and consumers | [[SQS]] | Direct synchronous calls |
| Strict order and exactly-once processing window | SQS FIFO | Standard queue if ordering is required |
| Fan-out notifications | [[SNS]] | SQS alone for pub/sub fan-out |
| Event bus and SaaS/AWS service routing | [[EventBridge]] | SNS when event filtering/routing is richer |
| Workflow with retries and human/long tasks | [[StepFunction]] | Lambda chaining |
| Streaming data ingestion | [[Kinesis]] | SQS for ordered replayable streams |
| Managed Kafka compatibility | [[MSK]] | Kinesis if Kafka compatibility is not required |

## Security

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Identity and permissions | [[IAM]] | Root user for daily work |
| Multi-account governance | [[AWSOrganisations]], [[ControlTower]] | One account for all environments |
| Short-lived cross-account access | [[STS]] AssumeRole | Long-lived access keys |
| Encrypt data at rest | [[KMS]] | Customer-managed key when AWS-managed key is enough |
| Store database credentials and rotate | [[SecretsManager]] | Parameter Store if automatic rotation is required |
| Store config strings and simple secrets | [[SSMParameterStore]] | Secrets Manager when rotation is unnecessary |
| Web exploit protection | [[WAF]] | Security groups; they do not inspect HTTP |
| DDoS protection | [[AWSShield]] | WAF alone |
| Threat detection | [[GuardDuty]] | CloudTrail alone; it records but does not detect all threats |
| Sensitive data discovery in S3 | [[Macie]] | Manual object scanning |
| Certificate provisioning | [[ACM]] | Self-managed certs for common AWS integrations |

## Migration And Data Transfer

| Requirement | Choose | Avoid / watch |
|---|---|---|
| Online file/object transfer | [[DataSync]] | Manual rsync for large repeatable jobs |
| Database migration | [[DMS]] | Snapshot-only if downtime must be tiny |
| Server rehosting | Application Migration Service | Manual rebuild for lift-and-shift |
| Offline bulk transfer | Snow Family | Network transfer for petabyte-scale or poor links |
| SaaS data integration | [[AppFlow]] | Custom ETL when managed connector exists |
| SFTP/FTPS/FTP into AWS storage | [[Transfer]] Family | Self-managed FTP servers |

