---
name: compare-channels
description: Compare spend, conversions, cost per conversion and ROAS by ad platform for this period against the previous one
---

# /compare-channels

Compare paid channels side by side for the last 30 days against the 30 days before (or the periods the user gives).

1. Call `get_connectors` and list the connected ad platforms and accounts. Include all of them unless the user named a subset.
2. For each connector, call `get_fields`, then `get_data` for the current period and for the previous period with the fields from the field map in the paid-media-insights skill (account, currency, campaign, spend, clicks, impressions, and each platform's own conversion and value fields). Microsoft Ads conversions come from `conversions_qualified`, Meta Ads from the action field for the result that matters, TikTok Ads from `conversions` grouped by `campaign_optimization_goal`, LinkedIn Ads from `oneclickleads` or `externalwebsiteconversions` chosen by `campaign_objective_type`, and Amazon Ads from the Sponsored Products campaign report with one attribution window. For ChatGPT Ads with a country, device or platform breakdown, read conversions and sales in a separate call without it. For Google Ads, LinkedIn Ads and Microsoft Ads, make two reads per period, one for spend, clicks and impressions and one for the conversion and value fields with the goal fields, with all accounts of the connector in each. Join each period's pair on account and campaign as the goal split in the paid-media-insights skill says.
3. Output one table: platform | account | currency | result type | spend | change % | conversions | change % | cost per conversion | ROAS. The result type is what the conversions count, such as purchases, leads or another goal (Google Ads split by `conversion_action_name`, LinkedIn Ads by `conversion_name`, Microsoft Ads by `goal`, in a separate read from spend and clicks; a platform total that cannot be split is labelled "all conversion goals (mixed)" and kept on its own row). Keep one row per result type and currency when an account has several, such as TikTok Ads campaigns with different optimization goals. Spend and clicks can be totalled per currency, but never add conversions across result types or compute cost per conversion or ROAS over a mix of them. Compute the ratios from the raw fields, and use one goal's conversions for cost per conversion or ROAS only where the campaign optimizes for or reports that one goal. Compute change % only between rows with the same result type in both periods, and a mixed row only against the mixed row of the previous period.
4. Below the table, two or three sentences on what moved most and whether volume, rate or price drove it.
5. State that each platform counts conversions with its own attribution window, so the platforms are not directly comparable, and never add amounts across currencies.

This command is read-only. Offer /paid-media-manage once if the user wants to act on the result.
