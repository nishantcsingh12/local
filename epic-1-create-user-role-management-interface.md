# Epic 1: User & Role Management Interface — Implementation Plan

**Stack context:** Next.js 16 (App Router), React 19, Tailwind CSS 4, TypeScript — greenfield UI with no auth or persistence layer yet. This plan assumes you will add a database, session/auth, and API boundaries consistent with that stack.

**Product context:** The experience must work sensibly for **any signed-in user role** (not only administrators): some users manage identities and permissions; others only need clarity about their own access. **UI is in scope** for listing, assigning, and (where permitted) creating or editing roles.

---

## 1. Goals and non-goals

### 1.1 Goals

- Provide a **secure, server-enforced** model for users, roles, and permissions.
- Ship **responsive UI** for: user directory, user detail (profile + roles), role directory, role detail (members + permission set), and a **“My access”** view for non-privileged users.
- Support **auditable** changes to role assignments and (where allowed) role definitions.
- Align with **accessibility** (WCAG 2.2 AA targets), **clear empty/loading/error states**, and **mobile-first** layouts.

### 1.2 Non-goals (initial slice)

- Building a full identity provider (use a proven library or external IdP unless explicitly required).
- Fine-grained attribute-based access control (ABAC) across arbitrary JSON attributes — start with **RBAC**; leave hooks for future ABAC.
- Self-service **permission escalation** (users granting themselves admin).

---

## 2. Resolved decisions (“grey areas” → concrete best practices)

| Topic | Ambiguity | Resolution (best practice) |
| --- | --- | --- |
| **Authorization model** | RBAC vs ABAC vs hybrid | **RBAC first:** roles bundle permissions as `resource:action` (e.g. `users:read`, `roles:assign`). Optional **resource scopes** later (e.g. org/team IDs) without full ABAC. |
| **Who may do what** | Which roles manage users/roles | **Split capabilities:** `users:*`, `roles:*`, `role-assignments:*` as separate permissions. **Super-admin** (platform) vs **org admin** (tenant) only if multi-tenant; otherwise a single **Admin** role with these permissions. |
| **System vs custom roles** | Editable “Admin” vs user-created roles | **System roles:** fixed `slug`, non-deletable, limited edits (e.g. display name only). **Custom roles:** org-created, fully editable, deletable if no users assigned (or soft-delete). |
| **Permission source of truth** | Config files vs DB | **Database** for assignable permissions and role bindings in production; **seed** system roles/permissions from migration or seed script. Optional **feature flags** for gating new permissions. |
| **Many roles per user** | Single role vs multiple | **Many-to-many** `user ↔ role` with **effective permissions = union** of all assigned roles. UI shows combined effective permissions on user detail and “My access.” |
| **Conflicts / precedence** | Deny wins vs allow wins | **Default allow union; explicit deny optional later.** Avoid deny rules in v1 to reduce complexity; use **least privilege** roles instead. |
| **UI for non-admin users** | Full admin screens for everyone? | **Role-aware UI:** users without `users:read` see **only “My access”** (self) and settings; users with partial rights see **scoped** lists (e.g. team only) if product requires it — v1 can be **global list only for admins** and **403** for others. |
| **Invitations vs open signup** | How users enter the system | **Invite-first** for B2B: admin sends invite, user accepts, account links to org. Document **public signup** only if product needs it (add email verification + default least-privilege role). |
| **Authentication** | Custom JWT vs session | **HttpOnly, Secure, SameSite session cookie** via established auth library (e.g. Auth.js / NextAuth-compatible patterns, Clerk, etc.). **Do not** store access tokens in `localStorage` for session semantics. |
| **Where to enforce authz** | Client-only checks | **Enforce on server** for every Route Handler, Server Action, and data fetch used by the UI. **Client checks** are for UX only (hiding nav), never for security. |
| **IDs and enumeration** | Sequential IDs, verbose errors | Use **opaque IDs** (UUID/ULID) in APIs. Return **generic 403/404** where appropriate to reduce **user enumeration** on sensitive paths. |
| **Audit & compliance** | Logging assignments | **Append-only audit log:** actor, target user, role, action (`assign`/`remove`), timestamp, correlation ID. Surface **recent changes** on user/role admin screens. |
| **Pagination & search** | Loading all users | **Cursor-based pagination** + **debounced search** (server-side). Hard cap page size (e.g. max 50) enforced server-side. |
| **Deleting users** | Hard delete vs GDPR | **Soft-delete** or **anonymize** with **retention policy**; **revoke sessions** immediately on deactivate. |
| **Breaking changes** | Renaming permissions | Treat permission strings as **stable API**; **deprecate** old keys, dual-write during migration, then remove. |

---

## 3. Domain model

### 3.1 Core entities

- **User:** identity fields (email, name, status), optional `externalId` if syncing from IdP, timestamps, soft-delete flag.
- **Role:** `slug` (unique), display name, description, `isSystem` flag, optional `organizationId` if multi-tenant.
- **Permission:** stable string key (`users:read`), human description, optional grouping (`Users`, `Roles`).
- **UserRole:** join table `(userId, roleId, assignedBy, assignedAt)`.
- **RolePermission:** join table `(roleId, permissionId)`.
- **AuditEvent:** immutable records for security-relevant actions.

### 3.2 Recommended indexes

- Users: unique email (per org if multi-tenant), index on `status`.
- Roles: unique `(organizationId, slug)` or global unique `slug` if single-tenant.
- UserRole: index on `userId`, `roleId`.
- Audit: index on `(targetType, targetId, createdAt)`.

### 3.3 Seed data

- System roles: e.g. `admin`, `member`, `viewer` with documented permission sets.
- Permissions catalog: full list inserted by migration; UI reads from DB for role editor checklists.

---

## 4. Permission catalog (example baseline)

Define a **closed set** of permissions (expand only with migration + release notes):

| Permission | Intended use |
| --- | --- |
| `users:read` | List/read users (directory, profiles). |
| `users:write` | Create/update user profile fields (not roles). |
| `users:deactivate` | Deactivate/reactivate users. |
| `roles:read` | View roles and permission matrices. |
| `roles:write` | Create/update/delete custom roles and their permissions. |
| `role-assignments:read` | See who has which roles. |
| `role-assignments:write` | Assign/remove roles on users. |
| `audit:read` | View audit history (optional, admin-only). |

**Default mapping (example):** `viewer` → `users:read` (optional); `member` → app usage permissions only; `admin` → all of the above. Adjust to product needs.

---

## 5. API and server layer

### 5.1 Style

- Prefer **Route Handlers** (`app/api/.../route.ts`) or **Server Actions** with **Zod** (or similar) schemas for input validation.
- **Reject unknown JSON fields** in write payloads where feasible (stricter contracts).

### 5.2 Endpoints (illustrative)

- `GET /api/users` — paginated, searchable; requires `users:read`.
- `GET /api/users/:id` — requires `users:read` or **self** (`id === session.user.id` for limited fields).
- `PATCH /api/users/:id` — requires `users:write` or self for non-privileged fields only.
- `POST /api/users/:id/roles` / `DELETE ...` — requires `role-assignments:write`; **cannot assign** roles whose permissions exceed actor’s **delegable** set (see §5.4).
- `GET /api/roles`, `GET /api/roles/:id` — requires `roles:read`.
- `POST /api/roles`, `PATCH /api/roles/:id`, `DELETE /api/roles/:id` — requires `roles:write`; block mutation of `isSystem` critical fields.
- `GET /api/me/access` — returns current user’s roles and **effective permissions** (always allowed for authenticated user).

### 5.3 Authorization checks (every mutating path)

1. Resolve **session** and **user id**.
2. Load actor’s **effective permissions** (cached per request).
3. Verify **object-level** rules: e.g. target user in same org; role assignable by actor.
4. Perform mutation in a **transaction** (user-role change + audit row).
5. Return **minimal** DTO (no internal stack traces).

### 5.4 Delegation rule (prevents privilege escalation)

When assigning roles, the actor may only assign role `R` if **every permission in `R` is a subset of** the actor’s permissions (or a configured **delegable** subset). Admins with `roles:write` still should not grant permissions they do not hold unless product explicitly defines **break-glass** super-admin.

### 5.5 Rate limiting and abuse

- Apply **rate limits** to login, invite accept, password reset (if applicable), and bulk assignment endpoints.
- Log **failed authz** at warn level with user id and route (no secrets).

---

## 6. Next.js App Router structure (suggested)

> Follow the **current** Next.js 16 docs under `node_modules/next/dist/docs/` for APIs that differ from older versions.

- `app/(authenticated)/layout.tsx` — session gate, shared shell (nav, skip link).
- `app/(authenticated)/me/access/page.tsx` — **“My access”** for all roles.
- `app/(authenticated)/admin/users/page.tsx` — user directory (permission-gated).
- `app/(authenticated)/admin/users/[userId]/page.tsx` — user detail + role assignment UI.
- `app/(authenticated)/admin/roles/page.tsx` — role list.
- `app/(authenticated)/admin/roles/[roleId]/page.tsx` — role editor + members snippet.
- `app/api/**` — JSON APIs or form actions backing the above.

**Middleware:** optional lightweight session refresh / route prefix protection; **still** re-validate on server for each data mutation.

---

## 7. UI specification (all roles)

### 7.1 Global UX requirements

- **Semantic HTML:** `main`, `nav`, `table` or equivalent responsive grid, headings in order.
- **Keyboard:** focus order, visible focus rings, dialogs trap focus (if using modal patterns).
- **Feedback:** loading skeletons or spinners, inline field errors, toast or banner for success/failure.
- **Confirmations:** destructive actions (remove role, deactivate user, delete custom role) require **explicit confirm** (dialog) with role/user name repeated.
- **Empty states:** explain why empty and next action (“Invite user”, “Create role”).
- **Responsive:** tables become **card lists** on small screens; actions in **kebab menus** with text labels.

### 7.2 “My access” (every authenticated user)

- Summary: display name, email, **active roles** (badges), **effective permissions** grouped by category.
- Read-only; link to support or admin if user believes access is wrong.

### 7.3 User directory (admin / `users:read`)

- Search, filters (status, role), paginated list.
- Row actions: view, deactivate (if permitted), manage roles (if permitted).

### 7.4 User detail

- Profile card; **Assigned roles** multi-select or chip list with add/remove.
- **Effective permissions** expandable section (computed).
- **Recent access changes** (audit subset) if `audit:read` or simplified inline history for admins.

### 7.5 Role list & role editor

- List: system badge, user count, updated date.
- Editor: name/description; **permission matrix** (grouped checkboxes); show **impact warning** when removing permissions (how many users affected).
- Prevent deleting system roles; prevent removing last admin without safeguard (e.g. require another admin exists).

### 7.6 Navigation visibility

- Compute a **nav model** from session capabilities (server-side) and pass to layout.
- Routes remain **protected server-side** even if someone crafts URLs.

---

## 8. Security checklist (must-haves before release)

- [ ] All mutations validated with schema; authorization re-checked server-side.
- [ ] Session cookie flags: **HttpOnly**, **Secure** (prod), **SameSite** appropriate.
- [ ] CSRF protection for cookie-based POST (framework defaults or explicit tokens).
- [ ] No permission changes based solely on hidden form fields from untrusted clients without server verification.
- [ ] Audit log for role assignment and role definition changes.
- [ ] Automated tests for **authz matrix** (see §10).

---

## 9. Observability and operations

- **Structured logs** for auth failures and admin actions.
- **Metrics:** invite acceptance rate, failed login rate, role assignment volume.
- **Runbooks:** how to grant break-glass admin, rotate secrets, restore soft-deleted user.

---

## 10. Testing strategy

- **Unit tests:** permission union logic, delegation rule, slug normalization.
- **Integration tests:** API routes with mocked session for allow/deny cases.
- **E2E (optional but valuable):** critical flows — admin assigns role; member sees “My access” update after re-login or session refresh.

---

## 11. Rollout phases

1. **Foundation:** auth session, DB schema, seed permissions/roles, `GET /api/me/access`.
2. **Read-only admin UI:** users/roles lists and detail without mutations.
3. **Assignments:** user ↔ role changes + audit + delegation checks.
4. **Custom roles:** role editor, validation, safeguards for system roles.
5. **Hardening:** rate limits, E2E, accessibility pass, performance (pagination, indexes).

---

## 12. Open product choices (document in README/ADR, not blockers)

- **Multi-tenancy:** single org vs many orgs determines composite uniqueness and scoping rules.
- **IdP sync:** if using external directory, map groups → roles with a documented sync job.
- **2FA / SSO:** enterprise requirements — plan separately but keep user status fields extensible.

---

## 13. Definition of done

- Any authenticated user can open **My access** and see accurate roles and effective permissions.
- Admins (or delegated roles) can **list users**, **assign/remove roles** within delegation rules, and **manage custom roles** where permitted — with **server-side enforcement** matching the UI.
- **Audit entries** exist for role changes; **basic a11y** and **mobile** layouts are verified on primary screens.
- **Documentation** lists permission strings, default roles, and admin runbooks for common tasks.

---

*This plan intentionally avoids framework-specific code samples so it stays valid as you adopt Next.js 16’s current APIs; implement against the in-repo Next.js documentation and your chosen auth and ORM stack.*