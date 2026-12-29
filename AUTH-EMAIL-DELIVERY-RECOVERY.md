# Tara Clinic — Auth Email Recovery and Single-Owner Handover

**Status:** Existing Supabase Auth email recovery remains in use. Custom SMTP is deferred. No provider account, DNS record, Auth setting, or credential has been changed.
**Project:** `Tara-clinic` (`aylgpodseqygocqguxjs`)

## Current password recovery

- Keep the existing Supabase Auth password-recovery flow.
- Do not disable email confirmation, weaken password requirements, or evade rate limits.
- If rate-limited, wait for the provider limit to reset and use only the newest valid recovery link.
- The local 4–6 digit PIN is only a device lock. Resetting it does not replace Supabase Auth verification.

## If the administrator forgets the login email

The public panel must not reveal the registered email or permit an unauthenticated email change.

1. Contact the technical support contact supplied in the handover pack, or the verified Supabase project/organization owner.
2. Verify the claimant's identity and authority to manage the clinic out of band.
3. If the owner has merely forgotten the address, identify the existing account through the trusted project-owner process.
4. If the mailbox is inaccessible, recover it through the mailbox provider where possible.
5. If the Supabase project-owner account is also inaccessible, use Supabase's official account/organization recovery process. The clinic panel's password-reset flow cannot recover project ownership.
6. After verification, change the email on the existing Auth user through a trusted authenticated process; preserve the UUID and profile.
7. Test sign-in and password recovery to the new mailbox and record the recovery event without storing secrets.

The Preview “forgot email” guidance is not itself proof of identity and must not expose account details.

## Final handover

1. The clinic owner provides and verifies an email mailbox they personally control.
2. Change the email on the current Auth user using the supported authenticated Supabase Auth user-update flow. Complete all configured confirmations.
3. Verify the Auth UID remains unchanged and the active profile/role is preserved.
4. The clinic owner sets a new password and completes a password-recovery test.
5. Transfer Supabase organization/project ownership, GitHub repository access, and hosting/domain/DNS separately.
6. Remove developer access only after the clinic owner confirms independent access to the panel and infrastructure.

## Custom SMTP

The clinic has no registered domain/DNS access at this stage. Custom SMTP remains deferred until the clinic controls a domain, DNS records, and an approved transactional email provider. Do not add a new recurring service or cost without approval.

## Security prohibitions

Never put passwords, recovery links, access tokens, service-role keys, or private identity documents in GitHub, source code, screenshots, or chat. Never change `auth.users` by ad-hoc SQL for this handover.
