# Tara Clinic — Administrator Account and Infrastructure Handover Checklist

**Purpose:** Transfer the existing single administrator account and project control to the clinic owner.
**Do not store passwords, OTP codes, recovery links, API secrets, or service-role keys in this document.**

## A. Before handover

- [ ] Confirm the clinic owner's preferred email address is active and personally controlled by the owner.
- [ ] Confirm the owner can receive and open messages at that address.
- [ ] Confirm the current administrator can sign in to the existing Supabase Auth account.
- [ ] Record the existing Auth UID in a secure handover record, not in public documentation, so it can be compared after the email change.
- [ ] Confirm the owner has an appropriate Supabase account and can be invited/transferred into the project organization.
- [ ] Confirm the clinic's GitHub repository ownership/admin access and hosting account can be transferred or shared.
- [ ] Confirm domain/DNS ownership if a domain is registered later.
- [ ] Fill the support contact details below before giving this checklist to the clinic.

## B. Change the administrator email on the same Auth user

- [ ] Sign in to the existing administrator account.
- [ ] Request the email change through the supported authenticated Supabase Auth user-update flow.
- [ ] Complete the email confirmation required by the project's Auth settings.
- [ ] Verify the Auth UID is unchanged.
- [ ] Verify the existing active `profiles` row and administrator role remain associated with that UID.
- [ ] Sign in using the clinic owner's email and a newly chosen password.
- [ ] Test password recovery through the clinic owner's new mailbox.
- [ ] Confirm all expected administrator operations still work.
- [ ] Do not create a second administrator account just to change the login email.

## C. Forgotten email or inaccessible mailbox

- [ ] If the owner forgets the login email, direct them to the support contact below or the verified Supabase project owner.
- [ ] Verify identity and authority out of band before any account change.
- [ ] If the mailbox is inaccessible, use the mailbox provider's recovery process first where possible.
- [ ] If the Supabase project-owner account is inaccessible, use Supabase's official account/organization recovery process.
- [ ] Change the email on the existing Auth user only through a trusted, authenticated process.
- [ ] Verify the same Auth UID, profile, role, sign-in, and password recovery after the change.
- [ ] Record who approved and completed the recovery, without recording secrets.

## D. Infrastructure ownership

- [ ] Clinic owner has verified access to the Supabase organization and project.
- [ ] Clinic owner controls the Supabase account's recovery email and MFA/recovery options.
- [ ] Clinic owner has the required GitHub repository access and controls repository/deployment settings.
- [ ] Clinic owner controls hosting and domain/DNS accounts, where applicable.
- [ ] Required configuration and operational instructions are handed over securely.
- [ ] Developer access is removed only after the owner confirms independent access to the panel and infrastructure.

## E. Support contact — must be completed before final delivery

- Technical support contact/person: **[to be completed]**
- Support phone or approved contact channel: **[to be completed]**
- Supabase project/organization owner contact: **[to be completed]**
- Escalation route if the mailbox and Supabase owner account are both inaccessible: **[to be agreed]**

Do not publish private contact details in the public catalog. Supply this completed section privately to the clinic owner.

## F. Final acceptance

- [ ] Owner confirms successful panel login.
- [ ] Owner confirms password recovery.
- [ ] Owner confirms the login email is theirs and accessible.
- [ ] Owner confirms control of Supabase, GitHub, and hosting.
- [ ] Owner confirms the developer no longer needs ongoing access.
- [ ] Handover date and acceptance recorded: **[to be completed]**
