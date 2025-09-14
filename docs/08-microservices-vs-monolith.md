# 8. Microservices vs. Monoliths

Learning goals:
- Choose deployment units based on team topology and change cadence
- Avoid microservice sprawl and distributed monoliths

Key ideas:
- Modular monolith first; split by seams, not by entities
- Operational maturity is prerequisite for microservices

Checklist:
- Write a "Why not microservices yet" note if appropriate
- Identify seams for future extraction; guard with contracts

Exercises:
- Map cross-context dependencies; design for strangler extractions
- Calculate cost of independent deployability vs. complexity overhead
