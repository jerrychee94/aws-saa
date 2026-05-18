# AWS Health Dashboard

## TLDR

AWS Health Dashboard shows AWS service events and account-specific health events that can affect your resources.

## Use When

- You need visibility into AWS service disruptions.
- You need account-specific notifications for scheduled maintenance or resource-impacting events.
- You need to integrate health events into operations workflows.

## Do Not Use When

- You need application metrics: use [[CloudWatch]].
- You need API audit history: use [[CloudTrail]].
- You need configuration compliance: use [[AWSConfig]].

## Exam Clues

- "AWS service event affecting my account/resources" = AWS Health Dashboard.
- "Is the EC2 instance CPU high?" = CloudWatch, not Health Dashboard.

