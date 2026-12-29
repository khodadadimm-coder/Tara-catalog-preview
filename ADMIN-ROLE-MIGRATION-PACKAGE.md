# SUPERSEDED — DO NOT EXECUTE

This file is retained only as historical audit material.

**The SQL and permission model below are obsolete. Do not run any statement in this file.**

The user has approved a different target architecture documented in `ADMIN-OWNERSHIP-AND-DEPUTY-ARCHITECTURE.md`:
- Primary administrator is the sole owner with exclusive authority over deputy assignment, administrator roles, ownership transfer, recovery/security, and infrastructure settings.
- Deputy administrator has full day-to-day CRUD, including specialists, services, banners, articles, media, service images, requests, and reviews, but cannot manage administrators or ownership.
- Deputy is not equivalent to the old restricted `content_manager` role.

The old proposal restricted deputy deletion, service-image operations, request management, and review moderation. It also used the legacy `content_manager` role and does not implement a protected primary-owner/deputy identity model. It must not be adapted piecemeal.

No SQL in this file has been executed. No live Supabase policy, grant, function, profile, Auth user, Storage policy, bucket, or production record has been changed.

Before a new migration is drafted, establish an isolated test environment, take a fresh inventory of schemas/grants/RLS/functions/dependencies/Storage policies, and design the complete owner/deputy migration and rollback as a single reviewed package. See the authoritative architecture document.
