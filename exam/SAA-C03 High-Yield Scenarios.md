# SAA-C03 High-Yield Scenarios

## Security

- Secure root user: enable MFA, do not use access keys, use IAM Identity Center or IAM users/roles for daily work.
- Cross-account access: use IAM role assumption with [[STS]], not shared users or shared keys.
- Multi-account guardrails: use [[AWSOrganisations]] and SCPs; use [[ControlTower]] to set up landing zones.
- App credentials: use [[SecretsManager]] for rotation; use [[SSMParameterStore]] for simple configuration and cheaper secret storage without rotation.
- Data at rest: use [[KMS]] keys. Customer managed keys give more control over policy, rotation, and auditing.
- Data in transit: use TLS certificates from [[ACM]] where supported.
- Private AWS service access from VPC: use VPC endpoints. Gateway endpoints are for [[S3]] and [[DynamoDB]], interface endpoints use PrivateLink.
- HTTP attack protection: put [[WAF]] on CloudFront, ALB, or API Gateway.
- DDoS: Shield Standard is automatic; Shield Advanced is for higher protection, cost protection, and DRT support.
- Audit API calls: use [[CloudTrail]]. Detect config drift: use [[AWSConfig]]. Detect suspicious behavior: use [[GuardDuty]].

## Resilience

- Multi-AZ is the default production answer for HA.
- Multi-Region is for disaster recovery, latency, or compliance, not ordinary HA.
- RDS Multi-AZ gives synchronous standby and automatic failover; read replicas improve read scaling and can be promoted.
- Aurora has cluster endpoints, replicas, fast failover, and global database options for low-latency cross-Region reads.
- S3 is Region-level durable storage; use versioning, replication, lifecycle, Object Lock, and backups when requirements demand them.
- Avoid single points of failure: ALB across subnets, ASG across AZs, NAT Gateway per AZ for strongest AZ isolation.
- Decouple with [[SQS]] when a consumer can be temporarily unavailable.
- Use dead-letter queues for messages that repeatedly fail.
- Use [[Route53]] health checks and routing policies for failover.
- Disaster recovery order from cheapest/slowest to most expensive/fastest: backup and restore, pilot light, warm standby, multi-site active-active.

## Performance

- Use CloudFront for cached global content and lower latency to users.
- Use Global Accelerator for static anycast IPs and fast global routing to regional endpoints when caching is not the main goal.
- Use ALB for HTTP/HTTPS layer 7 routing; NLB for ultra-low latency TCP/UDP/TLS; Gateway Load Balancer for appliances.
- Use S3 multipart upload for large objects and S3 Transfer Acceleration for long-distance uploads.
- Use DynamoDB when access patterns are known and need high scale with low latency.
- Use DAX for DynamoDB read caching when microsecond response time is needed.
- Use ElastiCache for database query cache, session store, leaderboards, and hot keys.
- Use RDS Proxy for Lambda or bursty apps that create too many database connections.
- Use Kinesis for streaming ingestion and replay; use SQS for queue-based decoupling.
- Use EFS performance and throughput modes deliberately; use FSx for specialized file workloads.

## Cost

- Prefer S3 lifecycle policies over manual movement or deletion.
- Use S3 Intelligent-Tiering when access patterns are unknown and object size/duration make monitoring fees worthwhile.
- Use S3 Standard-IA or One Zone-IA only when retrieval fees and minimum storage durations are acceptable.
- Spot Instances are best for interruptible workloads. Use On-Demand for spiky unpredictable critical work. Use Reserved Instances or Savings Plans for steady compute.
- For dev/test, reduce availability and use schedules where requirements allow.
- Use serverless for bursty or low-utilization workloads.
- Avoid NAT Gateway data charges by using VPC endpoints for AWS service access.
- Avoid cross-AZ data transfer when possible by keeping chatty components in the same AZ or using service-native endpoints.
- Use Compute Optimizer, Cost Explorer, Budgets, cost allocation tags, and CUR for visibility.
- For databases, right-size instance class/storage, use Aurora Serverless or DynamoDB on-demand when demand is variable, and stop/delete idle resources where safe.

## Common Exam Patterns

### Static Website

Best answer:
- [[S3]] static website or private S3 origin with [[Cloudfront]].
- Use ACM cert in us-east-1 for CloudFront.
- Use Route 53 alias record.

Watch for:
- If private bucket is required, use CloudFront origin access control.

### Three-Tier Web App

Best answer:
- Public ALB subnets.
- Private app subnets with EC2 Auto Scaling, ECS, or Lambda depending on requirement.
- Private DB subnets with RDS/Aurora Multi-AZ.
- NAT Gateway for outbound internet from private subnets, VPC endpoints for AWS service access.

### Serverless API

Best answer:
- API Gateway + Lambda + DynamoDB.
- Cognito for user auth.
- SQS/EventBridge for async tasks.
- CloudWatch Logs/X-Ray for visibility.

### Read-Heavy Relational App

Best answer:
- RDS/Aurora read replicas for read scaling.
- ElastiCache if the same reads are repeated.
- RDS Proxy if the issue is too many DB connections.

### Long-Running Async Job

Best answer:
- SQS + ECS/Fargate or AWS Batch.
- Step Functions for orchestration.

Avoid:
- Lambda if the task runs over 15 minutes.

### Hybrid Architecture

Best answer:
- Site-to-Site VPN for quick encrypted setup.
- Direct Connect for dedicated consistent bandwidth.
- Direct Connect + VPN when encrypted traffic over dedicated connectivity is required.
- Transit Gateway when many VPCs and networks must connect centrally.

### Data Lake

Best answer:
- S3 as storage layer.
- Glue Data Catalog and ETL.
- Athena for serverless SQL.
- Lake Formation for governance.
- QuickSight for BI.

