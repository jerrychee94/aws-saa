# Amazon ECR

## TLDR

Amazon Elastic Container Registry stores container images for [[ECS]], [[EKS]], [[Fargate]], and other container platforms.

## Use When

- You need a private container image registry integrated with IAM.
- You run containers on ECS, EKS, or Fargate.
- You want image vulnerability scanning and lifecycle policies.
- You want cross-account or cross-Region image replication.

## Features

- Private and public repositories.
- IAM-based authentication and authorization.
- Image tag immutability to prevent accidental overwrite.
- Lifecycle policies to expire old images.
- Encryption at rest.
- Pull-through cache rules for upstream public registries.

## Exam Clues

- "Store Docker images for ECS/EKS" = ECR.
- "Remove old container images automatically" = ECR lifecycle policy.
- "Scan container image vulnerabilities" = ECR image scanning, often with [[Inspector]].

## Common Distractors

- S3 can store files but is not the managed container registry answer.
- CodeArtifact is for package artifacts and is out of scope for SAA-C03.

