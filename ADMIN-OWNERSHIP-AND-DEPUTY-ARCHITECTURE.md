# Tara Clinic — Single Administrator Account & Client Handover

**Status:** Approved direction for Preview preparation. The user has clarified that no deputy administrator is wanted.
**Repository:** `khodadadimm-coder/Tara-catalog-preview`
**Branch:** `tara-admin-hardening-phase2`
**Supabase project:** Existing `Tara-clinic` (`aylgpodseqygocqguxjs`)

## 1. Correct operating model

The clinic will have **one primary administrator account**. During development and testing, the account remains under the developer's current email. At final handover, the email on that same Supabase Auth user is changed to the clinic owner's own email.

This is an email/account handover, not the creation of a deputy, second administrator, or replacement profile.

### Required properties
- Keep the same Auth user UUID when changing the email.
- Preserve the existing active `profiles` row, role, and all foreign-key/data relationships.
- Do not create a second administrator account merely to change the login email.
- Require the new email to be controlled by the clinic owner and verified through the supported Auth flow.
- After handover, the clinic owner controls the administrator email, password, recovery mailbox, and Supabase project/organization ownership.
- The developer's access is removed only after the owner has successfully signed in, tested password recovery, and confirmed control of the infrastructure.

## 2. Email change at handover

Preferred route:
1. The current administrator signs in with a valid Auth session.
2. The administrator requests an email change using the supported authenticated Supabase Auth user-update flow.
3. Supabase email confirmation requirements are completed. Do not bypass confirmation.
4. Verify that the Auth UID is unchanged and that the new email is confirmed.
5. Sign in again using the clinic owner's email and a newly chosen password.
6. Test the existing password-recovery flow using the new mailbox.
7. Confirm that the active profile and all admin capabilities remain intact.

If the current mailbox is unavailable, do not edit `auth.users` with ad-hoc SQL and do not expose a service-role key in the browser. Use a trusted, owner-controlled backend/project-owner process after identity verification. No such bypass is to be implemented as a public browser form.

## 3. If the owner forgets the login email

The public login page must not reveal the administrator's email or provide an unauthenticated email-change operation.

Safe recovery path:
1. The owner contacts the technical support contact recorded in the handover pack, or the verified Supabase project/organization owner.
2. The claimant's identity and authority to manage the clinic are verified out of band using the agreed handover records and direct confirmation by the clinic.
3. If the mailbox itself is inaccessible, recover that mailbox through its email provider first where possible.
4. If the owner has also lost access to the Supabase account that owns the project, follow Supabase's official account/organization recovery process. App-level password reset cannot recover the Supabase organization owner account.
5. After identity is verified, change the email on the existing Auth user through an authenticated, trusted process; preserve its UUID and profile.
6. Test sign-in and password recovery to the new email. Record the change in the handover log.

The Preview login screen may explain this process, but must never disclose the email, accept identity claims as proof, or directly mutate Auth from the browser.

## 4. Local PIN versus Supabase Auth

- The 4–6 digit PIN is a convenience lock for one browser/device only.
- It is not the administrator identity, not a database role, and not a substitute for Supabase Auth.
- Existing email-based Supabase password recovery remains the authoritative recovery path for the PIN reset workflow.
- If the email is forgotten, the user must use the out-of-band support path above; repeated guessed emails are not a recovery mechanism.

## 5. Supabase database and RLS implications

Changing the email on the **same Auth user** preserves the UID. Therefore UID-bound RLS policies and references to that UID do not need to be rewritten solely because the email changes.

Do not create a `deputy_admin` role, owner/deputy registry, deputy invitation flow, or owner-transfer RPC for this project. The clinic's single administrator is the owner after handover.

Any separate role/RLS hardening must be justified by an observed security requirement and tested in an isolated environment. No live SQL, Auth user, profile, RLS, Storage, or production-data changes are authorized by this document.

## 6. Infrastructure ownership handover

The Auth login email and Supabase project ownership are separate things. Final delivery must separately verify:
- Clinic owner has access to the Supabase organization and project.
- Recovery email and MFA/recovery options for the Supabase account are controlled by the clinic owner.
- GitHub repository ownership/admin access and deployment settings are transferred or shared appropriately.
- Hosting/domain/DNS ownership is controlled by the clinic.
- Required environment/configuration information is documented without placing secrets in source control or chat.
- Developer access is removed only after the clinic confirms successful independent operation.

## 7. Safety gates

- Work only on `tara-admin-hardening-phase2` in `Tara-catalog-preview`.
- Do not modify `main`, the published catalog, or live Supabase.
- Do not create test Auth users or alter real clinic records.
- Do not run ad-hoc SQL to change an Auth email.
- Do not place service-role/secret keys, passwords, recovery tokens, or private recovery details in browser code or GitHub.
- Do not claim real account recovery or RLS tests unless performed in a safe test environment.
