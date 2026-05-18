# AWS Security Hub

## TLDR

Central service for aggregating, organizing, and prioritizing security findings from AWS services and partner tools.

## Use When

- You need a central view of security findings across accounts.
- You want automated checks against security standards.
- You need to aggregate findings from [[GuardDuty]], [[Inspector]], [[Macie]], IAM Access Analyzer, and partner tools.

## Do Not Use When

- You only need raw API event logs: use [[CloudTrail]].
- You need threat detection: use [[GuardDuty]].
- You need vulnerability scanning: use [[Inspector]].
- You need S3 sensitive data discovery: use [[Macie]].

## Exam Clues

- "Centralize security findings" = Security Hub.
- "Check compliance against security best practices" = Security Hub.
- "Detect malicious activity" = GuardDuty, then findings can appear in Security Hub.

## Multi-Account

- Commonly used with [[AWSOrganisations]].
- Designate an administrator account and aggregate findings from member accounts.

