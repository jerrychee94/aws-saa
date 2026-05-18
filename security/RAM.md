# AWS Resource Access Manager

## TLDR

AWS RAM shares supported AWS resources across accounts or within [[AWSOrganisations]] without duplicating them.

## Use When

- Share VPC subnets across accounts.
- Share Transit Gateway attachments/resources.
- Share Route 53 Resolver rules.
- Share license configurations or other supported resources.
- Keep centralized network ownership while application teams deploy into shared subnets.

## Do Not Use When

- You need to grant API permissions to a user or role: use [[IAM]].
- You need cross-account temporary access: use [[STS]] AssumeRole.
- You need to copy data between accounts: use service-specific replication or sharing.

## Exam Clues

- "Share subnets with accounts in the same organization" = RAM.
- "Central networking account owns VPC, application accounts deploy resources" = VPC sharing with RAM.

## Important

- Resource owner keeps ownership.
- Participant accounts can create resources in shared subnets but cannot modify the shared VPC itself.

