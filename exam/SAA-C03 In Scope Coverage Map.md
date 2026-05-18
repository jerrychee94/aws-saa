# SAA-C03 In Scope Coverage Map

This maps official in-scope SAA-C03 services to vault notes. Use it to see what to study and where gaps remain.

Official AWS in-scope list checked: 2026-05-17.

Source:
- [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)

## Highest Priority

| Area | Must know notes |
|---|---|
| Identity and governance | [[IAM]], [[IdentityCenter]], [[STS]], [[AWSOrganisations]], [[ControlTower]], [[RAM]] |
| Network | [[VPC]], [[SecurityGroup]], [[NAT]], [[Route53]], [[Cloudfront]], [[GlobalAccelerator]], [[DirectConnect]], [[VPN]] |
| Compute | [[EC2]], [[ASG]], [[ELB]], [[Lambda]], [[Fargate]], [[ECS]], [[EKS]] |
| Storage | [[S3]], [[EBS]], [[EFS]], [[FSxWindowsFileServer]], [[FSxLustre]], [[Backup]] |
| Database | [[RDS]], [[Aurora]], [[DynamoDB]], [[ElastiCache]], [[Redshift]], [[OpenSearch]], [[Neptune]] |
| Integration | [[SQS]], [[SNS]], [[EventBridge]], [[StepFunction]], [[AppSync]], [[MQ]], [[MSK]], [[Kinesis]] |
| Security | [[KMS]], [[SecretsManager]], [[WAF]], [[AWSShield]], [[GuardDuty]], [[Macie]], [[Inspector]], [[SecurityHub]] |
| Migration | [[MGN]], [[DMS]], [[DataSync]], [[Snow]], [[StorageGateway]], [[Transfer]] |
| Monitoring | [[CloudWatch]], [[CloudTrail]], [[AWSConfig]], [[X-Ray]], [[HealthDashboard]], [[WellArchitectedTool]] |
| Cost | [[Budgets]], [[CostExplorer]], [[CostAndUsageReport]], [[SavingsPlans]], [[TrustedAdvisor]], [[ComputeOptimizer]] |

## Lower Priority But In Scope

- [[Outposts]]
- [[Wavelength]]
- [[ECR]]
- [[ElasticBeanstalk]]
- [[AppRunner]]
- [[DocumentDB]]
- [[Keyspaces]]
- [[LakeFormation]]
- [[QuickSight]]
- [[Comprehend]]
- [[Kendra]]
- [[Lex]]
- [[Polly]]
- [[Recognition]]
- [[SageMaker]]
- [[Texttract]]
- [[Transcribe]]
- [[Translate]]
- [[ElasticTranscoder]]

## Out Of Scope To Avoid Overstudying

AWS lists some services as out of scope. Do not spend deep study time on these for SAA-C03 unless they help your job:

- Lightsail
- CDK
- CloudShell
- CodeBuild, CodeDeploy, CodeCommit, CodeArtifact
- Fault Injection Simulator
- Cloud Map
- Managed Workflows for Apache Airflow
- Most IoT services
- Deep SageMaker subfeatures such as Canvas and Ground Truth

