---
name: campaign-report
description: "Campaign performance report across every connected ad account: Meta Ads, Google Ads, TikTok Ads, Amazon Ads, LinkedIn Ads, Microsoft Ads and ChatGPT Ads"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected ad account.

## Instructions

1. Call `get_connectors` and list the connected ad accounts. If the user named a platform or account, report on that one only. With many accounts, keep this report: pass all accounts of a connector in each `get_data` call and split by account only if the result is truncated. Do not delegate to portfolio-analyst, whose health review uses its own period and drills into campaigns only for flagged accounts.
2. For each connector, call `get_fields` and pick the fields from the field map in the paid-media-insights skill (account, currency, campaign, spend, clicks, impressions, and each platform's own conversion and value fields): for Meta Ads the action fields for the result that matters, such as `actions_purchase`; for TikTok Ads `campaign_optimization_goal`; for LinkedIn Ads `campaign_objective_type`, `externalwebsiteconversions` and `oneclickleads`; for Microsoft Ads `conversions_qualified` and `revenue`; for Amazon Ads the `sponsored_products_campaign__` fields with one attribution window.
3. Call `get_data` once per connector with those fields and the date range. For Google Ads, LinkedIn Ads and Microsoft Ads, make two calls: one for spend, clicks and impressions, and one for the conversion and value fields with the goal fields. Match them on account and campaign as the goal split in the paid-media-insights skill says. A campaign with several goals has several goal rows, so take spend, clicks and impressions, and their totals, from the performance read only (one row per campaign) and never sum them after matching.
4. Show one markdown table per account, sorted by spend descending: campaign, result type, spend, impressions, clicks, CTR, conversions, cost per conversion, ROAS. The result type is what the conversions count, such as purchases, leads or another goal (Google Ads split by `conversion_action_name`, LinkedIn Ads by `conversion_name`, Microsoft Ads by `goal`, in a separate read from spend and clicks; a platform total that cannot be split is labelled "all conversion goals (mixed)" and kept on its own row): the Meta Ads action you picked, the TikTok Ads optimization goal, or the LinkedIn Ads result chosen by the campaign objective (`oneclickleads` for lead generation, `externalwebsiteconversions` for website conversions). Compute CTR (clicks / impressions), cost per conversion and ROAS from the raw fields. Divide a campaign's spend by one goal's conversions only where the campaign optimizes for or reports that one goal; otherwise compute them on its "all conversion goals (mixed)" row.
5. End with totals per currency. Spend, impressions and clicks can be totalled per currency, from the performance read (one row per campaign), not from the result-type rows. Keep conversions, cost per conversion and ROAS per result type as well as per currency, one totals line each, and never add different result types together. Never add amounts across currencies, and note that conversions are platform-reported with different attribution windows.

If a connector does not return one of these fields, leave that column out for it and say so.
