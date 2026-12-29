# Tara Clinic — Auth Email Delivery Recovery Plan

**Status:** Preparation only. No provider account, DNS record, Supabase Auth setting, or credential has been changed.
**Target:** Existing Supabase project `Tara-clinic` (`aylgpodseqygocqguxjs`).
**Scope:** Transactional authentication email delivery (password recovery and related Auth messages), not marketing email.

## 1. Decision

Use **Brevo Free SMTP** as the first candidate, subject to account approval and domain verification.

Why:
- Brevo documents a free tier with 300 email sends per day, including transactional email; no paid upgrade is required for the initial low-volume clinic use.
- Brevo supports SMTP relay and lists EU data hosting (France/Germany) for its transactional email service.
- Resend is a viable alternative, but its free tier is 100 emails/day and 3,000/month.

Provider quotas and terms can change; re-check the provider dashboard before relying on them. Free Brevo emails include Brevo branding. Do not send marketing campaigns through this Auth channel.

## 2. Required inputs — keep secrets out of GitHub and chat

The project owner must have:
- A domain controlled by the clinic (preferred sender domain or a dedicated subdomain).
- Access to the domain's DNS control panel.
- A Brevo account approved for transactional sending.
- A sender mailbox/address on that domain, e.g. `no-reply@<clinic-domain>`.
- The SMTP host, port, username, and SMTP key/password issued by Brevo.

Never place SMTP credentials, Supabase access tokens, service-role keys, or recovery links in `index.html`, GitHub, screenshots, or chat messages.

## 3. Brevo account and sender-domain setup

1. Create/sign in to Brevo and remain on the Free plan.
2. Open the transactional email / SMTP area and enable SMTP access if the account requires it.
3. Add the clinic's sending domain (or a dedicated subdomain such as `auth.<clinic-domain>`).
4. Publish the exact SPF/DKIM records supplied by Brevo in the domain DNS panel. Add/adjust DMARC carefully; do not create a second conflicting SPF record.
5. Wait for Brevo to verify the domain and sender. Do not proceed while the domain remains unverified or sending approval is pending.
6. Create/copy SMTP credentials. Use the SMTP key, not the normal account login password.

If the clinic does not yet control a domain, pause here. Do not use a random personal sender or invent DNS ownership.

## 4. Configure Supabase Auth — Dashboard only

After domain verification, the project owner should:
1. Open Supabase Dashboard → project `Tara-clinic` → Authentication → Emails → SMTP Settings (the label may vary slightly).
2. Enable Custom SMTP.
3. Enter the exact SMTP host, port (normally 587 with STARTTLS when supplied), username, SMTP key/password, sender name `کلینیک توانبخشی تارا`, and verified sender address.
4. Save the settings.
5. Confirm the SMTP configuration is enabled before testing.

Use the Dashboard rather than the Management API for the initial setup. Supabase documents that enabling custom SMTP in the Dashboard raises the default Auth email limit to 30 messages/hour. Do not disable email confirmation or weaken Auth security to work around rate limits.

**No configuration change has been made by this document.** The credentials must be entered directly by the owner in the Supabase Dashboard and must never be shared with the assistant.

## 5. Safe verification sequence

Use only the existing primary administrator account and a single controlled recovery attempt:
1. Confirm the Preview site's registered redirect URL remains the intended Preview URL.
2. Trigger one password-recovery email from Preview.
3. Confirm delivery and sender identity; check spam/quarantine if necessary.
4. Open the newest message only. Do not reuse an old recovery link.
5. Confirm the link returns to the Preview recovery page and shows the new-password + repeat-password form.
6. Set a new password without sharing it in chat.
7. Sign out, then sign in again with the new password and the existing local PIN.
8. Confirm the admin panel loads and its Supabase connection indicator is successful.
9. Record the date, provider message status, and outcome — never the password, SMTP key, access token, or full recovery URL.

Do not repeatedly request recovery emails. If a link expires, inspect provider delivery logs and Supabase Auth logs before requesting one new message.

## 6. Rollback

If Auth emails fail after enabling Custom SMTP:
1. Check provider SMTP logs, account approval, domain verification, SPF/DKIM, sender identity, port, username, and SMTP key.
2. Correct provider-side issues first.
3. If necessary, the owner may disable Custom SMTP in the Dashboard to return to the built-in provider temporarily. The built-in service remains severely limited (currently 2 emails/hour and recipient restrictions), so this is not a production solution.
4. Never disable email confirmation as a workaround.

## 7. Current blockers and authorization gates

- No Docker Desktop is installed; no local Supabase test stack is available yet.
- The Supabase organization is on the Free plan and has no development branches. No branch was created and no charge incurred.
- No clinic domain/DNS verification or Brevo account approval has yet been confirmed.
- No SMTP settings, Auth configuration, RLS policy, Storage policy, or production data has been changed.
- No deputy account should be created and the role migration SQL must remain unexecuted until a safe isolated test environment and explicit owner approval exist.

## 8. Official references

- Supabase custom SMTP: https://supabase.com/docs/guides/auth/auth-smtp
- Supabase Auth testing and built-in email limits: https://supabase.com/docs/guides/auth/testing-auth-flows
- Brevo Free plan limits: https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan
- Brevo transactional email: https://www.brevo.com/products/transactional-email/
- Resend pricing (alternative): https://resend.com/pricing
