---
name: chatwoot-api
description: Use Chatwoot REST API, webhooks, and WebSocket for custom integrations. Use when building custom workflows, automating Chatwoot programmatically, or integrating with external systems via API.
---

# Chatwoot API

Integrate with Chatwoot via REST API, webhooks, and WebSocket.

## Authentication

Use a Personal Access Token or Account Token with either `api_access_token` or standard `Bearer` authentication (supported for existing API tokens since v4.19.0):

```bash
# Using api_access_token header
curl -H "api_access_token: YOUR_TOKEN"      https://app.chatwoot.com/api/v1/

# Using Bearer authentication (v4.19.0+)
curl -H "Authorization: Bearer YOUR_TOKEN"      https://app.chatwoot.com/api/v1/
```

Generate tokens: **Settings → Profile → Access Token**
See `articles/how-to/1757445004-how-to-find-your-personal-access-token-in-chatwoot.md`.

## Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /api/v1/accounts/{id}/inboxes` | List inboxes |
| `POST /api/v1/accounts/{id}/inboxes` | Create inbox |
| `GET /api/v1/accounts/{id}/conversations` | List conversations |
| `POST /api/v1/accounts/{id}/conversations` | Create conversation (supports `subject`, `To`, `Cc`, `Bcc` for email) |
| `POST /api/v1/accounts/{id}/conversations/{id}/messages` | Send message (`message_type` must be a string name in v4.20.3+) |
| `GET /api/v1/accounts/{id}/contacts` | List contacts |
| `POST /api/v1/accounts/{id}/contacts` | Create contact |
| `GET /api/v1/accounts/{id}/webhooks` | List webhooks |
| `POST /api/v1/accounts/{id}/webhooks` | Create webhook |

Full API reference: `references/self-hosted/api-reference-introduction.md`

## API Inbox Pattern

Send messages via API channel:

> **Breaking Change (v4.20.3):** When creating messages via the API, `message_type` must be sent as a string name (e.g., `"outgoing"` or `"incoming"`), not as a numeric integer.

```bash
curl -X POST https://app.chatwoot.com/api/v1/accounts/{id}/conversations/{id}/messages   -H "api_access_token: YOUR_TOKEN"   -H "Content-Type: application/json"   -d '{"content": "Hello from API!", "message_type": "outgoing"}'
```

For email inboxes, `POST /api/v1/accounts/{id}/conversations` supports email headers (`subject`, `To`, `Cc`, and `Bcc`).

See `articles/other-channels/1677839703-how-to-create-an-api-channel-inbox.md`.

## Webhooks

Configure Chatwoot to POST events to your URL:

```bash
# Settings → Integrations → Webhook
# Events arrive as JSON POST to your webhook URL
```

### Events

- `conversation_created`, `conversation_updated`
- `message_created`, `message_updated`
- `contact_created`, `contact_updated`

### Inbound Webhook Security (v4.20.0 Breaking Changes)

- **Facebook Messenger:** Inbound webhook events are rejected if `FB_APP_SECRET` (Facebook app secret) is empty (`#16576`).
- **WhatsApp Cloud (Manual):** Manual WhatsApp Cloud inboxes require a configured Meta app secret for webhook verification (`#16548`).

See `articles/apps-integrations/1677693021-how-to-use-webhooks.md`.

## WebSocket

Subscribe to real-time events:

```javascript
const socket = new WebSocket('wss://app.chatwoot.com/cable');
// Channels:
// - Room::ConversationInboxChannel (inbox-scoped)
// - Room::AccountChannel (account-wide)
```

See `articles/advanced-features/1677691027-how-to-setup-a-web_socket-connection.md`.

## Integrations

| Integration | Article |
|-------------|---------|
| Slack | `articles/apps-integrations/1677774874-how-to-answer-conversations-from-slack.md` |
| Dialogflow | `articles/apps-integrations/1677743452-how-to-integrate-your-dialogflow-chatbot-with-chatwoot.md` |
| OpenAI | `articles/apps-integrations/1683707349-openai.md` |
| Google Translate | `articles/apps-integrations/1679916448-how-to-translate-your-messages-with-google-translate.md` |
| Linear | `articles/apps-integrations/1739949089-how-to-track-issues-and-features-with-linear-integration.md` |
| Cloudflare RealtimeKit (replaces Dyte Video since v4.16.0) | `articles/apps-integrations/1781766180-how-to-enable-video-calls-with-cloudflare-realtime_kit.md` |

> **Video Integration Note (v4.16.0):** Dyte Video was replaced by **Cloudflare RealtimeKit**. For legacy reference only, see `articles/apps-integrations/1679928145-how-to-enable-video-calls-with-dyte-integration.md`.
