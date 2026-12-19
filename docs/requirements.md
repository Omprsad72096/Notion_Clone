# Notion clone: Phase 1 requirements (client brief)

Dec 15, 2026 · @Om Prasad

## 1. Project overview

We need a web app where people sign up, create a workspace, and organize their notes as nested pages built from blocks (text, headings, to-dos, code, images). Phase 1 is the first usable version: one person edits a page at a time, and everything saves automatically. Real-time collaboration, sharing links and search come in Phase 2.

**Written as a client brief.** The company name and numbers below are placeholders for a fictional client; you play the development team.

**Business goals**

- A new user reaches their first saved page in under 3 minutes after sign-up.
- No user ever loses content: every edit is saved within 2 seconds of the user pausing.
- The data model, login system and permission checks built now must carry Phase 2 without a rewrite.

**Success criteria for sign-off**

- All functional requirements in section 4 pass their acceptance criteria.
- 3 test users complete the main flow (register, create workspace, create nested pages, edit, reload, see content intact) with no help.
- The system runs from one command (`docker compose up`) on a clean machine.
- A page with 500 blocks loads in under 1.5 seconds on a normal broadband connection.

## 2. Users and roles

There are three roles, set per workspace. A person can be an owner in one workspace and a viewer in another.
Each workspace has exactly one Owner in Phase 1. The user who creates the workspace automatically becomes its Owner. Multiple owners and ownership transfer are out of scope for Phase 1.

| Action | Owner | Editor | Viewer |
| --- | --- | --- | --- |
| View pages and blocks | Yes | Yes | Yes |
| Create, edit, move pages and blocks | Yes | Yes | No |
| Delete pages (to trash), restore from trash | Yes | Yes | No |
| Permanently delete from trash | Yes | No | No |
| Invite or remove members, change roles | Yes | No | No |
| Rename or delete the workspace | Yes | No | No |
| View workspace members and their roles | Yes | Yes | Yes |
| Leave the workspace | No | Yes | Yes |

Phase 1 has no admin panel and no public (logged-out) access. Every request must come from a logged-in user who is a member of the workspace.

## 3. Scope

Phase 1 covers eight features; anything not listed is out of scope and must not be built yet.

**In scope**

- Registration, login, logout, token refresh, profile
- Workspaces with members and roles
- Nested pages (a page tree) with a sidebar
- Block editor with 9 block types, nesting, block conversion, and keyboard and Markdown shortcuts
- Drag and drop reordering of blocks and pages
- Auto-save
- Trash with soft delete and restore
- Desktop browser support (latest Chrome, Firefox, Edge, Safari)

**Out of scope (Phase 2 and later)**

- Real-time multi-user editing, live cursors, presence
- Public links and per-page sharing
- Full-text search
- File and image upload (image blocks take a URL in Phase 1)
- Version history, comments, @mentions, notifications
- Databases, Kanban, templates, AI features
- Mobile apps and full offline mode (opening uncached pages without an internet connection, offline login and full offline workspace navigation). Temporary network failure recovery during an active editing session is supported under FR-6.
- Google login (email and password only)

## 4. Functional requirements

Each requirement has an ID (FR-1 to FR-8) and acceptance criteria. A requirement is done only when every criterion passes.

### FR-1 Authentication

Users register and log in with email and password.

- Registration needs name, email and password. Email must be unique and valid; password must be at least 8 characters with one letter and one digit.
- Passwords are stored only as BCrypt hashes, never in plain text or in logs.
- Login returns a short-lived access token (15 minutes) and a refresh token (7 days).
- When the access token expires, the app silently gets a new one using the refresh token; the user is not logged out mid-edit.
- Refresh tokens are stored hashed, rotated on every use, and revoked on logout.
- A wrong email or password shows one generic message ("Invalid credentials"), so attackers cannot tell which was wrong.
- After 5 failed logins in 10 minutes from one IP, further attempts are blocked for 15 minutes.

### FR-2 Workspaces and members

A workspace is the container for a team's pages.

- On registration, a personal workspace is created automatically with the user as owner.
- A user can create more workspaces and switch between them from the sidebar.
- The owner can invite an existing user by email and assign the Editor or Viewer role.
- The owner can change an existing member's role between Editor and Viewer or remove that member.
- The Owner role cannot be assigned through invitations or role updates.
- The owner cannot leave the workspace, remove themselves or change their own role. They must delete the workspace instead.
- A user can only see workspaces they belong to. Requesting another workspace returns 404, not 403, so its existence is not revealed.
- All workspace members can view the list of members and their roles.
- Only the owner can rename the workspace.
- Only the owner can permanently delete the workspace, after an explicit confirmation dialog. Deleting a workspace permanently deletes all its pages, blocks, trashed pages and memberships.
- Editors and viewers can leave a workspace voluntarily.

### FR-3 Nested pages

Pages form a tree: any page can contain child pages, to any depth.

- The sidebar shows the page tree for the active workspace; branches expand and collapse, and their state is remembered.
- "New page" creates an untitled page at the top level; "Add subpage" on a page creates a child.
- A page has a title (up to 200 characters) and an optional emoji icon.
- Renaming a page updates the sidebar immediately.
- Pages can be moved to a new parent by drag and drop. A page cannot be moved into itself or into its own descendants; the app rejects this with a clear message.
- A breadcrumb above the title shows the path from the workspace root to the current page, and each part is clickable.
- Opening a page by its URL (`/w/{workspaceId}/p/{pageId}`) works after a reload and can be bookmarked.

### FR-4 Block editor

A page body is a tree of blocks, and Phase 1 supports 9 block types. The editor is built in two parts: **FR-4A** (blocks, slash menu, shortcuts) comes first, and **FR-4B** (nesting, drag to nest, block conversion) follows once 4A works end to end.

| Block type | Behaviour | Can have nested children |
| --- | --- | --- |
| Paragraph | Plain text with bold, italic, underline, strikethrough, inline code and links | Yes |
| Heading | Levels 1, 2 and 3 | No |
| To-do | Text with a checkbox; checked state is saved | Yes |
| Bulleted list item | One bullet per block | Yes |
| Numbered list item | Numbered list; the numbers are calculated when the page is shown, never stored | Yes |
| Toggle list | A collapsible block: its text is the title, and clicking it hides or reveals the blocks nested inside | Yes |
| Code | Monospace text with a language selector | No |
| Image | Shows an image from a pasted URL, with an optional caption | No |
| Divider | A horizontal line | No |

#### FR-4A Blocks, slash menu and shortcuts

- Every block has a stable UUID created in the browser when the block is created, so a save can be retried without creating duplicates (FR-6).
- Typing `/` at the start of a line opens a menu to choose any of the 9 block types; typing filters it.
- `Enter` creates a new block below. Inside a list item it continues the same list type; `Enter` on an empty list item exits the list back to a paragraph.
- `Backspace` on an empty block deletes it and moves the cursor up.
- A viewer sees the page read-only: no cursor, no slash menu, no keyboard or Markdown shortcuts, and no controls.
- Markdown shortcuts (prefix, then `Space`, at the start of a line):
  - `#`, `##`, `###` make Heading 1, 2, 3
  - `-` or `*` makes a bulleted list item
  - `1.` makes a numbered list item
  - `[]` or `[ ]` makes a to-do item
  - `>` makes a toggle list
  - three backticks make a code block
  - `---` makes a divider
- Keyboard shortcuts (`Mod` is `Cmd` on macOS and `Ctrl` on Windows and Linux):
  - `Mod+Alt+0` Paragraph; `Mod+Alt+1`, `Mod+Alt+2`, `Mod+Alt+3` Heading 1, 2, 3
  - `Mod+Shift+7` numbered list; `Mod+Shift+8` bulleted list; `Mod+Shift+9` to-do
  - `Mod+Alt+7` toggle list; `Mod+Alt+8` code block
  - `Mod+Alt+Enter` inserts a new block directly below without splitting the current block
  - `Mod+Z` and `Mod+Shift+Z` undo and redo within the open page
- Every shortcut the editor handles must stop the browser’s own action (for example, `Ctrl+D` must not bookmark the page). The `Alt+digit` shortcuts are tested on both macOS and Windows, because `Option+digit` types special characters on a Mac.

#### FR-4B Nesting, drag to nest and conversion

- `Tab` makes a block the last child of the block directly above it; `Shift+Tab` moves it up one level, placing it right after its former parent.
- Only paragraph, to-do, bulleted, numbered and toggle blocks can have children (see the table). If the block above cannot have children, `Tab` does nothing. Headings and dividers can still sit inside a toggle.
- The maximum nesting depth is 8 levels; `Tab` at the limit does nothing.
- Dragging a block by its hover handle (`⋮⋮`) can reorder it among siblings and also nest or unnest it inside another block. A block cannot be dropped into itself or into its own descendants; the app rejects this with a clear message, the same rule as for pages.
- Moving or deleting a parent moves or deletes all its children. The database removes child rows together with their parent.
- Depth styling is automatic: bulleted items cycle `•`, `◦`, `▪`; numbered items cycle `1.`, `a.`, `i.`; toggles hide or reveal all their children when clicked.
- A toggle’s open or closed state is remembered per user in that user’s browser, not in the database, so one person collapsing a toggle does not change it for anyone else.
- `Mod+/`, or the menu on a block’s `⋮⋮` handle, opens a searchable action menu for the current or selected blocks. Its actions are Turn into a compatible type, Duplicate (`Mod+D`) and Delete (`Backspace` or `Delete`).
- Duplicate copies the block together with all its children, gives every copy a new ID, and places the copy directly below the original.
- Paragraph, Heading 1/2/3, To-do, Bulleted list, Numbered list, Toggle list and Code convert freely into one another and keep text and inline formatting. Converting to Code strips formatting to plain text. Converting to Toggle keeps the text as the title and keeps existing children inside it.
- Converting a block that has children into a type that cannot have children (Heading or Code) moves its children up to become siblings right after it, in the same order.
- Image and Divider cannot convert to or from text blocks; they can still be duplicated or deleted.

### FR-5 Drag and drop

- Each block shows a drag handle on hover. Dragging it to a new position moves the block, with a visible drop line.
- The new order survives a reload.
- Reordering one block updates one database row, not every block on the page. Nesting a block under a new parent also updates only that block’s row (its parent and position).
- Sidebar pages can be reordered among siblings by drag and drop, using the same rule.

### FR-6 Auto-save

- There is no Save button. Changes are sent to the server 1 second after the user stops typing.
- A status label shows "Saving...", "Saved" or "Offline, will retry".
- If the network drops during an active editing session, the user can continue editing the currently open page.
- Unsent edits are queued locally in the browser and automatically retried in their original order when connectivity returns.
- Retrying a save must not create duplicate blocks or overwrite newer successfully saved edits.
- The save status displays "Offline, will retry" while connectivity is unavailable.
- After all pending edits are successfully synchronized, the save status returns to "Saved".
- Full offline workspace access and navigation are outside the scope of Phase 1.
- Closing the tab with unsent changes triggers a browser warning.
- If the user edits the same page in two tabs, the last successfully accepted new edit wins in Phase 1.
- Retrying an older save request must not overwrite a newer successfully saved edit, even if the retry arrives later.
- Concurrent editing must not cause duplicate blocks, corrupted page structures or application crashes.

### FR-7 Trash and restore

- Deleting a page moves it and all its subpages to the trash; nothing is erased from the database.
- The Trash view lists deleted pages with the date deleted. Owners and editors can restore a page; restoring a subpage whose parent is still in the trash puts it at the top level.
- Owners can delete a page permanently, after a confirmation dialog.
- Pages in the trash for more than 30 days are deleted permanently by a nightly job.

### FR-8 Profile

- A user can change their display name and password.
- Changing the password logs the user out of all other devices by revoking their refresh tokens.
- The current user's name appears in the sidebar header.

## 5. Non-functional requirements

These decide whether the system is production-quality, and they are what interviewers probe.

| Area | Requirement | How it is checked |
| --- | --- | --- |
| Security | HTTPS-ready config, BCrypt, JWT validation on every request, CORS limited to the frontend origin, input validation on every DTO, no stack traces in responses | Security tests; manual review against the OWASP Top 10 |
| Authorization | Every page and block call verifies workspace membership and role on the server; the UI hiding a button is never the only guard | Integration tests: a viewer and an outsider both get rejected |
| Performance | API responses under 300 ms at the 95th percentile with 10,000 pages and 100,000 blocks seeded; no N+1 queries | A load script; `EXPLAIN ANALYZE` on the page-tree and block queries |
| Reliability | Saves are idempotent: the same request sent twice produces one result; the app restarts cleanly with no data loss | Retry test; restart test |
| Data integrity | Schema changes only through Flyway migrations; foreign keys and unique constraints enforced by the database | Startup fails if the schema and entities disagree (`ddl-auto=validate`) |
| Error handling | One JSON error shape for every failure: status, code, message, timestamp, field errors | Contract test on all error paths |
| Usability | Keyboard-first editing; loading and empty states on every screen; clear messages on failure | Manual walkthrough with the 3 test users |
| Code quality | Feature-based packages, DTOs separate from entities, service-layer logic, no business rules in controllers | Code review; at least 70% line coverage on service classes |
| Testing | Unit tests with JUnit and Mockito; integration tests with Testcontainers running real PostgreSQL | CI blocks merges when tests fail |
| Observability | Request logs with a request ID, health endpoint, basic metrics | `/actuator/health` and `/actuator/metrics` respond |
| Deployability | `docker compose up` starts the database, backend and frontend; config comes from environment variables, never committed secrets | Fresh-machine test |

## 6. API contract and data model

The backend exposes a REST JSON API under `/api`. Every endpoint except register, login and refresh needs the header `Authorization: Bearer <access token>`.

| Method and path | Purpose | Requirement |
| --- | --- | --- |
| POST /auth/register | Create account and personal workspace | FR-1, FR-2 |
| POST /auth/login | Return access and refresh tokens | FR-1 |
| POST /auth/refresh | Rotate refresh token, return new access token | FR-1 |
| POST /auth/logout | Revoke the refresh token | FR-1 |
| GET /me, PATCH /me | Read and update profile | FR-8 |
| POST /me/password | Change password | FR-8 |
| GET /workspaces, POST /workspaces | List and create workspaces | FR-2 |
| PATCH /workspaces/{id} | Rename a workspace (owner only) | FR-2 |
| DELETE /workspaces/{id} | Permanently delete a workspace and all its associated data (owner only) | FR-2 |
| GET /workspaces/{id}/members | List workspace members and their roles | FR-2 |
| DELETE /workspaces/{id}/members/me | Leave a workspace (non-owner members only) | FR-2 |
| POST /workspaces/{id}/members | Invite a member with a role | FR-2 |
| PATCH, DELETE /workspaces/{id}/members/{userId} | Change role, remove member | FR-2 |
| GET /workspaces/{id}/pages | Return the page tree | FR-3 |
| POST /pages | Create a page (title, parentId, workspaceId) | FR-3 |
| PATCH /pages/{id} | Rename, change icon, move, reorder | FR-3, FR-5 |
| DELETE /pages/{id} | Move to trash | FR-7 |
| GET /workspaces/{id}/trash | List trashed pages | FR-7 |
| POST /pages/{id}/restore | Restore from trash | FR-7 |
| DELETE /pages/{id}/permanent | Permanent delete (owner) | FR-7 |
| GET /pages/{id}/blocks | Return a flat list of blocks, each with parentBlockId and position; the client builds the tree | FR-4 |
| PUT /pages/{id}/blocks | Save a batch of block changes (create, update, move, nest, delete); each block carries its parentBlockId | FR-4, FR-5, FR-6 |

**Rules for every endpoint**

- Success codes: 200 for reads and updates, 201 for creates, 204 for deletes.
- Failure codes: 400 invalid input, 401 not logged in, 403 role too low, 404 not found or not visible, 409 conflict, 429 too many requests.
- Lists are paginated where they can grow (`?page=0&size=50`); the page tree is returned whole, since it is small.

**Workspace ownership rules**

- `workspaces.owner_id` is the authoritative reference to the workspace owner and must reference an existing user.
- Every workspace must have exactly one corresponding `workspace_members` row with the `OWNER` role.
- The `user_id` of that membership row must match `workspaces.owner_id`.
- Workspace creation and owner membership creation must occur within the same database transaction.
- The system must prevent multiple OWNER memberships within the same workspace.
- Ownership transfer is not supported in Phase 1.

**Data model**

| Table | Key columns | Notes |
| --- | --- | --- |
| users | id (uuid), email (unique), password\_hash, name, created\_at |  |
| refresh\_tokens | id, user\_id, token\_hash, expires\_at, revoked | Hash only; rotate on use |
| workspaces | id (uuid), name, owner\_id, created\_at |  |
| workspace\_members | workspace\_id, user\_id, role | Primary key on both ids; role is OWNER, EDITOR or VIEWER |
| pages | id (uuid), workspace\_id, parent\_id, title, icon, position, is\_deleted, deleted\_at, created\_by, created\_at, updated\_at | Index on (workspace\_id, parent\_id) |
| blocks | id (uuid), page\_id, parent\_block\_id (nullable uuid), type, content (jsonb), position, created\_at, updated\_at | Index on (page\_id, parent\_block\_id, position); children are deleted with their parent (ON DELETE CASCADE) |

Block and page `position` is a text fractional index (for example "a0", "a1", then "a0V" between them), so moving an item rewrites one row. For blocks, position orders only the siblings that share the same parent\_block\_id.

## 7. Screens and user flows

The app has seven screens. The main flow runs from registration to a first saved page; the save loop below is the one that needs the most care.

| Screen | Route | Contents |
| --- | --- | --- |
| Register | /register | Name, email, password, inline validation errors |
| Login | /login | Email, password, link to Register |
| App shell | /w/{workspaceId} | Left sidebar (workspace switcher, page tree, Trash link, user menu) and a main area |
| Page editor | /w/{workspaceId}/p/{pageId} | Breadcrumb, icon and title, block editor, save status label |
| Trash | /w/{workspaceId}/trash | Deleted pages with date, Restore, Delete permanently |
| Members | /w/{workspaceId}/settings | Member list, role dropdown, invite by email, rename workspace |
| Profile | /profile | Change name, change password |

**Main flow:** Register, land in the personal workspace, click New page, type a title, press `/` and add blocks, reload the browser and find everything intact.

*Diagram: An expired token costs one silent retry, not the edit (auto-save loop · 6 steps, 1 decision)*

If the access token has expired, the app refreshes it and resends the same edits; only a rejected refresh sends the user back to Login (FR-1, FR-6).

## 8. Deliverables, milestones and definition of done

Phase 1 is delivered in four gated stages over about eight weeks, assuming 10 hours a week; a stage is accepted only when its gate passes.

*Diagram: Four gated stages take Phase 1 from empty repo to deployed in eight weeks (Phase 1 roadmap · 4 stages, 4 gates)*

Each gate is checked by a passing test or a manual walkthrough.

**Deliverables**

- Source code in one GitHub repository (backend and frontend folders) with a readable commit history
- A README with what the app does, an architecture diagram, setup in three commands, an API summary and screenshots
- Flyway migration files for every schema change
- API documentation through Swagger UI (springdoc-openapi)
- Automated tests plus a GitHub Actions pipeline that runs them on every push
- Dockerfiles and a `docker-compose.yml` for the whole system
- A live URL (preferred) or a 2-minute demo video

**Definition of done for Phase 1**

- [ ] FR-1 to FR-8 pass every acceptance criterion in section 4
- [ ] Tests cover nesting, conversion, duplicate and delete of nested blocks (FR-4B)
- [ ] Tests prove that a viewer cannot edit and an outsider cannot see another workspace
- [ ] Tests run against real PostgreSQL through Testcontainers and pass in CI
- [ ] A page with 500 blocks, including nested ones, loads in under 1.5 seconds
- [ ] `docker compose up` works on a clean machine, following only the README
- [ ] No secrets in the repository; configuration comes from environment variables
- [ ] 3 test users finish the main flow without help
