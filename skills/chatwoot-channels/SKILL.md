---
name: chatwoot-channels
description: Connect and configure Chatwoot channels — WhatsApp, Facebook, Instagram, Telegram, Email, SMS, Line, TikTok, API inbox, and voice (Twilio). Use when setting up a messaging channel or inbox.
---

# Chatwoot Channels

Connect messaging channels to Chatwoot inboxes. Each channel type has specific setup steps and requirements.

## WhatsApp

| Method | Best for | Article |
|--------|----------|---------|
| **Meta Embedded Signup** | Easy, official | `articles/other-channels/1752129193-how-to-use-whatsapp-embedded-signup.md` |
| **Manual (Meta)** | Existing Meta setup (requires Meta app secret in v4.20.0+) | `articles/other-channels/1756799850-how-to-setup-a-whats_app-channel-manual-flow.md` |
| **Twilio** | Twilio customers | `articles/other-channels/1742910590-how-to-set-up-a-whats_app-channel-with-twilio.md` |

### WhatsApp Capabilities (v4.16–v4.20)

- **Guided setup & account health (v4.18.0):** Streamlined onboarding and inbox health visibility.
- **Templates management (v4.17.0):** Create and manage Cloud API and Twilio templates directly from Chatwoot UI and API.
- **Voice calling & BSUID contacts:** WhatsApp calling supported on non-embedded inboxes (v4.16.0); BSUID-only contacts supported (v4.18.0).
- **Rich inbound context (v4.17.0):** Supports Click-to-WhatsApp ad referrals and WhatsApp Flow responses.
- **Webhook security (v4.20.0):** Manual WhatsApp Cloud inboxes require a Meta app secret.

### WhatsApp Templates

- Templates need Meta approval for proactive messaging
- Manage Cloud API and Twilio templates via Chatwoot UI and API (v4.17.0)
- See `articles/advanced-features/1754940076-whatsapp-templates.md`
- Twilio content templates: `articles/advanced-features/1756195741-twilio-content-templates.md`

### WhatsApp CSAT

CSAT surveys work on WhatsApp:
`articles/features-explained/1768303449-whats_app-csat-surveys-in-chatwoot.md`

### Common Issues

- Brazil/Argentina number quirks: `articles/other-topics/1758697086-inconsistencies-for-whats_app-numbers-in-brazil-mexico-and-argentina.md`
- General issues: `articles/advanced-features/1768986869-common-whats_app-issues-and-how-to-fix-them.md`
- Migrate embedded to manual: `articles/other-topics/1783938358-migrate-a-whats_app-embedded-signup-inbox-to-manual-setup.md`

## Facebook & Instagram

| Channel | Article |
|---------|---------|
| Facebook Page | `articles/other-channels/1677778588-how-to-setup-a-facebook-channel.md` |
| Instagram (via Facebook) | `articles/other-channels/1677829420-how-to-setup-an-instagram-channel.md` |
| Instagram (direct / Unified Login, v4.20.0) | `articles/other-channels/1744361165-how-to-setup-an-instagram-channel-via-instagram-login.md` |
| Human Agent Tag | `articles/advanced-features/1745225158-what-is-human-agent-tag-in-instagram-messenger-channel.md` |

- **Instagram Unified Login (v4.20.0):** Simplified unified Instagram authentication flow for connecting Instagram inboxes.

## Email

Connect any IMAP/SMTP email:

```yaml
IMAP: imap.example.com:993 (SSL)
SMTP: smtp.example.com:587 (TLS)
```

- **Independent SMTP (v4.18.0):** Configure SMTP without requiring IMAP.
- **Email forwarding & subject search (v4.19.0):** Forward email conversations and search conversations by email subject.

See `articles/other-channels/1677843043-how-to-setup-an-email-channel.md`.

## SMS (Twilio)

Uses Twilio messaging service, supports short and long codes.
See `articles/other-channels/1677846958-how-to-setup-an-sms-channel.md`.

## Other Channels

| Channel | Article |
|---------|---------|
| Twitter | `articles/other-channels/1677831888-how-to-setup-a-twitter-channel.md` |
| Telegram | `articles/other-channels/1677838569-how-to-setup-a-telegram-channel.md` |
| Line | `articles/other-channels/1677838977-how-to-setup-a-line-channel.md` |
| TikTok | `articles/other-channels/1769595702-how-to-setup-a-tik_tok-channel.md` |
| API Inbox | `articles/other-channels/1677839703-how-to-create-an-api-channel-inbox.md` |

## Voice Channels

| Provider | Article |
|----------|---------|
| Twilio Voice | `articles/voice-channels/1779871614-connecting-twilio-voice-channel.md` |
| WhatsApp Voice | `articles/voice-channels/1779871708-connecting-whats_app-voice-channel.md` |
| Voice Overview | `articles/voice-channels/1779863425-voice-calling-in-chatwoot.md` |

### Twilio Voice Capabilities (v4.17–v4.20)

- **Captain transcription (v4.17.0):** Automatic call recording transcription powered by Captain.
- **Per-inbox recording & transcription (v4.18.0):** Toggle recording and transcription independently per voice inbox.
- **Call handling (v4.19–v4.20):** Mobile ringing, call routing, custom greetings, business hours, call hold, DTMF keypad, and separate voice agent availability.

## Channel-Adjacent Integrations (Shopify & Slack)

- **Shopify:** Connect via the Shopify App Store or a custom app using the GraphQL API.
- **Slack:** Supports an **alerts-only** mode and can deliver **conversation monitor** alerts without syncing full conversation threads. See `articles/apps-integrations/1677774874-how-to-answer-conversations-from-slack.md`.
