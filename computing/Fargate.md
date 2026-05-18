# AWS Fargate

## TLDR

Serverless compute engine for containers. Use Fargate with [[ECS]] or [[EKS]] when you want to run containers without managing EC2 instances.

## Use When

- You need containers but want low operational overhead.
- Workloads scale up and down and should not require cluster capacity planning.
- You want each task/pod isolated without managing hosts.
- You need a good fit for microservices, APIs, workers, and scheduled jobs.

## Do Not Use When

- You need direct host access, custom kernel modules, GPUs, or special EC2 instance features.
- You need the absolute lowest cost for steady high utilization and can manage EC2 capacity.
- You need daemon-style agents on every host.

## Exam Clues

- "Run containers without managing servers" = Fargate.
- "Need control over container instances" = ECS/EKS on EC2.
- "Batch container job, no servers" = AWS Batch on Fargate can fit.
- "Scale each service independently" = containers or serverless.

## Security

- Tasks use IAM task roles for AWS API access.
- Images usually come from [[ECR]].
- Networking uses VPC subnets and security groups.
- Store secrets in [[SecretsManager]] or [[SSMParameterStore]].

## Cost

- Pay for vCPU and memory resources used by tasks.
- Good for variable workloads.
- EC2 launch type can be cheaper for steady, high utilization if the team can manage capacity.

