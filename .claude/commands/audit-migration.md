---
description: Reviews a Prisma-generated migration SQL file for destructive or risky operations before applying it. Pass the migration folder name as argument, or leave empty to audit the latest migration.
---

Use the migration-auditor agent to review the migration SQL.

$ARGUMENTS

If an argument is provided, read the SQL file at:
`backend/prisma/migrations/$ARGUMENTS/migration.sql`

If no argument is provided, find the most recently created folder inside `backend/prisma/migrations/` and read its `migration.sql`.

Classify every DDL statement:

- **DANGER** — DROP TABLE, DROP COLUMN, ALTER COLUMN TYPE (truncating), CREATE UNIQUE on existing data, SET NOT NULL without DEFAULT on existing table.
- **WARNING** — ADD COLUMN NOT NULL without DEFAULT, CREATE INDEX without CONCURRENTLY on large table, enum value addition (irreversible), implicit rename (DROP + ADD pair).
- **SAFE** — CREATE TABLE, ADD COLUMN NULL, ADD CONSTRAINT FK, CREATE TYPE (enum), CREATE INDEX on new table.

Output:
1. Overall verdict: **SAFE TO APPLY** / **REVIEW REQUIRED** / **DO NOT APPLY**
2. Statement-by-statement table: Statement | Risk | Reason | Recommendation
3. Additive check: confirm which existing tables are modified and whether all changes are additive
4. If any DANGER items exist, provide the rollback SQL.

Existing protected tables (any DROP or destructive ALTER on these is automatically DANGER):
`Candidate`, `Education`, `WorkExperience`, `Resume`
