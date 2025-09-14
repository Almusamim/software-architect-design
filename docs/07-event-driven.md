# 7. Event-Driven and Messaging

Learning goals:
- Understand async communication, eventual consistency, and choreography vs. orchestration
- Choose messaging tech: Kafka, RabbitMQ, SNS/SQS, or in-process bus

Key ideas:
- Idempotency, ordering, deduplication, and replays
- Sagas and outbox patterns for reliable state transitions

Checklist:
- Define event taxonomy and naming conventions
- Decide choreography vs orchestration per workflow; record in ADR-004

Exercises:
- Model one saga with compensation steps
- Implement an outbox pattern for a critical aggregate
