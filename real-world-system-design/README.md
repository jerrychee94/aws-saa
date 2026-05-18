# Real World System Design

This folder is for practical architecture learning using real company-style scenarios.

Start here:

- [[How Spotify Scales]]
- [[How YouTube Scales]]
- [[How Netflix Scales]]
- [[How To Avoid DDoS]]
- [[Bastion Server And Private Access]]
- [[Horizontal Scaling Server Design]]
- [[Company Style Scenarios]]
- [[System Design Thinking Framework]]

```mermaid
flowchart TD
    START[Real World System Design] --> SCALE[Scaling Patterns]
    START --> SECURITY[Security Patterns]
    START --> COMPANY[Company Case Studies]
    START --> THINK[Thinking Framework]

    SCALE --> HORIZONTAL[[Horizontal Scaling Server Design]]
    SCALE --> YOUTUBE[[How YouTube Scales]]
    SCALE --> SPOTIFY[[How Spotify Scales]]
    SCALE --> NETFLIX[[How Netflix Scales]]

    SECURITY --> DDOS[[How To Avoid DDoS]]
    SECURITY --> BASTION[[Bastion Server And Private Access]]

    COMPANY --> SCENARIOS[[Company Style Scenarios]]
    THINK --> FRAMEWORK[[System Design Thinking Framework]]
```

## Learning Goal

Do not memorize AWS services.

Learn to ask:

1. What is the traffic pattern?
2. What can be cached?
3. What must be strongly consistent?
4. What can be asynchronous?
5. What fails when traffic grows 100x?

That is how senior engineers think about architecture.

## Core AWS Mapping

| Problem | Common AWS Pattern |
|---|---|
| Static website | [[S3]] + [[Cloudfront]] |
| Global low-latency delivery | [[Cloudfront]] |
| Short backend logic | [[Lambda]] |
| Long-running jobs | [[ECS]] / [[Fargate]], [[Batch]] |
| Async processing | [[SQS]], [[EventBridge]], [[Kinesis]] |
| Workflow orchestration | [[StepFunction]] |
| File/object storage | [[S3]] |
| Authentication | [[Cognito]] or federated identity ([[IAM]]) |
| Relational data | [[RDS]] or [[Aurora]] |
| Key-value/document access | [[DynamoDB]] |
| Search | [[OpenSearch]] |
| Caching | [[ElastiCache]] / [[Redis]] |
| DDoS protection | [[Cloudfront]], [[Route53]], [[AWSShield]], [[WAF]] |
| Private server access | [[SystemsManager]] Session Manager or bastion ([[EC2]]) |
| More app traffic | [[ELB]] + stateless [[EC2]] / containers + [[ASG]] |

## Tie-in to broader vault

- Thinking checklist: [[System Design Thinking Framework]]
- Exam picks: [[SAA-C03 Service Selection Matrix]], [[SAA-C03 High-Yield Scenarios]]
- Quick ref: [[CheatSheet]]
