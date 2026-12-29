# Preview Source Gap Register — Owner / Deputy Delivery

**Date:** 2026-12-29
**Branch:** `tara-admin-hardening-phase2`
**Scope:** Read-only inspection of current `index.html`; no code or live data changed by this review.

## Current implementation observed

1. **Identity loading:** `supaLoadRole()` accepts only active `profiles.role` values `admin` and `content_manager`. It does not read a protected primary-owner/deputy assignment.
2. **Capabilities:** `TARA_ROLE_CAPS` currently enables all listed capabilities for `admin`, while every listed capability for `content_manager` is false. This is a deliberate fail-closed temporary state, not the approved final role model.
3. **Admin-only data area:** `account_admin` gates the Data tab, including Supabase configuration and pull/push controls. This must remain owner-only, but the tab is not yet a proper administrator lifecycle interface.
4. **No administrator lifecycle UI:** no complete invite/provision, revoke/disable, deputy replacement, or ownership-transfer workflow was identified in the inspected sections.
5. **Catalog CRUD:** generic `supaSyncRecord` has an explicit table allowlist and capability check. `supaDeleteRecord` has a narrower allowlist. Banner, specialist, article, service, media, and service-image flows exist in varying degrees; each handler still needs a complete owner/deputy audit and direct server-side test.
6. **Reviews:** the current UI supports add, approval toggle, and delete through `tara_reviews`; the current helper requires the relevant capability. Under the approved architecture these are deputy operational actions too.
7. **Requests:** the current UI renders request details and has export controls, but no per-request edit/follow-up/delete UI was identified. `supaPushReqs()` upserts by `code` and uses `on_conflict=code`. The table has no generic `id` field, so the existing generic delete helper cannot be reused. Verify the database unique constraint on `code` before implementing safe per-request update/delete.
8. **Exports:** both Excel and CSV handlers currently require `account_admin`. The approved model gives the deputy operational access to requests; decide the exact export action in the final handler audit and guard it as an operational capability, not owner administration.
9. **Storage:** upload is capability-gated and creates a new object with `x-upsert:false`; cleanup scans references across known tables and preserves the file if a scan fails. This client-side scan is defense-in-depth only. The final server policies must allow the deputy's required upload/update/delete operations without exposing private assets.
10. **Data integrity:** service-image metadata and service rows are separate REST requests with compensating cleanup. This is not a database transaction. Do not claim atomic multi-record CRUD until the flow is moved to a safe transactional/RPC design or equivalent server-side compensation is tested.

## Required implementation changes (Preview only)

### Identity and roles
- Replace the provisional `admin/content_manager` model with the protected owner/deputy identity contract in `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md`.
- Read and validate active profile plus protected owner/deputy assignment on login, restored session, and token refresh.
- Keep the PIN as a local lock only.
- Fail closed if profile, assignment, or server verification is missing, inactive, inconsistent, or unavailable.

### Owner-only administrator management
- Add a dedicated owner-only interface for inviting/provisioning one deputy, revoking/replacing the deputy, and initiating controlled ownership transfer.
- Perform Auth Admin API operations only in a protected backend/Edge Function; never in browser code.
- Require fresh owner verification and explicit confirmation for destructive or transfer actions.
- Do not expose Supabase project credentials, role editing, or ownership records to the deputy.

### Deputy daily operations
- Enable the deputy for all approved operational catalog CRUD, service images, media, reviews, and request follow-up.
- Add request edit/delete only after confirming a stable unique key. Prefer `code` only if a live read-only schema inventory confirms a unique constraint.
- Move request export behind an operational capability shared by owner and deputy.
- Keep bulk sync disabled for the deputy until the entire table allowlist and failure semantics are proven safe.

### Server boundary and tests
- Implement matching RLS and Storage policies only after a safe isolated database exists.
- Test allowed and denied operations using direct REST/Storage calls for owner, deputy, inactive user, missing profile, and unauthenticated user.
- Test file-reference cleanup and service-image metadata consistency.
- Do not use real clinic records as test fixtures.

## Current disposition

The existing Preview is not yet the approved owner/deputy implementation and is not production-ready for deputy access. The current fail-closed behavior is safer than granting a deputy from client-side code before server policy alignment. Continue on the Preview branch only; no Supabase SQL, Auth user, profile, RLS, Storage policy, or production record has been changed.
