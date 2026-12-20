# AGENTS.md

## 1. Project Overview & Source of Truth
- **Project:** Collaborative Notion-like workspace (`Notion_Clone`) built as a modular monolith.
- **Primary Spec:** Always read `docs/requirements.md` before planning or writing code. All implementations must strictly satisfy the acceptance criteria in Section 4 (`FR-1` to `FR-8`), non-functional requirements in Section 5, API/schema contracts in Section 6, screen flows in Section 7, and delivery criteria in Section 8. Flag conflicts and propose resolutions before implementing affected work.
- **Scope Boundary:** Implement Phase 1 requirements only. Do **not** add out-of-scope Phase 2 features (WebSockets/STOMP, Yjs/CRDTs, Redis, MinIO/S3, RabbitMQ/Kafka, OAuth2/Google login, public page links, full-text search, or AI features) during Phase 1 unless explicitly instructed.

---

## 2. Repository Layout & Locked Tech Stack
- `AGENTS.md` — Standing repository instructions (this file)
- `docker-compose.yml` — Local PostgreSQL, backend, and frontend services
- `docs/requirements.md` — Phase 1 client brief and technical specification
- `docs/architecture.md` — System design and module boundaries
- `docs/implementation-plan.md` — Feature order, dependencies and verification gates
- `docs/decisions.md` — Significant design decisions and trade-offs
- `docs/progress.md` — Requirement status and verification evidence
- `README.md` — Developer setup, usage and project overview
- `backend/` — Spring Boot (Maven), base package: `com.om.backend`
- `frontend/` — React + TypeScript (Vite)

### Locked Backend Stack (`backend/`)
- **Runtime & Framework:** Java 21 target (local JDK 25), Spring Boot 4.2.x, Maven (`./mvnw`).
- **Core Libraries:** Spring Web, Spring Security (stateless JWT + refresh-token rotation), Spring Data JPA, PostgreSQL driver, Flyway, Bean Validation (`jakarta.validation`), Lombok, `springdoc-openapi`, Spring Boot Actuator.
- **Database:** PostgreSQL (`jsonb` for block content; text fractional indexing for `position`).
- **Testing:** JUnit Jupiter, Mockito, Spring Security Test, Testcontainers with real PostgreSQL. Check versions and coordinates against the Maven build before adding dependencies.

### Locked Frontend Stack (`frontend/`)
- **Runtime & Framework:** React 19, TypeScript (strict mode), Vite.
- **Styling & UI:** Tailwind CSS v4 (`@tailwindcss/vite` plugin with `@import "tailwindcss";` in `src/index.css` — do not create a legacy `tailwind.config.js`).
- **State & Networking:** TanStack Query (server state/caching), Zustand (client UI state), Axios (HTTP client + silent 401 refresh interceptor), React Router (`react-router-dom`).
- **Editor:** TipTap (ProseMirror) with extensions for Paragraph (bold, italic, underline, strikethrough, inline code, links), Heading (H1–H3), To-do (`TaskList`/`TaskItem`), Bulleted list item, Numbered list item, Toggle list, Code block (with language selector), Image (URL + optional caption), Horizontal rule (divider), `/` slash command menu, Markdown input shortcuts, and Undo/Redo.

---

## 3. Backend Architecture & Coding Rules (`backend/`)
1. **Feature-Based Package Structure (`com.om.backend`):**
   - `auth/` — Registration, login, JWT generation/validation, refresh-token rotation & revocation, IP login rate limiter.
   - `user/` — User entity, profile (`GET /me`, `PATCH /me`), password change (`POST /me/password`).
   - `workspace/` — Workspaces, membership, roles (`OWNER`, `EDITOR`, `VIEWER`), member invitations/role updates/removals.
   - `page/` — Hierarchical pages, page tree retrieval, fractional-index sibling reordering, breadcrumb path, soft delete/trash/restore, scheduled 30-day permanent purge.
   - `block/` — Page blocks (`jsonb` content, fractional-index `position`), batch idempotent `PUT /pages/{id}/blocks`.
   - `common/` — Security configuration, `@RestControllerAdvice` global exception handler, standard API error DTO, request-ID logging filter, pagination helpers, fractional-indexing utility.
2. **Layer Separation:**
   - Keep `@RestController` thin (HTTP mapping and `@Valid` input binding only). Put all business logic, ownership invariants, and permission checks inside `@Service` classes.
   - Never expose JPA entities in controller request or response bodies; use dedicated Java `record` DTOs.
3. **Database & Flyway Rules:**
   - Set `spring.jpa.hibernate.ddl-auto=validate` across all profiles.
   - Manage all schema changes exclusively via sequential Flyway migrations (`src/main/resources/db/migration/V1__*.sql`, `V2__*.sql`, etc.). Never modify an already-applied migration.
   - Enforce foreign keys, unique constraints, and indexes (`pages(workspace_id, parent_id)` and `blocks(page_id, parent_block_id, position)`) in SQL migrations.
4. **Security & Authorization Invariants:**
   - Passwords must be BCrypt-hashed and never logged.
   - Refresh tokens must be hashed before DB storage, rotated on every `/api/auth/refresh` call, and revoked for the current session on logout. On password change, revoke all other sessions per FR-8.
   - Login failures must return a generic `"Invalid credentials"` message and enforce IP rate limiting (block for 15 minutes after 5 failed attempts in 10 minutes).
   - Create the personal workspace and its OWNER membership atomically with registration. Every workspace must have exactly one OWNER matching `workspaces.owner_id`. Prevent owner reassignment, removal, departure and demotion. Follow Section 2 of `docs/requirements.md` for member permissions and FR-2 for permanent workspace deletion.
   - Enforce workspace membership and role permissions on the server for every workspace, page, and block endpoint.
   - Return `404 Not Found` (not `403`) when a user requests a workspace or resource they are not a member of, so resource existence is not leaked; return `403 Forbidden` when a workspace member lacks the required role (e.g., `VIEWER` attempting to edit).
5. **Error Handling & Observability:**
   - Return one consistent JSON error structure for all error responses (`400`, `401`, `403`, `404`, `409`, `429`, `500`): `status`, `code`, `message`, `timestamp`, and `fieldErrors`. Never leak stack traces.
   - Include a request correlation ID in request logs and expose `/actuator/health` and `/actuator/metrics`.
6. **Performance:**
   - Avoid N+1 queries (use `JOIN FETCH`, `@EntityGraph`, or single-query tree fetches).
   - Ensure reordering a block or sibling page updates only the moved row's `position` string. Reparenting updates the parent and position on that row. Reject cycles and invalid cross-workspace page or cross-page block references.

---

## 4. Frontend Architecture & Coding Rules (`frontend/`)
1. **Directory Structure (`frontend/src/`):**
   - `types/` — TypeScript interfaces mirroring backend API DTOs and block schemas.
   - `services/` — Axios instance (`api.ts`) with Bearer token attachment, single-flight silent 401 refresh-token queue, and domain API modules (`authApi.ts`, `workspaceApi.ts`, `pageApi.ts`, `blockApi.ts`).
   - `stores/` — Zustand stores for active workspace, sidebar expanded/collapsed tree state (persisted in `localStorage`), and save status (`"Saved"`, `"Saving..."`, `"Offline, will retry"`).
   - `hooks/` — TanStack Query hooks and debounced auto-save / offline retry queue hooks.
   - `components/` — Reusable UI components (AppShell, Sidebar, PageTree, Breadcrumb, TipTapBlockEditor, SlashMenu, Modals).
   - `pages/` — Route screens (`/register`, `/login`, `/w/:workspaceId`, `/w/:workspaceId/p/:pageId`, `/w/:workspaceId/trash`, `/w/:workspaceId/settings`, `/profile`).
2. **Auto-Save & Resilience Rules (`FR-6`):**
   - Trigger block saves 1 second after typing stops (no manual Save button).
   - Give every new block a stable browser-generated UUID. Preserve IDs across retries. Duplicate a subtree with fresh IDs for every copy.
   - Follow FR-4A and FR-4B for shortcuts, allowed parents, conversion, deletion and the eight-level limit, including the depth of moved subtrees. Remember toggle state per user in the browser.
   - Queue edits in order while offline and flush automatically when connectivity returns.
   - Preserve pending edits during token refresh. Retry the same batch after a successful refresh. Distinguish rejected refreshes from transient network failures.
   - Enforce idempotency on the server. The last accepted new edit wins across tabs. An older retry must never overwrite a newer accepted edit. Document and test the chosen ordering and retry rules.
   - Attach a `beforeunload` browser warning whenever unsent edits exist.
   - Render read-only mode (no cursor, slash menu, or drag handles) when the user's workspace role is `VIEWER`.

---

## 5. Development Workflow & Verification Gates
1. **Plan Before Coding:** For every feature slice, inspect the codebase and `docs/requirements.md` first, propose the exact files, migrations, endpoints/components, and tests, and wait for approval before proceeding. Plan approval alone does not authorize code changes.
2. **Mandatory Backend Verification:** After backend implementation changes, run `cd backend && ./mvnw test`. All JUnit/Mockito unit tests and Testcontainers PostgreSQL integration tests must pass.
3. **Mandatory Frontend Verification:** After frontend implementation changes, run `cd frontend && npm run lint && npm run build`. Zero TypeScript or ESLint errors are permitted.
4. **Guardrails:**
   - Never commit `.env` files, credentials, JWT secrets, or API keys. Keep secrets in environment variables with safe defaults/placeholders in `.env.example`.
   - List any new Maven or npm dependencies in the plan before installing them.
   - Do not modify or reformat files outside the scope of the current task.

## 6. Documentation and Progress

- Treat the repository layout as a target. Inspect actual files before claiming that a feature, dependency or service exists.
- Read relevant architecture, implementation plan, decisions and progress documents when available. Do not create missing documents unless the task calls for them.
- For a documentation-only request, edit only the requested documents. Check them against the requirements and repository. Application tests and builds are unnecessary unless requested.
- Keep proposed designs, approved decisions and implemented behavior clearly distinguished. Never change `docs/requirements.md` without explicit approval.
- After implementation, update `docs/progress.md` when available. Track the requirement ID, status, verification evidence and remaining acceptance criteria.
- Use Not Started, In Progress, Implemented - Verification Pending, Completed or Blocked. Mark a requirement Completed only after every acceptance criterion passes, including applicable manual checks.
- Keep existing architecture, implementation plan and README documents current when the design, dependencies, sequence, setup or supported behavior changes. Record significant decisions, alternatives and trade-offs in `docs/decisions.md`. Respect narrower file limits in the user's request and flag deferred updates.

## 7. Implementation and Learning

- Work on one approved feature slice at a time. Explain important choices and trade-offs in plain language. Prefer simple designs that meet Phase 1 requirements.
- Ensure changed behavior is covered by appropriate tests. Include failure paths and role boundaries where relevant. Maintain at least 70% line coverage on service classes. CI must run tests on every push.
- For full-stack changes, run both verification gates in Section 5. Report failures and skipped checks accurately, including any environmental blockers.
- After implementation, summarize what changed, the files involved, how it works, key concepts, verification results, manual checks and remaining work.
- Default to hands-on learning. The developer writes application code, configuration and tests unless explicitly delegated. Follow Section 6 for documentation.
- Guide the developer one task at a time. Explain concepts, implementation steps and acceptance criteria. Prefer hints and pseudocode before complete solutions.
- Review developer-written code for correctness, security, performance and maintainability. Explain issues before suggesting fixes. Connect concepts to interview preparation when relevant.

## 8. Git Workflow

- Follow GitHub Flow. Use a dedicated branch for each feature or independent task, created from the latest `main`.
- Check the current branch and working tree before implementation. Flag branch mismatches and preserve unrelated changes.
- Use branch prefixes such as `feature/`, `fix/`, `chore/`, `docs/`, `refactor/`, `perf/` and `ci/`.
- Suggest Conventional Commit messages and pull request descriptions when requested.
- The developer handles Git operations. Do not perform Git write operations without explicit authorization.
- Before recommending a merge, review changes, applicable acceptance criteria, verification results and documentation. Report any outstanding checks.
