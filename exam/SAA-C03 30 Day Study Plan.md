# SAA-C03 30 Day Study Plan

Goal: pass efficiently by learning decision rules, not trivia.

Assumption: 1.5-2.5 hours per day. If you have less time, stretch each week to two weeks.

## Week 1 - Core Architecture And Security

Day 1:
- Read [[SAA-C03 Exam Strategy]].
- Read [[IAM]], [[STS]], [[IdentityCenter]], [[AWSOrganisations]].
- Practice: 20 IAM/security questions.

Day 2:
- Read [[VPC]], [[SecurityGroup]], [[NAT]].
- Draw public/private subnet design from memory.
- Practice: 20 VPC questions.

Day 3:
- Read [[KMS]], [[SecretsManager]], [[SSMParameterStore]], [[ACM]].
- Practice: 20 encryption/secrets questions.

Day 4:
- Read [[WAF]], [[AWSShield]], [[GuardDuty]], [[Macie]], [[CloudTrail]], [[AWSConfig]].
- Practice: 20 detection/compliance questions.

Day 5:
- Review wrong answers.
- Write 10 personal "If requirement says X, choose Y" rules.

Day 6:
- Timed mini exam: 30 questions.

Day 7:
- Rest or light review: [[SAA-C03 Service Selection Matrix]].

## Week 2 - Resilience And Compute

Day 8:
- Read [[EC2]], [[ASG]], [[ELB]].
- Practice: 25 compute/scaling questions.

Day 9:
- Read [[Lambda]], [[APIGateway]], [[StepFunction]].
- Practice: 25 serverless questions.

Day 10:
- Read [[ECS]], [[EKS]], [[Batch]], [[ElasticBeanstalk]].
- Practice: 20 container/platform questions.

Day 11:
- Read [[Route53]], [[Cloudfront]], [[GlobalAccelerator]].
- Practice: 25 routing/edge questions.

Day 12:
- Study DR patterns: backup and restore, pilot light, warm standby, active-active.
- Practice: 20 resilience questions.

Day 13:
- Timed mini exam: 40 questions.

Day 14:
- Review every wrong answer and update decision rules.

## Week 3 - Storage, Databases, Data Movement

Day 15:
- Read [[S3]], [[EBS]], [[EFS]], [[EFSvEBS]].
- Practice: 25 storage questions.

Day 16:
- Read [[RDS]], especially [[RDS#RDS Proxy]], and [[Aurora]].
- Practice: 25 relational DB questions.

Day 17:
- Read [[DynamoDB]], [[ElastiCache]], [[Redshift]], [[OpenSearch]].
- Practice: 25 database selection questions.

Day 18:
- Read [[SQS]], [[SNS]], [[EventBridge]], [[Kinesis]].
- Practice: 25 messaging questions.

Day 19:
- Read [[DMS]], [[DataSync]], [[StorageGateway]], [[Transfer]], [[VPN]], [[DirectConnect]].
- Practice: 25 migration/hybrid questions.

Day 20:
- Full timed practice exam.

Day 21:
- Deep review. Categorize misses by domain and service.

## Week 4 - Cost, Performance, Final Exam Readiness

Day 22:
- Read [[CostExplorer]], [[SavingsPlans]], [[TrustedAdvisor]], [[ComputeOptimizer]], [[AWSBilling]].
- Practice: 25 cost questions.

Day 23:
- Review [[SAA-C03 High-Yield Scenarios]].
- Practice: 25 mixed scenario questions.

Day 24:
- Build 4 diagrams from memory:
  - static website
  - three-tier web app
  - serverless API
  - hybrid network

Day 25:
- Full timed practice exam.

Day 26:
- Review wrong answers. Do not study everything; study the mistake pattern.

Day 27:
- Weak domain drill: 40 questions in your lowest domain.

Day 28:
- Final full timed practice exam.

Day 29:
- Light review only:
  - [[SAA-C03 Service Selection Matrix]]
  - [[SAA-C03 High-Yield Scenarios]]
  - personal wrong-answer rules

Day 30:
- Exam day.
- Use elimination first.
- For multi-response, each selected answer must independently satisfy the requirement.
- If stuck, choose managed, secure, multi-AZ, least operational effort, and cost-aware.
