# Phase 1 implementation plan

Proposed order for the four gates in [requirements §8](requirements.md#8-deliverables-milestones-and-definition-of-done). Follow [D1–D3](decisions.md) and the locked stack. Resolve each open choice when its slice starts. Examples in [architecture](architecture.md) remain proposals.

Work through one slice at a time. Before coding, propose the exact files, dependencies, migrations, endpoints, components and tests for approval. The developer writes code and tests unless explicitly delegated. Record results in [progress](progress.md).

## Stage 1 — Database and infrastructure

| Slice | Work and decisions due | Proof |
| --- | --- | --- |
| 1.1 Database connection | Connect host Spring Boot to Docker PostgreSQL via JDBC and explicit root `.env` import. Confirm launch directory and missing-setting behavior. | Read a value from PostgreSQL through the backend. Verify failure with invalid settings without logging secrets. |
| 1.2 Persistence tests | Wire JPA, Flyway, schema validation and isolated PostgreSQL Testcontainers. Add domain migrations with their features. | Start against a clean test database without local credentials. Verify migration and mismatch detection with the first entity. |
| 1.3 CI | Run tests on every push. Decide coverage tooling and merge checks. | Demonstrate a failing check blocks a merge. Enforce 70% service line coverage as services appear. |
| 1.4 Shared API | Add DTO validation, common errors, request IDs, Actuator and springdoc. Decide access policy for metrics, health and Swagger. | Exercise invalid requests, safe errors and operational access. |
| 1.5 Browser connection | Switch Axios to relative `/api` and configure Vite forwarding before retiring the demo. | Follow `/api/hello` through Vite to Spring Boot in the browser. |
| 1.6 Frontend foundation | Add Tailwind v4, routing, Query and Zustand. Decide component and browser testing tools. | Render a route, test a component and run frontend checks in CI. |

**Gate 1.** Demonstrate both connections, isolated database tests and passing checks on push.

## Stage 2 — Identity and workspaces

| Slice | Work and decisions due | Proof |
| --- | --- | --- |
| 2.1 Registration · FR-1/2 | Migrate users, workspaces and memberships. Decide owner consistency enforcement. Register with BCrypt and create the personal workspace atomically. | Test duplicate email, rollback, exactly one matching owner and schema validation. |
| 2.2 Login · FR-1 | Implement JWT authentication and login throttling. Decide JWT library, trusted IP source and limiter storage. Retire the demo. | Test generic failures, lockout timing, token expiry and protected endpoint errors. |
| 2.3 Sessions · FR-1 | Migrate hashed refresh tokens. Decide storage, transport, rotation races, session identity, revocation timing and cleanup. | Test rotation, replay, concurrent refresh and current-session logout. |
| 2.4 Account screens · FR-1/8 | Wire register, login, silent refresh, profile and password changes. | Reach the personal workspace, replay failed requests once and revoke other sessions on password change. |
| 2.5 Workspace access · FR-2 | Build workspace creation, switching, member listing and reusable access checks. | Test different roles per workspace, outsider 404 and insufficient-role 403. |
| 2.6 Settings · FR-2 | Add invitations, role changes, removal, leaving, rename and confirmed permanent deletion. | Exercise the role matrix and owner protections. Extend deletion tests when content exists. |

**Gate 2.** Walk through signup, session renewal, profile changes and workspace management with owner, editor, viewer and outsider accounts.

## Stage 3 — Pages, editing and recovery

| Slice | Work and decisions due | Proof |
| --- | --- | --- |
| 3.1 Page tree · FR-3 | Migrate pages. Decide parent constraints and fractional ordering. Add creation, metadata, sidebar, breadcrumbs and deep links. | Reload a nested URL and verify titles, icons, remembered branches and workspace isolation. |
| 3.2 Page moves · FR-3/5 | Decide drag interaction, locking and position collisions. Reorder and reparent pages. | Test cycles and conflicting moves. Confirm one moved row and persistent order. |
| 3.3 Block model · FR-4A | Decide TipTap mapping, JSONB schema, URL validation, parent constraints and complete snapshot retrieval. Migrate blocks and implement reads. | Round-trip content and IDs through a flat block response. Reject cross-page references. |
| 3.4 Batch writes · FR-6 | Agree on the PUT contract, request identity, revision storage, retention and stale-edit rules before adding metadata. | Test atomic rollback, duplicate requests, lost acknowledgements and newer accepted edits across tabs. |
| 3.5 First saved paragraph · FR-4A/6 | Connect TipTap to batch writes with stable UUIDs, debounce, status and unload warning. | Pause for one second, verify persistence within two seconds online and reload. Deny viewer writes. |
| 3.6 Recovery · FR-6 | Decide queue storage, retry timing, account isolation and conflict recovery. Integrate silent refresh. | Disconnect, edit and reconnect. Verify ordered replay, rejected versus transient refresh and two-tab safety. |
| 3.7 Complete FR-4A | Select extensions and finish all nine types, formatting, menus, shortcuts and undo/redo. | Save and reload each type. Check keyboard behavior on macOS and Windows and viewer restrictions. |
| 3.8 Nesting · FR-4B/5 | Add indentation, toggle state, depth styling and block drag operations. | Test allowed parents, eight-level subtree limits, cycles, drop indicators and one-row moves. |
| 3.9 Block actions · FR-4B | Add action menu, conversion, duplication and subtree deletion. | Automate formatting, child promotion, fresh descendant IDs and cascading deletes. |
| 3.10 Trash · FR-7 | Decide independent descendant restoration and purge scheduling. Implement trash, restore and confirmed permanent deletion. | Test root fallback, owner restrictions, nightly 30-day boundary and workspace deletion including trashed content. |

**Gate 3.** Complete FR-4A end to end before starting FR-4B. Demonstrate all seven screens, reload persistence, recovery and role boundaries.

## Stage 4 — Delivery

1. **4.1 Full Compose.** Add application Dockerfiles and services. Decide deployed routing and HTTPS configuration. Verify clean startup, deep links and restart persistence.
2. **4.2 Acceptance.** Decide load-test tooling. Verify [§5](requirements.md#5-non-functional-requirements) performance, query plans, security, desktop browsers and three unaided user walkthroughs.
3. **4.3 Handoff.** Finish README setup, diagram, API summary, screenshots and Swagger. Choose the live URL or two-minute demo.

**Gate 4.** Record evidence for every acceptance criterion and the complete §8 checklist before sign-off.

## Checks for every slice

Run `./mvnw test` from `backend/` for backend changes and `npm run lint && npm run build` from `frontend/` for frontend changes. Run both for full-stack work, plus applicable automated and manual checks. Record failures and skipped checks explicitly.
