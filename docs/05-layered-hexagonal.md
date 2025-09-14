# 5. Layered and Hexagonal Architectures

Learning goals:
- Compare layered, clean, and hexagonal architectures
- Recognize dependency direction and ports/adapters patterns

Key ideas:
- Domain in the center; IO at the edges
- Dependency rule: source code dependencies point inward
- Adapters translate; ports define contracts

Checklist:
- Establish module boundaries and dependency rules
- Create one adapter per external dependency

Exercises:
- Refactor a service to invert a dependency via a port
- Write an architecture test to enforce dependency direction
