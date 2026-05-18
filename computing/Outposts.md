# AWS Outposts

## TLDR

AWS infrastructure installed on premises for workloads that must remain local but need AWS APIs, services, and operating model.

## Use When

- Low latency to on-prem systems is mandatory.
- Data residency requires local processing.
- The workload needs AWS-managed infrastructure in a data center.
- Hybrid architecture must use the same AWS tools and APIs.

## Do Not Use When

- A normal Region can meet latency and compliance needs.
- You only need network connectivity to AWS; use [[VPN]] or [[DirectConnect]].
- You need a cheap edge solution.

## Exam Clues

- "Run AWS services on premises" = Outposts.
- "Consistent hybrid experience with AWS APIs" = Outposts.
- "Mobile/5G ultra-low latency at carrier edge" = [[Wavelength]], not Outposts.

## Related

- [[DirectConnect]]
- [[VPN]]
- [[StorageGateway]]
- [[Wavelength]]

