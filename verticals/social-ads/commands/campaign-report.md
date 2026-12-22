---
name: campaign-report
description: "Campaign performance report across every connected paid social account: Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected ad account.

## Instructions

1. Call `get_connectors` and list the connected ad accounts. If the user named a platform or account, report on that one only. With many accounts, keep this report: pass all accounts of a connector in one `get_data` call and split by account only if the result is truncated. Do not delegate to portfolio-analyst, whose health review uses its own period and drills into campaigns only for flagged accounts.
2. For each connector, call `get_fields` and pick the account id, account name and currency fields, the campaign name and id, spend, impressions, reach (where the platform has it), clicks, and each platform's own conversion and value fields:
   - Meta Ads: the action fields for the result that matters, such as `actions_purchase` and `action_values_purchase`, or `actions_lead`. Name them in the report.
   - LinkedIn Ads: add `campaign_objective_type` and pick the result by objective: `oneclickleads` for lead generation, `externalwebsiteconversions` and `conversionvalueinlocalcurrency` for website conversions. `externalwebsiteconversions` counts post-click and post-view conversions. Never use the generic `conversions`, which counts only post-view conversions.
   - Pinterest Ads: `impressions_paid` and `clickthrough_paid` instead of `impressions` and `clicks`, which also count earned activity, plus `total_conversions` and `total_conversions_value`, which add up every conversion event: label them "all conversion events (mixed)".
   - TikTok Ads: add `campaign_optimization_goal` and group results by it. `conversions` counts each ad group's own optimization event, so never add it across different goals. Use the goal's own metric where there is one: `complete_payment` and `total_complete_payment_rate` (website purchase value) for purchases, `form` for website leads, `onsite_form` for instant form leads.
   - Snapchat Ads: `conversion_purchases` and `conversion_purchases_value`.
3. Call `get_data` once per connector with those fields and the date range.
4. Show one markdown table per account, sorted by spend descending: campaign, result type (the Meta action, the LinkedIn result chosen by objective, the TikTok optimization goal, Snapchat purchases, or Pinterest "all conversion events (mixed)"), spend, impressions, reach (where the platform returns it), clicks, CTR, conversions, cost per conversion, ROAS. Compute CTR, cost per conversion and ROAS from the raw fields, never from a platform's ratio field, and show ROAS as a ratio (2.5x). Read reach over the whole period, not by day.
5. End with totals per currency. Spend, impressions and clicks can be totalled per currency. Keep conversions, conversion value, cost per conversion and ROAS per result type as well as per currency, one totals line each, and never add different result types together. Never add amounts across currencies, and note that conversions are platform-reported with different attribution windows. Leave reach out of the totals: it is not additive across campaigns or rows, because the same person can be reached by several.

If a connector does not return one of these fields, leave that column out for it and say so.
