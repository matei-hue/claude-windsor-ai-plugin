---
name: shopping-get-started
description: Set up Windsor.ai for Shopping Feeds and get to a first answer - sign in to the Windsor.ai shopping MCP server, connect or reconnect Google Merchant Center, Google Ads, Meta Ads, Microsoft Ads (Bing Ads), Google Analytics 4, Google Search Console, Shopify or WooCommerce, resolve which account a request means, and run a first feed check. Use when the user has just installed the plugin, says "set up", "get started" or "connect my Merchant Center", sees no data, or gets a sign-in or permission error.
---

# Get started with Windsor.ai for Shopping Feeds

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-shopping`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-shopping`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. This server serves eight connectors: Google Merchant Center (`google_merchant`), Google Ads (`google_ads`), Meta Ads (`facebook`), Microsoft Ads (`bing`), Google Analytics 4 (`googleanalytics4`), Google Search Console (`searchconsole`), Shopify (`shopify`) and WooCommerce (`woocommerce`). List the connected accounts per connector and which ones have no account yet.
- Google Merchant Center is the main source for this plugin. If it has no account, suggest connecting it first, then the Google Ads account that runs Shopping or Performance Max campaigns.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- A permission error on a write is fixed by reconnecting that account through the same link. Shopify writes need a store connected through its own Shopify app. If a write is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names a store, brand, Merchant Center account or ad account, match it to a connected account id. If several accounts could match, ask which one before any read or write.

## 5. First answer
Offer one first report and run it on a yes:
- With Merchant Center connected: product status by destination and country, and the issues that affect the most products (`/feed-issues`).
- With only an ad account connected: spend, conversion value and ROAS per product for the last 30 days (`/product-performance`).

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report -> /shopping-insights
- Changes to products, product groups or campaigns -> /shopping-manage
