---
name: organic-traffic-get-started
description: "Set up Windsor.ai for Organic Traffic and get to a first answer: sign in to the Windsor.ai organic traffic MCP server, connect or reconnect Google Search Console, GA4, Google Business Profile, Bing Webmaster Tools or an SEO tool, resolve which site or location a request means, and run a first organic search report. Use when the user has just installed the plugin, says \"set up\", \"get started\" or \"connect Search Console\", sees no data, or hits a sign-in or permission error."
---

# Get started with Windsor.ai for Organic Traffic

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-organic-traffic`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-organic-traffic`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected accounts per source, starting with Google Search Console (`searchconsole`) and Google Analytics 4 (`googleanalytics4`), and which of the nine sources have no account yet.
- If nothing is connected, ask which source matters most (usually Search Console) and continue with step 3.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- If a Google Business Profile change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names a site, domain, property, location, brand or client, match it to a connected account id. Search Console properties can be a domain (`sc-domain:example.com`) or a URL prefix; if both exist for the same site, ask which one. If several accounts could match, ask before any read.

## 5. First answer
Offer one first report and run it on a yes: top Search Console queries and pages for the last 28 days against the 28 days before (`/seo-report`).

## Out of scope on this server
This plugin connects only Google Search Console (`searchconsole`), Google Analytics 4 (`googleanalytics4`), Google Business Profile (`google_my_business`), Bing Webmaster Tools (`bing_webmaster`), PageSpeed Insights (`google_pagespeed`), Semrush (`semrush`), Ahrefs (`ahrefs`), SE Ranking (`seranking`) and Serpstat (`serpstat`). Ad platforms, organic social, CRM, e-commerce, finance and product analytics tools such as Matomo, Plausible or Mixpanel are not available on it; for those, point the user to the main Windsor.ai plugin or connector.

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report -> /organic-traffic-insights
- Google Business Profile posts, reviews and listing edits -> /google-business-profile
