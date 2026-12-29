# Preview Source Gap Register — Owner / Deputy Delivery

**Date:** 2026-12-29  
**Branch:** `tara-admin-hardening-phase2`  
**Source reviewed:** `index.html` at the current Preview branch head  
**Status:** Source inspection completed; implementation remains gated by server-side authorization design. No production or Supabase changes were made.

## 1. Confirmed source findings

| Area | Current source location | Observed behavior | Required outcome |
|---|---:|---|---|
| Identity / role | `supaLoadRole()`, ~2025 | Reads active `profiles.role`; accepts only `admin` and `content_manager`. It does not verify a protected owner/deputy assignment. | Verify Auth UID, active profile, and protected owner/deputy registry on login, restored session, and token refresh. |
| Capability map | `TARA_ROLE_CAPS`, ~2045 | `admin` receives all listed capabilities; `content_manager` receives none. | Replace with explicit owner and deputy capabilities only after matching RLS/Storage policies exist. |
| Tab visibility | `taraApplyRoleUI()`, ~2063 | Requests tab depends on `requests_read`; Data tab depends on `account_admin`. | Keep infrastructure/settings owner-only; expose all approved operational tabs to deputy. |
| Generic upsert | `supaSyncRecord()`, ~2431 | Allowlist includes `tara_requests`, but function requires `row.id` and uses `on_conflict=id`. | Keep requests out of generic ID-based path. |
| Generic delete | `supaDeleteRecord()`, ~2451 | Requests are not in its delete allowlist; deletion filters by `id`. | Add a dedicated request mutation path keyed by a verified unique `code`, not by `id`. |
| Bulk sync | `supaPush()`, ~2470 | Rewrites/upserts multiple tables from local state; currently owner-only. | Keep disabled for deputy until all table allowlists, conflict keys, partial-failure semantics, and data-loss behavior are proven. |
| Request list | `admRenderReqs()`, ~5075 | Displays local request rows and a bulk-push control; no per-request edit, follow-up, or delete UI exists. | Add operational request management after stable key and RLS are verified. |
| Request export | `exportReqsXls/Csv()`, ~5100 | Restricted to `account_admin`. | Move to a shared operational capability for owner and deputy, with privacy-aware access. |
| Request sync | `supaPushReqs()`, ~5116 | Uses `on_conflict=code` and bulk upsert; no individual CRUD or response-row verification. | Verify a database UNIQUE constraint on `code`; implement individual updates/deletes and verify returned rows. |
| Data / connection tab | `admRenderData()` and handlers, ~5130 onward | Contains Supabase URL/key configuration, Auth login/logout, pull/push, exports, and local reset. | Separate owner-only system controls from deputy operational exports; do not expose project configuration to deputy. |
| Clinic content save | `admSaveClinic()`, ~5060 | Updates local state and calls `saveDB()` before online confirmation. | Use candidate state; commit visible/persisted success only after confirmed server response, while reporting offline-local mode accurately. |
| Storage cleanup | `supaCleanupStorageImage()`, ~4300 | Performs client-side reference scans then direct object DELETE. | Keep conservative UI behavior, but enforce object permissions and reference safety server-side; client scans are not an authorization boundary. |
| Service images | `admServiceForm()`, `admDeleteServiceImage()`, ~4720–4810 | Metadata and service record operations are separate requests with compensating cleanup. | Test rollback and make related changes transactional/server-coordinated before claiming atomicity. |

Line numbers are approximate and may shift as the source is edited; function names are the stable references.

## 2. Important data-model constraints

- `tara_requests` has no generic `id` column. The application reads fields such as `code,name,phone,service,service_id,shift,note,ts`.
- Existing code uses `on_conflict=code`; this alone is not proof of a database UNIQUE constraint. Confirm the constraint in a fresh read-only schema inventory before adding individual request update/delete.
- Do not use `supaSyncRecord()` or `supaDeleteRecord()` for requests.
- The current client role map is not the final authority. The existing live RLS policies are tied to the historical primary-admin UID and do not yet implement the approved deputy role.
- A UI capability change before matching server policies would be misleading and could leave partial or inconsistent behavior. Therefore the source must remain fail-closed until the backend contract is ready.

## 3. Required implementation order

### A. Server authorization contract — first
1. Finalize the protected singleton owner/deputy registry and role constraint transition.
2. Define narrowly scoped security-definer helpers for primary owner and deputy; retain compatibility with existing functions until all policy dependencies are mapped.
3. Define RLS for every operational table so owner and deputy receive the agreed CRUD, while only owner can manage profiles, roles, owner/deputy assignment, and security settings.
4. Define Storage INSERT/UPDATE/DELETE permissions for the approved public asset folders; preserve intentional public-read behavior.
5. Define protected server-side operations for deputy invitation/provisioning, revocation/replacement, and ownership transfer. Auth Admin API calls must live in an Edge Function or trusted backend; never put service-role credentials in browser code.
6. Include a complete rollback and explicit preflight/postflight checks.

### B. Preview panel — after the contract is fixed
1. Replace the provisional `admin/content_manager` role model with explicit `primary_owner` and `deputy_admin` identity states.
2. Add a dedicated owner-only administrator area for inviting, revoking/replacing the deputy, and initiating ownership transfer.
3. Give deputy full daily CRUD for specialists, services, banners, articles, clinic content, media, service images, requests, and reviews.
4. Make request management use the verified unique `code` key, with per-record response verification.
5. Give both roles operational request exports; keep connection settings, Auth administration, data reset, owner/deputy management, and infrastructure controls owner-only.
6. Preserve current catalog design, content, responsive navigation, and media layout.
7. For every mutation, wait for the server response before applying persisted local state or displaying online success.

### C. Isolated verification — before any shared database migration
1. Establish an isolated local or separately approved test database.
2. Test migration and rollback.
3. Test allowed and denied REST/Storage operations for owner, deputy, inactive user, missing profile, and unauthenticated user.
4. Test deputy invitation/revocation, owner transfer, request CRUD, Storage reference cleanup, and service-image failure recovery.
5. Use synthetic fixtures only; never use real clinic records as test data.

## 4. Explicit release blockers

- The current Preview source does not yet implement the approved owner/deputy model.
- No owner/deputy management UI or protected Auth Admin backend exists.
- Request edit/delete has now been added to Preview using a dedicated `code`-key path. A read-only catalog query confirmed `tara_requests_pkey` is a PRIMARY KEY on `code`; no request row was changed.
- Existing RLS/Storage policies are not aligned with deputy permissions.
- No isolated Supabase test environment is available in the current setup; Docker/Supabase CLI are not installed.
- No browser end-to-end or direct REST/Storage authorization tests have been completed.

## 5. Safety and delivery status

- Continue only on `tara-admin-hardening-phase2` in `Tara-catalog-preview`.
- Do not modify `main`, the published catalog, or live Supabase.
- Do not create real Auth users, profiles, or test records.
- Do not run the superseded SQL package.
- Do not grant deputy access in the client before matching RLS/Storage enforcement is ready.
- If an isolated database remains unavailable, complete Preview code and the reviewed migration package, but mark activation and production readiness as blocked.

## 6. Progress update — 2026-12-29

Preview commit `43d0d19c8ef24473fd125296e85c5788bd6d8a64` adds:
- Per-request editing of requester name, phone, and preferred shift.
- A manager follow-up note appended to the existing note, preserving the original text.
- Per-request deletion after explicit confirmation.
- Dedicated PostgREST `PATCH` and `DELETE` operations filtered by the verified primary key `code`; generic ID-based helpers remain excluded.
- `Prefer: return=representation` plus returned-row verification before local state is changed.
- Request exports now use the operational `requests_read` capability; bulk request sync remains owner-only via `bulk_sync`.

Verification completed without touching clinic request data:
- Read-only schema query confirmed `tara_requests_pkey(code)`.
- JavaScript syntax compilation passed for the inline script.
- Mocked request PATCH/DELETE tests passed, including code-key filtering, allowed-field filtering, and response verification.
- No live request CRUD, RLS, Storage, or browser end-to-end test was run.

Remaining blockers are unchanged: protected owner/deputy identity, owner-only administrator lifecycle backend/UI, matching RLS and Storage policies, isolated database tests, and full browser/device verification.
