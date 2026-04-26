---
description: Reviews the current Prisma schema for 3NF compliance. Identifies String fields that should be enums, transitive dependencies, and missing business-level unique constraints. Proposes the corrected schema blocks.
---

Use the normalization-specialist agent to review the current schema for 3NF compliance.

Read `backend/prisma/schema.prisma`.

Apply normalization analysis:

### 1NF check
- All columns must store atomic values (no comma-separated lists).
- Each row must be uniquely identifiable.

### 2NF check
- No partial dependencies on composite PKs.

### 3NF check
- No transitive dependencies: non-key attributes must depend only on the PK, not on other non-key attributes.

### Enum conversion
Flag any String field that stores a finite set of known values (status, role, type, result, category, employment type). For each flagged field:
- Propose the enum name (PascalCase: `PositionStatus`, `EmployeeRole`, etc.)
- Propose the enum values (SCREAMING_SNAKE_CASE)
- Show the corrected field definition

### Business constraint check
Identify combinations of FK fields that should be `@@unique` due to business rules (e.g., a candidate cannot apply twice to the same position).

Output:
1. All proposed enum definitions (ready to paste)
2. Model blocks that need changes (only changed lines, with context)
3. Justification table: Model | Field/Change | Normalization rule violated | Proposed fix
4. List of `@@unique` constraints to add with business justification

Constraint: do NOT propose changes that would require dropping or renaming existing columns in `Candidate`, `Education`, `WorkExperience`, `Resume`.
