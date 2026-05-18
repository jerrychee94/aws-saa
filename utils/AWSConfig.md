# AWS Config
- detailed view of the config of aws resources
- used for audit and complicance
- relations over time
- changes over time
- can stream changes and rules notifications to SNS

## Rules
- predefined and customizable
- did i import a bad cert?

## TLDR

AWS Config records resource configuration history and evaluates resources against rules.

## Use When

- You need to know how a resource was configured at a past point in time.
- You need compliance checks such as "S3 buckets must not be public".
- You need to detect configuration drift.
- You need evidence for audit and governance.

## Do Not Use When

- You need API call history: use [[CloudTrail]].
- You need metrics and alarms: use [[CloudWatch]].
- You need threat detection: use [[GuardDuty]].
- You need central security findings: use [[SecurityHub]].

## Rules

- AWS managed rules cover common best practices.
- Custom rules can use Lambda.
- Conformance packs group rules and remediation actions.
- Rules can trigger remediation through Systems Manager Automation.

## Exam Clues

- "Track resource configuration changes over time" = AWS Config.
- "Evaluate whether resources comply with required settings" = AWS Config rules.
- "Who deleted this bucket?" = CloudTrail, not Config.
