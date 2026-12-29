> **Updated scope notice (2026-12-30):** The user clarified that no deputy administrator is wanted. The approved target is one existing administrator Auth account whose email will be changed to the clinic owner's verified email at handover. All owner/deputy findings below are historical and must not be treated as the current implementation plan. The audit remains a read-only snapshot; no live Supabase changes are authorized.

---

> **Current status notice (2026-12-29):** This is a historical read-only audit snapshot. Its legacy `admin/content_manager` framing and any permission assumptions are superseded by `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md` and the current `ADMIN-PREVIEW-SOURCE-GAP-REGISTER.md`. The user has approved a primary-owner + full-operational-deputy model. Do not use this historical report or the superseded migration package as the final permission specification. No live Supabase changes are authorized.

---

# Tara Admin Role Security Audit — Read-only Report

**Date:** 2026-12-29  
**Repository:** `khodadadimm-coder/Tara-catalog-preview`  
**Branch:** `tara-admin-hardening-phase2`  
**Audited branch head:** `b1c5183f437c9dd417c23eadf870b2ff0e746162`

## Safety boundary

This audit used source inspection and read-only Supabase metadata/catalog queries only.

- No SQL DDL/DML was executed.
- No RLS policy, grant, function, bucket, Storage object, Auth user, profile, or production record was changed.
- No deputy account was created.
- The audit did not use a service-role key or add credentials to the repository.

## Executive result

**Do not create the deputy account yet.** The Preview role map and the current shared Supabase RLS policies are not aligned. The browser code can show the deputy as authorized for content work, but the current database policies still restrict most writes and private reads to the existing primary administrator UID.

## 1. Preview source findings

### Role capability map

The current client map gives `content_manager` these capabilities:

- Content create/update and delete.
- Review create/update, but not delete.
- Read requests, but not write/sync.
- Media upload.
- No bulk sync or account administration.

The map is a client-side guard only. It cannot authorize a REST or Storage request independently of Supabase RLS.

### Mutation entry points

- Individual table upsert and delete helpers check client capabilities.
- Bulk sync, clinic-content save, request sync, and image upload have client-side role checks.
- The request tab is conditionally hidden, and direct rendering of the requests area checks `requests_read`.
- The request export functions themselves do not check a capability. Excel/CSV export controls are rendered for any role that can open the requests tab. This needs an explicit decision and a handler-level guard if deputy access is intended to be view-only.
- Banner and specialist save handlers, and the article save handler, update local state and show a success toast before the Supabase write result is confirmed. If RLS rejects a deputy write, the local browser cache can look successful even though the server rejected the change. These flows should wait for server success before presenting an online-success state and should clearly distinguish local draft from server persistence.
- `account_admin` currently appears only in the role capability map; no account/role management workflow or handler was found in the inspected source.
- The generic record helpers accept a table name argument. RLS remains the actual security boundary; before adding deputy server policies, the client helper should also use an explicit table/operation allowlist to prevent accidental or unintended calls to other exposed tables.

### Storage code paths

- The current upload helper accepts JPEG, PNG, and WebP up to 5 MB and generates a new timestamped object path.
- Uploads are used for service images and motion covers.
- Upload uses `x-upsert: false`; it creates a new object rather than replacing an existing object at the same path.
- No Storage object delete helper or delete call was found in the current admin source.
- Replacing a service image or motion cover can leave the previous object in Storage. A later cleanup workflow must be designed carefully so it does not delete a file still referenced by another record.
- Service-image metadata is stored in `public.tara_service_images`, separately from the Storage object itself.

### Direct REST writes

The inspected direct write paths are:
- The public family-request form insert (anonymous submission path).
- The guarded record upsert/delete helpers.
- The guarded clinic-content upsert.
- The guarded bulk sync and request-sync paths.

No additional direct administrative table-write path was identified in the inspected source.

## 2. Current Supabase state (read-only inspection)

### Profiles and RLS

- `public.profiles` exists with `id`, `role`, and `is_active` fields.
- Its role constraint allows `admin`, `reception`, and `content_manager`.
- RLS is enabled.
- The current profile inventory contains one row, and the UID referenced by the existing admin policies has an active admin profile. No deputy profile currently exists.
- Current profile policies: self-select for the signed-in user and admin-only management. The deputy must not receive profile/role-management access.

### Content-table policies

RLS is enabled on the relevant tables. Existing management policies for the following tables are still tied to the current primary-admin UID rather than the role helper:

- `tara_articles`
- `tara_banners`
- `tara_clinic_content`
- `tara_media`
- `tara_requests`
- `tara_reviews`
- `tara_services`
- `tara_specialists`

The current `tara_service_images` management policy uses `is_admin()`, not `content_manager`.

Consequences:
- A deputy will not have the planned table access merely because the Preview code loads a `content_manager` profile.
- The deputy cannot currently read private request rows through the existing `tara_requests` policy.
- Draft/unapproved content may require a separate SELECT policy for the deputy; public SELECT policies only expose the published/approved subset on some tables.
- UPDATE policies must be paired with suitable SELECT visibility and both `USING` and `WITH CHECK` conditions.

### Storage bucket and policies

- Bucket `clinic-media` exists and is public.
- Its current size limit is 5 MB and allowed MIME types are JPEG, PNG, and WebP.
- Existing Storage object policies for this bucket allow INSERT, UPDATE, and DELETE to authenticated users for whom `is_admin()` or `has_role('content_manager')` is true.
- These Storage policies are broader than the current table policies: a future active content_manager could mutate Storage objects directly even while table metadata writes remain blocked.
- The current policy inventory did not show a matching SELECT policy on `storage.objects`. The current code does not perform an upsert, but any future same-path replacement/list workflow must be checked against the exact Storage permission requirements.
- Because the bucket is public, anyone who knows an object's public path can download that object. This is appropriate only for assets intended for public display; private family documents must never be stored there.

### Role helper functions and security advisories

The following functions exist in `public`:

- `current_user_role()`
- `has_role(text)`
- `is_admin()`

All three are `SECURITY DEFINER`, use an empty search path, and are executable by authenticated users but not anonymous users. The current Supabase security check reports warnings for these three functions. They are also referenced by existing policies, so do not revoke EXECUTE or rewrite them blindly. Their behavior, ownership, grants, and policy dependencies must be reviewed together.

Supabase also reports leaked-password protection as disabled. This is an Auth configuration advisory, not a role-migration requirement; it was not changed during this audit.

## 3. Required policy design before any migration

The migration must be additive or otherwise demonstrably preserve the primary administrator's current access. It must not be executed against the shared project until a reviewed rollback is ready and explicitly approved.

The proposed least-privilege model should cover:

1. **Primary admin:** preserve full intended access, including account and role administration.
2. **Content manager:** SELECT plus INSERT/UPDATE for permitted content tables; DELETE only where explicitly approved; no profile/role administration.
3. **Reviews:** allow the deputy to read and create/update moderation state if agreed, but not delete.
4. **Requests:** SELECT only for the deputy; no insert/update/delete/export unless explicitly approved. Decide whether local exports are considered outside “view-only”.
5. **Services and service images:** grant only the needed read/write operations; include SELECT visibility for rows that must be edited.
6. **Storage:** align INSERT/UPDATE/DELETE with the agreed folder/path scope. Verify upload, same-path replacement, and deletion separately. Keep public download limited to assets intentionally public.
7. **Auth and role lifecycle:** inactive/missing/unsupported profiles must fail closed; changing a role must require a fresh session/role read; the deputy must never be able to change their own role or the primary admin's role.

## 4. Required code corrections before deputy testing

- Guard request exports in both UI and export handlers according to the final request policy.
- Make banner, specialist, and article saves report success only after the server confirms the write; do not silently treat local cache changes as successful online writes.
- Add an explicit table/operation allowlist to generic mutation helpers.
- Decide whether the deputy may see the Data/Connection tab; keep account/security settings and destructive local reset controls restricted to the primary admin if they are not part of the deputy's duties.
- Define a safe Storage replacement/cleanup workflow before adding object deletion.
- Keep the PIN as a local lock only; continue requiring a verified Auth session and active profile role.

## 5. Verification matrix

Before creating a deputy Auth user or applying any shared-project migration, test these cases against a safe environment or a separately approved test fixture:

- Primary admin: login, PIN, password recovery, token refresh, all intended CRUD, Storage upload/replace/delete, bulk sync, requests, and role administration.
- Deputy: allowed content reads/writes; prohibited review/request deletes; prohibited bulk sync; prohibited profile/role operations; Storage operations only within the approved scope.
- Unprofiled user, inactive profile, unsupported role, expired token, invalid refresh token: all privileged operations fail closed.
- Direct REST and Storage calls: verify server rejection for every prohibited operation, not just hidden buttons.
- Rollback: verify the exact previous policies/grants/functions can be restored without changing content rows or Auth users.

## Current decision

**Continue Preview-only preparation. No deputy account, SQL migration, RLS change, Storage policy change, or production-data change is authorized by this audit.**


## 6. Preview code hardening — 2026-12-29

The following changes were committed only to `tara-admin-hardening-phase2`. No Supabase mutation was performed.

### Implemented in Preview

- Added explicit table allowlists to the generic single-record upsert and delete helpers. The delete helper is deliberately narrower and does not expose generic deletion for service-image metadata or requests.
- Restricted request Excel/CSV export in both the rendered UI and the export handlers to the primary-admin capability. A content manager may still view requests if/when server RLS grants that read access, but cannot export them through these handlers.
- Restricted the Data/Connection tab to the primary-admin capability at tab navigation, rendering, and action-handler levels. This includes Supabase configuration edits, login/logout, pull/push, and local reset.
- Restricted local database reset to the primary-admin capability.
- Changed banner, specialist, and article save flows to wait for a successful Supabase response before updating the local DB, closing the edit form, refreshing the public UI, or showing an online-success toast.
- Those save flows now build a separate candidate object rather than mutating the currently displayed DB object before the server confirms the write. A failed server write therefore leaves the previously loaded local record unchanged.

### Scope and remaining verification

- The changes are client-side hardening only. They do not replace Supabase RLS, grants, or Storage policies.
- No deputy account was created and no RLS, SQL, Auth, profile, Storage policy, bucket, or production data was changed.
- No Storage object deletion/replacement cleanup was introduced. Existing uploads can still leave old objects behind; safe reference-aware cleanup remains a separate design/test item.
- No GitHub Actions CI result or browser end-to-end test has been established by this change. The source was re-fetched from GitHub and the changed sections were inspected, but a full browser test and JavaScript syntax validation remain outstanding.
- The next verification should test server-confirmed create/update/delete with the primary admin, confirm that failed requests leave local records unchanged, then test direct REST/Storage denial cases in an approved safe fixture before any deputy account or shared-project policy migration.


## 7. Follow-up verification — 2026-12-29 (supersedes earlier Storage notes)

**Verified branch head:** `8356bf53005407e98860146d201236fa7994f870`

The earlier sections above describe an earlier audit snapshot. The following follow-up supersedes any earlier statement that the current Preview source has no Storage deletion helper.

### Preview Storage deletion path

- The current `supaCleanupStorageImage()` scans exact references in `tara_banners.img`, `tara_specialists.img`, `tara_articles.img`, `tara_media.thumbnail`, `tara_service_images.storage_path`, and `tara_services.imgs`.
- It uses `limit=1` for each candidate/reference probe and preserves the file if any probe fails or finds a reference.
- After all reference probes pass, it sends a direct `DELETE` request to `/storage/v1/object/clinic-media/{path}`.
- The current source was inspected at the verified branch head. Its inline JavaScript passed a static syntax parse. This is not a browser or live Storage test.

### Exact Storage operation and narrow policy design

The Supabase Storage route registry identifies the direct single-object DELETE route as `storage.object.delete`. This is distinct from the SDK `remove()` operation, which uses `storage.object.delete_many`. The current Preview code uses the direct single-object route, so the matching operation-specific SELECT visibility policy must target `storage.object.delete`.

The current `storage.objects` policy inventory contains authenticated INSERT, UPDATE, and DELETE policies for `clinic-media`, each limited to `is_admin() OR has_role('content_manager')`. There is no SELECT policy.

**Proposed SQL only — not executed:**

```sql
create policy "Clinic media manager delete visibility"
on storage.objects
for select
to authenticated
using (
  bucket_id = 'clinic-media'
  and storage.allow_only_operation('storage.object.delete')
  and (is_admin() or has_role('content_manager'))
);
```

This proposal is intended to make SELECT visible only during the exact single-object delete operation, while preserving the existing DELETE policy as the actual deletion authorization. It does not grant object listing, authenticated download, signed URL creation, or general SELECT. It must remain unexecuted until the user separately approves a reviewed migration and rollback plan. Supabase documents operation-specific matching through `storage.allow_only_operation()`; the official Storage route registry distinguishes `storage.object.delete` from `storage.object.delete_many`.

### Role helper functions and security warnings — rechecked

- `public.current_user_role()`, `public.has_role(text)`, and `public.is_admin()` are owned by `postgres`, declared `SECURITY DEFINER`, and set an empty `search_path`.
- Their current ACL output grants execution to `authenticated` and the owner; no `anon` or `PUBLIC` execute grant was shown.
- Their bodies use `auth.uid()` to look up only the caller's own active profile. `has_role(text)` tests whether that caller has the requested role; `is_admin()` delegates to that check.
- These helpers are referenced by existing RLS policies on profiles, operational tables, service images, and Storage. Do not revoke authenticated EXECUTE or convert them to invoker blindly; doing so could break existing policy evaluation.
- Supabase's security advisor still reports the three authenticated SECURITY DEFINER warnings. In this design, they are used as RLS helper functions and their bodies are scoped to the calling UID; the warnings should be documented and revisited if the function bodies, grants, or exposure change.

### Current content RLS — rechecked

The current policies on `tara_articles`, `tara_banners`, `tara_clinic_content`, `tara_media`, `tara_requests`, `tara_reviews`, `tara_services`, and `tara_specialists` still use the existing primary administrator UID for authenticated management. Public SELECT policies remain separately scoped to public/published/approved content. `tara_service_images` management uses `is_admin()`. The deputy role is not yet granted these content-table management permissions by the current policy set.

### Auth advisory and Preview comparison

- Supabase still reports leaked-password protection as disabled. No Auth setting was changed.
- Current branch head is `8356bf53005407e98860146d201236fa7994f870`; static parsing found one inline script and no syntax errors.
- The branch compares as 33 commits ahead of `main`, zero behind. The compare lists `index.html`, `ADMIN-ROLE-AUDIT-REPORT.md`, and `ADMIN-ROLE-HARDENING-PLAN.md` as differing files. The `main` base commit remains `ab43f1d981a3827f6c3b993e85eedc41e3e1cef6`.
- No browser end-to-end test, live Storage deletion test, live CRUD test, SQL migration, policy change, Auth setting change, or deputy-account creation was performed.

### Current decision

Continue Preview-only preparation. Do not create the deputy account or change shared Supabase policies/Auth settings until the complete role migration, rollback, and safe end-to-end verification environment are approved.


## 8. Role migration package prepared — 2026-12-29

A separate review-only package was added at `ADMIN-ROLE-MIGRATION-PACKAGE.md` in the Preview branch.

It includes:
- Fresh read-only confirmation of the `profiles` role constraint, profile counts, table grants, helper-function definitions/ACLs, and existing RLS/Storage policy baseline.
- A conservative deputy capability matrix.
- A complete proposed additive RLS policy migration and a matching rollback transaction.
- Storage policy redesign: manager uploads restricted to `banners`, `specialists`, `articles`, and `motion-covers`; Storage UPDATE/DELETE remain admin-only; SELECT is restricted to the exact `storage.object.delete` operation for the admin.
- Manager requests are read-only and not exportable; reviews are read-only until column-scoped moderation is designed; service-image metadata and service image uploads remain admin-only until the multi-record flow is safe.
- Required preflight, positive/negative test matrix, Preview code alignment checklist, and separate account-provisioning procedure.

### Additional safety decisions
- No new table grants are proposed because the inspected authenticated grants already cover the catalog tables; profile INSERT/DELETE remains unavailable to authenticated users.
- No helper function, Auth setting, profile, role, Storage object, or clinic data was changed.
- The package explicitly records **NO-GO** for execution against the current shared Supabase project until an isolated test environment exists and the package is separately approved.
- The manager role remains uncreated. The Preview capability map remains fail-closed until server-side policy deployment and verification.

### GitHub verification after documentation commit
- Migration package commit: `8b10e157320dd3aea0567af3f1199f7ea2cab273`.
- Branch head at this check: `8b10e157320dd3aea0567af3f1199f7ea2cab273`.
- `main` remains `ab43f1d981a3827f6c3b993e85eedc41e3e1cef6`; Preview is 37 commits ahead and zero behind.
- Static structural check found 25 policies created and all 25 new policy names covered by rollback drops; both SQL transactions have one BEGIN and one COMMIT.
- No GitHub Actions push workflow run was returned for this commit. This does not confirm a Pages deployment.
- SQL has not been executed or integration-tested against Supabase; the structural check is not a database parser or authorization test.
