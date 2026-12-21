---
name: crm-get-started
description: "Set up Windsor.ai for CRM and get to a first answer: sign in to the Windsor.ai CRM MCP server, connect or reconnect HubSpot, Salesforce, Pipedrive, GoHighLevel, Zoho CRM or ActiveCampaign, resolve which account a request means, and run a first pipeline report. Use when the user has just installed the plugin, says \"set up\", \"get started\" or \"connect my CRM\", sees no data, or hits a sign-in or permission error."
---

# Get started with Windsor.ai for CRM

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-crm`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-crm`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected accounts for HubSpot (`hubspot`), Salesforce (`salesforce`), Pipedrive (`pipedrive`), GoHighLevel (`gohighlevel`), Zoho CRM (`zoho`) and ActiveCampaign (`activecampaign`), and which of these have no account yet.
- If nothing is connected, ask which CRM they use and continue with step 3.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the account that appeared.
- If a change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Resolve the account
If a request names a company, client or sub-account, match it to a connected account id. If several accounts could match, ask which one before any read or write.

## 5. First answer
Offer one first report and run it on a yes: open deals by stage with count and value, and deals won in the last 30 days (`/pipeline-report`).

## Out of scope on this server
This plugin connects only Windsor.ai's CRM endpoint. Ad platforms, web analytics, e-commerce and finance sources are not available on it; for those, point the user to the main Windsor.ai plugin or connector.

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Any report -> /crm-insights
- Creating or changing records -> /crm-manage
