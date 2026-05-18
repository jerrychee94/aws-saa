# Security Token Service
-  the service that you can use to create and provide trusted users with temporary security credentials that can control access to your AWS resources. Temporary security credentials work almost identically to the long-term access key credentials that your IAM users can use.

## TLDR

STS issues temporary credentials. It is the core service behind role assumption, federation, cross-account access, and many AWS service roles.

## Use When

- Users or applications need temporary access instead of long-lived access keys.
- One AWS account needs access to resources in another account.
- A user signs in through federation and maps to an IAM role.
- An AWS service needs to act on your behalf through a role.

## Common APIs

- `AssumeRole`: cross-account access or role switching.
- `AssumeRoleWithSAML`: enterprise SAML federation.
- `AssumeRoleWithWebIdentity`: web identity federation such as OIDC.
- `GetSessionToken`: temporary credentials for an IAM user, often with MFA.

## Exam Clues

- "Temporary credentials" = STS.
- "Cross-account access without sharing access keys" = IAM role + STS AssumeRole.
- "Federated users access AWS resources" = federation to IAM role using STS.
- "Application on EC2 accesses S3 securely" = instance profile role; STS credentials are delivered automatically.

## Security Rules

- Prefer roles over IAM user access keys.
- Use external ID for third-party cross-account access.
- Use MFA conditions for sensitive role assumption.
- Limit role session duration where appropriate.
