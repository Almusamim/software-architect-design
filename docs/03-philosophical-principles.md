# 3. Philosophical Principles

Learning goals:
- Internalize symmetry, separation, abstraction, consistency, simplicity, adaptability
- Map principles to tactics and trade-offs

Key ideas:
- Symmetry enables predictability; asymmetry is used deliberately to localize change
- Separation of concerns reduces coupling; beware needless layering
- Abstraction hides change; encapsulation protects invariants
- Consistency reduces cognitive load; automate standards
- Simplicity is achieved by ruthless scope control
- Adaptability comes from isolating volatility and using contracts

Checklist:
- Define project principles; add ADR-001 (principles)
- Choose code guidelines and formatters/linters

Exercises:
- Rewrite a module interface to reduce leakage
- Identify a hotspot and propose an encapsulation boundary
