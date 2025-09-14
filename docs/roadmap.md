# Practical Roadmap

Pick a pace: 6, 8, or 12 weeks. Each week delivers a concrete artifact. Use the same capstone domain throughout (e.g., "Learning Platform" or "Order & Payments").

## Week 1: Foundations + System Context
- Goals: Align on principles; define problem and scope
- Outputs: Vision doc, glossary, C4 Context diagram, ADR-001 (principles)
- Exercises: Write domain narrative; identify stakeholders; list NFRs

## Week 2: Boundaries + Data
- Goals: Identify domains and modules; pick storage patterns
- Outputs: C4 Container diagram, draft schema, ADR-002 (module boundaries)
- Exercises: Event storm 60m; map read/write vs. query patterns

## Week 3: API Contracts + Integrations
- Goals: Define interfaces and versioning strategy
- Outputs: OpenAPI/AsyncAPI spec, contract tests, ADR-003 (API style)
- Exercises: Design idempotent endpoints; error model; pagination strategy

## Week 4: Messaging + Resilience
- Goals: Introduce async flows; timeouts; retries; sagas
- Outputs: Sequence diagrams, dead-letter plan, ADR-004 (messaging choice)
- Exercises: Analyze failure modes; add backpressure and circuit breaker

## Week 5: Observability + Testing Strategy
- Goals: Logs, metrics, traces; testing pyramid with architecture tests
- Outputs: Observability plan, test matrix, ADR-005 (test strategy)
- Exercises: Define SLOs/SLIs; golden signals; chaos experiment outline

## Week 6: Evolution + Review
- Goals: Refactoring plan; evolutionary architecture guardrails
- Outputs: Fitness functions, roadmap, ADR-006 (evolution strategy)
- Exercises: Risk matrix; deprecations; performance envelope

### Optional Extended Pace
- Week 7-8: Deployment topologies; blue/green, canary; infra-as-code
- Week 9-10: Security by design; threat modeling; secrets management
- Week 11-12: Platform thinking; DX; internal platforms and paved paths
