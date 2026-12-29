# Tara Clinic — Auth Email Recovery (Deferred SMTP)

**Status:** Custom SMTP setup is deferred. No provider account, DNS record, Supabase Auth setting, or credential has been changed.
**Target:** Existing Supabase project `Tara-clinic` (`aylgpodseqygocqguxjs`).

## Current decision

The clinic does not currently have a registered domain or access to domain DNS. Therefore the earlier Brevo/Resend custom SMTP proposal is not actionable and is not part of the current delivery path.

For now:
- Keep the existing Supabase built-in Auth email recovery flow.
- Do not disable email confirmation, weaken password requirements, or attempt to evade rate limits.
- Avoid repeated recovery-email requests; wait for the provider limit to reset and use only the newest recovery link.
- Do not create a deputy account until the approved owner/deputy database authorization model has been implemented and verified in an isolated environment.

## Owner recovery and handover

The primary owner must retain control of the Supabase organization/project account and its recovery email independently of the clinic's deputy account. If the owner loses access to the former mailbox, recovery must follow the official Supabase account/organization recovery process and the email provider's account recovery process. This is an out-of-band ownership safeguard, not a promise that it bypasses Supabase Auth email delivery limits.

During client handover:
1. Establish a client-controlled owner email and ensure the client controls the Supabase organization/project.
2. Verify owner access and recovery before changing the clinic's primary administrator.
3. Update Auth email/contact details only through the supported authenticated process.
4. Verify the new owner can sign in and complete a recovery test before removing developer access.
5. Provision the deputy only after the database policies and Preview UI have passed the agreed tests.

Never put passwords, SMTP credentials, access tokens, service-role keys, or recovery links in GitHub, source code, screenshots, or chat.

## Revisit custom SMTP only when

- The clinic owns or controls a registered domain.
- The clinic has working DNS access to publish the exact sender-verification records.
- A transactional email provider account is approved and the sender domain is verified.
- The owner explicitly approves the provider and Supabase SMTP configuration.

No SMTP provider or configuration is selected at this stage.
