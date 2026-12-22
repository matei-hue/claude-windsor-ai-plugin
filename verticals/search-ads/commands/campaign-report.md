---
name: campaign-report
description: "Campaign performance report across every connected Google Ads, Microsoft Ads (Bing Ads) and Yahoo! JAPAN Ads account"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected search ads account.

## Instructions

1. Call `get_connectors` and list the connected accounts with their ids. If the user named a platform or account, report on that one only.
2. For each connector (`google_ads`, `bing`, `yahoo_japan`), call `get_fields` and pick the account id and name, the currency (`currency_code` on Google Ads and Microsoft Ads; Yahoo! JAPAN Ads has no currency field, so keep its accounts in their own tables and totals), the campaign name and id, spend, clicks, impressions, conversions and conversion value fields (on Microsoft Ads, `conversions_qualified` and `revenue`), and the result type fields: `conversion_action_name` and `conversion_action_category` on Google Ads, `goal` and `goal_type` on Microsoft Ads.
3. Call the platform's report tool (`google_ads_report`, `microsoft_ads_report` or `yahoo_japan_ads_report`) once per account, with `accounts: ["<account id>"]`, those fields and the date range. Read spend, clicks and impressions without the result type fields, and conversions and conversion value in a separate read split by result type, because Google Ads conversion action segments do not return cost. If it comes back pending, call it again with the same arguments.
4. Show two markdown tables per account, headed with the account name, id and currency. The first lists campaigns sorted by spend descending: campaign, spend, impressions, clicks, CTR. The second has one row per campaign and result type: campaign, result type, conversions, conversion value, cost per conversion, ROAS. A total that cannot be split by result type is labelled "all conversion goals (mixed)" and kept on its own row. Compute the rates from the raw fields.
5. End with totals per currency: spend, impressions and clicks per currency, and conversions, conversion value, cost per conversion and ROAS per result type and currency. Never add amounts across currencies or conversions across result types, and note that conversions are platform-reported.

If a connector does not return one of these fields, leave that column out for it and say so. Nothing is changed from this command; offer /search-ads-manage for any change.
