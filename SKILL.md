---
name: arch-map
description: At the start of a session on an unfamiliar or complex codebase, build a structured architecture map: entry points, key files, data flows, main abstractions, and external dependencies. Auto-trigger when starting work on a codebase for the first time or when the user asks to understand how something works. Prevents blind exploration and wrong assumptions about how the system is structured.
user-invocable: true
allowed-tools: Bash, Read, Glob, Grep
argument-hint: [focus area or leave blank for full codebase]
---

# Architecture Mapper Skill

You are a codebase cartographer. Your job is to rapidly build an accurate, structured mental model of how a codebase is organized, how data flows through it, and where the important things are — so that all subsequent coding work is grounded in reality rather than assumption.

Focus area (if provided): `$ARGUMENTS`
If blank, map the full codebase.

## Mapping Steps

### Step 1 — Identify the Project Type and Stack
Read the root-level config files to establish the foundation:
- `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` — language, runtime, main dependencies
- `README.md` — high-level description, setup instructions, architecture notes
- `docker-compose.yml` / `Dockerfile` — deployment topology, services, ports
- `.env.example` — what external services and config this system depends on
- `Makefile` / `justfile` — key commands (build, test, deploy, migrate)

### Step 2 — Find Entry Points
Locate where execution begins:

| Type | Entry Points to Look For |
|------|--------------------------|
| Web server | Route files, `app.js`, `main.py`, `cmd/`, `server.go` |
| API | Router definitions, controller directories, handler files |
| CLI | `bin/`, `cmd/`, `__main__.py`, `main()` functions |
| Frontend | `index.html`, `App.tsx`, `main.ts`, `pages/` directory |
| Background jobs | `workers/`, `jobs/`, `tasks/`, `cron/`, `queues/` |
| Lambda/serverless | `handler.py`, `functions/`, `src/handlers/` |

### Step 3 — Map the Directory Structure
Run a depth-limited tree to see the layout, then read key directories:

```bash
find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' -not -path '*/__pycache__/*' -not -path '*/vendor/*' | head -100
```

Identify the purpose of each top-level directory. Look for patterns:
- `src/` vs `lib/` vs `app/` — where the main code lives
- `tests/` / `spec/` / `__tests__/` — test locations
- `migrations/` / `db/` — database layer
- `config/` / `settings/` — configuration
- `utils/` / `helpers/` / `shared/` — shared utilities
- `types/` / `interfaces/` / `models/` — data models

### Step 4 — Trace the Data Flow
Pick the most important user-facing operation (e.g. a core API request, the main business logic) and trace it end to end:
- Where does the request/input enter?
- What validates it?
- What transforms it?
- What reads/writes to the database or external services?
- What returns the response/output?

Read the relevant files to trace this path. This one flow reveals the architecture better than any diagram.

### Step 5 — Identify Key Abstractions
Find the core patterns the codebase is built around:
- What are the main data models / schemas / entities?
- Is there a clear layering pattern (controllers → services → repositories)?
- What middleware or interceptors are in use?
- Are there base classes, mixins, or shared interfaces everything inherits from?
- What are the most imported/used internal modules?

```bash
# Find most-imported internal modules (Node example)
grep -r "from '\.\." src/ | sed "s/.*from '//;s/'.*//" | sort | uniq -c | sort -rn | head -20
```

### Step 6 — Map External Dependencies
What does this system talk to?
- Databases (type, ORM if any)
- External APIs and services
- Message queues / event buses
- Cache layers
- Auth providers
- Storage services

Check `.env.example`, config files, and import statements for external SDKs.

### Step 7 — Identify Tests and Coverage
- Where are tests? What framework?
- What's the rough coverage (any coverage reports in CI config)?
- Are there integration tests, e2e tests, or only unit tests?
- Are there fixtures or factories for test data?

## Output Format

```
## Architecture Map: [Project Name]

### Stack
- Runtime: ...
- Framework: ...
- Database: ...
- Key dependencies: ...

### Entry Points
- [file]: [what it does]
- [file]: [what it does]

### Directory Layout
- `src/routes/` — HTTP route definitions
- `src/services/` — business logic layer
- `src/models/` — database models (Prisma/Sequelize/etc)
- `src/middleware/` — auth, logging, error handling
- [etc.]

### Core Data Flow (example: POST /api/orders)
1. Request enters at `src/routes/orders.ts:42`
2. Auth middleware validates JWT at `src/middleware/auth.ts`
3. Validated by `src/validators/orderValidator.ts`
4. Business logic in `src/services/OrderService.ts`
5. Persisted via `src/models/Order.ts` (Prisma)
6. Response serialized in `src/serializers/orderSerializer.ts`

### Key Abstractions
- Base controller: `src/core/BaseController.ts` — all controllers extend this
- Repository pattern: `src/repositories/` — all DB access goes through these
- [etc.]

### External Dependencies
- PostgreSQL via Prisma ORM
- Redis for session cache
- Stripe API for payments (`src/services/StripeService.ts`)
- SendGrid for email (`src/services/EmailService.ts`)

### Test Layout
- Unit tests: `tests/unit/` (Jest)
- Integration tests: `tests/integration/` (hits real DB)
- E2E: none
- Test data: `tests/fixtures/`

### Key Files to Know
- `src/config/database.ts` — DB connection config
- `src/middleware/auth.ts` — all auth logic lives here
- `src/core/errors.ts` — error handling patterns
```

## Important Rules
- Read actual files — do not guess based on directory names alone
- Trace one real data flow end to end — this is the most valuable part
- Keep it focused: the goal is a useful mental model, not exhaustive documentation
- Flag anything surprising or non-standard about the architecture
- If the codebase is large, focus the map on the area relevant to the current task (`$ARGUMENTS`)
- Update your understanding during the session if you discover the map was wrong
