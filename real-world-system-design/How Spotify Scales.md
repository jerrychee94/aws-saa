# How Spotify Scales

Spotify is not just one app with one database. At scale, the hard problem is many teams building many services without creating operational chaos.

## Simplified Architecture

```text
Mobile/Web App
   -> API Gateway / Backend-for-Frontend
   -> Many microservices
      -> User service
      -> Playlist service
      -> Search service
      -> Recommendation service
      -> Playback service
   -> Databases / caches / event streams
   -> Observability + CI/CD + Backstage
```

```mermaid
flowchart TD
    U[Mobile and Web Users] --> BFF[Backend for Frontend]
    BFF --> AUTH[Auth Service]
    BFF --> PLAYLIST[Playlist Service]
    BFF --> SEARCH[Search Service]
    BFF --> REC[Recommendation Service]
    BFF --> PLAYBACK[Playback Service]

    PLAYLIST --> DB1[(Playlist Database)]
    SEARCH --> IDX[(Search Index)]
    REC --> EVENTS[(Listening Events)]
    PLAYBACK --> CDN[Audio CDN]

    subgraph Platform[Platform Engineering]
        BACKSTAGE[Backstage Developer Portal]
        CICD[CI/CD]
        OBS[Logs Metrics Traces]
        TPL[Service Templates]
    end

    BACKSTAGE --> TPL
    BACKSTAGE --> CICD
    BACKSTAGE --> OBS
```

## The Real Lesson

Spotify scales engineering, not only servers.

At small scale, the question is:

> Can my app handle more users?

At Spotify scale, the question becomes:

> Can hundreds or thousands of engineers safely change the system every day?

## Backstage Pattern

Spotify built Backstage as a developer portal. It helps engineers:

- Create new services from templates
- Track service ownership
- Follow pull requests through CI/CD
- Find documentation
- View infrastructure and operational status

This reduces cognitive load. Engineers do not need to manually remember every tool, dashboard, deployment process, and monitoring system.

## Why Backstage Matters

Imagine 500 services and every team documents things differently.

Without a developer portal:

```text
Where is the repo?
Who owns this service?
Where are the logs?
How do I deploy?
What alerts exist?
Which database does it use?
```

With a developer portal, these answers become part of the service catalog.

```mermaid
flowchart LR
    DEV[Developer] --> PORTAL[Backstage]
    PORTAL --> REPO[Repository]
    PORTAL --> DOCS[Docs]
    PORTAL --> PIPE[Pipeline]
    PORTAL --> LOGS[Logs]
    PORTAL --> OWNER[Owner]
    PORTAL --> SLO[SLO and Alerts]
```

## AWS Version

Vault-oriented mapping:

- Frontend: [[Cloudfront]] + [[S3]]
- API: [[APIGateway]] / [[ELB]]
- Services: [[ECS]], [[Fargate]], [[EKS]], [[Lambda]]
- Data: [[DynamoDB]], [[Aurora]], [[ElastiCache]], [[OpenSearch]]
- Events: [[MSK]], [[Kinesis]], [[EventBridge]], [[SQS]]
- Platform: IaC ([[Cloudformation]]) / Terraform templates + CI/CD + service catalog
- Observability: [[CloudWatch]] + [[X-Ray]] + OpenTelemetry

## Practical Lesson

Use microservices only when team and product complexity need them.

If you have a small team, a modular monolith may be better. Spotify-style architecture solves organizational scale, not just server scale.

## Common Mistake

Copying microservices too early.

Microservices create new problems:

- Service discovery
- Distributed tracing
- Versioning
- Network failures
- Ownership boundaries
- Deployment coordination

Use them when the benefits are worth the operational cost.

## Practical Scenario

You are building a music app with:

- User accounts
- Playlists
- Search
- Audio playback
- Recommendations

Early-stage design:

```text
One backend service
One relational database
S3 for audio files
CloudFront for audio delivery
```

Growth-stage design:

```text
Split search, recommendations, playback, and playlist logic
Use async events for listening history
Use cache for popular playlists
Use CDN for audio
Add service ownership and deployment standards
```

The useful lesson is not "start with microservices." The useful lesson is "split when a boundary becomes painful."

## Related vault notes

[[Cloudfront]], [[S3]], [[APIGateway]], [[ELB]], [[ECS]], [[Fargate]], [[EKS]], [[Lambda]], [[DynamoDB]], [[Aurora]], [[ElastiCache]], [[OpenSearch]], [[MSK]], [[Kinesis]], [[EventBridge]], [[SQS]], [[CloudWatch]], [[X-Ray]], [[Cloudformation]], [[VPC]], [[IAM]].

## Source

- Spotify Engineering: https://engineering.atspotify.com/2020/03/what-the-heck-is-backstage-anyway
