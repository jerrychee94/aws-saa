# Document DB
- fully managed document database
- supports mongoDB
- replication across 3 AZ
- storage grows automaticly

## TLDR

Amazon DocumentDB is a managed document database with MongoDB compatibility.

## Use When

- The application stores JSON-like document data.
- You are migrating a MongoDB-compatible workload to a managed AWS service.
- Flexible schema is more important than relational joins.

## Do Not Use When

- You need relational SQL and joins: use [[RDS]] or [[Aurora]].
- You need key-value access at massive scale: use [[DynamoDB]].
- You need graph relationship traversal: use [[Neptune]].
- You need search engine behavior: use [[OpenSearch]].

## Architecture

- Cluster storage is distributed and replicated across multiple AZs.
- Compute instances can be scaled separately from storage.
- Supports read replicas for read scaling.

## Exam Clues

- "MongoDB-compatible managed database" = DocumentDB.
- "JSON document database" = DocumentDB.
