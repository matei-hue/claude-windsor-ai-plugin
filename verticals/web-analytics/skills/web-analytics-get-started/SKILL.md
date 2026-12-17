---
name: web-analytics-get-started
description: "Set up Windsor.ai for Web Analytics and get to a first answer: sign in to the Windsor.ai web analytics MCP server, connect or reconnect Google Analytics 4, Google Search Console, Google Business Profile or another analytics or SEO tool, resolve which account a request means, and run a first traffic report. Use when the user has just installed the plugin, says \"set up\", \"get started\" or \"connect my analytics\", sees no data, or hits a sign-in or permission error."
---

# Get started with Windsor.ai for Web Analytics

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-web-analytics`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-web-analytics`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected accounts per source, starting with Google Analytics 4 (`googleanalytics4`), Google Search Console (`searchconsole`) and Google Business Profile (`google_my_business`), and which sources have no account yet.
- If nothing is connected, ask which source matters most (usually GA4 or Search Console) and continue with step 3.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- If a change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names a site, property, brand or client, match it to a connected account id. If several accounts could match, ask which one before any read or write.

## 5. First answer
Offer one first report and run it on a yes: sessions, users and key events by channel for the last 30 days against the 30 days before (`/traffic-report`).

## Out of scope on this server
This plugin connects only Windsor.ai's web analytics endpoint. Ad platforms, social media, CRM, e-commerce and finance sources are not available on it; for those, point the user to the main Windsor.ai plugin or connector.

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report -> /web-analytics-insights
- Google Business Profile posts, reviews and listing edits -> /google-business-profile
