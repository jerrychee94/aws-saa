# AWS X-Ray

## TLDR

Distributed tracing service. Use X-Ray to trace requests through microservices and find latency, errors, and downstream dependency issues.

## Use When

- You need request-level tracing across services.
- You need to identify where latency occurs in a distributed application.
- You need service maps for microservices.
- You run Lambda, API Gateway, ECS, EC2, or other instrumented apps.

## Do Not Use When

- You need metrics and alarms: use [[CloudWatch]].
- You need AWS API audit logs: use [[CloudTrail]].
- You need configuration history: use [[AWSConfig]].

## Exam Clues

- "Trace a request through multiple microservices" = X-Ray.
- "Find which downstream service causes latency" = X-Ray.
- "CPU alarm when instance is high" = CloudWatch.

## Related

- [[CloudWatch]] collects metrics, logs, and alarms.
- X-Ray traces request paths and segments.

