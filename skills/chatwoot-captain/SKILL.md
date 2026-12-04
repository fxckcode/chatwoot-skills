---
name: chatwoot-captain
description: Set up and use Captain AI — Chatwoot's built-in AI agent for automated customer support. Use when configuring AI assistants, FAQ bots, copilot features, or custom tools for Captain.
---

# Chatwoot Captain AI

Captain is Chatwoot's built-in AI assistant for automated customer support.

> **Captain V1 Sunset (v4.19.0):** Captain V1 was removed in Chatwoot v4.19.0. Self-hosted installations still running V1 must migrate to Captain V2 before upgrading to v4.19.0+. See the [Captain V1 Sunset Guide](https://github.com/chatwoot/chatwoot/blob/v4.19.0/docs/captain_v1_sunset.md).

## Setup

1. **Settings → Captain** → Enable
2. Create an assistant with personality/prompt
3. Connect to an inbox
4. Configure auto-resolution, audience controls, active hours, inactivity timeouts, and scenarios (v4.17–v4.18)
5. Test behavior in the enhanced Captain Playground before enabling in production (v4.17–v4.18)

See `articles/captain/1738101283-captain-_-introduction.md`.
See `articles/captain/1738101547-creating-an-assistant-with-captain.md`.

## Knowledge Base (FAQ)

Upload documents for Captain to reference:

- Supported: PDF, DOCX, TXT, MD
- Create Q&A pairs manually
- Automatic translation support for multilingual responses (v4.19.0)

See `articles/captain/1738101609-creating-an-faq-with-captain.md`.
See `articles/captain/1738104411-creating-a-document-in-captain.md`.

## Memories

Captain remembers facts about contacts across conversations:

- Automatically extracted from chat history
- Manually addable via Memories panel

See `articles/captain/1738101691-how-to-use-captain-memories.md`.

## Copilot

Agents use Captain as a copilot:

- Suggest replies and summarize conversations
- Research from connected sources and configure knowledge assistant settings (v4.20.0–v4.20.3)
- Analyze reports and propose actions requiring agent approval (v4.20.0–v4.20.3)

See `articles/captain/1738110272-how-to-use-captain-copilot.md`.

## Custom Tools & MCP Connections

Extend Captain with API-connected tools, curated toolsets, or MCP servers:

1. Navigate to **Captain → Tools → Create**
2. Define: name, description (most important!), method, endpoint URL
3. Add parameters for data extraction
4. Configure auth (Bearer, Basic, API Key, or None)
5. Use the **toolsets catalog** and require **customer verification for sensitive tools** (v4.19.0)
6. Connect external **Captain MCP connections** to expose external tools and context (v4.20.0)

### Context Sent to Your API

Captain includes metadata headers with every tool call:

- `X-Chatwoot-Account-Id`, `X-Chatwoot-Conversation-Id`
- `X-Chatwoot-Contact-Email`, `X-Chatwoot-Contact-Id`
- `X-Chatwoot-Contact-Inbox-Verified` (HMAC check)

### Limits

- Max 15 tools per account (recommended ≤ 10)
- 30-second timeout, 1 MB response cap
- HTTPS only, no localhost/private IPs

See `articles/captain/1775045339-v2-_-how-to-set-up-custom-tools-for-captain.md`.

## Self-Hosted Captain

Requires OpenAI API key or Ollama endpoint:
See `articles/captain/1755284287-how-to-enable-captain-on-self_hosted-installations.md`.

## AI Credits

AI operations consume credits. Purchase credits or subscribe.
See `articles/captain/1765223602-how-ai-credits-work-in-captain.md`.

## Website Crawling

Allow Captain to crawl your site:
Update `robots.txt` to allow `FirecrawlAgent`.
See `articles/captain/1765224466-updating-robots-txt-to-allow-chatwoot-assistant-to-crawl-your-website.md`.
