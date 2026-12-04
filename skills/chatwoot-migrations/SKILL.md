---
name: chatwoot-migrations
description: Migrate to Chatwoot from Zendesk, Freshdesk, Intercom, or Front. Use when moving customer support data from another platform to Chatwoot.
---

# Chatwoot Migrations

Guides for migrating from other customer support platforms to Chatwoot.

## Native Data Imports (v4.16–v4.20.3)

- **All plans supported (v4.20.0):** Built-in data imports are available across all Chatwoot plans.
- **Intercom native import (v4.16.0):** Direct import flow for migrating data from Intercom.
- **Freshdesk native import (v4.17.0):** Direct import flow for migrating data from Freshdesk.
- **CSV contact-to-Company linking (v4.20.3):** CSV contact imports automatically link contacts to **Companies** by company name or email domain.

## From Zendesk

1. Export Zendesk data (conversations, contacts, articles)
2. Import to Chatwoot via API
3. Recreate inboxes and teams
4. Test and switch DNS

See `articles/migrations/1696162432-how-to-migrate-from-zendesk-to-chatwoot.md`.

## From Freshdesk

Use the native Freshdesk import flow (v4.17.0+) or follow the migration guide:
See `articles/migrations/1696159781-how-to-migrate-from-freshdesk-to-chatwoot.md`.

## From Intercom

Use the native Intercom import flow (v4.16.0+) or follow the migration guide:
See `articles/migrations/1696162098-how-to-migrate-from-intercom-to-chatwoot.md`.

## From Front

See `articles/migrations/1696163019-how-to-migrate-from-front-to-chatwoot.md`.

## WhatsApp: Embedded to Manual

Migrate a WhatsApp Embedded Signup inbox to manual setup.
See `articles/other-topics/1783938358-migrate-a-whats_app-embedded-signup-inbox-to-manual-setup.md`.

## General Migration Tips

- Export all data before deactivating old platform
- Map agents and teams first
- Test with a small group before full rollout
- Keep old platform active during transition
- Notify customers about the change
- Monitor CSAT scores during the first weeks post-migration
