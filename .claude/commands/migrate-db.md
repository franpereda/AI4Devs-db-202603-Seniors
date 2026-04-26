---
description: Runs the full database migration workflow orchestrated by db-orchestrator. Analyzes current schema, applies pending Prisma migrations, and reports the result. Pass a migration name as argument or leave empty to use the default name.
---

Use the db-orchestrator agent to execute the database migration workflow.

Migration name (optional): $ARGUMENTS

## Steps to execute in order

### Step 1 — Pre-flight check
Run `/analyze-schema` logic to confirm the current schema state before migrating.

### Step 2 — Generate migration (dry run)
Run the following command from the backend directory:
```
cd backend && npx prisma migrate dev --create-only --name <migration_name>
```
Use the provided $ARGUMENTS as the migration name, or `expand_ats_schema` if none provided.

### Step 3 — Audit the generated SQL
Run `/audit-migration` logic on the newly generated SQL file. If the verdict is DO NOT APPLY, stop and report the issues. If REVIEW REQUIRED, show the warnings and ask the user to confirm before proceeding.

### Step 4 — Apply migration (only if audit passed)
If the audit verdict is SAFE TO APPLY, run:
```
cd backend && npx prisma migrate dev
```
Then run:
```
cd backend && npx prisma generate
```

### Step 5 — Report
Show:
- Tables created
- Tables modified (and what changed)
- Indexes created
- Overall migration status: SUCCESS / FAILED
- Next recommended action (e.g., seed data, update domain models)

## Safety rules
- Never skip Step 3 (audit) before Step 4 (apply).
- If the database is not available, stop at Step 2 and tell the user to start Docker (`docker-compose up -d`) before retrying.
- Never use `--force` or `--skip-generate` flags.
