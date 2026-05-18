# Amazon Neptune

## TLDR

Managed graph database service for highly connected data.

## Use When

- The data model is graph-shaped: nodes, edges, relationships.
- You need relationship queries such as fraud rings, social networks, recommendations, identity graphs, or network topology.
- Queries traverse relationships deeply and relational joins become expensive or awkward.

## Do Not Use When

- Key-value access at massive scale: use [[DynamoDB]].
- Relational transactions and SQL joins: use [[RDS]] or [[Aurora]].
- Document JSON workloads: use [[DocumentDB]].
- Full-text search: use [[OpenSearch]].

## Exam Clues

- "Highly connected data" = Neptune.
- "Graph relationships" = Neptune.
- "Find relationships between customers, accounts, and transactions for fraud" = Neptune.

