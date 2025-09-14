# 15. Modularization and Boundaries

Learning goals:
- Choose module boundaries that minimize change ripple
- Apply interface segregation and dependency inversion

Key ideas:
- Group by business capability, not by technical layer
- Keep data private; expose behavior via contracts

Checklist:
- Define modules; list public vs private APIs
- Add architecture tests to prevent boundary violations

Exercises:
- Identify a chatty dependency; propose bulk or async interface
- Introduce a compatibility layer for a planned extraction
