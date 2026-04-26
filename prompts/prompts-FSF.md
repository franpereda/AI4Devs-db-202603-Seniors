# Prompts iniciales — Ejercicio expansión de base de datos ATS

Este fichero documenta los prompts utilizados con Claude Code para completar el ejercicio de migración de base de datos, siguiendo la metodología de agentes especializados descrita en *Estrategias administración BBDD con IA.md*.

---

## Fase 1 — Diseño de la arquitectura de agentes

**Prompt al orquestador (usuario → Claude Code):**

> Tengo que realizar el siguiente ejercicio:
> "Tu misión en este ejercicio es actualizar la base de datos con las nuevas entidades que nos permitan operar el flujo completo de aplicación para diversas posiciones. Usando la IA (y los conocimientos adquiridos en este módulo) procede a convertir el ERD en formato mermaid que te proporcionamos, a un script SQL. Analiza la base de datos del código actual y el script SQL y expande la estructura de datos usando las migraciones de Prisma. Recuerda aplicar buenas prácticas, como la definición de Índices y la normalización de la base de datos, ya que el ERD proporcionado no cuenta con ello."
>
> La base de datos del proyecto es relacional PostgreSQL. En el siguiente prompt te añadiré el esquema ERD, pero antes necesito que en base a esta información crees los agentes (uno que orquestre a los demás) y skills que vayan a necesitar (como administrador de BBDD, especialista/analista en BBDD relacionales, creador índices, etc) para completar el ejercicio de una manera más profesional. Plantea la solución antes de hacer nada y yo te iré confirmando.

**Resultado:** Claude Code propuso una arquitectura con 1 agente orquestador y 5 sub-agentes especializados, más 5 skills (slash commands). El usuario confirmó la arquitectura antes de proceder.

---

## Fase 2 — Creación de agentes y skills en `.claude/`

**Prompt (usuario → Claude Code):**

> Sí, este sería el esquema ERD: [ERD en formato Mermaid]

**Resultado:** Claude Code creó los siguientes ficheros:

### Agentes (`.claude/agents/`)
- `db-orchestrator.md` — Coordina el flujo completo de migración
- `schema-analyst.md` — Audita el schema existente (FKs sin índice, tipos, normalización)
- `erd-converter.md` — Convierte entidades Mermaid a modelos Prisma con tipos PostgreSQL correctos
- `normalization-specialist.md` — Aplica 3NF, convierte campos String a enums, añade constraints de negocio
- `index-designer.md` — Propone índices B-tree en FKs y columnas de filtrado frecuente
- `migration-auditor.md` — Revisa el SQL generado clasificando operaciones como SAFE / WARNING / DANGER

### Skills (`.claude/commands/`)
- `/analyze-schema` — Auditoría de salud del schema actual
- `/audit-migration [nombre]` — Revisión de una migración SQL antes de aplicarla
- `/design-indexes` — Propuesta de índices para el schema actual
- `/normalize-schema` — Revisión 3NF del schema
- `/migrate-db [nombre]` — Flujo completo de migración orquestado

---

## Fase 3 — Análisis del schema existente

**Agente:** `schema-analyst`

**Prompt interno (orquestador → schema-analyst):**

> Lee `backend/prisma/schema.prisma` y los ficheros de migración en `backend/prisma/migrations/`. Identifica FKs sin índice, campos que deberían ser enums, violaciones de normalización y constraints faltantes.

**Hallazgos:**
- `Education.candidateId`, `WorkExperience.candidateId`, `Resume.candidateId` — FK sin `@@index` (PostgreSQL no indexa FKs automáticamente)
- Sin otros problemas de normalización en las tablas existentes

---

## Fase 4 — Conversión ERD → Prisma

**Agente:** `erd-converter`

**Prompt interno (orquestador → erd-converter):**

> Convierte el siguiente ERD Mermaid a modelos Prisma. Mapea `string`→`VarChar`, `text`→`Text`, `numeric`→`Decimal(10,2)`, `date`→`DateTime`, `boolean`→`Boolean`. Marca con `// TODO: enum` los campos String de estado/tipo/rol/resultado.

**Decisiones de mapeo:**
| ERD | Prisma |
|---|---|
| `string name/title/email` | `String @db.VarChar(n)` |
| `text description/notes` | `String @db.Text` |
| `numeric salary_min/max` | `Decimal @db.Decimal(10, 2)` |
| `date application_deadline` | `DateTime?` |
| `boolean is_active/is_visible` | `Boolean @default(...)` |
| `int score` | `Int?` (nullable, puede no haber puntuación aún) |
| `string status/role/result/employment_type` | → delegado al Normalization Specialist |

---

## Fase 5 — Normalización 3NF

**Agente:** `normalization-specialist`

**Prompt interno (orquestador → normalization-specialist):**

> Revisa el schema combinado (existente + nuevos modelos del ERD). Aplica 3NF: convierte campos String de estado/tipo a enums PostgreSQL, verifica dependencias transitivas, propone `@@unique` para constraints de negocio.

**Decisiones de normalización:**

| Modelo | Campo | Problema | Solución |
|---|---|---|---|
| `Employee` | `role: String` | Conjunto finito de valores | `enum EmployeeRole` |
| `Position` | `status: String` | Conjunto finito de valores | `enum PositionStatus` |
| `Position` | `employment_type: String` | Conjunto finito de valores | `enum EmploymentType` |
| `Application` | `status: String` | Conjunto finito de valores | `enum ApplicationStatus` |
| `Interview` | `result: String` | Conjunto finito de valores | `enum InterviewResult` |
| `Application` | `(candidateId, positionId)` | Un candidato no puede aplicar 2 veces a la misma posición | `@@unique([candidateId, positionId])` |
| `InterviewStep` | `(interviewFlowId, orderIndex)` | El orden debe ser único dentro de un flow | `@@unique([interviewFlowId, orderIndex])` |

**Enums generados:**
```prisma
enum EmployeeRole      { ADMIN, RECRUITER, INTERVIEWER, HIRING_MANAGER }
enum PositionStatus    { DRAFT, OPEN, CLOSED, CANCELLED }
enum EmploymentType    { FULL_TIME, PART_TIME, CONTRACT, INTERNSHIP, FREELANCE }
enum ApplicationStatus { PENDING, REVIEWING, INTERVIEW_SCHEDULED, REJECTED, OFFER_EXTENDED, HIRED, WITHDRAWN }
enum InterviewResult   { PENDING, PASS, FAIL, NO_SHOW }
```

---

## Fase 6 — Diseño de índices

**Agente:** `index-designer`

**Prompt interno (orquestador → index-designer):**

> Analiza el schema normalizado. Propón índices para todas las FK y para columnas de filtrado frecuente en patrones de query típicos de un ATS (posiciones por empresa, aplicaciones por candidato, entrevistas por fecha).

**Índices propuestos:**

| Modelo | Índice | Justificación |
|---|---|---|
| `Employee` | `@@index([companyId])` | FK sin índice automático |
| `InterviewStep` | `@@index([interviewTypeId])` | FK (el `interviewFlowId` ya cubierto por `@@unique`) |
| `Position` | `@@index([companyId])` | FK |
| `Position` | `@@index([interviewFlowId])` | FK |
| `Position` | `@@index([status])` | Filtro frecuente: "posiciones abiertas" |
| `Application` | `@@index([positionId])` | FK |
| `Application` | `@@index([status])` | Filtro frecuente: "candidaturas en revisión" |
| `Interview` | `@@index([applicationId])` | FK |
| `Interview` | `@@index([interviewStepId])` | FK |
| `Interview` | `@@index([employeeId])` | FK |
| `Interview` | `@@index([interviewDate])` | Range queries en dashboard |
| `Education` | `@@index([candidateId])` | FK faltante (tabla existente) |
| `WorkExperience` | `@@index([candidateId])` | FK faltante (tabla existente) |
| `Resume` | `@@index([candidateId])` | FK faltante (tabla existente) |

---

## Fase 7 — Generación de la migración

**Prompt (orquestador → CLI):**

```bash
cd backend && npx prisma migrate dev --create-only --name expand_ats_schema
```

**Resultado:** Migración generada en `backend/prisma/migrations/20260426164020_expand_ats_schema/migration.sql`

---

## Fase 8 — Auditoría de la migración

**Agente:** `migration-auditor`

**Prompt interno (orquestador → migration-auditor):**

> Lee el SQL generado en `backend/prisma/migrations/20260426164020_expand_ats_schema/migration.sql`. Clasifica cada sentencia DDL como SAFE / WARNING / DANGER. Las tablas protegidas son: `Candidate`, `Education`, `WorkExperience`, `Resume`.

**Resultado de la auditoría:**

| Operación | Cantidad | Veredicto |
|---|---|---|
| `CREATE TYPE` (enums) | 5 | SAFE |
| `CREATE TABLE` (tablas nuevas) | 8 | SAFE |
| `ALTER TABLE ADD CONSTRAINT FK` | 10 | SAFE |
| `CREATE INDEX` en tablas existentes | 3 | SAFE |
| `CREATE INDEX/UNIQUE INDEX` en tablas nuevas | 11 | SAFE |

**Veredicto final: SAFE TO APPLY — cero operaciones destructivas.**

Todas las modificaciones sobre tablas existentes son operaciones `CREATE INDEX`, que en PostgreSQL moderno no bloquean lecturas ni escrituras y no destruyen datos.

---

## Artefactos generados

| Fichero | Descripción |
|---|---|
| `backend/prisma/schema.prisma` | Schema Prisma ampliado con 8 nuevos modelos, 5 enums, 14 índices y 2 constraints únicas de negocio |
| `backend/prisma/migrations/20260426164020_expand_ats_schema/migration.sql` | SQL de migración auditado y listo para aplicar |
| `.claude/agents/db-orchestrator.md` | Definición del agente orquestador |
| `.claude/agents/schema-analyst.md` | Definición del agente analista de schema |
| `.claude/agents/erd-converter.md` | Definición del agente conversor ERD→Prisma |
| `.claude/agents/normalization-specialist.md` | Definición del agente especialista en normalización |
| `.claude/agents/index-designer.md` | Definición del agente diseñador de índices |
| `.claude/agents/migration-auditor.md` | Definición del agente auditor de migraciones |
| `.claude/commands/analyze-schema.md` | Skill `/analyze-schema` |
| `.claude/commands/audit-migration.md` | Skill `/audit-migration` |
| `.claude/commands/design-indexes.md` | Skill `/design-indexes` |
| `.claude/commands/normalize-schema.md` | Skill `/normalize-schema` |
| `.claude/commands/migrate-db.md` | Skill `/migrate-db` |
