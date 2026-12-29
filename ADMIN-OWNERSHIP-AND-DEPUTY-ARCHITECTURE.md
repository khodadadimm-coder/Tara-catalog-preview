# Tara Clinic — Primary Owner & Deputy Administrator Architecture

**Status:** Approved architecture baseline; Preview documentation only. No Supabase SQL or live account changes have been made.
**Repository:** `khodadadimm-coder/Tara-catalog-preview`
**Branch:** `tara-admin-hardening-phase2`
**Supabase:** Existing project `Tara-clinic` (`aylgpodseqygocqguxjs`)

## 1. User-approved operating model

The clinic must be independently operable after handover. The system therefore has two distinct administrator authorities:

### Primary administrator (owner)
- Full authority over all day-to-day clinic operations.
- Sole authority to appoint, replace, suspend, or revoke the deputy.
- Sole authority to change administrator roles, ownership, account security settings, and administrator recovery contacts.
- Sole authority to access sensitive system configuration and perform ownership transfer.
- Cannot be demoted or replaced by the deputy.

### Deputy administrator
- Full daily operational authority: create, read, update, and delete specialists, services, banners, articles, clinic content, media, service images, and related catalog records.
- Full operational authority over family requests and reviews, including viewing, following up, moderating, and deleting records where the application supports those operations.
- Can upload, replace, and remove public clinic assets through safe application workflows.
- Cannot create, edit, disable, promote, demote, or delete administrator accounts; cannot appoint another deputy; cannot change the primary owner; cannot transfer ownership; cannot access project credentials, Auth configuration, database policies, or infrastructure settings.

The deputy is not the old restricted `content_manager` role. The old migration package's limited permissions are superseded.

## 2. Authorization source of truth

Do not rely on a browser-side role map, local PIN, user-editable Auth metadata, or a hard-coded historical user UUID as the authorization boundary.

The final database design must establish an explicit, protected ownership record with:
- Exactly one primary-owner Auth UID.
- Zero or one deputy Auth UID.
- A singleton/unique invariant so two primary owners or two deputies cannot be created accidentally.
- A foreign-key relationship to `auth.users` where supported, with corresponding active `public.profiles` rows.
- A controlled ownership-transfer operation; no direct client UPDATE/INSERT/DELETE on the ownership record.

The existing `public.profiles.role` constraint currently allows `admin`, `reception`, and `content_manager`. Do not assume it already supports `deputy_admin`. The final migration must deliberately reconcile the role constraint and existing profile rows. The ownership record, not a mutable client claim, is authoritative for primary-owner identity. The deputy identity must likewise be checked against the protected record and an active profile.

### Concrete role and ownership representation

- Keep `profiles.role = 'admin'` as the primary-owner profile label, but it is not sufficient by itself to grant owner privileges.
- Add `deputy_admin` to the allowed role values for the deputy profile. Keep `reception` and legacy `content_manager` only as non-owner/non-deputy roles unless a later permission model is separately approved.
- Add a protected singleton ownership/control record (for example in a non-exposed schema) with `primary_owner_uid` and nullable `deputy_uid`. Enforce one singleton row and ensure the two UIDs cannot be equal.
- The active profile role and protected UID assignment must agree: the owner UID must have an active `admin` profile; the deputy UID must have an active `deputy_admin` profile. A missing or inconsistent row denies privileged access.
- Only the existing owner bootstrap/migration may initialize the first owner record. Subsequent deputy assignment, revocation, and ownership transfer must go through owner-verified server-side operations. No browser client may write the control record directly.
- Auth user invitation/deactivation requires the Supabase Auth Admin API and therefore belongs in a protected Edge Function/backend endpoint. Never put a service-role key in `index.html`. The endpoint must validate the caller's current owner identity server-side before acting.

Use narrowly scoped database helpers such as `is_primary_admin()` and `is_deputy_admin()` (names are design labels until the final schema review). Helpers must:
- Derive identity from `auth.uid()` and protected database state.
- Reject missing, inactive, or inconsistent profiles.
- Be safe against recursive RLS evaluation and search-path hijacking.
- Have the minimum required EXECUTE grants.
- Never trust `raw_user_meta_data` / user-editable `user_metadata` for authorization.

Existing `is_admin()`, `has_role(text)`, and `current_user_role()` functions are policy dependencies. Do not change or revoke them until every dependency and intended legacy behavior has been inventoried. The migration must either preserve compatibility or update all dependent policies atomically.

## 3. Permission matrix

| Capability | Primary owner | Deputy |
|---|---:|---:|
| Public catalog operations (all CRUD) | Yes | Yes |
| Specialists, services, banners, articles, clinic content | Yes | Yes |
| Media and service-image metadata | Yes | Yes |
| Storage upload, replace, delete of approved public assets | Yes | Yes |
| Family requests: view, follow-up, update, delete | Yes | Yes |
| Family reviews: view, moderate, update, delete | Yes | Yes |
| Operational exports | Yes | Yes |
| Bulk catalog synchronization | Yes | Only if the final implementation is transaction-safe and explicitly allowlisted |
| Create/revoke deputy | Yes | No |
| Create/manage administrator accounts and roles | Yes | No |
| Change primary owner / transfer ownership | Yes | No |
| Auth recovery/security and Supabase project settings | Owner/project owner only | No |
| Database schema, RLS, Storage policies, API secrets | Owner/project owner only | No |
| Local PIN | Device convenience only | Device convenience only |

Bulk sync is not a separate privilege to assume. Before enabling it for the deputy, every table and operation must be allowlisted, atomicity/failure handling reviewed, and server-side RLS tested. Individual CRUD remains the required baseline. Current `tara_requests` has no generic `id` column; the Preview currently uses `code` as the `on_conflict` key. Before request update/delete is implemented for either role, verify that `code` has a real unique constraint and use it as the stable row key (or add a safe migration in the isolated test environment). Do not pass requests through generic `id`-based helpers.

## 4. Database and Storage enforcement requirements

- RLS must enforce the matrix on every exposed `tara_*` table, including `tara_service_images`, `tara_requests`, and `tara_reviews`.
- Both administrators must have the intended daily CRUD through server-side policies, not merely visible controls.
- Only the primary owner may manage profiles, roles, the ownership record, and administrator lifecycle.
- UPDATE policies must include correct `USING` and `WITH CHECK`; SELECT visibility required for UPDATE must be considered.
- Storage object policies must authorize the deputy's approved asset folders for INSERT, UPDATE, and DELETE as required by the actual UI. Public-read behavior must remain intentional because `clinic-media` is a public bucket.
- Storage deletion must not orphan referenced images. The current client-side reference scan is conservative but is not a security boundary and does not guarantee atomicity. The final workflow must verify references server-side or use a safe transactional/RPC design.
- Service-image metadata and service-row changes must be atomic or have verified compensating rollback.
- Keep service-role/secret keys out of browser code and GitHub.

## 5. Safe administrator lifecycle

1. The existing verified owner remains the only primary owner during migration.
2. The primary owner invites/provisions the deputy through a controlled Auth process; never place passwords or recovery links in source control.
3. The deputy profile and protected deputy assignment are created only after the server-side policies are deployed and verified.
4. The primary owner can replace or revoke the deputy without affecting ownership.
5. Ownership transfer requires fresh primary-owner authentication, explicit confirmation, a transaction that preserves exactly one owner, and an auditable handover. The former owner must not retain owner-only capabilities after transfer.
6. If the owner loses access to the prior email, recovery must use an independently controlled Supabase project-owner/organization recovery path. The deputy cannot recover or seize ownership.

## 6. Preview implementation sequence

1. Keep all work on `tara-admin-hardening-phase2`; do not modify `main`, the published catalog, or live Supabase.
2. Finish the source inventory of every admin tab, handler, direct REST call, bulk path, and Storage mutation.
3. Replace the provisional `admin/content_manager` UI model with explicit primary-owner/deputy capabilities only after the final schema contract is documented.
4. Add a dedicated primary-owner-only administrator management area and safe invitation/revocation/transfer workflows.
5. Make every mutation await server confirmation before showing success or mutating persisted local state.
6. Ensure deputy operational CRUD covers all agreed tables and Storage paths; keep system/security settings owner-only.
7. Do not create real Auth users or test CRUD against clinic records.

## 7. Mandatory gates before shared Supabase changes

The existing Supabase Free project has no isolated database branch confirmed. No local Supabase test stack is currently available. Therefore:
- Do not execute migration SQL on the shared project as an experiment.
- First establish a safe isolated test environment (local Supabase or a separately approved isolated project).
- Take a fresh schema, grants, RLS, function, dependency, and Storage-policy snapshot.
- Test migration and rollback against representative schema, with owner/deputy/unauthorized/inactive/no-profile cases.
- Verify every allowed and denied operation directly against PostgREST and Storage, not only the UI.
- Confirm owner recovery and a verified owner login before any production migration.
- Obtain explicit approval before applying the final reviewed migration to the shared project.

If no isolated environment can be made available without cost or production risk, complete Preview code and documentation, but clearly mark database activation and production readiness as blocked. Never represent a client-only Preview as securely role-separated.

## 8. Email recovery decision

No clinic domain is currently registered and no DNS control is available. Custom SMTP through Brevo/Resend is therefore deferred, not a current workstream. Keep the existing Supabase Auth email recovery path without weakening confirmation or rate limits. Document owner-controlled out-of-band project recovery separately; do not promise it bypasses provider rate limits. Revisit custom SMTP only after the clinic controls a domain and DNS.

## 9. Current safety status

- User has approved the owner/deputy permission model described above.
- This approval authorizes architecture and Preview preparation only; it does not authorize changes to shared Supabase.
- Existing live Supabase schema still has the legacy role constraint and policies tied to the historical primary-admin identity.
- No deputy account/profile has been created.
- No live SQL, RLS, grants, Auth, Storage policy, bucket, or production data has been changed.
- The previous `ADMIN-ROLE-MIGRATION-PACKAGE.md` is superseded and must not be executed.
- The email SMTP plan is deferred until a clinic-owned domain and DNS access exist.
