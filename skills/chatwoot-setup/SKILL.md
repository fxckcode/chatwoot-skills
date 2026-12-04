---
name: chatwoot-setup
description: Set up a Chatwoot account, configure agents, teams, inboxes, labels, roles, SAML SSO, and notification preferences. Use when the user needs to create or configure a Chatwoot workspace.
---

# Chatwoot Setup

Set up and configure a Chatwoot workspace for production use.

## Account & Workspace

1. Go to https://app.chatwoot.com and sign up
2. Confirm email and set workspace name
3. Complete or skip onboarding wizard

See `articles/setup-account/1677242820-create-your-chatwoot-account.md`.

## Profile & General Settings

| Setting | Article |
|---------|---------|
| Personal profile | `articles/setup-account/1677477447-customizing-your-personal-profile.md` |
| General settings | `articles/setup-account/1677480617-customizing-your-general-settings.md` |
| Notifications | `articles/setup-account/1731478912-setting-up-notifications.md` |

## Agents

Add agents via **Settings → Agent Management**:

- Agents receive email invitations
- Roles: **Agent** (default), **Administrator** (full access)
- Granular roles available in v3.18+ (`articles/features-explained/1741923706-manage-team-access-control-with-flexible-role_based-permissions.md`)

See `articles/setup-account/1677482414-adding-agents.md`.

## Teams

**Settings → Teams** → Create team, add agents:

- Route conversations to specific teams
- Filter by team in reports

See `articles/setup-account/1677492970-adding-teams.md`.

## Inboxes

**Settings → Inboxes** → Add inbox:

- Each inbox connects to a channel (WhatsApp, Email, Website, etc.)
- Configure auto-assignment, collaborators, and business hours

See `articles/setup-account/1677492191-adding-inboxes.md`.

## Labels

**Settings → Labels**:

- Color-coded categories for conversations
- Apply from conversation side panel
- Display on sidebar for filtering

See `articles/features-explained/1677496066-how-to-add-labels.md`.

## Custom Attributes

Define custom fields for contacts and conversations:

- Types: text, number, date, dropdown, checkbox
- Use in automations, campaigns, and API

See `articles/features-explained/1677502327-how-to-create-and-use-custom-attributes.md`.

## Security & Authentication (2FA & SAML SSO)

- **Account-level mandatory 2FA (v4.19.0):** Enforce two-factor authentication across all users in the account from security settings.
- **SAML SSO (Enterprise):** Configure under **Settings → Login & Authentication** (supports Okta, Azure AD, Google Workspace).
- **SAML metadata URLs & auto certificate refresh (v4.20.0):** Point Chatwoot to an IdP metadata URL so SAML signing certificates refresh automatically without manual rotation.

See `articles/advanced-features/1758635327-setting-up-saml.md`.

## Agent Capacity

Limit concurrent conversations per agent:

- **Settings → Agent Capacity**
- Prevents overload

See `articles/advanced-features/1741998212-agent-capacity.md`.
