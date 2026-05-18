# Message Queue
- rabbit mq or active mq 
- use for migration if you dont wanna migrate app
- multi az availabvle, needs efs for failover
- topic and queue feature (emulate sqs and sns)

## TLDR

Amazon MQ is a managed message broker for Apache ActiveMQ and RabbitMQ. It is mainly an exam answer when existing applications already use open messaging protocols and you want minimal code changes.

## Use When

- Migrating an app that already uses ActiveMQ, RabbitMQ, JMS, AMQP, MQTT, OpenWire, or STOMP.
- You need broker features such as queues, topics, and protocol compatibility.
- Rewriting the app to use [[SQS]] or [[SNS]] is not acceptable.

## Do Not Use When

- You are building a new cloud-native queue: prefer [[SQS]].
- You need pub/sub fan-out without broker management: prefer [[SNS]].
- You need event routing from AWS services and SaaS: prefer [[EventBridge]].

## Availability

- Can run as single-instance broker for lower cost.
- Active/standby Multi-AZ broker improves availability.
- Broker storage and failover are managed by AWS, but it still has more operational complexity than SQS/SNS.

## Exam Clues

- "Existing app uses RabbitMQ/ActiveMQ and must migrate with minimal changes" = Amazon MQ.
- "Fully managed cloud-native decoupling queue" = SQS.
