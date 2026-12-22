---
name: social-ads-manage
description: "Make confirmed changes on Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads through Windsor.ai: pause or enable campaigns, ad sets, ad groups, ad squads and ads; set budgets and bids; create Meta Ads campaigns, ad sets, ads, lead forms and website, lookalike and customer list audiences, upload customer lists and send Conversions API events; create TikTok Ads campaigns, ad groups and ads and change their targeting and bids; change LinkedIn Ads targeting, audiences and schedules, upload company list audiences and create ads from existing posts. Use when the user wants to pause, enable, stop, resume, set, raise, lower, create, duplicate, or update something on a paid social account. Always read first, confirm the exact change, then execute. Do not use for reporting only."
---

# Manage social ad accounts

Make confirmed changes on connected paid social accounts through Windsor.ai. Write actions exist on Meta Ads (`facebook`), TikTok Ads (`tiktok`), LinkedIn Ads (`linkedin`), Pinterest Ads (`pinterest`) and Snapchat Ads (`snapchat`). The exact set is whatever list_actions returns for the connector; it changes over time, so never assume an action exists. The per-platform skills (facebook-ads, tiktok-ads, linkedin-ads, pinterest-ads, snapchat-ads) describe each platform's actions and units.

## Non-negotiable contract
- Interpret pause, enable, stop, resume, set, raise, lower, create, duplicate, update, and change as a write request for this skill.
- Every write follows read, propose, confirm, execute. Never call execute_action without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If list_actions has no matching action, say so and offer the dashboard link from get_windsor_login_url.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call get_connectors to find the connector slug and account; ask if several accounts match.
2. Resolve the target with a get_data read (name plus id fields) so the change points at an id, not a name.
3. Call list_actions for the connector and build the params from the returned JSON schema.
4. Show the concrete change, for example "Pause ad set 'Retargeting 30d' (id ...) on account ...?" or "Set the daily budget of campaign X to 50.00 USD (5000 in cents)?", and ask for confirmation.
5. After an explicit yes, call execute_action. If it returns a preview with a `confirmation_token`, nothing has changed yet: show the preview, and only after the user approves it call execute_action again with the same arguments plus that token. Report the change as done only from the call that ran it, including anything the platform returned.

## Rules that prevent wrong writes
- Budgets, bids, and targets are absolute values, not deltas. To raise a budget by 20 percent, read the current value, compute the new absolute amount, and set that.
- Units differ per platform: Meta Ads uses the currency's minor unit (5000 = 50.00 for USD), except currencies without cents such as JPY, KRW and HUF, which use whole units; TikTok, LinkedIn, Pinterest and Snapchat Ads use the major unit, and TikTok budget changes take whole numbers only. Show the user's amount and the sent value in the confirmation.
- Pinterest and Snapchat Ads have status and budget actions only, no create, bid or targeting actions. Snapchat budgets: a campaign daily budget must be at least 20 and at least a quarter of the sum of its ad squad budgets (`set_campaign_budget` adds a daily budget if the campaign has none), and an ad squad daily budget at least 5. A Snapchat campaign's current budget cannot be read here, so ask the user for it before computing a relative change.
- New campaigns, ad sets, ad groups and ads on Meta Ads and TikTok Ads (and duplicated Meta ad sets) are created paused by default, and new LinkedIn Ads campaign groups, campaigns and creatives as drafts, which do not deliver. Name the status in the confirmation, and enable or activate them only when the user asks.
- Changes to budgets, bids and targeting, and changes that turn spend on, can come back from execute_action as a preview with a `confirmation_token` instead of running. Show the preview, and only after the user approves it call execute_action again with that token.
- Archiving on Meta Ads cannot be undone; prefer pause unless the user asks to archive. Deleting a LinkedIn audience is permanent, and Conversions API events sent to Meta cannot be deleted.
- Meta limits how often a budget can change; space out repeated budget edits on the same campaign or ad set.
- TikTok Upgraded Smart+ ads cannot be paused, enabled or edited through the API; their budgets can be changed.

## Hand-offs
- Reporting before a change -> /social-ads-insights
- Finding what to cut -> /social-ads-optimize
- Connecting or reconnecting an account -> /social-ads-get-started
