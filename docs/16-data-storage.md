# 16. Data and Storage Design

Learning goals:
- Select storage by access patterns and consistency needs
- Plan migrations, backups, and retention

Key ideas:
- OLTP vs OLAP; indexing; partitioning; CQRS/read models
- Schema evolution; blue/green data migrations; event sourcing

Checklist:
- Choose primary storage per context; define backup policy
- Define data governance: PII, encryption, lifecycle

Exercises:
- Design a read model optimized for a hot query
- Plan an online schema change for a large table
