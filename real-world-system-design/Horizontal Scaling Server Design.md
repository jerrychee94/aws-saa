# Horizontal Scaling Server Design

Horizontal scaling means adding more servers to handle more traffic, instead of making one server bigger.

```text
Vertical scaling:
One bigger server

Horizontal scaling:
Many smaller servers working together
```

## Why We Need Horizontal Scaling

One server has limits:

- CPU
- RAM
- Network bandwidth
- Disk I/O
- Max concurrent connections
- Failure tolerance

If your whole app runs on one server and that server dies:

```text
App is down
```

With horizontal scaling:

```text
Server 1 dies
Server 2 and Server 3 still serve traffic
```

Horizontal scaling gives you:

- More capacity
- Better availability
- Easier maintenance
- Safer deployments
- Better traffic spike handling

## Basic Architecture

```text
Users
   -> Load Balancer
      -> App Server 1
      -> App Server 2
      -> App Server 3
   -> Shared database/cache/storage
```

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> APP1[App Server 1]
    LB --> APP2[App Server 2]
    LB --> APP3[App Server 3]

    APP1 --> DB[(Database)]
    APP2 --> DB
    APP3 --> DB

    APP1 --> CACHE[(Redis Cache)]
    APP2 --> CACHE
    APP3 --> CACHE

    APP1 --> S3[(S3 File Storage)]
    APP2 --> S3
    APP3 --> S3
```

## Step 1: Make The App Stateless

This is the most important rule.

Bad design:

```text
User logs in -> Server 1 stores session in memory
Next request -> Goes to Server 2
Server 2 does not know the user
```

Good design:

```text
Session stored outside the server
```

Use:

- JWT token
- [[ElastiCache]] / [[Redis]] session store
- Database session table
- [[Cognito]] or another auth provider

Why:

Any server should be able to handle any request.

## Step 2: Put A Load Balancer In Front

A load balancer distributes requests across servers.

```text
Users
  -> Load Balancer
      -> App Server 1
      -> App Server 2
      -> App Server 3
```

AWS options:

- Application Load Balancer ([[ELB]]) for HTTP/HTTPS apps
- Network Load Balancer ([[ELB]]) for TCP/UDP or very high performance
- [[APIGateway]] for serverless APIs

Why:

Users should not connect directly to individual servers. They connect to one stable entry point.

## Step 3: Run Multiple App Instances

Instead of one server, run many copies of the same app.

Example:

```text
app-v1 running on EC2 1
app-v1 running on EC2 2
app-v1 running on EC2 3
```

AWS options:

- [[EC2]] [[ASG]]
- [[ECS]] / [[Fargate]] service
- [[EKS]] deployment
- [[Lambda]] for serverless horizontal scaling

Why:

If traffic increases, add more instances. If traffic decreases, remove instances.

## Step 4: Add Health Checks

The load balancer must know which servers are healthy.

Example:

```text
GET /health
```

Example response:

```json
{
  "status": "ok"
}
```

If Server 2 is unhealthy:

```text
Load Balancer
  -> Server 1
  -> Server 3

Server 2 removed from traffic
```

Why:

A broken server should not receive user requests.

## Step 5: Move Files Out Of The Server

Bad design:

```text
User uploads image -> stored on Server 1 local disk
Next request goes to Server 2
Image missing
```

Good design:

```text
User uploads image -> S3
App stores image URL in database
```

Why:

In horizontal scaling, servers are temporary. Do not depend on local disk for user data.

Use:

- S3 for files
- EFS only when shared filesystem is truly needed
- Database for metadata

## Step 6: Scale The Database Carefully

App servers are easy to multiply. Databases are harder.

Basic pattern:

```text
App Servers -> Primary Database
```

At scale:

```text
App Servers
  -> Write queries -> Primary DB
  -> Read queries -> Read Replicas
```

Use:

- Read replicas for read-heavy workloads
- Caching for repeated reads
- Indexes for query performance
- Sharding only when necessary

Why:

If you add 20 app servers but all hit one small database, the database becomes the bottleneck.

## Step 7: Add Cache

Use cache for repeated expensive reads.

Example:

```text
Product page requested 10,000 times
```

Bad:

```text
Every request hits database
```

Good:

```text
First request -> Database
Next requests -> Cache
```

AWS options:

- [[Cloudfront]] for static/public content
- [[ElastiCache]] Redis for app data
- [[APIGateway]] cache for API responses

Why:

Cache protects your database and improves speed.

## Step 8: Use Queues For Heavy Work

Do not make users wait for slow jobs.

Bad:

```text
User uploads video -> API processes video for 5 minutes
```

Good:

```text
User uploads video
  -> API returns "processing"
  -> SQS queue
  -> Worker servers process video
```

Architecture:

```text
User -> API Servers -> SQS -> Worker Servers
```

Why:

Queues smooth traffic spikes and prevent slow tasks from killing your API.

## Step 9: Autoscale Based On Metrics

Autoscaling means AWS adds or removes servers automatically.

Scale out when:

```text
CPU > 70%
Request count is high
Queue depth is high
Memory is high
Latency is high
```

Scale in when:

```text
Traffic is low
```

Example:

```text
Normal traffic: 2 servers
Campaign traffic: 20 servers
After campaign: back to 2 servers
```

Why:

You get capacity when needed without paying for peak capacity all day.

## Step 10: Deploy Safely

With many servers, deployment must be controlled.

Common deployment strategies:

```text
Rolling deployment:
Replace servers gradually

Blue-green deployment:
Old version and new version run separately

Canary deployment:
Send 5% traffic to new version first
```

Why:

If the new version is broken, you want to affect only a small amount of traffic.

## Complete Design

```mermaid
flowchart TD
    U[Users] --> CF[CloudFront]
    CF --> ALB[Application Load Balancer]

    ALB --> APP1[App Server 1]
    ALB --> APP2[App Server 2]
    ALB --> APP3[App Server 3]

    APP1 --> REDIS[(Redis Cache / Sessions)]
    APP2 --> REDIS
    APP3 --> REDIS

    APP1 --> DB[(Primary Database)]
    APP2 --> DB
    APP3 --> DB

    DB --> RR[(Read Replica)]

    APP1 --> S3[(S3 File Storage)]
    APP2 --> S3
    APP3 --> S3

    APP1 --> Q[SQS Queue]
    APP2 --> Q
    APP3 --> Q

    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
```

## Simple Rule

To design a horizontally scalable server:

```text
No user state on the server
No important files on the server
Use a load balancer
Use shared storage/database/cache
Use queues for slow work
Use health checks
Use autoscaling
```

The key idea:

> Any server can disappear at any time, and the system should still work.

## Related vault notes

[[ELB]], [[APIGateway]], [[EC2]], [[ASG]], [[ECS]], [[Fargate]], [[EKS]], [[Lambda]], [[S3]], [[EFS]], [[RDS]], [[Aurora]], [[ElastiCache]], [[Redis]], [[Cloudfront]], [[SQS]], [[Cognito]], [[VPC]], [[SecurityGroup]].

