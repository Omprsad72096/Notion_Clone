# Notion_Clone Phase 1 architecture

**Status — Phase 1 target.** [Requirements](requirements.md) §§2–8 and [AGENTS.md](../AGENTS.md) govern the design. Only the three local development choices in [decisions](decisions.md) have been approved beyond those rules. Resolve proposals and open questions in the relevant [implementation slice](implementation-plan.md).

## What exists today

- `frontend/src/App.tsx` uses the Axios client in `frontend/src/services/api.ts` to request `GET /api/hello`. React Router is installed but no product routes are wired.
- `backend/src/main/java/com/om/backend/controller/HelloController.java` returns static JSON and allows the local Vite origin. Spring Boot has a context smoke test. Its properties file only names the application.
- `docker-compose.yml` defines PostgreSQL 17, a health check and a named volume. There is no backend datasource, migration, business API or full-stack Compose setup yet.

This baseline comes from source inspection. It makes no claim about running services or passing acceptance tests. Everything below is the Phase 1 target.

## 1. System overview

The browser handles editing and temporary network interruptions. One Spring Boot application checks permissions and commits changes to one PostgreSQL database. Collaboration in Phase 1 means shared workspace access with one active editor at a time. Concurrent tabs still need safe saves.

```mermaid
flowchart TD
    subgraph Browser
        UI["React routes and TipTap editor"]
        State["TanStack Query and Zustand"]
        Queue["Pending edits in browser storage"]
        HTTP["Axios client"]
        UI <--> State
        UI --> Queue
        Queue --> HTTP
        State <--> HTTP
    end
    subgraph Backend["One Spring Boot application"]
        API["Spring Security and REST controllers"]
        Services["Feature services and transactions"]
        Data["Spring Data JPA repositories"]
        Job["Nightly trash purge"]
        API --> Services --> Data
        Job --> Services
    end
    HTTP <-->|"Relative /api requests"| Proxy["Vite proxy in development"]
    Proxy <-->|"REST JSON under /api"| API
    Data <--> DB[("PostgreSQL 17")]
    Flyway["Flyway at backend startup"] --> DB
```

For example, opening a bookmarked page loads the workspace tree and the page's blocks. The backend checks membership on both requests. React builds the breadcrumb from the tree and reconstructs the editor from the flat block response. Typing updates the editor immediately while a separate save process sends pending changes.

## 2. Backend modules

Use Java 21 as the target, Spring Boot 4.2.x and the Maven wrapper. A **modular monolith** keeps related code together by feature while deploying one application. Modules call each other's services inside the same process. Registration can therefore commit changes across three modules in one database transaction.

| Package under `com.om.backend` | Responsibility |
| --- | --- |
| `auth` | Coordinate registration, authenticate credentials, issue and validate JWTs, rotate and revoke refresh tokens, limit failed logins by IP. |
| `user` | Own user records, profile reads and edits, and password changes. Coordinate session revocation with `auth`. |
| `workspace` | Create workspaces, maintain owner and member rules, resolve access for other modules and handle permanent workspace deletion. |
| `page` | Manage page metadata, tree reads, moves, trash, restore and the nightly purge. Resolve a page's actual workspace for block operations. |
| `block` | Validate block content and trees, load ordered blocks and apply retry-safe batches. |
| `common` | Share security configuration, error handling, request IDs, pagination and fractional position utilities. Keep feature rules in their owning modules. |

Each request follows **controller → service → repository**. Controllers bind HTTP inputs to Java record DTOs and apply Jakarta Bean Validation with `@Valid`. A DTO describes the data crossing the API boundary. JPA entities stay internal. Services enforce permissions, business rules and transaction boundaries. Repositories perform database queries.

Follow the method and path inventory in [§6](requirements.md#6-api-contract-and-data-model). Return 200 for reads and updates, 201 for creates and 204 for deletes. Paginate growing lists with `?page=0&size=50`. Return the workspace page tree whole. Publish the API through springdoc-openapi and Swagger UI.

## 3. Frontend and state

Use React 19, strict TypeScript, Vite and Tailwind CSS v4 through `@tailwindcss/vite` and `@import "tailwindcss";` in `src/index.css`.

React Router maps `/register`, `/login` and `/profile` to screens in `src/pages/`. The workspace shell at `/w/:workspaceId` shares a sidebar and user menu with its `p/:pageId`, `trash` and `settings` routes. Show the user's name in the sidebar. Support direct reloads and provide loading, empty and failure states on every screen.

| Owner | What it manages |
| --- | --- |
| `src/types/` and `src/services/` | API DTOs, block content types, shared Axios configuration and domain requests. |
| TanStack Query in `src/hooks/` | Server snapshots of profiles, workspaces, members, trees, trash and blocks. Scope cache keys to the relevant user and resources. |
| Zustand in `src/stores/` | Active workspace, expanded branches and save status. Use the URL to restore the active workspace on reload. |
| `src/components/` and TipTap | Reusable shell, tree, breadcrumb, dialogs, editor, slash menu, selection and page-local undo history. |
| Browser storage and save hooks | Remember tree expansion in localStorage and toggle state per user. Keep pending batches separate from cached server data. |

An incoming query response must preserve unsent local edits. After a successful save, update the cached snapshot without replacing newer typing. On account changes, isolate queued work and clear the previous user's cached data.

**Proposed editor design — open.** Use one TipTap/ProseMirror document per open page for shared selection and undo history. Map each logical block to one stable UUID. Translate editor-specific wrappers into the API's flat block records. Test the mapping in both directions before building nesting. A viewer gets a read-only rendering without a caret, shortcuts, slash menu or editing handles.

## 4. Database relationships

Use sequential Flyway migrations under `backend/src/main/resources/db/migration/`. Never edit an applied migration. Set `spring.jpa.hibernate.ddl-auto=validate` in every profile so Hibernate checks its mappings against the migrated schema.

| Table | Relationships and constraints |
| --- | --- |
| `users` | UUID primary key, unique email, name, BCrypt password hash and creation time. |
| `refresh_tokens` | Many tokens may reference one user. Store the token hash, expiry and revocation state. |
| `workspaces` | Each workspace references exactly one user through `owner_id`. A user may own several workspaces. |
| `workspace_members` | Joins users to workspaces. Composite primary key `(workspace_id, user_id)` allows one role per user per workspace. |
| `pages` | Each page references a workspace, creator and optional parent page in that workspace. Store title, icon, position, deletion flags and timestamps. Index `(workspace_id, parent_id)`. |
| `blocks` | Each block references a page and optional parent block on that page. Store type, JSONB content, position and timestamps. Index `(page_id, parent_block_id, position)`. Use `ON DELETE CASCADE` for child blocks. |

Enforce foreign keys, unique constraints and allowed roles in SQL. Proposed composite foreign keys include the workspace or page ID alongside the parent ID to prevent links between unrelated trees. Services also reject cycles.

`workspaces.owner_id` is authoritative. The matching membership must be the only `OWNER`. A unique partial index on owner memberships can prevent a second owner. It cannot guarantee that the first owner exists or matches. **Open:** choose how to enforce that final check at transaction commit, for example with a deferred PostgreSQL constraint trigger.

## 5. Authentication and authorization · FR-1, FR-2, FR-8

1. **Register.** Validate name, unique valid email and a password of at least eight characters containing a letter and a digit. Hash it with BCrypt. Create the user, personal workspace and owner membership in one transaction. Any failure rolls back all three. Establish a session and open the personal workspace.
2. **Log in.** Return the same `Invalid credentials` message for either incorrect field. After five failed attempts from one IP in ten minutes, block further attempts for fifteen minutes. Issue a 15-minute access JWT and a seven-day refresh token.
3. **Authenticate.** Only register, login and refresh are exempt from Bearer authentication under `/api`. Spring Security validates the JWT on each protected request. Services look up current membership using the resource's actual workspace.
4. **Refresh.** On an expired access token, Axios starts one refresh request and holds other failed requests. The server atomically invalidates the old refresh token and stores the replacement hash. Replay waiting requests once with the new access token. Avoid refreshing the refresh request itself.
5. **End sessions.** Logout revokes the current session's refresh token. Changing the password through `POST /api/me/password` revokes all other sessions' refresh tokens. `GET` and `PATCH /api/me` read and update the profile.

**Open:** agree on refresh-token transport, session identity across rotations and simultaneous refreshes from different tabs. An in-memory access token and HttpOnly refresh cookie reduce JavaScript access to long-lived credentials but require cookie and CSRF protections. Revoking refresh tokens alone leaves existing access JWTs valid until expiry.

### Workspace permissions

| Action | Owner | Editor | Viewer |
| --- | --- | --- | --- |
| Read pages, blocks and member roles | Yes | Yes | Yes |
| Create, edit and move content, trash or restore pages | Yes | Yes | No |
| Permanently delete trashed pages | Yes | No | No |
| Manage members, rename or delete workspace | Yes | No | No |
| Leave workspace | No | Yes | Yes |

Owners invite existing users by email as editor or viewer. No invitation or role update can assign ownership. Prevent owner transfer, removal, departure and demotion. Confirm permanent workspace deletion in the UI and atomically remove all memberships, pages including trash, and blocks.

Return **401** for missing or invalid authentication, **404** for an outsider or missing resource, and **403** for a member with insufficient permissions. Apply these checks even when the UI hides an action.

## 6. Hierarchies, editing and ordering · FR-3 to FR-5, FR-7

### Pages and trash

Fetch the active tree in one workspace query and assemble it using parent IDs. This avoids an extra query for each page. A null parent means a root page. Support unlimited page depth, untitled new pages, titles up to 200 characters and optional emoji icons. Reflect renames immediately in the sidebar and make breadcrumb entries clickable.

Reject moves into the same page, its descendants or another workspace. Serialize conflicting structural changes and validate against the current tree inside the transaction so two simultaneous moves cannot create a cycle.

Soft deletion marks a page and its descendants with deletion dates. Show those dates in Trash. Restore a subpage at the root if its parent remains trashed. Owners must confirm permanent deletion. A nightly job permanently removes pages trashed for more than 30 days. **Open:** define how to preserve independently trashed descendants when restoring a parent.

### Blocks

**FR-4A comes first.** Support paragraphs with inline formatting and links, headings H1–H3, to-dos, bulleted items, numbered items, toggles, code with language selection, URL images with optional captions and dividers. Store rich content in JSONB. Compute list numbering when rendering. Implement the filtered slash menu, Enter and Backspace behavior, Markdown rules, keyboard shortcuts and page-local undo/redo from §4. Prevent browser defaults for handled shortcuts and check macOS and Windows behavior.

**FR-4B adds nesting and conversion.** Only paragraphs, to-dos, bulleted items, numbered items and toggles accept children. Tab nests under the preceding eligible sibling when directly above. Shift+Tab moves the block just after its former parent. Reject cycles, cross-page links and moves that push any descendant past level eight. Invalid indentation is a no-op. Show clear feedback for invalid drops.

Move a subtree by moving its root. Duplicate it immediately below with fresh UUIDs for every copy and remap the parent links. Deleting a block cascades to descendants. Preserve text and formatting during compatible conversions, strip formatting for code and promote children in order when converting to a heading or code. Images and dividers stay outside text conversions. Render depth-dependent list markers and remember toggle visibility locally.

### Sibling order

Both trees use text fractional positions. Between `a0` and `a1`, a new position can be `a0V`. Dragging shows a drop line. Reordering writes only the moved row's position. Reparenting also changes its parent ID. Descendant links remain intact.

**Proposed:** generate positions on the server under a lock for the affected tree, with matching text ordering in Java and PostgreSQL. Test concurrent drops into the same gap. Return blocks as a flat list with `parentBlockId` and `position`. **Open:** choose the position algorithm and decide how a complete editor snapshot fits the general pagination rule.

## 7. Auto-save and recovery · FR-6

### Browser behavior

1. Assign a browser-generated UUID to each new block. Keep that ID across retries. Track unsent changes immediately and attach a `beforeunload` warning while work is pending.
2. One second after typing stops, send changes through `PUT /api/pages/{id}/blocks`. There is no Save button. Show `Saving...`. Aim for persistence within two seconds of the pause under normal connectivity.
3. Keep one batch in flight per page and queue later changes in order. Freeze each submitted batch so edits made during a request become a separate batch.
4. On connectivity loss, show `Offline, will retry`, keep the current page editable and retry automatically in order when connectivity returns. A temporary refresh failure also preserves the queue. Only a rejected refresh sends the user to Login.
5. After successful refresh, resend the identical batch. Surface validation, permission and conflict errors instead of repeatedly sending a rejected change. Preserve unsaved work for resolution. Show `Saved` and remove the warning only after all changes synchronize.

**Open:** IndexedDB could preserve pending batches across reloads at the cost of managing storage and cleanup. Scope each queue to the user, workspace and page. Phase 1 covers interruptions during active editing only.

### Proposed server protocol — open for agreement

**Idempotency** means repeating a request has the same effect as accepting it once. A stable block ID prevents duplicate creation, but an old update can still overwrite a newer one. The following proposal adds metadata beyond the six core tables and requires API and schema agreement.

- Give each batch a unique request ID and the server revision on which it was based. A revision is a counter for accepted page edits. Keep accepted request records with a payload fingerprint and result revision.
- Authenticate and authorize first. Lock the page inside a transaction. Check the request ID before checking the revision. A previously accepted identical request gets its original acknowledgement without applying changes again. Reject reuse of that ID with different content.
- For an unseen request based on the current revision, validate the resulting tree, apply the batch atomically, advance the revision and record acceptance in the same transaction. Only changed block rows are written. The last accepted new edit wins across tabs.
- For an unseen stale request, propose `409 Conflict`. Retain the draft and fetch the latest snapshot. Never silently relabel an older retry as a new edit. After an acknowledgement, advance dependent queued work using that acknowledged revision. Never move the visible snapshot backwards.

**Example:** Tab A saves revision 8 but loses the response. Tab B reads revision 8 and saves revision 9. Retrying A returns its original acknowledgement and leaves revision 9 intact.

**Still open:** agree on conflict recovery for independently edited tabs, request-record retention and revision storage. Verify lost responses, offline replay, refresh during a save, duplicate submissions, stale updates and competing tree moves against real PostgreSQL.

## 8. Errors and observability

Use `@RestControllerAdvice` for application errors and equivalent Spring Security handlers for failures before controllers. Every error returns `status`, `code`, `message`, `timestamp` and `fieldErrors`. Use 400 for invalid input, 401/403/404 as described above, 409 for conflicts, 429 for throttling and a safe 500 for unexpected failures.

Assign a request ID at entry and include it in logs to trace a failed save. Keep passwords, tokens, authorization headers and private page content out of logs. Never expose stack traces in responses. Expose Actuator health and metrics at `/actuator/health` and `/actuator/metrics`. **Open:** define access controls for operational endpoints and Swagger UI.

## 9. Local development and delivery

**Approved development setup (D1–D3).** Docker Compose runs PostgreSQL only. Spring Boot and React with Vite run on the host. Spring Boot connects to `localhost` on the published `POSTGRES_PORT`.

Compose reads the single repository-root `.env`. Spring Boot explicitly imports that same file for local development without a dotenv dependency. Use `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_PORT`. Keep secrets out of browser configuration and track only placeholders in `.env.example`.

Axios uses relative `/api` paths. The browser requests `/api/hello` from Vite on port 5173, and Vite forwards the path unchanged to Spring Boot on port 8080. Today Axios still uses an absolute URL and Vite has no proxy. Restrict any direct cross-origin access to the configured frontend origin.

**Delivery milestone.** Defer application containers until this milestone. The target is `docker compose up` on a clean machine after documented setup. Only PostgreSQL exists in Compose today.

| Service | Local role and connectivity |
| --- | --- |
| `postgres` | PostgreSQL 17 uses the `postgres_data` volume, a `pg_isready` check and a loopback host port from `POSTGRES_PORT`. |
| `backend` | Proposed Java container waits for database readiness, connects to `postgres:5432`, runs Flyway and validates JPA mappings before serving traffic. |
| `frontend` | Proposed container serves the Vite build and supports deep-link fallback. A same-origin proxy could forward browser `/api` requests to `backend:8080`. |

**Open for delivery:** decide how the deployed frontend routes `/api` and supports HTTPS without the Vite development server.

## 10. How to verify the design

- Run JUnit Jupiter and Mockito tests with at least 70% service line coverage. Use Spring Security Test and Testcontainers PostgreSQL for migrations, ownership, viewer denial, outsider concealment, tree integrity and retry behavior. Run tests on every push and block failing merges.
- Verify the backend with `./mvnw test` in `backend/` and the frontend with `npm run lint && npm run build` in `frontend/`. Exercise nesting, conversion, duplication and deletion in automated editor tests.
- Measure API latency with 10,000 pages and 100,000 blocks. The 95th percentile must stay below 300 ms. Inspect tree and block query plans with `EXPLAIN ANALYZE`. Load 500 nested blocks in under 1.5 seconds on normal broadband.
- Verify clean Compose startup and restart without data loss. Check the latest desktop Chrome, Firefox, Edge and Safari. Have three users register, create a workspace and nested pages, edit and reload without assistance. Measure the under-three-minute goal from sign-up to the first saved page.
