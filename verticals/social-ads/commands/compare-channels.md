---
name: compare-channels
description: Compare spend, conversions, cost per conversion and ROAS by social ad platform for this period against the previous one
---

# /compare-channels

Compare paid social platforms side by side for the last 30 days against the 30 days before (or the periods the user gives).

1. Call `get_connectors` and list the connected ad platforms and accounts. Include all of them unless the user named a subset.
2. For each connector, call `get_fields`, then `get_data` twice (current period and previous period) with account and currency fields plus spend, impressions, clicks, and each platform's own conversion and value fields from `get_fields`. Meta Ads has no generic conversions field: use the action fields for the result that matters, such as `actions_purchase` and `action_values_purchase`, or `actions_lead`, and name them. For LinkedIn Ads, add `campaign_objective_type` and count `oneclickleads` for lead generation campaigns and `externalwebsiteconversions` with `conversionvalueinlocalcurrency` for website conversion campaigns (`externalwebsiteconversions` includes post-view; the generic `conversions` counts only post-view conversions, so never use it). For TikTok Ads, add `campaign_optimization_goal` and never add `conversions` across different goals: use `complete_payment` and `total_complete_payment_rate` for purchases, `form` for website leads and `onsite_form` for instant form leads. For Pinterest Ads use `impressions_paid` and `clickthrough_paid`, not `impressions` and `clicks`, which also count earned activity.
3. Output one table: platform | account | currency | result | spend | change % | conversions | change % | cost per conversion | CPM | ROAS. Compute the ratios from the raw fields, never from a platform's ratio field. Give a platform one row per result type when its campaigns count different results, such as leads and purchases.
4. Below the table, two or three sentences on what moved most and whether volume, rate or price drove it (impressions, CTR, conversion rate, CPM or CPC).
5. State that each platform counts conversions with its own attribution window, so the platforms are not directly comparable, and never add amounts across currencies.

This command is read-only. Offer /social-ads-manage once if the user wants to act on the result.
