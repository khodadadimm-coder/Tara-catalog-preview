# Tara Admin Role Hardening — Preview Plan

## Scope and safety boundary

- Repository: `khodadadimm-coder/Tara-catalog-preview`
- Working branch: `tara-admin-hardening-phase2`
- Supabase project: existing `Tara-clinic` (`aylgpodseqygocqguxjs`)
- This document is a design/audit artifact only. It does not execute SQL, create users, change RLS, alter Storage policies, or touch production data.
- The Supabase project currently has no separate database branch. Any SQL/RLS change there would affect the shared project and potentially the currently published catalog. Therefore database changes are explicitly out of scope until a separate safe test environment or a reviewed rollback procedure is available.

## Findings from the current Preview source

1. The browser authenticates through Supabase Auth using email/password and verifies the returned access token with `/auth/v1/user`.
2. The browser sends the real Supabase access token as the Bearer token; the publishable key is used as the `apikey`. No service-role key should be introduced into browser code.
3. The current admin unlock flow also uses a device-local 4–6 digit PIN hash in localStorage. This is a local UI lock, not server-side identity or authorization.
4. The current data write helpers (`supaSyncRecord`, `supaDeleteRecord`, and bulk sync) check for a Supabase session token, but do not first load and enforce a server-side role in the UI.
5. The final authorization boundary must therefore remain RLS and table grants. Hiding or disabling controls in the browser is only a usability layer, never a security boundary.
6. Existing content operations include individual upsert/delete calls and a bulk sync path. Role-aware work must cover both paths, plus Storage upload/update/delete, rather than only the visible buttons.

## Agreed role model

### Primary administrator — `admin`

- Full management of catalog content, services, specialists, articles, banners, media, reviews, and requests.
- Sole in-panel authority to manage administrator accounts and role assignments.
- Can manage the deputy administrator's access.
- Must not be lockable out by a deputy-role policy or migration.

### Deputy administrator — `content_manager`

- Can create and edit clinic content, services, specialists, articles, banners, and media.
- Can upload and manage permitted clinic media in the `clinic-media` bucket.
- Can review and moderate family reviews and view/follow up requests, subject to the final agreed least-privilege policy.
- Cannot manage users or roles, promote/demote accounts, change primary administrator recovery/security settings, or access Supabase project settings.
- Destructive actions on requests/reviews should be restricted to the primary administrator unless a narrower explicit permission is later agreed.

### Emergency recovery

- Supabase project owner retains out-of-band recovery capability.
- Recovery must not depend on the deputy administrator or on the browser-local PIN.
- No paid SMS service or new paid plan is assumed.

## Required server-side authorization design

1. Keep role data in the protected `public.profiles` table, linked by `profiles.id = auth.uid()`; do not trust user-editable `user_metadata` for authorization.
2. Keep RLS enabled on every relevant `tara_*` table and on Storage objects.
3. Replace hard-coded single-UID content policies only after a complete policy/grant/function dependency inventory and a tested rollback plan.
4. Ensure `admin` retains all currently intended permissions.
5. Permit `content_manager` only the explicit content operations above. Do not grant access to `profiles` role management or project/security settings.
6. Keep both `USING` and `WITH CHECK` conditions correct for UPDATE; remember UPDATE also depends on SELECT visibility.
7. Preserve and inspect the existing helper functions `current_user_role()`, `has_role(text)`, and `is_admin()` before changing grants or function security. Do not revoke EXECUTE blindly: existing RLS policies may depend on these functions.
8. Keep Storage policies aligned with table permissions; verify upload, overwrite, and delete separately.
9. Re-authentication or token refresh may be required before a changed role is reflected in JWT/session state.

## Preview implementation sequence (code only until DB safety is resolved)

1. Add a role-loading state after successful Supabase Auth verification. Fetch the signed-in user's own profile role and active status; fail closed if missing, inactive, or unreadable.
2. Keep the existing PIN as a local convenience lock only. Never let a successful PIN unlock bypass missing/invalid Supabase Auth or role state.
3. Add a small centralized capability map for `admin` and `content_manager`; do not scatter role string checks across event handlers.
4. Render role-appropriate tabs and controls. The deputy must not see account/role/security management controls.
5. Guard every individual write/delete, bulk sync, and Storage mutation with the capability map for clear feedback, while relying on RLS for actual enforcement.
6. Review request/review actions separately so the deputy receives only the agreed read/follow-up/moderation scope.
7. Preserve existing public read behavior and all catalog layout, responsive navigation, content, and media presentation.
8. Do not create the deputy Auth user until server policies have been safely deployed and verified. Do not place credentials in source control.

## Verification checklist before any shared Supabase migration

- Capture a fresh snapshot of all RLS policies, grants, table schemas, role constraints, function definitions, function grants, and dependencies.
- Confirm the current primary administrator UID and prove the proposed migration preserves its access.
- Review exact policy behavior for anon, authenticated without a profile, inactive profile, admin, and content_manager.
- Verify every relevant table: banners, specialists, clinic content, articles, media, reviews, requests, services, and service images.
- Verify Storage INSERT, UPDATE/overwrite, DELETE, and public read behavior for `clinic-media`.
- Test unauthorized operations are rejected by the server, not merely hidden in the UI.
- Test the primary administrator and deputy separately, including attempts by the deputy to edit profiles/roles and primary security settings.
- Prepare an idempotent migration and explicit rollback SQL before execution.
- Execute only after the risk to the shared project has been explicitly accepted; re-check the live catalog and both administrator paths immediately afterward.

## Current decision

Proceed with Preview source review and role-aware code preparation only. No Supabase SQL or live-data changes are authorized by this plan.

## Preview code phase — implemented on 2026-12-29

The Preview branch now contains an initial role-aware client layer in `index.html`:

- After Auth sign-in, the app verifies the access token with `/auth/v1/user`, then reads only the signed-in user's `profiles.role,is_active` row.
- A role is accepted only when the profile exists, is active, and has role `admin` or `content_manager`. Missing, inactive, unreadable, or unsupported profiles fail closed for online write operations.
- A centralized capability map distinguishes primary administrator and deputy capabilities.
- Single-record writes/deletes, clinic-content save, image upload, bulk sync, and request bulk sync have client-side capability checks.
- The deputy UI hides the requests tab and request export/bulk actions for now because the current shared RLS policy inventory does not yet grant the deputy request access.
- Restored sessions are re-validated; an expired access token attempts the existing refresh-token flow before the session is cleared.
- JavaScript syntax was checked after the changes. This is a static syntax check, not an end-to-end browser or authorization test.

### Important limitations — not production authorization yet

- These checks are a Preview/UI safety layer only. They are not a substitute for RLS and grants.
- The current shared Supabase policies still contain single-admin UID restrictions on most content tables. Therefore a future `content_manager` may pass the Preview role check but still be rejected by the database until the separate, reviewed RLS migration is approved and deployed.
- Requests access for the deputy is intentionally deferred; the current role layer does not expose request data or request export to the deputy.
- No deputy Auth user has been created, no role has been assigned, and no Supabase SQL, RLS, Storage policy, table, or real clinic data has been changed.
- No live authorization test has been claimed. Before deployment, both roles must be tested against the actual server policies, including negative tests for profile/role changes and restricted request/review deletes.


## Preview code implementation progress — 2026-12-29

The following browser-side preparation has now been implemented on `tara-admin-hardening-phase2` only:

- After password login, the app verifies the Supabase Auth user and loads that user's active role from `profiles`; unknown, inactive, or unreadable profiles fail closed.
- The local PIN remains only a device lock and does not create an administrator role.
- A centralized capability map distinguishes `admin` from `content_manager`.
- Individual record upsert/delete, bulk sync, request sync, and image upload entry points contain capability checks.
- The deputy can read the requests area when `requests_read` is granted, but request synchronization is not rendered unless `requests_write` is granted.
- Direct tab navigation and direct rendering of the requests area are guarded, not only the visible tab button.
- After every Auth token refresh, the app re-verifies the current Auth identity and reloads the active profile role before allowing the retried operation to continue. If identity or role verification fails, the local session is cleared.

### Important unresolved security boundary

These changes are client-side defense-in-depth and UI behavior only. They do **not** make deputy restrictions secure against a user who can call Supabase REST or Storage endpoints directly. The real enforcement still requires verified RLS policies, grants, and Storage policies in the shared Supabase project. Those database changes have not been made and remain explicitly unauthorized at this stage.

### Remaining Preview verification

- Inspect every content mutation handler and Storage mutation path, including any delete/overwrite helper not covered by the centralized helpers.
- Confirm the actual existing `profiles` schema, RLS read policy, role values, and primary administrator UID from a safe schema/policy inventory before proposing SQL.
- Run static JavaScript checks and browser tests for primary admin, deputy, missing profile, inactive profile, expired session, and direct-call attempts.
- Do not create the deputy Auth account or claim server-side role isolation until the database policies have been safely deployed and tested.
