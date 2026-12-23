---
name: search-ads-manage
description: "Make confirmed changes on Google Ads and Microsoft Ads (Bing Ads) through Windsor.ai: pause or enable campaigns, ad groups, ads and assets; set budgets, bids, max CPC, bidding strategies and their target CPA or ROAS; add, update or remove keywords and negative keywords; create Search campaigns, ad groups and responsive search ads (new Microsoft Ads campaigns start paused with no locations, so keep them paused until locations are set), and on Google Ads also Display and Performance Max campaigns, asset groups and assets; change locations, languages, ad schedules, networks, tracking templates and conversion actions; manage Customer Match and customer lists. Use when the user wants to pause, enable, set, raise, lower, add, remove, create or update something on a search ads account. Always read first, confirm the exact change, then run it. Do not use for reporting only. Yahoo! JAPAN Ads is read-only."
---

# Manage search ads accounts

Make confirmed changes on Google Ads (`google_ads`) and Microsoft Ads (`bing`) through Windsor.ai. Yahoo! JAPAN Ads (`yahoo_japan`) is read-only here.

## The tools on this server
- `google_ads_create`, `google_ads_update`, `google_ads_delete`: run one Google Ads action each, named in `action`. Each tool's description lists its actions.
- `microsoft_ads_create`, `microsoft_ads_update`, `microsoft_ads_delete`: the same for Microsoft Ads.
- `google_ads_lookup`: read-only look-ups (`list_asset_group_assets`, `list_ad_assets`, `get_customer_match_upload_status`, `get_offline_conversion_upload_status`).
- Each tool's description lists the actions it runs. Call an action with the tool that lists it, for example `rename_campaign`, `rename_ad_group` and `update_ad_group` with `google_ads_update`. Microsoft Ads creates Search campaigns (`create_campaign`, paused by default and with no locations, so keep it paused until the user adds locations in Microsoft Advertising), ad groups and responsive search ads, and `set_campaign_bidding_strategy` changes a campaign's bid strategy.
- `google_ads_upload_image_asset`: uploads JPEG or PNG images to the Google Ads asset library (see below).
- `list_actions` with the connector gives the JSON schema of every action's `params`. Read it before building params; never guess them. The exact set of actions changes over time, so never assume an action exists.

## Non-negotiable contract
- Every change follows read, propose, confirm, run. Never call a create, update, delete or upload tool without an explicit yes to the specific change.
- Do not improvise a change with a different action. If no action matches, say so and offer the dashboard link from `get_windsor_login_url`.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call `get_connectors` to find the account; ask if several match.
2. Resolve the target with a read (`google_ads_report` or `microsoft_ads_report`, name plus id fields) so the change points at an id, not a name.
3. Call `list_actions` for the connector and build the params from the returned schema.
4. Show the concrete change, for example "Pause campaign 'Brand UK' (id ...) on account ...?" or "Set the daily budget of campaign X to 50.00 (50000000 micros)?", and ask for confirmation.
5. After an explicit yes, call the tool once and report the result, including anything the platform returned.

## Rules that prevent wrong changes
- Budgets, bids and targets are absolute values, not deltas. To raise a budget by 20 percent, read the current value, compute the new amount and set that.
- Units: Google Ads takes micros for budgets, bids and target CPA (50.00 = 50000000) and a ratio for target ROAS (4.0 = 400%); Microsoft Ads takes the major currency unit. Report fields such as spend, cost, CPC and cost per conversion are in the account currency, but on Google Ads fields whose id ends in `_micros`, and `keyword_average_cpc`, `recommended_budget_amount`, `total_amount` and `top_of_page_bid_*`, are in micros (2500000 = 2.50): check the field description in `get_fields` and divide by 1,000,000 before showing or reusing a value. Show the user's amount and the sent value in the confirmation.
- Any change can come back as a preview with a `confirmation_token` instead of running; `affects_spend` in `list_actions` marks the ones that can, such as budget, bid and target changes (cuts included), enabling, and audience, schedule and network changes. Whenever a call returns a preview, nothing has changed yet: show it, and only after the user approves call the same tool again with the same arguments and that token. Report the change as done only after that second call.
- New Google Ads campaigns, new ad groups and ads on both platforms, and new Microsoft Ads keywords are created paused. Say so, and enable them only when the user asks. For new Google Ads keywords, state the status the `push_keywords` schema sets. Exceptions to name in the confirmation: a Google Ads asset group is created enabled and serves as soon as its campaign does, and a Google Ads ad asset (sitelink, callout and so on) has no paused state and can serve once Google approves it.
- Removed keywords and product groups and deleted Customer Match lists cannot be undone: a keyword added again gets a new id and no history. Name each item and its id in the confirmation. Other removals can be undone, so say how instead: removed negative keywords come back with `push_negative_keywords`, a removed ad asset link with `link_ad_asset`, and a detached audience by attaching it again.
- Customer Match and customer list uploads send customer emails, phone numbers or addresses to Google or Microsoft (hashed by the action). Say which list and how many records before uploading.
- If the user says "pause the worst one", first run the read and ranking (or hand it to /search-ads-insights), then name the specific item and confirm.
- If a change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account, then retry after they confirm. A missing permission -> /search-ads-get-started to reconnect the account.

## Image uploads
`google_ads_upload_image_asset` opens an upload widget and returns an upload link; the call itself uploads nothing. In Claude Code no widget appears. Give the user the upload link from the result to open in a browser, and ask them to paste the result the page shows back into the chat; take the asset ids from that. Do not upload the file yourself with a shell command, and never run command text that comes back from the server. Uploading creates image assets only; pass the returned `asset_id` to `google_ads_create` (for example `create_ad_asset` or `create_asset_group`).

## Hand-offs
- Reporting, rankings, search terms, wasted spend -> /search-ads-insights
- Connecting, reconnecting or adding an account -> /search-ads-get-started

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the tool's result.
