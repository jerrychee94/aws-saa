![[Pasted image 20221031094503.png]]
# AWS Compute Optimizer

## TLDR
This is a tool to help you not over or under provision on compute resources ([[ECS]] , [[ASG]])

## Features
- Recommends optimal compute resources 
- Uses machine learning to give analysis and recommendations
- Helps you choose [[EC2]] instance types

## Resources It Can Recommend

- EC2 instance types and sizes.
- Auto Scaling group configurations.
- EBS volume types and sizes.
- Lambda memory size.
- ECS services on Fargate.

## Use When

- You need rightsizing recommendations.
- You suspect workloads are over-provisioned or under-provisioned.
- You need cost and performance optimization suggestions based on metrics.

## Do Not Use When

- You need billing exploration: use [[CostExplorer]].
- You need budget alerts: use [[Budgets]].
- You need detailed billing export: use [[CostAndUsageReport]].

## Exam Clues

- "Recommend optimal EC2 instance type" = Compute Optimizer.
- "Find over-provisioned EBS volumes or Lambda memory" = Compute Optimizer.
- "Analyze cost by service over time" = Cost Explorer.
