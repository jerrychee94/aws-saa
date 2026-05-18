# How Netflix Scales

Netflix is a useful case study because it popularized several cloud reliability patterns:

- Microservices
- Autoscaling
- Regional resilience
- Chaos engineering
- Heavy observability
- CDN/video delivery optimization

## Simplified Architecture

```text
User opens Netflix
   -> DNS / CDN edge
   -> API services
   -> Auth/profile service
   -> Recommendation service
   -> Playback service
   -> Metadata service
   -> CDN serves video
```

```mermaid
flowchart TD
    U[Viewer] --> DNS[DNS]
    DNS --> EDGE[CDN Edge]
    U --> API[API Gateway]
    API --> AUTH[Auth Service]
    API --> PROFILE[Profile Service]
    API --> REC[Recommendation Service]
    API --> META[Catalog Metadata Service]
    API --> PLAY[Playback Service]
    PLAY --> EDGE
    EDGE --> VIDEO[(Cached Video Segments)]
    REC --> CACHE[(Recommendation Cache)]
    META --> DB[(Catalog Database)]
```

## The Real Lesson

Netflix assumes things will fail.

Weak design:

```text
If nothing breaks, the system works.
```

Strong design:

```text
Something is always broken, but the customer experience should survive.
```

## Practical Reliability Patterns

- Timeouts on every network call
- Retries with exponential backoff
- Circuit breakers
- Bulkheads so one failing area does not kill everything
- Multi-AZ deployment
- Autoscaling
- Graceful degradation
- Strong monitoring and alerting

## Graceful Degradation Example

If the recommendation service fails, the app should still show:

```text
Continue watching
Popular titles
Cached recommendations
Recently added
```

It should not show:

```text
500 Internal Server Error
```

```mermaid
flowchart TD
    HOME[Home Page Request] --> REC{Recommendation service healthy?}
    REC -->|Yes| PERSONAL[Show personalized rows]
    REC -->|No| FALLBACK[Show cached popular rows]
    PERSONAL --> PAGE[Render home page]
    FALLBACK --> PAGE
```

## AWS Version

Vault-oriented mapping:

- Compute: [[ECS]], [[EKS]], [[Lambda]]
- Resilience: Multi-AZ, [[ASG]]
- Async: [[SQS]], [[EventBridge]], [[Kinesis]]
- Data: [[DynamoDB]], [[Aurora]], [[ElastiCache]]
- CDN: [[Cloudfront]]
- Observability: [[CloudWatch]], [[X-Ray]], OpenTelemetry

AWS Fault Injection Simulator is listed out-of-scope for [[SAA-C03 In Scope Coverage Map]]; use controlled chaos in non-prod with approved tooling.

## Senior Architecture Question

Ask this for every dependency:

> What does the user see when this dependency fails?

## Common Mistake

Building features without fallback behavior.

At scale, reliability is not only about preventing failure. It is also about controlling the blast radius when failure happens.

## Failure Thinking

For every service, define:

| Failure | Good Behavior |
|---|---|
| Recommendation service down | Show cached or popular content |
| Payment provider slow | Retry safely, do not double charge |
| One Availability Zone down | Shift traffic to healthy AZs |
| Cache unavailable | Fall back to database with rate limits |
| Database overloaded | Shed non-critical traffic |

## Resilience Pattern

```mermaid
flowchart LR
    CLIENT[Client] --> TIMEOUT[Timeout]
    TIMEOUT --> RETRY[Retry with backoff]
    RETRY --> CB{Circuit breaker open?}
    CB -->|No| SERVICE[Call dependency]
    CB -->|Yes| FALLBACK[Use fallback response]
    SERVICE --> OK[Success]
    SERVICE --> FAIL[Failure]
    FAIL --> FALLBACK
```

## Related vault notes

[[ECS]], [[EKS]], [[Lambda]], [[ASG]], [[SQS]], [[EventBridge]], [[Kinesis]], [[DynamoDB]], [[Aurora]], [[ElastiCache]], [[Cloudfront]], [[CloudWatch]], [[X-Ray]], [[Route53]], [[ELB]], [[APIGateway]], [[VPC]], [[WellArchitectedTool]], [[Pillars]].

## Source

- AWS Prime Video chaos engineering example: https://aws.amazon.com/blogs/opensource/building-resilient-services-at-prime-video-with-chaos-engineering/
