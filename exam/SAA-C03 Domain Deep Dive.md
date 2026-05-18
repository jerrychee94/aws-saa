# SAA-C03 Domain Deep Dive

Official AWS exam scope checked: 2026-05-17.

Source:
- [AWS SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)

## Domain 1 - Secure Architectures

Security is the largest domain. For the exam, security means identity, network isolation, encryption, governance, detection, and least privilege.

Know these decisions:

| Requirement | Best answer |
|---|---|
| Workforce access across many AWS accounts | [[IdentityCenter]] |
| Cross-account temporary access | [[STS]] AssumeRole |
| Multi-account governance | [[AWSOrganisations]], SCPs, [[ControlTower]] |
| Encrypt application data | [[KMS]] |
| Store and rotate database password | [[SecretsManager]] |
| Store config value or simple secret | [[SSMParameterStore]] |
| Protect ALB/API Gateway/CloudFront from HTTP attacks | [[WAF]] |
| Central WAF/security policy across accounts | [[FireWallManager]] |
| DDoS protection with response support | [[AWSShield]] Advanced |
| Threat detection | [[GuardDuty]] |
| Central security findings | [[SecurityHub]] |
| S3 sensitive data discovery | [[Macie]] |
| Vulnerability scanning | [[Inspector]] |
| Audit AWS API calls | [[CloudTrail]] |
| Detect resource config drift | [[AWSConfig]] |
| Share subnets/license/resources across accounts | [[RAM]] |

Security exam traps:
- Security groups are stateful, NACLs are stateless.
- IAM policies grant identity permissions; resource policies grant access directly on a resource.
- SCPs set maximum permissions but do not grant permissions.
- KMS key policy matters. IAM permission alone is not always enough.
- Public subnet means route to internet gateway, not simply "has public IP".
- Private access to AWS services from a VPC usually means VPC endpoints, not NAT.

## Domain 2 - Resilient Architectures

Resilience means the design continues working when components fail.

Know these decisions:

| Requirement | Best answer |
|---|---|
| EC2 app across AZs | [[ELB]] + [[ASG]] in multiple subnets |
| Relational DB automatic failover | [[RDS]] Multi-AZ or [[Aurora]] |
| Relational read scaling | Read replicas |
| Queue between services | [[SQS]] |
| Fan-out event to many consumers | [[SNS]] + SQS subscribers |
| Event routing across AWS/SaaS/apps | [[EventBridge]] |
| Long workflow with retries | [[StepFunction]] |
| Object durability and version recovery | [[S3]] versioning and replication |
| Central backup policy | [[Backup]] |
| DNS failover | [[Route53]] health checks |
| Many VPCs connected centrally | Transit Gateway |

DR patterns:

| Pattern | Cost | RTO/RPO | Exam signal |
|---|---:|---:|---|
| Backup and restore | Lowest | Highest | Cheapest DR, slow restore accepted |
| Pilot light | Low | Medium | Core services running, scale after event |
| Warm standby | Medium | Lower | Scaled-down full environment already running |
| Multi-site active-active | Highest | Lowest | Near-zero downtime, global traffic serving |

Resilience exam traps:
- Multi-AZ is not the same as multi-Region.
- Read replicas are not the same as Multi-AZ standby.
- S3 replication is asynchronous.
- A single NAT Gateway is an AZ dependency.
- Increasing instance size is not resilience; spreading across AZs is.

## Domain 3 - High-Performing Architectures

Performance means matching services to access patterns and scaling dimensions.

Know these decisions:

| Requirement | Best answer |
|---|---|
| Global cached content | [[Cloudfront]] |
| Global static IP and optimized routing | [[GlobalAccelerator]] |
| HTTP path/host routing | ALB |
| TCP/UDP ultra-low latency | NLB |
| Appliance insertion | Gateway Load Balancer |
| Huge object upload | S3 multipart upload |
| Long-distance S3 upload | S3 Transfer Acceleration |
| Known key-value access at high scale | [[DynamoDB]] |
| Microsecond cache for DynamoDB | DAX |
| Repeated DB reads | [[ElastiCache]] |
| Too many DB connections from Lambda | [[RDS#RDS Proxy]] |
| Streaming ingestion and replay | [[Kinesis]] or [[MSK]] |
| SQL on S3 data lake | [[Athena]] |
| ETL and catalog | [[Glue]] |
| Big data processing | [[EMR]] |

Performance exam traps:
- CloudFront caches; Global Accelerator does not cache.
- ALB is layer 7; NLB is layer 4.
- DynamoDB design starts with access patterns.
- Lambda memory also increases CPU allocation.
- SQS is a queue, not a streaming replay service.

## Domain 4 - Cost-Optimized Architectures

Cost optimization means meeting requirements at the lowest total cost, including operations.

Know these decisions:

| Requirement | Best answer |
|---|---|
| Unknown S3 access pattern | S3 Intelligent-Tiering |
| Predictable infrequent access | S3 Standard-IA |
| Re-creatable infrequent data in one AZ | S3 One Zone-IA |
| Archive retrieval in minutes | S3 Glacier Instant Retrieval or expedited retrieval |
| Deep archive rarely accessed | S3 Glacier Deep Archive |
| Steady EC2/Fargate/Lambda usage | [[SavingsPlans]] |
| Steady RDS usage | Reserved DB instances |
| Interruptible compute | Spot Instances |
| Cost alerts | [[Budgets]] |
| Cost exploration | [[CostExplorer]] |
| Detailed billing data | [[CostAndUsageReport]] |
| Rightsizing recommendations | [[ComputeOptimizer]] |
| Avoid NAT data charges to AWS services | VPC endpoints |

Cost exam traps:
- Cheapest is wrong if it violates availability, durability, or compliance.
- One Zone storage is not for critical data that must survive AZ failure.
- NAT Gateway has hourly and data processing charges.
- Cross-AZ and cross-Region data transfer can dominate costs.
- Serverless is not always cheaper for steady high-volume workloads.

