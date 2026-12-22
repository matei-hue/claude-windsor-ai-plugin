---
name: campaign-report
description: "Campaign performance report across every connected Google Ads, Microsoft Ads (Bing Ads) and Yahoo! JAPAN Ads account"
---

# /campaign-report

Campaign performance for the last 30 days (or the range the user gives) across every connected search ads account.

## Instructions

1. Call `get_connectors` and list the connected accounts with their ids. If the user named a platform or account, report on that one only.
2. For each connector (`google_ads`, `bing`, `yahoo_japan`), call `get_fields` and pick the account id and name, the currency (`currency_code` on Google Ads and Microsoft Ads; Yahoo! JAPAN Ads has no currency field, so keep its accounts in their own tables and totals), the campaign name and id, spend, clicks, impressions, conversions and conversion value fields (on Microsoft Ads, `conversions_qualified`).
3. Call the platform's report tool (`google_ads_report`, `microsoft_ads_report` or `yahoo_japan_ads_report`) once per account, with `accounts: ["<account id>"]`, those fields and the date range. If it comes back pending, call it again with the same arguments.
4. Show one markdown table per account, headed with the account name, id and currency, sorted by spend descending: campaign, spend, clicks, CTR, conversions, cost per conversion, ROAS. Compute the rates from the raw fields.
5. End with a totals line per currency. Never add amounts across currencies, and note that conversions are platform-reported.

If a connector does not return one of these fields, leave that column out for it and say so. Nothing is changed from this command; offer /search-ads-manage for any change.
