---
name: search-ads-get-started
description: Set up Windsor.ai for Search Ads and get to a first answer - sign in to the Windsor.ai search ads MCP server, connect or reconnect Google Ads, Microsoft Ads (Bing Ads) or Yahoo! JAPAN Ads accounts, resolve which account a request means, and run a first campaign report. Use when the user has just installed the plugin, says "set up", "get started" or "connect my Google Ads", sees no data, or hits a sign-in or permission error.
---

# Get started with Windsor.ai for Search Ads

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-search-ads`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-search-ads`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected accounts per platform, and which of the three platforms (Google Ads `google_ads`, Microsoft Ads `bing`, Yahoo! JAPAN Ads `yahoo_japan`) have no account yet.
- If nothing is connected, ask which platform matters most and continue with step 3.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- A permission error on a change is fixed by reconnecting that account through the same link. If a change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names an account, brand or client, match it to a connected account id. If several accounts could match, ask which one before any read or change.

## 5. First answer
Offer one first report and run it on a yes: spend, clicks, conversions and cost per conversion by campaign for the last 30 days across every connected account (`/campaign-report`).

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard. `contact_windsor` sends a support or feature request to Windsor.ai in the user's name: show the message and ask before sending it. Never discuss plans or pricing.

## Hand-offs
- Any report -> /search-ads-insights
- Changes on an account -> /search-ads-manage
