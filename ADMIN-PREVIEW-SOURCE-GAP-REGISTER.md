# Preview Source Gap Register — Single Administrator Handover

**Date:** 2026-12-30
**Branch:** `tara-admin-hardening-phase2`
**Authoritative design:** `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md`
**Status:** Source inspection and Preview-only support guidance. No live Supabase changes.

## 1. User's confirmed target

There is one administrator account. It remains under the developer's current email during development. At final handover, the email on that same Supabase Auth user changes to the clinic owner's email. No deputy account or second administrator is required.

## 2. Existing source behavior

- `supaLogin(email, pass, cb)` authenticates using Supabase Auth and verifies the returned session.
- `supaWhoami()` obtains the actual Auth UID and email from the authenticated endpoint.
- `supaLoadRole()` reads the active profile role from `public.profiles`; privileged actions fail closed if the profile is missing/inactive/unsupported.
- The local 4–6 digit PIN is device-local convenience only; it is not authorization.
- `taraRequestAdminRecovery()` asks for the account email and calls the Supabase recovery endpoint. It does not discover a forgotten email.
- The login/PIN screen previously had no explicit guidance for the case where the administrator forgot the email address.

## 3. Preview change in this delivery

Add a separate **“فراموشی ایمیل ورود؟”** action beside the existing password/PIN recovery action. It explains:
- Do not guess email addresses or repeatedly request recovery messages.
- Contact the technical support contact in the handover pack or the verified Supabase project owner.
- After out-of-band identity verification, change the email on the existing Auth user, preserving the UUID and profile.
- If access to the Supabase project-owner account is also lost, use Supabase's official account/organization recovery process.
- The public page never reveals the registered email or permits an unauthenticated email change.

This is recovery guidance, not a self-service identity-verification mechanism.

## 4. Handover requirements

1. Keep the current Auth user during development.
2. At handover, verify the clinic owner's mailbox and change email on the same Auth user using the supported authenticated flow.
3. Verify unchanged Auth UID, active profile, role, and operational access.
4. Have the clinic owner set a new password and complete a real password-recovery test.
5. Transfer Supabase project/organization, GitHub repository, and hosting/domain ownership separately.
6. Remove developer access only after the owner confirms independent control.

## 5. Explicitly out of scope

- No deputy administrator or `deputy_admin` role.
- No second Auth account for the clinic owner.
- No public “show my admin email” endpoint.
- No phone/SMS login or recovery in this phase; recycled phone numbers and SMS-provider dependencies require a separate security/cost review.
- No custom SMTP until the clinic owns a domain and DNS access.
- No SQL, RLS, Storage, Auth-user, profile, or production-data mutation on the shared Supabase project.

## 6. Verification limits

Static source checks can verify that the guidance button and text are present. They cannot prove:
- Supabase email delivery or confirmation behavior.
- That an email change preserves a live account's UID (this is a documented Auth behavior to verify during controlled handover).
- That the owner controls the Supabase organization, GitHub repository, or hosting account.
- Successful recovery from a forgotten mailbox.

These must be tested at handover with the clinic owner and the appropriate provider accounts.
