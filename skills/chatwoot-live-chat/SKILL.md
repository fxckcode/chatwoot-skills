---
name: chatwoot-live-chat
description: Install and customize the Chatwoot live chat widget on websites — Next.js, Vue, React Native, WordPress, Webflow, Gatsby, Docusaurus, and more. Use when embedding live chat or configuring the widget SDK.
---

# Chatwoot Live Chat

Install and customize the Chatwoot live chat widget on any website or app.

## Quick Install

Replace `YOUR_WEBSITE_TOKEN` with your inbox website token:

```html
<script>
  window.chatwootSettings = {
    hideMessageBubble: false,
    position: 'right',
    locale: 'en',
    type: 'standard'
  };
  (function(d,t) {
    var BASE_URL='https://app.chatwoot.com';
    var g=d.createElement(t),s=d.getElementsByTagName(t)[0];
    g.src=BASE_URL+'/packs/js/sdk.js';
    g.async = true;
    s.parentNode.insertBefore(g,s);
    g.onload=function(){
      window.chatwootSDK.run({
        websiteToken: 'YOUR_WEBSITE_TOKEN',
        baseUrl: BASE_URL
      });
    };
  })(document,'script');
</script>
```

The official SDK script URL is `https://app.chatwoot.com/packs/js/sdk.js`.

See `articles/website-live-chat/1677580558-website-live-chat-settings-explained.md` for all settings.

## Platform-Specific Guides

| Platform | Article |
|----------|---------|
| Next.js | `articles/website-live-chat/1677676986-how-to-install-live_chat-on-a-next-js-app.md` |
| Vue.js | `articles/website-live-chat/1677677232-how-to-install-live_chat-on-a-vue-js-app.md` |
| React Native | `articles/website-live-chat/1677672686-how-to-install-live_chat-on-a-react-native-app.md` |
| WordPress | `articles/website-live-chat/1677669989-how-to-install-live-chat-on-a-word_press-website.md` |
| Docusaurus | `articles/website-live-chat/1677669621-how-to-install-live-chat-on-a-docusaurus-website.md` |
| Gatsby | `articles/website-live-chat/1677671443-how-to-install-live-chat-on-a-gatsby-website.md` |
| Webflow | `articles/website-live-chat/1677671793-how-to-install-live-chat-on-a-webflow-website.md` |
| Google Tag Manager | `articles/website-live-chat/1677588225-how-to-install-live-chat-using-google-tag-manager.md` |

## Advanced Features

| Feature | Article |
|---------|---------|
| Custom user data via SDK | `articles/website-live-chat/1677587234-how-to-send-additional-user-information-to-chatwoot-using-sdk.md` |
| Identity validation (HMAC) | `articles/website-live-chat/1677587479-how-to-enable-identity-validation-in-chatwoot.md` |
| Dark mode | `articles/website-live-chat/1677587636-how-to-enable-dark-mode-on-live_chat-widget.md` |
| Continue via email | `articles/website-live-chat/1677587761-how-to-continue-conversations-through-email.md` |
| Contact identity | `articles/website-live-chat/1782283175-understanding-contact-identity-and-identity-validation-in-chatwoot.md` |

- **CSAT survey expiration (v4.20.3):** Configured CSAT survey expiration windows are enforced directly in the live chat widget.

## Identity Validation (HMAC)

Prevent impersonation with HMAC-based validation. Inboxes support **secret rotation** for the identity validation HMAC key (v4.18.0) so you can roll keys without recreating the inbox.

```javascript
// Server-side
const crypto = require('crypto');
const hmac = crypto.createHmac('sha256', CHATWOOT_SECRET_KEY);
hmac.update(contact_identifier);
const identifierHash = hmac.digest('hex');

// Client-side
window.chatwootSettings = {
  identifier: user.email,
  identifierHash: identifierHash,
  user: { name: user.name, email: user.email, avatar_url: user.avatar }
};
```

See `articles/website-live-chat/1677587479-how-to-enable-identity-validation-in-chatwoot.md`.

## Pre-Chat Forms

Customize the form customers see before starting a chat:

- Add custom fields, make required/optional
- See `articles/advanced-features/1677688647-how-to-use-pre_chat-forms.md`
