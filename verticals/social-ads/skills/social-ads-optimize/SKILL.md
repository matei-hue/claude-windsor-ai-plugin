---
name: social-ads-optimize
description: "Find and fix wasted paid social spend across Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads through Windsor.ai: spend with no conversions, campaigns, ad sets and ads far above the account's cost per conversion, ads with rising frequency and falling CTR, and budgets on items worth pausing. Use when the user asks where money is wasted, how to cut spend, or to optimize campaigns. Proposes changes and applies them only after explicit approval."
---

# Optimize social ad spend

Find spend that is not paying off, show the evidence, and apply the fixes the user approves.

## 1. Scope
- Call `get_connectors` and list the connected ad accounts. Ask which accounts to include if there are several; default to all. With many accounts, keep this workflow: pass all accounts of a connector in one `get_data` call and split by account only if the result is truncated. Do not delegate to portfolio-analyst, which drills into campaigns only for flagged accounts, at most ten, and would miss zero-conversion items.
- Use the last 30 days unless the user gives a range. State the currency per account and never sum across currencies.

## 2. Find waste, per platform
For each ad connector, read field ids from `get_fields` first, then call `get_data` with the account id, name and currency fields, campaign (and ad set or ad group, and ad) name and id, spend, impressions, clicks, and the platform's own conversion field. For Meta Ads pick the action field for the result that matters (for example `actions_purchase` or `actions_lead`) and name it. For LinkedIn Ads add `campaign_objective_type` and judge each campaign by its objective: `oneclickleads` for lead generation, `externalwebsiteconversions` for website conversions. A lead form campaign has no website conversions, and the generic `conversions` counts only post-view conversions, so either would make a converting campaign look like waste. For Pinterest Ads use `impressions_paid` and `clickthrough_paid`, since `impressions` and `clicks` also count earned activity. For TikTok Ads add `campaign_optimization_goal`. `conversions` counts each ad group's own optimization event, so compare items and compute the account average only within one goal, and name it. Use the goal's own metric where there is one: `complete_payment` for purchases, `form` for website leads, `onsite_form` for instant form leads. For Snapchat Ads use `conversion_purchases`. Keep each item with its account, so every proposed change names the account it applies to.
- **Zero-conversion spend:** items with spend above zero and no conversions, sorted by spend.
- **Expensive conversions:** items whose cost per conversion (spend / conversions) is more than twice the account average; show both numbers.
- **Creative fatigue (Meta Ads):** ads whose frequency rose and CTR fell. One whole-period read gives a single value of each and cannot show a direction, so read ad-level impressions, clicks and frequency by `year_week_iso`, or for the current and the previous period, and flag an ad only when frequency went up and CTR went down between the first and the last week or between the two periods; show both pairs of numbers. Never sum daily reach or average daily frequency. Propose pausing the ad or refreshing its creative.
- **Audience overlap is not readable here.** If the user asks, say so rather than guessing.
- Ignore items with too little data to judge (for example under 1,000 impressions) and say so.
- If conversions are zero on every item while spend continues, suspect tracking (pixel, Insight Tag, Conversions API) before proposing pauses.

## 3. Propose
Present one table per account: item, spend, conversions, cost per conversion, suggested action (pause, or lower budget or bid by an absolute amount), and the expected saving. Never propose touching items the user marked as intentional, such as awareness or retargeting campaigns judged on reach.

## 4. Apply only what is approved
- Wait for an explicit yes to the exact list. Partial approval is fine.
- Call `list_actions` for each connector and build params from the returned schema (`pause_campaign`, `pause_adset`, `set_campaign_budget` and similar; the live set is what `list_actions` returns). Units differ per platform; see /social-ads-manage and the platform skills, and show the user's amount and the value sent.
- Call `execute_action` once per approved change. Any change can come back as a preview with a `confirmation_token` instead of running; `affects_spend` in `list_actions` marks the ones that can, such as budget, bid and target changes (cuts included) and enabling an item. Whenever a result carries a token, nothing has changed yet: show the preview, and only after the user approves it call `execute_action` again with the same arguments plus that token. Report a change as done only after the call that ran it (the second call when a preview came back): what changed, before and after, and anything the platform rejected.
- If write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account and retry after they confirm.

## Hand-offs
- Reporting only -> /social-ads-insights
- Other changes (new campaigns, audiences, targeting) -> /social-ads-manage
- A health check across several clients, without changes -> portfolio-analyst agent
