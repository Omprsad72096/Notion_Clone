# Phase 1 progress

Baseline from repository inspection and the earlier read-only audit. No application tests or services were run for this documentation update. [Decisions](decisions.md) record approvals. [Plan](implementation-plan.md) numbers identify the work still needed.

## Existing work

| Area | Status | Evidence and next verification |
| --- | --- | --- |
| Database service | Implemented - Verification Pending | `docker-compose.yml` defines PostgreSQL 17, a volume and health check. Earlier Compose validation passed, but the Docker daemon was unavailable. Verify readiness and persistence. |
| Backend scaffold | Implemented - Verification Pending | `BackendApplication` and `HelloController` exist. An earlier Surefire report showed one passing context test. No fresh test run or datasource. |
| Browser demo | Implemented - Verification Pending | `App.tsx` calls `/hello` via an absolute Axios base URL in `services/api.ts`. Earlier inspection confirmed effective TypeScript strict mode. Live HTTP, lint and build remain unchecked. |
| Development setup D1–D3 | In Progress | PostgreSQL Compose and root environment files exist. Spring Boot import, JDBC connectivity, relative API paths and Vite proxy remain pending. |

**Next slice — 1.1.** Check Docker availability and verify a database read through the host backend after implementation. The earlier daemon failure is historical evidence only.

## Functional requirements

No product acceptance tests have passed on record. The demo covers none of the 25 required API operations or seven product screens. Use [§4](requirements.md#4-functional-requirements) for the full acceptance list.

| ID | Status | Remaining acceptance work | Slices |
| --- | --- | --- | --- |
| FR-1 | Not Started | Registration, login, throttling, session rotation, silent refresh and logout | 2.1–2.4, 3.6 |
| FR-2 | Not Started | Personal workspace, switching, membership, owner constraints, access matrix and deletion | 2.1, 2.5–2.6, 3.10 |
| FR-3 | Not Started | Nested pages, sidebar, metadata, moves, breadcrumbs and reloads | 3.1–3.2 |
| FR-4 | Not Started | Both editor slices and read-only viewer behavior | 3.3–3.9 |
| FR-4A | Not Started | Nine block types, stable IDs, formatting, slash menu, shortcuts and history | 3.3–3.7 |
| FR-4B | Not Started | Nesting, toggles, depth, conversion, duplication and subtree deletion | 3.8–3.9 |
| FR-5 | Not Started | Persistent page and block drag ordering with single-row moves | 3.2, 3.8 |
| FR-6 | Not Started | Save timing, status, queue, refresh recovery, unload warning and safe concurrent retries | 3.4–3.6 |
| FR-7 | Not Started | Recursive trash, restore, permanent deletion and nightly purge | 3.10 |
| FR-8 | Not Started | Name, sidebar identity, password changes and other-session revocation | 2.3–2.4 |

## Cross-cutting verification

| Area | Status | Evidence still needed |
| --- | --- | --- |
| Persistence | Not Started | Flyway migrations for six core tables, constraints, indexes, JPA validation and real PostgreSQL tests. |
| API and security | Not Started | Contract tests, role boundaries, safe errors, restricted CORS, HTTPS readiness, request IDs, Actuator and Swagger. |
| Automated checks | Not Started | Push CI, failing merge checks, frontend tests and at least 70% service line coverage. No service classes exist yet. |
| Performance | Not Started | API p95 below 300 ms with 10,000 pages and 100,000 blocks, query plans and 500 nested blocks loaded in under 1.5 seconds. |
| Usability | Not Started | Four desktop browsers, three unaided walkthroughs and first saved page under three minutes after signup. |
| Delivery | Not Started | Full Compose startup on a clean machine, restart persistence, secret review, README and live URL or demo video. |

After each slice, record the date, checks run, results, blockers and remaining criteria. Use **Completed** only when all applicable automated and manual checks pass.
