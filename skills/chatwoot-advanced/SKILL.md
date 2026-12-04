---
name: chatwoot-advanced
description: Configure Chatwoot advanced features — automation rules, webhooks, SLA policies, assignment rules, agent bots, audit logs, dashboard apps, and custom attributes. Use when setting up automation, integrations, or governance features.
---

# Chatwoot Advanced Features

Advanced capabilities for automation, governance, and extensibility.

## Automation Rules

Create if-this-then-that rules for conversations:

```yaml
trigger: conversation_created
conditions:
  - attribute: inbox_id
    operator: equal_to
    value: "1"
actions:
  - action: add_label
    value: "auto-responded"
  - action: send_email_transcript
```

### Available Conditions

- Conversation attributes (status, priority, inbox)
- Message content, contact attributes
- Business hours timing
- **Additional conditions for delayed automations** (v4.18.0)
- **AI-evaluated conditions** and **AI label/priority suggestions** (v4.19.0)

### Available Actions

- Change status, priority, assignee
- Add/remove labels, send message, email transcript
- Mute conversation

See `articles/advanced-features/1677689800-how-to-use-automation.md`.

## Conversation Monitors

- **Conversation monitors (v4.19.0):** Continuously watch conversations against configured criteria and trigger alerts (including Slack monitor alerts) when thresholds or anomalies occur.

## Assignment Rules (V2)

Automatic conversation routing:

- **Round-robin**: Even distribution
- **Capacity-based**: By agent workload
- **Team-based**: Route to specific teams
- **Custom rules**: Match conditions to assignee
- **Inactive conversation exclusion (v4.16.0):** Exclude inactive conversations from assignment policies to avoid skewed capacity routing

See `articles/advanced-features/1763978164-chatwoot-assignment-v2.md`.
Round-robin: `articles/best-practices/1677696868-assigning-conversations-in-a-round_robin-fashion.md`

## SLA Policies

Define and enforce response/resolution times:

1. **Settings → SLA → Add policy**
2. Set FRIT (First Response In Time) and NRT (Next Response Time)
3. Configure breach actions (escalate, notify, mark priority)

Setup: `articles/advanced-features/1713167310-service-level-agreemtns.md`
Reports: `articles/reports/1713170964-how-to-read-the-sla-reports.md`

## Webhooks

Receive real-time events from Chatwoot:

```bash
# Configure in Settings → Integrations → Webhook
# Events: conversation_created, message_created, contact_created
# POST to your URL with full JSON payload
```

See `articles/apps-integrations/1677693021-how-to-use-webhooks.md`.

### Webhook Events

- `conversation_created`, `conversation_updated`
- `message_created`, `message_updated`
- `contact_created`, `contact_updated`

## Agent Bots

Automate responses with bots:

- Built-in or custom webhook bots
- Handle common queries before human escalation
- See `articles/features-explained/1677497472-how-to-use-agent-bots.md`

## Audit Logs

Track all account changes:

- Who did what and when
- Settings changes, agent actions, system events
- **Filtering, search, and sorting** across audit entries (v4.17–v4.18)
- **Message deletion auditing** and **IP address masking** for privacy/compliance (v4.17–v4.18)
- See `articles/advanced-features/1692251809-how-to-use-audit-logs.md`

## Dashboard Apps

Embed third-party tools in the Chatwoot sidebar:

- Custom React/Vue components
- Receive conversation context via postMessage
- Execute Chatwoot API calls
- See `articles/apps-integrations/1677691702-how-to-use-dashboard-apps.md`

## Custom Attributes

Define custom fields for contacts and conversations:

- Types: text, number, date, dropdown, checkbox
- Use in automations, campaigns, and API
- See `articles/features-explained/1677502327-how-to-create-and-use-custom-attributes.md`
