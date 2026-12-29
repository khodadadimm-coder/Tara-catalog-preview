# Tara Clinic — Admin Role Migration Package (Review Only)

**Status:** Prepared for review; NOT executed.
**Repository:** `khodadadimm-coder/Tara-catalog-preview`
**Branch:** `tara-admin-hardening-phase2`
**Supabase project:** existing `Tara-clinic` (`aylgpodseqygocqguxjs`)

> This is a proposed migration and rollback package only. It has not been run against Supabase. It does not create an Auth user, profile, role, test row, or Storage object. Do not paste the migration SQL into the shared project until the separate test-environment and approval gates below are satisfied.

## 1. Confirmed live baseline (read-only snapshot, 2026-12-29)

### Profiles and roles
- `public.profiles` columns: `id uuid` (PK/FK to `auth.users.id`), `full_name`, `email`, `phone`, `role`, `is_active boolean NOT NULL DEFAULT true`, timestamps.
- Role constraint permits exactly `admin`, `reception`, and `content_manager`.
- Snapshot counts: one profile, one active profile, one `admin`, zero `content_manager`, zero `reception`.
- `authenticated` has SELECT and UPDATE on `profiles`; no INSERT or DELETE grant was present in the inspected table grants. Existing policies are self-SELECT and admin-only ALL. No manager policy is proposed for `profiles`.

### Table grants
For `authenticated`, the inspected catalog tables already have SELECT, INSERT, UPDATE, DELETE table grants. `anon` has SELECT on public catalog tables and INSERT on `tara_requests`. These are SQL privileges; RLS remains the row/operation authorization boundary.
No new GRANT is included in this package. In particular, do not add profile INSERT/DELETE or role-management grants to `authenticated`.

### Existing RLS model
- RLS is enabled on the inspected tables.
- Current management policies on `tara_articles`, `tara_banners`, `tara_clinic_content`, `tara_media`, `tara_requests`, `tara_reviews`, `tara_services`, and `tara_specialists` are tied to the existing primary-admin UID.
- `tara_service_images` management currently uses `is_admin()`.
- Public read policies remain separate and expose only the existing public/published/approved/active subset.
- No current `content_manager` profile exists.

### Role helper functions
The existing `public.current_user_role()`, `public.has_role(text)`, and `public.is_admin()` functions:
- are owned by `postgres`;
- are `SECURITY DEFINER`, `STABLE`, and use an empty `search_path`;
- use `auth.uid()` and read only the caller's active profile;
- have EXECUTE granted to `authenticated` and owner in the inspected ACL; no `anon` or `PUBLIC` grant appeared.
They are already dependencies of RLS policies. This package does not alter their bodies, ownership, security mode, or grants. The Supabase advisor warnings should be tracked, but revoking EXECUTE blindly could break current RLS evaluation.

### Storage
- Bucket `clinic-media` is public, with a 5 MB limit and JPEG/PNG/WebP restrictions.
- Existing object policies are named `Clinic media manager upload`, `Clinic media manager update`, and `Clinic media manager delete`; all target `authenticated` and currently allow `is_admin() OR has_role('content_manager')` within the bucket.
- No `storage.objects` SELECT policy was present.
- The Preview uploader creates new objects with `x-upsert: false`; it does not replace an existing object at the same path.
- Verified upload prefixes in the current Preview source: `banners`, `specialists`, `articles`, `motion-covers`, and `services/<service-id>`.
- The current cleanup helper sends a direct single-object DELETE to `/storage/v1/object/clinic-media/{path}`. Supabase Storage identifies this as `storage.object.delete`. It is not the SDK bulk `remove()` operation `storage.object.delete_many`.
- Because the bucket is public, public URLs can be downloaded by anyone who knows them. It must contain only assets intended for public display, never private family documents.

## 2. Proposed deputy permission model

This is deliberately less privileged than the primary administrator.

| Area | Primary admin | Content manager (proposed) |
|---|---|---|
| Banners, specialists, clinic content, articles, media | Existing full management | Read all + create + edit; no row deletion |
| Services and service-image metadata | Existing full management | Read all; create/edit active service records and add image metadata; no service deactivation or image metadata update/delete |
| Family reviews | Existing full management | Read all only for now; moderation remains admin-only until column-scoped update enforcement is designed |
| Family requests | Existing full management | Read only; no export, insert, update, delete, or bulk sync |
| Storage `clinic-media` | Existing access across bucket | Upload only under approved application folders; update/delete remain admin-only; manager cannot list or authenticated-download objects |
| `profiles`, roles, account recovery/security | Existing admin-only model | No access beyond existing self-SELECT; no role or account administration |
| Bulk sync / data reset / Supabase configuration | Admin only | Prohibited |
| Auth user creation / profile provisioning | Project owner / approved admin process | Prohibited |

**Why content deletion remains admin-only:** the current Preview capability map already fails closed for deputy content deletion. Keeping it that way reduces the chance of accidental loss while allowing create/edit workflows. Storage cleanup after replacing an image remains available only within the approved asset folders and only after the Preview code's reference scan passes.

Requests are proposed as view-only and export remains admin-only. If the clinic later wants the deputy to follow up or export requests, that is a separate permission decision and must be designed with the relevant fields and handlers; it is not silently included here.

## 3. Proposed database policy migration SQL — NOT EXECUTED

### Preconditions
Do not run this SQL unless all are true:
1. A separate, safe Supabase test environment exists and the complete migration has passed there. The current shared project has no isolated database branch confirmed.
2. A fresh preflight snapshot matches Section 1 exactly, including the current primary-admin policy predicates, table grants, helper definitions/ACLs, and Storage policy expressions.
3. The primary admin has a verified working Auth login and out-of-band project-owner recovery.
4. The Preview client code has been reviewed so it does not expose manager delete, request export, bulk sync, account management, or data reset.
5. The migration and rollback have been reviewed by the project owner and explicitly approved.

The migration is additive for content tables: it leaves all existing primary-admin policies intact. Storage policies are replaced with narrower folder-scoped equivalents; their exact original definitions are included in the rollback section.

### 3.1 Content table policies

The following policies grant the manager SELECT + INSERT + UPDATE on the specified catalog content, but deliberately no DELETE. Services can only be created/edited while active; service-image metadata can be read/added but not updated/deleted. Reviews are read-only for the manager. Existing primary-admin policies are not dropped or modified.

```sql
begin;

-- Banners
create policy "tara_cm_select_banners"
on public.tara_banners for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_banners"
on public.tara_banners for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_banners"
on public.tara_banners for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Specialists
create policy "tara_cm_select_specialists"
on public.tara_specialists for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_specialists"
on public.tara_specialists for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_specialists"
on public.tara_specialists for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Clinic content
create policy "tara_cm_select_clinic_content"
on public.tara_clinic_content for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_clinic_content"
on public.tara_clinic_content for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_clinic_content"
on public.tara_clinic_content for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Articles
create policy "tara_cm_select_articles"
on public.tara_articles for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_articles"
on public.tara_articles for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_articles"
on public.tara_articles for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Media records
create policy "tara_cm_select_media"
on public.tara_media for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_media"
on public.tara_media for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_media"
on public.tara_media for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Services
create policy "tara_cm_select_services"
on public.tara_services for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_services"
on public.tara_services for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_services"
on public.tara_services for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Service image metadata
create policy "tara_cm_select_service_images"
on public.tara_service_images for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_insert_service_images"
on public.tara_service_images for insert to authenticated
with check (public.has_role('content_manager'));
create policy "tara_cm_update_service_images"
on public.tara_service_images for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Reviews: read-only, but do not insert or delete.
create policy "tara_cm_select_reviews"
on public.tara_reviews for select to authenticated
using (public.has_role('content_manager'));
create policy "tara_cm_update_reviews"
on public.tara_reviews for update to authenticated
using (public.has_role('content_manager'))
with check (public.has_role('content_manager'));

-- Requests: read-only. Export remains blocked in Preview.
create policy "tara_cm_select_requests"
on public.tara_requests for select to authenticated
using (public.has_role('content_manager'));

commit;
```

**Important semantics:** PostgreSQL permissive policies combine with OR. These manager policies add access only when the caller's active profile role is `content_manager`. The existing primary-admin policies remain in place. UPDATE has both `USING` and `WITH CHECK`, and the matching SELECT policy is included because UPDATE requires row visibility. There are intentionally no manager DELETE policies.

### 3.2 Storage policies

The Preview uploader uses these first-level folders: `banners`, `specialists`, `articles`, `motion-covers`, and `services`. The manager may upload only to these folders; the primary admin retains update/delete access to every object in `clinic-media`.

The Storage policy set is replaced atomically. For safety, manager access is upload-only within approved folders. UPDATE and DELETE are admin-only because the client-side reference scan can be bypassed by a direct Storage API call. The operation-specific SELECT policy is admin-only and permits SELECT visibility only while Storage is processing the exact single-object delete operation. It does not grant listing or authenticated download. When a manager replaces an image URL, the old object is retained for later admin cleanup rather than deleted by the manager.

```sql
-- Run in the SAME transaction as Section 3.1, before COMMIT.
drop policy "Clinic media manager upload" on storage.objects;
drop policy "Clinic media manager update" on storage.objects;
drop policy "Clinic media manager delete" on storage.objects;

create policy "Clinic media manager upload"
on storage.objects for insert to authenticated
with check (
  bucket_id = 'clinic-media'
  and (
    public.is_admin()
    or (
      public.has_role('content_manager')
      and (storage.foldername(name))[1] = any (
        array['banners','specialists','articles','motion-covers','services']::text[]
      )
    )
  )
);

create policy "Clinic media manager update"
on storage.objects for update to authenticated
using (
  bucket_id = 'clinic-media'
  and (
    public.is_admin()
    or (
      public.has_role('content_manager')
      and (storage.foldername(name))[1] = any (
        array['banners','specialists','articles','motion-covers','services']::text[]
      )
    )
  )
)
with check (
  bucket_id = 'clinic-media'
  and (
    public.is_admin()
    or (
      public.has_role('content_manager')
      and (storage.foldername(name))[1] = any (
        array['banners','specialists','articles','motion-covers','services']::text[]
      )
    )
  )
);

create policy "Clinic media manager delete"
on storage.objects for delete to authenticated
using (
  bucket_id = 'clinic-media'
  and (
    public.is_admin()
    or (
      public.has_role('content_manager')
      and (storage.foldername(name))[1] = any (
        array['banners','specialists','articles','motion-covers','services']::text[]
      )
    )
  )
);

create policy "Clinic media manager delete visibility"
on storage.objects for select to authenticated
using (
  bucket_id = 'clinic-media'
  and storage.allow_only_operation('storage.object.delete')
  and (
    public.is_admin()
    or (
      public.has_role('content_manager')
      and (storage.foldername(name))[1] = any (
        array['banners','specialists','articles','motion-covers','services']::text[]
      )
    )
  )
);
```

Do not broaden this SELECT policy to general SELECT, `object.list`, or authenticated download. Public downloads continue to work through the bucket's public URL behavior and are not granted by this SELECT policy.

**Overwrite is not enabled by this package.** The current uploader sets `x-upsert: false`. If same-path upsert is introduced later, separately verify the exact Storage operation and add only the minimum operation-specific SELECT visibility required for that operation. Do not assume the delete-only SELECT policy enables upsert. If a manager replaces an image, the previous Storage object is intentionally left in place until the primary admin performs cleanup; the Preview UI should eventually label this as pending admin cleanup instead of implying the manager deleted it.

### 3.3 Transaction handling

Section 3.1 and 3.2 are intended to be applied as one transaction. In the complete migration, put the Storage drop/create statements before the final `COMMIT` from Section 3.1; do not run the sections as separate commits. If any statement fails, issue `ROLLBACK` and inspect the error before retrying. Do not continue with a partially applied role migration.

## 4. Rollback SQL — NOT EXECUTED

Rollback removes only the newly added `tara_cm_*` policies, removes the operation-specific Storage SELECT policy, and restores the three original Storage policies. It does not touch table data, Auth users, profiles, role values, grants, or helper functions.

```sql
begin;

drop policy "tara_cm_select_banners" on public.tara_banners;
drop policy "tara_cm_insert_banners" on public.tara_banners;
drop policy "tara_cm_update_banners" on public.tara_banners;

drop policy "tara_cm_select_specialists" on public.tara_specialists;
drop policy "tara_cm_insert_specialists" on public.tara_specialists;
drop policy "tara_cm_update_specialists" on public.tara_specialists;

drop policy "tara_cm_select_clinic_content" on public.tara_clinic_content;
drop policy "tara_cm_insert_clinic_content" on public.tara_clinic_content;
drop policy "tara_cm_update_clinic_content" on public.tara_clinic_content;

drop policy "tara_cm_select_articles" on public.tara_articles;
drop policy "tara_cm_insert_articles" on public.tara_articles;
drop policy "tara_cm_update_articles" on public.tara_articles;

drop policy "tara_cm_select_media" on public.tara_media;
drop policy "tara_cm_insert_media" on public.tara_media;
drop policy "tara_cm_update_media" on public.tara_media;

drop policy "tara_cm_select_services" on public.tara_services;
drop policy "tara_cm_insert_services" on public.tara_services;
drop policy "tara_cm_update_services" on public.tara_services;

drop policy "tara_cm_select_service_images" on public.tara_service_images;
drop policy "tara_cm_insert_service_images" on public.tara_service_images;
drop policy "tara_cm_update_service_images" on public.tara_service_images;

drop policy "tara_cm_select_reviews" on public.tara_reviews;
drop policy "tara_cm_update_reviews" on public.tara_reviews;

drop policy "tara_cm_select_requests" on public.tara_requests;

drop policy "Clinic media manager delete visibility" on storage.objects;
drop policy "Clinic media manager upload" on storage.objects;
drop policy "Clinic media manager update" on storage.objects;
drop policy "Clinic media manager delete" on storage.objects;

-- Restore original Storage policies from the read-only baseline.
create policy "Clinic media manager upload"
on storage.objects for insert to authenticated
with check (
  bucket_id = 'clinic-media'
  and (public.is_admin() or public.has_role('content_manager'))
);

create policy "Clinic media manager update"
on storage.objects for update to authenticated
using (
  bucket_id = 'clinic-media'
  and (public.is_admin() or public.has_role('content_manager'))
)
with check (
  bucket_id = 'clinic-media'
  and (public.is_admin() or public.has_role('content_manager'))
);

create policy "Clinic media manager delete"
on storage.objects for delete to authenticated
using (
  bucket_id = 'clinic-media'
  and (public.is_admin() or public.has_role('content_manager'))
);

commit;
```

Run rollback only if the matching migration was applied and the policy names/definitions still match this package. If the preflight or migration was modified, construct rollback from the actual current `pg_policies` snapshot instead of blindly pasting this script.

## 5. Required preflight and postflight checks

### Before migration
- Re-run the exact policy inventory for all ten tables plus `storage.objects`.
- Verify RLS is still enabled for every target table.
- Verify table grants have not changed.
- Verify `profiles_role_check` still allows the three documented roles.
- Verify helper function definitions, owner, `SECURITY DEFINER`, empty search path, and ACLs have not changed.
- Verify the original Storage policy names and predicates exactly match Section 1.
- Verify no policy with any proposed `tara_cm_*` name already exists.
- Record the current primary-admin profile and confirm the corresponding Auth user can log in before proceeding.
- Take/verify a restorable database backup and retain the pre-migration policy export.

### After migration in a safe test environment
Test each account separately and use disposable fixtures only in that isolated environment.

| Test identity | Allowed | Must be rejected |
|---|---|---|
| Primary admin | Existing full intended CRUD, requests, reviews, bulk sync, account administration, all bucket paths | None of the currently intended admin actions |
| Content manager | Read unpublished content; create/edit permitted content; read reviews; read requests; upload/delete assets only in approved folders | Content-row DELETE; review INSERT/DELETE; request INSERT/UPDATE/DELETE/export; bulk sync; profile/role changes; account/security settings; Storage listing/download via authenticated API; delete outside approved folders |
| Authenticated user without profile | Only existing public content and self-profile behavior | All privileged content, request, review, and Storage mutations |
| Inactive profile | Same as no active role | All privileged operations |
| Unsupported role / reception | Only explicitly designed reception permissions (none in this package) | All content-manager and admin operations |
| Anonymous user | Existing public reads and constrained public request submission | Any authenticated-only operation |

Also test:
- Auth login, password reset, session refresh, role reload, and local PIN behavior.
- REST calls directly, not just hidden buttons.
- Storage upload under each approved prefix and a rejected unapproved prefix.
- Single-object DELETE using the same direct endpoint as Preview.
- Attempted Storage list and authenticated download; they must not become available through the new SELECT policy.
- Replace-image cleanup where an image is still referenced (file must remain) and where it is unreferenced (delete must be confirmed).
- Failed table write after upload; rollback must preserve the file/metadata if safe cleanup cannot be confirmed.
- Admin can still manage legacy objects in any existing bucket folder.
- Public website images continue loading from public URLs.

No live CRUD test against real clinic content should be used as a substitute for isolated fixtures.

## 6. Account provisioning — separate future approval

No deputy is created by this package.

After policy migration has passed in a safe environment and is separately approved:
1. The project owner creates/invites the Auth user through the Supabase Auth dashboard or another approved secure provisioning path. Do not put credentials in GitHub or browser code.
2. The project owner provisions exactly one matching `public.profiles` row with the Auth user's UUID, `role='content_manager'`, and `is_active=true`. Current authenticated table grants do not include profile INSERT; do not broaden them for convenience.
3. The deputy signs in, completes the normal local PIN setup, and the Preview client reloads the active role from `profiles`.
4. Run the positive and negative tests in Section 5 before using the account with real clinic operations.
5. Keep role changes and deactivation under primary-admin/project-owner control. Never allow the deputy to modify their own role or the primary admin's profile.

If a separate test environment is not available, stop before step 1. Do not create the account in the shared project merely to test whether it works.

## 7. Explicitly out of scope

- No SQL, RLS, Storage policy, GRANT, Auth setting, profile, or role change has been performed.
- No manager Auth user or profile has been created.
- No clinic data, real service, specialist, article, banner, review, request, or Storage object has been inserted, updated, or deleted.
- No new Supabase project or database branch has been created.
- No change to `main`, published Pages, or production hosting is included.
- Leaked Password Protection remains a separate Auth setting decision and is not mixed into this role migration.
- The existing SECURITY DEFINER advisor warnings remain documented; function grants/bodies are not changed by this package.

## 8. Go / no-go decision

**Current status: NO-GO for execution against the shared Supabase project.**

The policy design and rollback are prepared for review, but the project has no confirmed isolated database test environment and no deputy test account. The next safe milestone is review of this package and securing an isolated test environment. Only after that should the migration be tested, approved, and considered for the shared project.
