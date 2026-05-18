# AWS AppSync

## TLDR

Managed GraphQL service for APIs that combine data from multiple sources such as [[DynamoDB]], [[Lambda]], HTTP endpoints, and relational databases.

## Use When

- You need a managed GraphQL API.
- Mobile/web clients need exactly the data they request.
- You need real-time subscriptions.
- You need offline and sync capabilities for application clients.
- You want to combine multiple backend data sources behind one API.

## Do Not Use When

- A simple REST API is enough: use [[APIGateway]].
- You need raw TCP/UDP networking.
- You want to avoid GraphQL complexity.

## Auth Options

- API key.
- IAM.
- Cognito user pools.
- OIDC.
- Lambda authorizers.

## Exam Clues

- "GraphQL API" = AppSync.
- "Real-time updates to web/mobile clients" = AppSync subscriptions.
- "REST API with Lambda integration" = API Gateway.

