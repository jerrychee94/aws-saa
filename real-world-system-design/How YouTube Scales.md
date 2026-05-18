# How YouTube Scales

YouTube has several different scaling problems:

- Uploading video
- Processing and transcoding video
- Storing massive files
- Serving video globally
- Handling comments, likes, subscriptions, and metadata
- Ranking and recommendations

## Simplified Video Architecture

```text
User uploads video
   -> Upload service
   -> Object storage
   -> Processing queue
   -> Transcoding workers
   -> Multiple video qualities generated
   -> Metadata database
   -> CDN / edge cache
   -> Viewer streams nearest cached copy
```

```mermaid
flowchart TD
    U[Creator Uploads Video] --> API[Upload API]
    API --> S3[(Object Storage)]
    API --> META[(Video Metadata)]
    S3 --> EVT[Upload Event]
    EVT --> Q[Processing Queue]
    Q --> W1[Transcode Worker 144p]
    Q --> W2[Transcode Worker 720p]
    Q --> W3[Transcode Worker 1080p]
    Q --> W4[Transcode Worker 4K]
    W1 --> OUT[(Processed Video Files)]
    W2 --> OUT
    W3 --> OUT
    W4 --> OUT
    OUT --> CDN[CDN Edge Cache]
    CDN --> VIEWER[Viewer]
    META --> APP[Watch Page]
    APP --> VIEWER
```

## Key Idea

YouTube does not generate every video format when you click play.

It processes videos ahead of time into many versions.

Example generated outputs:

```text
Original upload
   -> 144p
   -> 240p
   -> 360p
   -> 480p
   -> 720p
   -> 1080p
   -> 4K
   -> multiple codecs
   -> audio variants
```

When your network slows down, the player switches to a lower bitrate. This is adaptive streaming.

```mermaid
sequenceDiagram
    participant Player
    participant CDN
    participant Origin

    Player->>CDN: Request video segment at 1080p
    CDN-->>Player: Return cached segment
    Player->>Player: Detect buffering or slow network
    Player->>CDN: Request next segment at 480p
    CDN-->>Player: Return smaller segment
    CDN->>Origin: Fetch only if cache miss
```

## Database Scaling Lesson

YouTube historically used MySQL at massive scale and built Vitess to help scale it.

Vitess helped with:

- Sharding
- Query routing
- Connection pooling
- Schema changes
- Operational safety
- Managing many MySQL instances

The lesson is not "always use Vitess." The lesson is:

> Keep the simple database model as long as possible, then add a scaling layer when the operational pain justifies it.

```mermaid
flowchart TD
    APP[Application] --> VTG[Vitess Query Router]
    VTG --> S1[Shard 1]
    VTG --> S2[Shard 2]
    VTG --> S3[Shard 3]
    S1 --> M1[(MySQL Primary)]
    S1 --> R1[(MySQL Replica)]
    S2 --> M2[(MySQL Primary)]
    S2 --> R2[(MySQL Replica)]
    S3 --> M3[(MySQL Primary)]
    S3 --> R3[(MySQL Replica)]
```

## AWS Version

Vault-oriented mapping:

- Upload: [[S3]] presigned URL
- Queue: [[SQS]]
- Processing: [[ECS]], [[Fargate]], [[Batch]] (and AWS Elemental MediaConvert when you add a note)
- Metadata: [[DynamoDB]] or [[Aurora]]
- Search: [[OpenSearch]]
- Streaming: [[Cloudfront]]
- Recommendations: [[SageMaker]] / custom ML pipeline
- Events: [[Kinesis]]

## Bad Design

```text
User uploads video
   -> API waits 10 minutes
   -> Process video
   -> Return response
```

This creates timeouts, poor user experience, and fragile infrastructure.

## Better Design

```text
User uploads video
   -> Return "processing"
   -> Background workers process video
   -> User receives notification when ready
```

## Common Mistake

Doing heavy processing inside the request path.

Move expensive work to queues and workers.

## Scaling Pressure Points

| Area | Scaling Problem | Common Solution |
|---|---|---|
| Upload | Large files overload API | Direct upload to object storage |
| Processing | Video encoding is CPU/GPU heavy | Queue + worker fleet |
| Playback | Massive global read traffic | CDN and edge caching |
| Metadata | Comments, likes, subscriptions grow fast | Sharding, caching, read replicas |
| Recommendations | Expensive ranking computation | Precompute and cache |
| Search | Full-text search is not a normal DB query | Search index ([[OpenSearch]]) |

## Related vault notes

[[S3]], [[SQS]], [[ECS]], [[Fargate]], [[Batch]], [[DynamoDB]], [[Aurora]], [[OpenSearch]], [[Cloudfront]], [[SageMaker]], [[Kinesis]], [[ELB]], [[APIGateway]], [[Lambda]], [[RDS]] (MySQL-style patterns).

## Source

- USENIX: Vitess, Scaling MySQL at YouTube Using Go: https://www.usenix.org/conference/lisa12/vitess-scaling-mysql-youtube-using-go
