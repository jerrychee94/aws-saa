# System Design Thinking Framework

When someone asks, "How does X scale?", do not start with Kubernetes.

Start with traffic, data, failure modes, and correctness.

```mermaid
flowchart TD
    REQ[System Design Question] --> TRAFFIC[Traffic Pattern]
    TRAFFIC --> CACHE[What Can Be Cached?]
    CACHE --> CONSISTENCY[What Must Be Strongly Consistent?]
    CONSISTENCY --> ASYNC[What Can Be Async?]
    ASYNC --> FAIL[What Fails At 100x Traffic?]
    FAIL --> DESIGN[Choose Architecture]
    DESIGN --> VERIFY[Check Security Reliability Cost]
```

## Five Questions

### 1. What Is The Read/Write Pattern?

Examples:

- YouTube has many more video views than uploads.
- Chat apps have many small writes and real-time reads.
- Ticketing apps have extreme bursts during sales.
- Analytics systems ingest many events but read in batches.

Ask:

```text
Is this read-heavy, write-heavy, bursty, real-time, or batch?
```

### 2. What Can Be Cached?

Good candidates:

- Static assets
- Images
- Videos
- Public profiles
- Product catalog pages
- Search results
- Recommendations
- Feed pages

Bad candidates:

- Bank balance
- Seat inventory
- Payment state
- Security permissions

Ask:

```text
Can stale data be tolerated?
For how long?
```

### 3. What Must Be Strongly Consistent?

Strong consistency matters for:

- Payments
- Bank balances
- Ticket ownership
- Inventory reservation
- User permissions
- Account security

Eventual consistency may be okay for:

- View counts
- Likes
- Analytics
- Notifications
- Recommendations
- Search indexing

Ask:

```text
What would be unacceptable if two users saw different data for a few seconds?
```

### 4. What Can Be Asynchronous?

Good async tasks:

- Sending email
- Sending push notifications
- Processing video
- Generating reports
- Updating analytics
- Search indexing
- Image resizing
- Fraud scoring

Ask:

```text
Does the user need the result immediately, or just confirmation that work started?
```

### 5. What Fails When Traffic Grows 100x?

Possible bottlenecks:

- Database connections
- Hot partitions
- Login service
- Payment provider
- Search cluster
- Third-party API
- Expensive endpoints
- File processing workers

Ask:

```text
Which part gets overloaded first?
How do we protect it?
```

## Senior Design Checklist

For any architecture, check:

- Entry point: [[Cloudfront]], [[APIGateway]], [[ELB]]
- Compute: [[Lambda]], [[ECS]], [[EKS]], [[EC2]]
- Data store: [[DynamoDB]], [[Aurora]], [[RDS]], [[S3]], [[OpenSearch]]
- Async: [[SQS]], [[SNS]], [[EventBridge]], [[Kinesis]]
- Cache: [[Cloudfront]], [[ElastiCache]], [[Redis]], API cache ([[APIGateway]])
- Security: [[IAM]], [[WAF]], [[AWSShield]], [[VPC]] private subnets, [[SecretsManager]]
- Reliability: Multi-AZ, retries, timeouts, circuit breakers
- Observability: [[CloudWatch]], [[CloudTrail]], [[X-Ray]], alarms
- Cost: [[ASG]], caching, storage lifecycle ([[S3]]), right sizing ([[ComputeOptimizer]], [[TrustedAdvisor]])

## Architecture Rule Of Thumb

Use this mental map:

| If you see this | Think of this |
|---|---|
| Static files | [[S3]] + [[Cloudfront]] |
| Global content delivery | CDN ([[Cloudfront]]) |
| Short request logic | [[Lambda]] |
| Long processing | [[ECS]] / [[Fargate]], [[Batch]] |
| Unreliable downstream system | [[SQS]] |
| Multi-step business process | [[StepFunction]] |
| Real-time stream | [[Kinesis]] / [[MSK]] |
| Relational transactions | [[Aurora]] / [[RDS]] |
| Key-value lookup | [[DynamoDB]] |
| Search | [[OpenSearch]] |
| Expensive repeated reads | Cache ([[ElastiCache]], [[Cloudfront]]) |
| Public internet traffic | [[WAF]] + [[AWSShield]] + [[Cloudfront]] |

## Practice Method

For each scenario, write:

1. Requirements
2. Traffic pattern
3. Data model
4. Architecture diagram
5. Failure modes
6. Scaling strategy
7. Security strategy
8. Cost risks
9. Common mistake

Then compare it with real company patterns.

## Decision Flow

```mermaid
flowchart TD
    START[New Requirement] --> STATIC{Static content?}
    STATIC -->|Yes| S3[S3 + CloudFront]
    STATIC -->|No| RUNTIME{Short request logic?}
    RUNTIME -->|Yes| LAMBDA[Lambda or App Service]
    RUNTIME -->|No| LONG{Long-running processing?}
    LONG -->|Yes| ECS[ECS Fargate or Batch]
    LONG -->|No| DATA{Relational transactions?}
    DATA -->|Yes| RDS[Aurora or RDS]
    DATA -->|No| KV{Key-value access?}
    KV -->|Yes| DDB[DynamoDB]
    KV -->|No| SEARCH{Search needed?}
    SEARCH -->|Yes| OS[OpenSearch]
    SEARCH -->|No| REVIEW[Review access patterns]

    LAMBDA --> ASYNC{Can work be async?}
    ECS --> ASYNC
    ASYNC -->|Yes| QUEUE[SQS EventBridge Kinesis]
    ASYNC -->|No| DIRECT[Return response directly]
```

## Related vault notes

Other notes in **real-world-system-design**: [[Company Style Scenarios]], [[Horizontal Scaling Server Design]], [[How To Avoid DDoS]], [[Bastion Server And Private Access]], [[How YouTube Scales]], [[How Netflix Scales]], [[How Spotify Scales]].

Exam tie-in: [[SAA-C03 Service Selection Matrix]], [[SAA-C03 High-Yield Scenarios]]. Well-Architected: [[Pillars]], [[Principles]].

Services referenced above: [[Cloudfront]], [[APIGateway]], [[ELB]], [[Lambda]], [[ECS]], [[Fargate]], [[EKS]], [[EC2]], [[ASG]], [[S3]], [[DynamoDB]], [[Aurora]], [[RDS]], [[OpenSearch]], [[SQS]], [[SNS]], [[EventBridge]], [[Kinesis]], [[MSK]], [[StepFunction]], [[ElastiCache]], [[Redis]], [[IAM]], [[WAF]], [[AWSShield]], [[VPC]], [[SecretsManager]], [[CloudWatch]], [[CloudTrail]], [[X-Ray]], [[ComputeOptimizer]], [[TrustedAdvisor]], [[Batch]], [[Cognito]], [[SystemsManager]].
