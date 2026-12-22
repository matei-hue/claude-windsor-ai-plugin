---
name: paid-media-manage
description: "Make confirmed changes on Meta Ads, Google Ads, TikTok Ads, Amazon Ads, LinkedIn Ads, Microsoft Ads and ChatGPT Ads through Windsor.ai: pause or enable campaigns, ad sets, ad groups and ads; set budgets and bids; change Google Ads bidding, keywords, negatives, locations, schedules, tracking templates, Customer Match lists, assets and conversion actions; create Google Ads Search, Display and Performance Max campaigns, ad groups and ads; create Meta Ads campaigns, ad sets, ads, lead forms and audiences; create TikTok Ads campaigns, ad groups and ads; manage Microsoft Ads ad groups, ads, keywords, bids, negatives and audiences; change Amazon Ads bids, keywords, negatives and placements; change LinkedIn Ads targeting and schedules; create and manage ChatGPT Ads campaigns, ad groups and ads. Use when the user wants to pause, enable, set, raise, lower, create, duplicate, or update something on an ad account. Always read first, confirm the exact change, then execute. Do not use for reporting only."
---

# Manage ad accounts

Make confirmed changes on connected ad accounts through Windsor.ai. Write actions exist on Google Ads (`google_ads`), Meta Ads (`facebook`), TikTok Ads (`tiktok`), LinkedIn Ads (`linkedin`), Microsoft Ads (`bing`), Amazon Ads (`amazon_ads`) and ChatGPT Ads (`openai_ads`). The exact set is whatever list_actions returns for the connector; it changes over time, so never assume an action exists. The per-platform skills (facebook-ads, google-ads, tiktok-ads, linkedin-ads, microsoft-ads, amazon-ads, chatgpt-ads) describe each platform's actions and units.

## Non-negotiable contract
- Interpret pause, enable, stop, resume, set, raise, lower, create, duplicate, update, and change as a write request for this skill.
- Every write follows read, propose, confirm, execute. Never call execute_action without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If list_actions has no matching action, say so and offer the dashboard link from get_windsor_login_url.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call get_connectors to find the connector slug and account; ask if several accounts match.
2. Resolve the target with a get_data read (name plus id fields) so the change points at an id, not a name.
3. Call list_actions for the connector and build the params from the returned JSON schema.
4. Show the concrete change, for example "Pause campaign 'Summer Sale' (id ...) on account ...?" or "Set daily budget for campaign X to 50.00 (50000000 micros)?", and ask for confirmation.
5. After an explicit yes, call execute_action and report the result, including anything the platform returned.
6. Whenever a result carries a `confirmation_token`, nothing has changed yet. Show the preview and wait for an explicit yes to it. Then call execute_action again with the same connector, action, account and params plus the token. The token is valid for 10 minutes and one call. Report the change as done only from the result of that second call.

## Rules that prevent wrong writes
- Budgets, bids, and targets are absolute values, not deltas. To raise a budget by 20 percent, read the current value, compute the new absolute amount, and set that.
- Units differ per platform: Google Ads uses micros for budgets, bids and target CPA (50.00 = 50000000), and a ratio for target ROAS (4.0 = 400%); Meta Ads uses the currency's minor unit (5000 = 50.00 for USD), except currencies without cents such as JPY, KRW and HUF, which use whole units; TikTok, LinkedIn, Microsoft, Amazon and ChatGPT Ads use the major unit, and TikTok budget changes take whole numbers only. Show the user's amount and the sent value in the confirmation.
- New campaigns, ad sets, ad groups and ads on Meta Ads, Google Ads, TikTok Ads, Microsoft Ads and ChatGPT Ads (and duplicated Meta ad sets, and new Microsoft Ads keywords) are created paused by default, and new LinkedIn Ads campaign groups, campaigns and creatives as drafts. Say so, and enable them only when the user asks. Exceptions to name in the confirmation: a Google Ads asset group is created enabled and serves as soon as its campaign does, a Google Ads ad asset (sitelink, callout, image and so on) has no paused state and can serve once Google approves it, new Amazon Ads keywords start enabled, and a ChatGPT Ads ad cannot be activated after it is created paused, so an ad that should serve must be created with status active.
- Any action can come back from execute_action as a preview with a `confirmation_token` instead of running. The `affects_spend` flag in list_actions shows which ones can: enabling or creating a campaign, ad group, ad set, ad or creative, budgets, bids, targets and bidding strategies, and also settings such as locations, ad schedules, audiences, keywords and conversion actions. Whenever a result carries a token, follow step 6.
- Archiving on Amazon Ads (keywords, targets) and Meta Ads cannot be undone; prefer pause unless the user asks to archive.
- Deletes (for example a Google Ads Customer Match list) cannot be undone; name the item and its id in the confirmation.
- Meta limits how often a budget can change; space out repeated budget edits on the same campaign or ad set.
- If the user says "pause the worst one", first run the read and ranking (or hand it to /paid-media-insights), then name the specific item and confirm before writing.
- If execute_action reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /paid-media-get-started to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /paid-media-insights
- Finding what to cut before changing anything -> /paid-media-optimize
- Connecting, reconnecting, or adding an ad account -> /paid-media-get-started

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the execute_action result.
