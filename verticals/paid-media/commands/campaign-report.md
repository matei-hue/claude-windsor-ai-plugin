---
name: campaign-report
description: "Campaign performance report across every connected ad account: Meta Ads, Google Ads, TikTok Ads, Amazon Ads, LinkedIn Ads, Microsoft Ads and ChatGPT Ads"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected ad account.

## Instructions

1. Call `get_connectors` and list the connected ad accounts. If the user named a platform or account, report on that one only. With many accounts, keep this report: pass all accounts of a connector in one `get_data` call and split by account only if the result is truncated. Do not delegate to portfolio-analyst, whose health review uses its own period and drills into campaigns only for flagged accounts.
2. For each connector, call `get_fields` and pick the fields from the field map in the paid-media-insights skill (account, currency, campaign, spend, clicks, impressions, and each platform's own conversion and value fields): for Meta Ads the action fields for the result that matters, such as `actions_purchase`; for Microsoft Ads `conversions_qualified` and `revenue`; for Amazon Ads the `sponsored_products_campaign__` fields with one attribution window.
3. Call `get_data` once per connector with those fields and the date range.
4. Show one markdown table per account, sorted by spend descending: campaign, spend, impressions, clicks, CTR, conversions, cost per conversion, ROAS. Compute CTR (clicks / impressions), cost per conversion and ROAS from the raw fields.
5. End with a totals line per currency. Never add amounts across currencies, and note that conversions are platform-reported with different attribution windows.

If a connector does not return one of these fields, leave that column out for it and say so.
