# Tara Admin Hardening — Delivery Plan

**Authoritative architecture:** `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md`
**Repository:** `khodadadimm-coder/Tara-catalog-preview`
**Working branch:** `tara-admin-hardening-phase2`
**Safety boundary:** Preview branch only. No live Supabase changes are authorized.

## Approved target

- **Primary administrator / owner:** full daily operations plus exclusive control of deputy assignment, administrator roles, ownership transfer, recovery/security, and infrastructure settings.
- **Deputy administrator:** full daily CRUD and operational management of specialists, services, banners, articles, clinic content, media, service images, family requests, and reviews; no administrator lifecycle, ownership, Auth security, or Supabase infrastructure privileges.
- The deputy is not the legacy restricted `content_manager` role. The legacy migration package is superseded.

## Work completed before this delivery phase

Preview contains an initial role-aware client layer:
- Auth user is verified using the access token.
- The signed-in user's active profile role is loaded; unknown or inactive profiles fail closed.
- The local 4–6 digit PIN is only a device lock.
- A centralized capability map guards several single-record, bulk, request, and upload entry points.
- Role checks are client-side defense-in-depth only. They are not server authorization.
- Existing mutation/storage hardening includes response verification and guarded cleanup paths, but no end-to-end authorization test has been completed.

These existing checks currently model `admin` and `content_manager`; they are provisional and do not yet implement the approved owner/deputy architecture. Do not create a deputy account under this provisional model.

## Remaining delivery sequence

### Phase A — Architecture and source contract
1. Freeze the approved permission matrix and database ownership source of truth.
2. Inventory every admin tab, control, handler, REST mutation, bulk path, export, and Storage operation.
3. Specify the exact database objects, helper functions, grants, RLS policies, and rollback as one reviewed design.
4. Mark old role migration artifacts superseded.

### Phase B — Preview admin panel
1. Replace provisional role handling with explicit primary-owner and deputy identities/capabilities.
2. Add owner-only deputy invitation, revocation, and transfer controls.
3. Give the deputy all approved operational CRUD, including requests and reviews. The Preview request tab now has dedicated code-key edit/follow-up/delete handlers; these remain dependent on matching deputy RLS before deputy use.
4. Keep profiles/roles, owner transfer, Auth/security, project settings, and data-reset/configuration controls owner-only.
5. Ensure server responses gate success UI and local persisted state. Request PATCH/DELETE now use `tara_requests.code` (confirmed primary key) and verify returned rows before updating local state.
6. Ensure Storage create/replace/delete and metadata changes are safe and consistent.
7. Preserve existing catalog layout, responsive navigation, content, and media presentation.

### Phase C — Recovery and handover
1. Keep Supabase built-in Auth email recovery for now; do not weaken security to bypass rate limits.
2. Document owner-controlled out-of-band recovery through the Supabase project/organization owner account, without assuming it bypasses Auth email limits.
3. Defer custom SMTP until the clinic owns a domain and has DNS access.
4. Prepare owner handover: client-owned Auth email, primary owner, deputy, contact details, and removal of developer dependency. Never store credentials in GitHub or chat.

### Phase D — Isolated database verification
1. Establish an isolated local or separately approved test database before any schema change.
2. Test migration and rollback, all CRUD paths, Storage operations, owner/deputy separation, inactive/no-profile users, and direct API attempts.
3. Only after a successful isolated test and explicit approval may the migration be considered for the shared Supabase project.

### Phase E — Release readiness
1. Static syntax and source checks.
2. Browser/device tests for both roles and recovery.
3. Confirm GitHub Pages build/deployment status; do not infer deployment from a commit.
4. Compare Preview with main and review every changed file.
5. Production migration, owner/deputy provisioning, domain/hosting release, and handover are separate approval gates.

## Current blockers

- Supabase Free project has no isolated database branch confirmed.
- No local Supabase stack is currently available.
- Live RLS still reflects the legacy single-owner UID policies and legacy role constraint.
- No deputy account exists.
- Clinic has no registered domain or DNS control; custom SMTP is deferred.
- No browser end-to-end or direct API authorization tests have been completed.

## Non-negotiable safety rules

- Work only on `tara-admin-hardening-phase2` in `Tara-catalog-preview`.
- Never alter `main`, the published catalog, or live Supabase without separate explicit approval.
- Never use actual clinic records as test fixtures.
- Never claim successful CRUD, RLS, Storage, email delivery, or Pages deployment unless that exact test/result was observed.

## Progress update — 2026-12-29

Completed in Preview:
- Read-only database verification confirmed `tara_requests_pkey` is on `code`.
- Added per-request edit (name, phone, preferred shift), append-only manager follow-up note, and confirmed delete.
- Added dedicated request PATCH/DELETE handlers; generic `id` CRUD helpers are not used for requests.
- Request exports now follow the operational read capability; bulk request synchronization remains owner-only.
- Inline JavaScript syntax compilation and mocked PATCH/DELETE tests passed.

Not claimed:
- No live request record was created, edited, or deleted.
- No deputy access is enabled yet.
- No RLS/Storage policy or Auth user was changed.
- No end-to-end browser or Pages deployment success is claimed.
