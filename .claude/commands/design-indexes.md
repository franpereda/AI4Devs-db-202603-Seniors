---
description: Analyzes the current Prisma schema and proposes optimal PostgreSQL indexes (FK indexes, filter indexes, composite indexes). Outputs the @@index directives to add to each model with justification.
---

Use the index-designer agent to propose indexes for the current schema.

Read `backend/prisma/schema.prisma`.

Apply these rules:

1. **FK rule** — Every foreign key column that is not already covered by `@@unique` must have `@@index`. PostgreSQL does not auto-index FKs.
2. **Filter rule** — Add `@@index` on columns that appear in frequent WHERE clauses: status fields, date fields used in range queries, isActive booleans on large tables.
3. **Composite rule** — When two columns are almost always filtered together, propose `@@index([col1, col2])` instead of two separate indexes.
4. **Dedup rule** — Never propose `@@index` on columns already covered by `@@unique` or `@unique`.

For this ATS project, consider these common query patterns:
- "All open positions for a company" → Position(companyId, status)
- "All applications for a position" → Application(positionId)
- "All applications by a candidate" → Application(candidateId)
- "Interviews scheduled this week" → Interview(interviewDate)
- "Active employees" → Employee(companyId), Employee.isActive
- "Education/experience by candidate" → Education(candidateId), WorkExperience(candidateId), Resume(candidateId)

Output:
1. For each model, list the `@@index` lines to add (only additions, not the full model).
2. A summary table: Model | Index columns | Type | Reason
3. A count: X indexes added to existing tables, Y indexes added to new tables.
