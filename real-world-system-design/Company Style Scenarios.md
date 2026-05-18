# Company Style Scenarios

These are practical system design examples inspired by real company patterns.

## Ticketing App Like Ticketmaster

Scenario:

A famous concert goes on sale. Millions of users refresh at the same time.

Bad design:

```text
Users -> API -> Database
```

This fails because everyone hammers the database.

Better design:

```text
Users
   -> CloudFront
   -> WAF / bot protection
   -> Waiting room / queue
   -> API
   -> SQS
   -> Order service
   -> Payment service
   -> Inventory database
```

```mermaid
flowchart TD
    U[Fans] --> CF[CloudFront]
    CF --> WAF[WAF and Bot Protection]
    WAF --> WAIT[Waiting Room]
    WAIT --> API[Checkout API]
    API --> Q[SQS Order Queue]
    Q --> ORDER[Order Service]
    ORDER --> INV[(Seat Inventory)]
    ORDER --> PAY[Payment Provider]
    ORDER --> EMAIL[Confirmation Notification]
```

Key design:

Only let a controlled number of users enter checkout.

Use:

- CDN for static pages
- WAF for bots
- Waiting room for fairness
- SQS for order processing
- Strong consistency for seat inventory
- Idempotency keys for payment
- Rate limits per user, IP, and account

Important concept:

For scarce inventory, correctness matters more than raw speed.

You cannot sell seat A12 to two people.

The inventory database is the part where correctness matters most. You can cache event pages, but you cannot cache the final seat purchase decision.

## Uber-Style Ride Matching

Scenario:

Users request rides. Drivers move every few seconds. The system must match nearby drivers quickly.

Architecture:

```text
Rider app -> Location/matching API
Driver app -> Location updates
Location stream -> real-time processing
Matching service -> nearby drivers
Trip service -> active ride state
Payment service -> charge after trip
Notification service -> push updates
```

AWS version:

```text
API Gateway / ALB
ECS / EKS for matching service
Kinesis for location events
DynamoDB for active trip state
ElastiCache / Redis for nearby driver lookup
Aurora for payments/accounting
SNS / Pinpoint for notifications
```

```mermaid
flowchart TD
    RIDER[Rider App] --> API[Matching API]
    DRIVER[Driver App] --> LOC[Location Ingestion]
    LOC --> STREAM[Kinesis Location Stream]
    STREAM --> LIVE[(Redis Live Driver Location)]
    API --> LIVE
    API --> MATCH[Matching Service]
    MATCH --> TRIP[(Active Trip Store)]
    MATCH --> NOTIFY[Push Notification]
    TRIP --> PAY[Payment Service]
```

Key pattern:

Use fast ephemeral storage for live state, durable storage for final business records.

```text
Live driver position -> Redis / fast store
Completed trip -> durable database
```

Scaling pressure:

- Driver location updates are high-volume writes.
- Matching must be low latency.
- Completed trips need durable records for billing and support.

## WhatsApp-Style Chat App

Scenario:

Users send messages. Messages must arrive fast, but users can go offline.

Architecture:

```text
Sender
   -> Chat gateway
   -> Message service
   -> Message queue
   -> Recipient online? deliver now
   -> Recipient offline? store message
   -> Push notification
```

AWS version:

```text
WebSocket API Gateway
Lambda / ECS chat service
DynamoDB for messages
ElastiCache for online presence
SQS for delivery retries
SNS / Pinpoint for push notifications
S3 for media
```

```mermaid
sequenceDiagram
    participant Sender
    participant Gateway
    participant MessageService
    participant Store
    participant Recipient
    participant Push

    Sender->>Gateway: Send message
    Gateway->>MessageService: Validate and route
    MessageService->>Store: Persist message
    MessageService->>Recipient: Deliver if online
    MessageService->>Push: Notify if offline
```

Key ideas:

- WebSockets for real-time connection
- Store messages durably
- Track online/offline presence separately
- Use queues for retry
- Store media in object storage

Common mistake:

Saving images and videos directly in the database.

Better:

```text
Media file -> S3
Message metadata -> DynamoDB / Aurora
```

Design detail:

Presence is not the same as message history.

```text
Presence: fast, temporary, changes often
Message history: durable, must survive failures
```

## Instagram/TikTok-Style Feed

Scenario:

Users follow people. The home feed must load quickly.

Pull model:

```text
When user opens app:
  fetch posts from everyone they follow
  rank them
  return feed
```

Good for users who follow few people. Bad for users who follow thousands.

Push model:

```text
When creator posts:
  precompute and push post into followers' feeds
```

Good for fast reads. Bad when a celebrity has millions of followers.

Real systems often use hybrid:

```text
Normal users -> push fanout
Celebrities -> pull/rank at read time
```

AWS version:

```text
Post upload: S3
Metadata: DynamoDB / Aurora
Feed cache: Redis / DynamoDB
Events: Kinesis / SQS
Ranking: ML service
CDN: CloudFront
```

```mermaid
flowchart TD
    CREATOR[Creator Posts] --> POST[Post Service]
    POST --> MEDIA[(S3 Media)]
    POST --> META[(Post Metadata)]
    POST --> EVENT[New Post Event]
    EVENT --> FANOUT[Feed Fanout Workers]
    FANOUT --> FEED[(User Feed Cache)]
    VIEWER[Viewer Opens App] --> API[Feed API]
    API --> FEED
    API --> RANK[Ranking Service]
    RANK --> VIEWER
```

Architecture lesson:

At scale, read-heavy systems often precompute.

Hybrid feed rule:

```text
Normal creator: push post into followers' feeds
Celebrity creator: pull recent posts during feed generation
```

## Video Upload Platform

Scenario:

A user uploads a video. The app must transcode it into multiple resolutions, store results, notify the user when done, and show processing status.

Good design:

```text
User
   -> Request presigned upload URL
   -> Upload directly to S3
   -> S3 event
   -> SQS queue
   -> ECS Fargate / MediaConvert workers
   -> Store outputs in S3
   -> Update metadata/status in DynamoDB
   -> Notify user
   -> Serve through CloudFront
```

Why:

- Uploads do not overload the API
- Processing is asynchronous
- Workers can scale independently
- Status can be checked by the frontend
- CloudFront handles global delivery

Common mistake:

Making the API wait for video processing to finish.

```mermaid
flowchart TD
    USER[User] --> API[Request Upload URL]
    API --> URL[Presigned S3 URL]
    USER --> S3[(Upload Original Video to S3)]
    S3 --> EVENT[S3 Event]
    EVENT --> Q[SQS Queue]
    Q --> WORKER[MediaConvert or ECS Workers]
    WORKER --> OUT[(Processed Videos in S3)]
    WORKER --> STATUS[(DynamoDB Processing Status)]
    STATUS --> APP[Frontend Status Page]
    OUT --> CDN[CloudFront]
    CDN --> VIEWER[Viewer]
```

Key question:

```text
What should the user see while processing is still running?
```

Good answer:

```text
Status: Upload complete, processing 720p, processing 1080p, ready
```

## Related vault notes

Maps scenarios above to notes in this vault (AWS services). There is no dedicated note for **MediaConvert** yet; processing maps to [[ECS]], [[Fargate]], or [[Batch]].

### Ticketing / flash sale

[[Cloudfront]], [[WAF]], [[SQS]], [[Pinpoint]] (notifications). Inventory correctness aligns with [[RDS]] / [[Aurora]] / [[DynamoDB]] patterns.

### Uber-style ride matching

[[APIGateway]], [[ELB]], [[ECS]], [[EKS]], [[Kinesis]], [[DynamoDB]], [[ElastiCache]], [[Redis]], [[Aurora]], [[SNS]], [[Pinpoint]].

### WhatsApp-style chat

[[APIGateway]] (WebSocket API), [[Lambda]], [[ECS]], [[DynamoDB]], [[ElastiCache]], [[SQS]], [[SNS]], [[Pinpoint]], [[S3]].

### Instagram/TikTok-style feed

[[S3]], [[DynamoDB]], [[Aurora]], [[ElastiCache]], [[Kinesis]], [[SQS]], [[Cloudfront]]. Ranking may pair with [[SageMaker]] later.

### Video upload platform

[[S3]], [[SQS]], [[ECS]], [[Fargate]], [[Batch]], [[DynamoDB]], [[Cloudfront]].
