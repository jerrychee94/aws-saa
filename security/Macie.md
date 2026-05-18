# Amazon Macie
- fully managed data security and data privacy service
- uses ML
- discover and protect sensitive Data on S3
- Personal identifiable Information

## TLDR

Macie discovers sensitive data in [[S3]], especially personally identifiable information and credentials.

## Use When

- You need to find PII in S3 buckets.
- You need sensitive data discovery for compliance.
- You need visibility into public or shared S3 buckets that contain sensitive data.
- You need findings that can be sent to [[SecurityHub]] or EventBridge.

## Do Not Use When

- You need threat detection across accounts: use [[GuardDuty]].
- You need vulnerability scanning: use [[Inspector]].
- You need generic config compliance: use [[AWSConfig]].

## Exam Clues

- "Identify PII in S3" = Macie.
- "Classify sensitive data in S3" = Macie.
- "Detect suspicious API calls" = GuardDuty, not Macie.
