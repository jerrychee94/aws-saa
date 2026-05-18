# How To Avoid DDoS

You do not completely avoid DDoS. You design so attack traffic is absorbed, filtered, rate-limited, or blocked before it reaches fragile parts of your system.

## Bad Architecture

```text
Internet
   -> EC2 public IP
   -> App
   -> Database
```

Problems:

- Attackers can directly target the server
- No edge absorption
- No application firewall
- App and database can be overloaded quickly

```mermaid
flowchart TD
    ATTACK[Attack Traffic] --> EC2[Public EC2]
    USERS[Real Users] --> EC2
    EC2 --> DB[(Database)]
    EC2 -. overloaded .-> DOWN[App Down]
```

## Better Web Architecture

```text
Internet
   -> Route 53
   -> CloudFront
   -> AWS WAF
   -> ALB / API Gateway
   -> Private app servers
   -> Database in private subnet
```

```mermaid
flowchart TD
    USERS[Real Users] --> R53[Route 53]
    ATTACK[Attack Traffic] --> R53
    R53 --> CF[CloudFront Edge]
    CF --> WAF[AWS WAF]
    WAF -->|Allowed| ALB[ALB or API Gateway]
    WAF -->|Blocked or rate limited| BLOCK[Drop Challenge Block]
    ALB --> APP[Private App Servers]
    APP --> DB[(Private Database)]
```

## High-Risk Architecture

```text
Route 53
   -> CloudFront or Global Accelerator
   -> AWS Shield Advanced
   -> AWS WAF rate limits
   -> Bot control / managed rules
   -> ALB / API Gateway
   -> Private application
   -> Private database
```

## What Each Layer Does

| Layer | Purpose |
|---|---|
| [[Route53]] | Resilient DNS |
| [[Cloudfront]] | Absorbs traffic at global edge locations |
| [[GlobalAccelerator]] | Improves global routing for TCP/UDP workloads |
| [[AWSShield]] Standard | Basic automatic DDoS protection included with AWS |
| [[AWSShield]] Advanced | Stronger DDoS protection and response support |
| [[WAF]] | HTTP filtering, rate limits, managed rules |
| [[ELB]] / [[APIGateway]] | Controlled entry point |
| [[VPC]] private subnets | Prevent direct public access to app/database |
| [[ASG]] | Buys time during spikes |
| Caching ([[Cloudfront]], [[ElastiCache]]) | Reduces origin load |
| [[Budgets]] alarms | Helps detect cost spikes |

## Attack Types

| Attack Type | Example | Defense |
|---|---|---|
| Volumetric | Huge traffic flood | CloudFront, Global Accelerator, Shield |
| Protocol | SYN flood, UDP flood | Shield, edge services, load balancers |
| Application layer | Expensive HTTP requests | WAF, rate limits, caching |
| Bot abuse | Fake login/search/checkout traffic | WAF Bot Control, CAPTCHA, account limits |
| Denial of wallet | Traffic causes large cloud bill | Budgets, alarms, throttling, cache, WAF |

## WAF Rules To Consider

- Rate limit by IP
- Block known bad IP reputation lists
- Block suspicious user agents
- Use AWS managed rule groups
- Add CAPTCHA/challenge for suspicious traffic
- Protect expensive endpoints more aggressively

Example expensive endpoints:

```text
/login
/search
/checkout
/generate-report
/api/export
```

## Important Distinction

AWS WAF protects mostly at Layer 7:

```text
HTTP requests, headers, paths, query strings, bots, SQL injection, XSS
```

AWS Shield protects against DDoS across network and transport layers:

```text
SYN floods, UDP floods, volumetric attacks
```

Use both for serious public applications.

## Practical DDoS Scenario

Your ecommerce app has an expensive search endpoint:

```text
/search?q=...
```

An attacker sends thousands of search requests per second. The goal is to keep expensive systems from being the first thing hit.

```mermaid
flowchart TD
    REQ[Incoming Search Requests] --> WAF[AWS WAF]
    WAF --> RATE{Too many requests from same IP?}
    RATE -->|Yes| BLOCK[Block or challenge]
    RATE -->|No| CACHE{Cached result?}
    CACHE -->|Yes| HIT[Return from cache]
    CACHE -->|No| API[Search API]
    API --> OS[(OpenSearch)]
```

## Common Mistake

Putting a public EC2 instance directly on the internet and relying only on security groups.

Security groups help with access control, but they are not enough for large DDoS or application-layer abuse.

## Related vault notes

[[Route53]], [[Cloudfront]], [[GlobalAccelerator]], [[AWSShield]], [[WAF]], [[ELB]], [[APIGateway]], [[VPC]], [[EC2]], [[ASG]], [[OpenSearch]], [[ElastiCache]], [[Budgets]], [[CostExplorer]], [[SecurityGroup]].

## Source

- AWS DDoS resiliency docs: https://docs.aws.amazon.com/en_us/waf/latest/developerguide/ddos-resiliency.html
- AWS WAF vs Shield decision guide: https://docs.aws.amazon.com/pdfs/decision-guides/latest/waf-or-shield/waf-or-shield.pdf
