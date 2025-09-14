# 19. Scalability and Resilience

Learning goals:
- Scale read/write, handle failures gracefully
- Use backpressure, timeouts, retries, bulkheads, and circuit breakers

Key ideas:
- Capacity planning and load shedding
- Caching, batching, sharding, and queues

Checklist:
- Define failure policies per integration
- Establish timeouts and retries with jitter defaults

Exercises:
- Simulate a thundering herd; introduce backoff and jitter
- Design bulkheads for an expensive downstream dependency
