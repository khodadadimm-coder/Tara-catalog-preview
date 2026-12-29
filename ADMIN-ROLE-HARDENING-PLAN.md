# Tara Admin Hardening — Single Owner Handover Plan

**Authoritative design:** `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md`
**Repository:** `khodadadimm-coder/Tara-catalog-preview`
**Working branch:** `tara-admin-hardening-phase2`
**Safety boundary:** Preview branch only. No live Supabase changes are authorized.

## Approved target

- One administrator account only.
- Keep the current developer-controlled Auth account during implementation.
- At final delivery, change the email on that same Auth user to the clinic owner's verified email.
- Preserve the Auth UID, existing profile, role, and data relationships.
- Give the clinic owner control of Supabase project/organization, GitHub, hosting, and domain/DNS separately.
- No deputy account, second admin, or deputy-management UI.

## Work sequence

### Phase A — Preview source and recovery UX
1. Keep the existing Supabase Auth password recovery flow.
2. Keep the local PIN as a device-only lock, never as the authority for database access.
3. Add a clear “forgot login email” guidance action that does not reveal the registered email or change Auth details.
4. Document out-of-band identity verification through the handover support contact or verified project owner.
5. Keep all recovery secrets and credentials out of GitHub and browser code.

### Phase B — Same-account email handover
1. Verify the clinic owner's mailbox is accessible and controlled by them.
2. Sign in to the existing administrator account.
3. Change the email using the supported authenticated Supabase Auth flow and complete required confirmations.
4. Verify the Auth UID is unchanged and the existing profile/role still authorizes the administrator.
5. Have the owner set a new password and test password recovery through the new mailbox.
6. Remove developer access only after successful owner sign-in and recovery test.

### Phase C — Forgotten email and account-loss recovery
1. Never reveal the administrator email to an unauthenticated browser.
2. Direct the owner to the support contact in the handover pack or verified Supabase project owner.
3. Verify the claimant out of band using handover records and direct confirmation by the clinic.
4. If the mailbox is inaccessible, use the mailbox provider's recovery process first.
5. If the Supabase project-owner account is inaccessible, use Supabase's official account/organization recovery process; the app's Auth reset link cannot recover project ownership.
6. After verification, update the existing Auth user's email through a trusted, authenticated process; preserve the UUID/profile.
7. Log the handover/recovery event without recording passwords, tokens, or recovery links.

### Phase D — Release readiness
1. Static JavaScript syntax checks and review of the recovery guidance.
2. Test the existing Auth recovery flow with the current administrator when email rate limits permit.
3. At handover, test email change, owner sign-in, and password recovery with the clinic owner.
4. Verify independent access to Supabase, GitHub, and hosting.
5. Compare Preview against main and review every changed file before any release decision.

## Current blockers

- The clinic has no registered domain or DNS control; custom SMTP remains deferred.
- No isolated Supabase database branch or local test stack is available.
- Live Supabase policies and the existing admin UID are unchanged.
- Email change and forgotten-email recovery have not been tested with the clinic owner's account because handover has not occurred.

## Non-negotiable safety rules

- Work only on `tara-admin-hardening-phase2` in `Tara-catalog-preview`.
- Never alter `main`, the published catalog, or live Supabase without separate explicit approval.
- Never create test Auth users or use actual clinic records as fixtures.
- Never claim successful email delivery, email change, RLS, Storage, or Pages deployment unless that exact test/result was observed.
