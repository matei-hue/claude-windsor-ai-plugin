---
name: social-ads-optimize
description: "Find and fix wasted paid social spend across Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads through Windsor.ai: spend with no conversions, campaigns, ad sets and ads far above the account's cost per conversion, ads with rising frequency and falling CTR, and budgets on items worth pausing. Use when the user asks where money is wasted, how to cut spend, or to optimize campaigns. Proposes changes and applies them only after explicit approval."
---

# Optimize social ad spend

Find spend that is not paying off, show the evidence, and apply the fixes the user approves.

## 1. Scope
- Call `get_connectors` and list the connected ad accounts. Ask which accounts to include if there are several; default to all. If there are more than five accounts or several clients, delegate the read to the portfolio-analyst agent instead of reading them all here.
- Use the last 30 days unless the user gives a range. State the currency per account and never sum across currencies.

## 2. Find waste, per platform
For each ad connector, read field ids from `get_fields` first, then call `get_data` with campaign (and ad set or ad group, and ad) name and id, spend, impressions, clicks and conversions. For Meta Ads pick the action field for the result that matters (for example `actions_purchase` or `actions_lead`) and name it.
- **Zero-conversion spend:** items with spend above zero and no conversions, sorted by spend.
- **Expensive conversions:** items whose cost per conversion (spend / conversions) is more than twice the account average; show both numbers.
- **Creative fatigue (Meta Ads):** ads whose frequency rose and CTR fell over the period. Read reach and frequency over the whole period or by `year_week_iso`, never by summing daily rows. Propose pausing the ad or refreshing its creative.
- **Audience overlap is not readable here.** If the user asks, say so rather than guessing.
- Ignore items with too little data to judge (for example under 1,000 impressions) and say so.
- If conversions are zero on every item while spend continues, suspect tracking (pixel, Insight Tag, Conversions API) before proposing pauses.

## 3. Propose
Present one table per account: item, spend, conversions, cost per conversion, suggested action (pause, or lower budget or bid by an absolute amount), and the expected saving. Never propose touching items the user marked as intentional, such as awareness or retargeting campaigns judged on reach.

## 4. Apply only what is approved
- Wait for an explicit yes to the exact list. Partial approval is fine.
- Call `list_actions` for each connector and build params from the returned schema (`pause_campaign`, `pause_adset`, `set_campaign_budget` and similar; the live set is what `list_actions` returns). Units differ per platform; see /social-ads-manage and the platform skills, and show the user's amount and the value sent.
- Call `execute_action` once per approved change. A budget, bid or target change (cuts included) and a change that turns on spend, such as enabling an item, can come back as a preview with a `confirmation_token`. Nothing has changed yet. Show the preview, and only after the user approves it call `execute_action` again with the same arguments plus that token. A pause runs on the first call. Report a change as done only after the call that ran it: what changed, before and after, and anything the platform rejected.
- If write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account and retry after they confirm.

## Hand-offs
- Reporting only -> /social-ads-insights
- Other changes (new campaigns, audiences, targeting) -> /social-ads-manage
- More than five accounts or several clients at once -> portfolio-analyst agent
