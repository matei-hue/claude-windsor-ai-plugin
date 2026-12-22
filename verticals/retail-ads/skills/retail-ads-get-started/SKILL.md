---
name: retail-ads-get-started
description: "Set up Windsor.ai for Retail Ads and get to a first answer: sign in to the Windsor.ai MCP server, connect or reconnect Amazon Ads, Amazon DSP, Walmart Connect, Criteo, Amazon Seller Central, Amazon Vendor Central or Walmart Marketplace, resolve which account or marketplace a request means, and run a first retail ads report. Use when the user has just installed the plugin, says \"set up\", \"get started\" or \"connect my Amazon account\", sees no data, or hits a sign-in or permission error."
---

# Get started with Windsor.ai for Retail Ads

Get the user from a fresh install to a first real answer in as few steps as possible.

## Sources this plugin works with
Pass one of these connector slugs on every tool call. Never use a display name.

| Source | Slug | Changes through Windsor.ai |
|--------|------|----------------------------|
| Amazon Ads (Sponsored Products, Sponsored Brands, Sponsored Display) | `amazon_ads` | Sponsored Products campaigns, budgets, bids, keywords, negatives, placements |
| Amazon DSP | `amazon_dsp` | create a campaign (inactive), rename it, switch it on or off |
| Walmart Connect | `walmart_ads` | read-only |
| Criteo | `criteo` | read-only |
| Amazon Seller Central | `amazon_sp` | update an existing listing |
| Amazon Vendor Central | `amazon_vendor` | read-only |
| Walmart Marketplace | `walmart` | read-only |

The read-only rows reflect `list_actions` when this plugin was built; call `list_actions` for the current set before saying a source cannot be changed.

`get_connectors` can also list other Windsor.ai connectors. This plugin's skills, commands and agent cover only the sources above, so filter the list to them. For any other source (Google Ads, Meta Ads, Shopify, GA4 and so on), say that this plugin covers retail media and marketplaces only and point the user to the main Windsor.ai plugin.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-retail-ads`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-retail-ads`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. From the result, list the connected accounts for the seven slugs above only, and which of them have no account yet.
- If none is connected, ask which retailer matters most and continue with step 3.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen slug and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- For TACoS the user needs both an ad source and a sales source for the same marketplace, for example `amazon_ads` with `amazon_sp` (or `amazon_vendor`), or `walmart_ads` with `walmart`. Mention this once if only one side is connected.
- A permission error on a write is fixed by reconnecting that account through the same link. If a write is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
One Amazon login can hold several advertising profiles, one per marketplace. If a request names a brand, marketplace or client, match it to a connected account id. If several accounts could match, ask which one before any read or write.

## 5. First answer
Offer one first report and run it on a yes: ad spend, ad sales, ACoS and ROAS by retailer and campaign for the last 30 days (`/retail-report`).

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report, ACoS or TACoS -> /retail-ads-insights
- Changes on Amazon Ads, Amazon DSP or Amazon listings -> /retail-ads-manage
