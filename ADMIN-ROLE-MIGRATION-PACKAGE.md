# SUPERSEDED — DO NOT EXECUTE

This file is retained only as historical material. Any previous SQL or permission proposal in this file is obsolete and must not be run.

## Current approved direction

The clinic will use **one administrator account**. During development it remains under the developer's current email. At final handover, the email on the same Supabase Auth user is changed to the clinic owner's verified email.

No deputy administrator, second administrator account, `deputy_admin` role, owner/deputy registry, or deputy lifecycle RPC is part of the approved scope.

## Database implications

Changing the email on the same Supabase Auth user preserves the user's UUID. Therefore existing UID-bound RLS policies and profile relationships do not need to be rewritten solely to change the email.

Any unrelated database/RLS hardening must be separately justified, reviewed, and tested in an isolated environment. No SQL in this historical file is authorized.

No live Supabase schema, RLS, Storage policy, Auth user, profile, or production record has been changed by this plan.
