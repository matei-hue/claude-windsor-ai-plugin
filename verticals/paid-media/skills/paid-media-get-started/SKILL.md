---
name: paid-media-get-started
description: Set up Windsor.ai for Paid Media and get to a first answer - sign in to the Windsor.ai paid media MCP server, connect or reconnect Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Amazon Ads or ChatGPT Ads accounts, resolve which account a request means, and run a first campaign report. Use when the user has just installed the plugin, says "set up", "get started" or "connect my ad accounts", sees no data, or hits a sign-in or permission error.
---

# Get started with Windsor.ai for Paid Media

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-paid-media`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-paid-media`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected ad accounts per platform, and which of the seven platforms (Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Amazon Ads, ChatGPT Ads) have no account yet.
- If nothing is connected, ask which platform matters most and continue with step 3.

## 3. Connect or reconnect an ad account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- A permission error on a write is fixed by reconnecting that account through the same link. If a write is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names an account, brand or client, match it to a connected account id. If several accounts could match, ask which one before any read or write.

## 5. First answer
Offer one first report and run it on a yes: spend, clicks, conversions and cost per conversion by campaign for the last 30 days across every connected ad account (`/campaign-report`).

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report -> /paid-media-insights
- Changes on an ad account -> /paid-media-manage
