---
name: wasted-spend
description: "Ad groups on Google Ads, Microsoft Ads and Yahoo! JAPAN Ads that spend without converting, or at more than twice the account's cost per conversion, fixed after you approve"
---

# /wasted-spend

1. Call `get_connectors` and list the connected search ads accounts with their connector (`google_ads`, `bing` or `yahoo_japan`) and account id.
2. Call `wasted_spend_report` once per account, with its `connector`, `accounts: ["<account id>"]` and the last 30 days (or the range the user gives). If it comes back pending, call it again with the same arguments. Performance Max campaigns have no ad group and are not in these rows: on Google Ads, read them by campaign with `google_ads_report` for the same account and range.
3. List the ad groups with spend and no conversions, highest spend first, then the ad groups whose cost per conversion is more than twice their account's average, with both numbers. On Microsoft Ads, conversions are `conversions_qualified`.
4. Before proposing a fix, mark these as "check first" instead: items with fewer clicks than the account needs on average for one conversion (its total clicks divided by its total conversions), which is too little data to call them wasted; state the clicks, brand campaigns and ad groups, and campaigns or ad groups that target competitors or a category on purpose.
5. For the other top Google Ads and Microsoft Ads ad groups, read the terms behind the spend as `/search-terms` steps 1 to 6 do, on the same account, and include its proposed negatives in the list below.
6. Propose fixes as a numbered list with platform, account, item, id and value, using only what the platform can do here:
   - Google Ads search campaigns: pause an ad group, lower a bid, add negatives.
   - Google Ads Performance Max: no ad groups or negatives here; propose a lower budget or target, or pausing the campaign.
   - Microsoft Ads: pause an ad group, lower a max CPC, add negatives.
   - Yahoo! JAPAN Ads: read-only here; list the findings and say the change is made in Yahoo! JAPAN Ads itself.
7. Nothing is changed until the user approves the exact list. Then add approved negatives as `/search-terms` steps 8 and 9 do, and make the other changes through /search-ads-manage.
