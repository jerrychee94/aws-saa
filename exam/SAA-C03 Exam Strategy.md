# SAA-C03 Exam Strategy

Use this as the home page for AWS Certified Solutions Architect - Associate study.

Official AWS exam guide checked: 2026-05-17.

Source:
- [AWS SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)

## Exam Facts

- Exam: AWS Certified Solutions Architect - Associate, SAA-C03.
- Format: multiple choice and multiple response.
- Questions: 65 total, 50 scored and 15 unscored.
- Passing score: 720 on a 100-1000 scale.
- Target candidate: at least 1 year designing cloud solutions with AWS services.
- Main ability tested: design secure, resilient, high-performing, and cost-optimized architectures using the AWS Well-Architected Framework.

## Domain Weighting

| Domain | Weight | Study priority |
|---|---:|---|
| Design Secure Architectures | 30% | Highest |
| Design Resilient Architectures | 26% | Highest |
| Design High-Performing Architectures | 24% | High |
| Design Cost-Optimized Architectures | 20% | High |

Study ratio:
- Security: 3 sessions
- Resilience: 3 sessions
- Performance: 2 sessions
- Cost: 2 sessions

## Efficient Study Loop

1. Read one service note.
2. Add one line: "Use this when..."
3. Add one line: "Do not use this when..."
4. Answer 15-25 practice questions on that service or domain.
5. For every wrong answer, write the decision rule that would have picked the right answer.

Do not try to memorize every AWS feature. The exam mostly rewards choosing the best service under constraints.

## How To Read Questions

Highlight these in every scenario:
- Primary objective: secure, resilient, high performance, low cost, least operational effort.
- Hard constraints: must remain on premises, must use private connectivity, must be encrypted, must have low RPO/RTO, must avoid application changes.
- Workload pattern: read heavy, write heavy, bursty, steady, streaming, batch, static content, relational, key-value, file share.
- Failure scope: instance, AZ, Region, account, network link.
- Operational maturity: managed service beats self-managed unless the question requires control.

Common distractors:
- A technically valid option that has higher operational effort.
- A cheaper option that violates availability or security requirements.
- A highly available option that is overbuilt for dev/test.
- A migration option that needs application changes when the question says minimal change.
- A public internet path when the question requires private connectivity.

## High-Yield Rule

The exam answer is usually the service or design that satisfies every constraint with the least operational burden.

Prefer:
- Managed over self-managed.
- Multi-AZ over single-AZ for production availability.
- Serverless over servers for event-driven bursty workloads.
- Purpose-built database over forcing everything into RDS.
- Private endpoints over NAT or internet paths when the requirement is private AWS service access.
- Lifecycle policies and tiering over manual cleanup.

## Must-Know Vault Pages

- [[IAM]]
- [[VPC]]
- [[SecurityGroup]]
- [[NAT]]
- [[Route53]]
- [[Cloudfront]]
- [[ELB]]
- [[ASG]]
- [[EC2]]
- [[Lambda]]
- [[ECS]]
- [[S3]]
- [[EBS]]
- [[EFS]]
- [[RDS]]
- [[Aurora]]
- [[DynamoDB]]
- [[ElastiCache]]
- [[SQS]]
- [[SNS]]
- [[EventBridge]]
- [[StepFunction]]
- [[KMS]]
- [[SecretsManager]]
- [[CloudWatch]]
- [[CloudTrail]]
- [[AWSConfig]]
- [[DirectConnect]]
- [[VPN]]
- [[StorageGateway]]
- [[DataSync]]
- [[DMS]]
- [[WAF]]
- [[AWSShield]]

## Best Practice Resources

- Official exam guide first.
- Tutorials Dojo practice exams for timed practice and explanations.
- Stephane Maarek course for structured review.
- AWS Skill Builder official practice questions for style calibration.

