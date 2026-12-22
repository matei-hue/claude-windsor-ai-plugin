---
name: wasted-spend
description: "Ad groups on Google Ads, Microsoft Ads and Yahoo! JAPAN Ads that spend without converting, or at more than twice the account's cost per conversion, fixed after you approve"
---

# /wasted-spend

1. Call `get_connectors` and list the connected search ads accounts.
2. Call `wasted_spend_report` once per connector for the last 30 days (or the range the user gives). If it comes back pending, call it again with the same arguments.
3. List the ad groups with spend and no conversions, highest spend first, then the ad groups whose cost per conversion is more than twice their account's average, with both numbers. Read Performance Max campaigns separately with `google_ads_report` by campaign, because they have no ad group.
4. For the top items, run `/search-terms` on the same account to find the terms behind the spend.
5. Propose fixes as a numbered list (pause an ad group, lower a bid, add negatives) with account, item id and value. Nothing is changed until the user approves the exact list through /search-ads-manage.
