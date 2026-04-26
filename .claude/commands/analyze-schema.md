---
description: Audits the current Prisma schema for missing FK indexes, normalization violations, suboptimal types, and missing constraints. Produces a health report.
---

Use the schema-analyst agent to audit the current database schema.

Read `backend/prisma/schema.prisma` and all SQL files under `backend/prisma/migrations/`.

Produce a health report with four sections:

1. **FK columns without indexes** — list every foreign key field that lacks a `@@index` or `@@unique`.
2. **Type issues** — flag String fields that should be enums (status, role, result, type), monetary fields stored as Float instead of Decimal, and missing VarChar length constraints.
3. **Normalization issues (3NF)** — flag transitive dependencies, composite values stored in single columns, and missing entity extractions.
4. **Missing constraints** — flag missing `@unique` on business-level identifiers, missing `ON DELETE` behavior, and missing `@@unique` on composite business keys.

Format each section as a markdown table. End with an overall verdict: HEALTHY / ISSUES FOUND.
