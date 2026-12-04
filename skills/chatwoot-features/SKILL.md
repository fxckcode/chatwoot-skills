---
name: chatwoot-features
description: Use Chatwoot core features — conversations, CSAT surveys, canned responses, macros, campaigns, labels, priorities, business hours, omnichannel signatures, and interactive messages. Use when managing conversations or configuring workspace features.
---

# Chatwoot Features

Core features for managing conversations and customer interactions.

## Conversations

| Feature | Article |
|---------|---------|
| Conversation filters | `articles/advanced-features/1677688192-how-to-use-conversation-filters.md` |
| Priority assignment | `articles/features-explained/1682679737-how-to-assign-a-priority.md` |
| Sorting | `articles/advanced-features/1740546374-how-does-sorting-work.md` |
| CSAT surveys | `articles/features-explained/1677503828-how-to-enable-csat-surveys.md` |
| WhatsApp CSAT | `articles/features-explained/1768303449-whats_app-csat-surveys-in-chatwoot.md` |
| CSAT review notes | `articles/features-explained/1768536939-review-notes-for-csat.md` |
| Agent collision prevention | `articles/features-explained/1732243644-preventing-agent-collision.md` |
| Business hours & auto-responder | `articles/features-explained/1777421876-business-hours-and-auto_responder.md` |
| Required attributes | `articles/advanced-features/1769161760-required-conversation-attributes.md` |

## Command Bar

- Redesigned **Command Bar** (v4.20.0) provides fast global search, quick conversation actions, macro execution, and **bulk commands**.

## Canned Responses (Saved Replies)

1. **Settings → Canned Responses → Add**
2. Set a shortcut (`!greeting`)
3. Type `!greeting` in conversation to expand

See `articles/features-explained/1677501325-how-to-create-saved-reply-templates-with-canned-responses.md`.

## Macros

Pre-defined actions applied to conversations:

- Assign, add label, send message, change status
- Trigger directly from the **reply editor or command bar** (v4.17.0)
- Run **bulk macros** across multiple selected conversations (v4.19.0)
- Apply manually or via automation
- See `articles/advanced-features/1679978392-how-to-use-macros.md`

## Companies CRM & Billing Context

- Expanded **Companies CRM** links contacts and conversations at the organization level (v4.19.0).
- View **Stripe billing details** directly alongside customer and company context (v4.19.0).

## Help Center

Publish self-service portals and documentation:

- **Staged edits** for drafting changes safely before publishing (v4.16–v4.20.3)
- **Editable article URLs** and **signed preview links** for unpublished drafts (v4.16–v4.20.3)
- **Documentation layout** enabled as the default portal layout (v4.16–v4.20.3)
- See `articles/help-center/1677861202-how-to-setup-a-help-center.md`

## Campaigns

| Type | Use Case |
|------|----------|
| **One-off** | Broadcast to segment |
| **Ongoing** | Automated drip campaigns |
| **Widget campaigns** | In-app messages on websites |

See `articles/advanced-features/1677738682-how-to-use-campaigns.md`.
Wildcard URLs: `articles/advanced-features/1712785075-wildcard-url-support-in-website-live_chat-campaigns.md`

## Labels

Color-coded categories for organizing conversations:

- Create in **Settings → Labels**
- Apply from conversation side panel
- See `articles/features-explained/1677496066-how-to-add-labels.md`

## Interactive Messages

Send structured messages with buttons:

- Cards with images, titles, descriptions
- Action buttons (link, postback)
- See `articles/advanced-features/1677689344-how-to-use-interactive-messages.md`

## Omnichannel Message Signature

Set different signatures per channel:

- HTML-supported, channel-specific (email vs WhatsApp)
- See `articles/features-explained/1695209306-how-to-use-the-omnichannel-message-signature.md`

## Template Variables

Dynamic variables in messages:

```text
Hello {{contact.name}},
Ticket {{conversation.display_id}} updated.
Status: {{conversation.status}}
```

See `articles/advanced-features/1679579699-template-variables.md`.
