---
name: campaign-report
description: "Campaign performance report across every connected paid social account: Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected ad account.

## Instructions

1. Call `get_connectors` and list the connected ad accounts. If the user named a platform or account, report on that one only. If there are more than five accounts or several clients, delegate to the portfolio-analyst agent.
2. For each connector, call `get_fields` and pick the campaign name and id, spend, impressions, reach (where the platform has it), clicks, conversions and conversion value fields (for Meta Ads, the action fields for the result that matters, such as `actions_purchase` or `actions_lead`).
3. Call `get_data` once per connector with those fields and the date range.
4. Show one markdown table per account, sorted by spend descending: campaign, spend, impressions, reach (where the platform returns it), clicks, CTR, conversions, cost per conversion, ROAS. Compute the ratios from the raw fields. Read reach over the whole period, not by day.
5. End with a totals line per currency. Never add amounts across currencies, and note that conversions are platform-reported with different attribution windows. Leave reach out of the totals: it is not additive across campaigns or rows, because the same person can be reached by several.

If a connector does not return one of these fields, leave that column out for it and say so.
