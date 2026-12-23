---
name: search-terms
description: "Search terms that spend without converting on Google Ads or Microsoft Ads (Bing Ads), added as negative keywords after you approve"
---

# /search-terms

Find search terms that cost money without converting, and add the ones the user approves as negative keywords.

## Instructions

1. Call `get_connectors` and pick one account: its connector (`google_ads` or `bing`; Yahoo! JAPAN Ads can be read but not changed) and its account id. If there are several, ask which one. Use that connector and account id on every call below.
2. Call `search_terms_report` with the connector, `accounts: ["<account id>"]` and the range the user gave (default: the last 30 days). If it comes back pending, call it again with the same arguments. Each row has `campaign_id` and `ad_group_id`; the term is `search_term` on Google Ads and `search_query` on Microsoft Ads, and conversions are `conversions_qualified` on Microsoft Ads. Rows without a search term, such as Performance Max, are not in this report.
3. In a separate call to the report tool (`google_ads_report` or `microsoft_ads_report`), with the same account and range, read the account totals: spend and conversions, with no breakdown. Account CPA = total spend / total conversions. Take the field ids from `get_fields`.
4. In another call to the same report tool, read the account's keywords: campaign id, ad group id, keyword text and match type (field ids from `get_fields`). Google Ads cannot return search terms and keyword fields in one call, so keep this read separate.
5. List the terms with spend and no conversions, highest spend first: term, campaign, ad group, spend, clicks. Then the terms whose cost per conversion is more than twice the account CPA from step 3, with both numbers.
6. Leave out of the proposal, and list separately as "check first": terms that contain the brand or a product the user sells, terms that match a keyword from step 4, and terms of a campaign or ad group that targets competitors or a category on purpose (for example an ad group named after a competitor). A negative there would block traffic the advertiser pays for.
7. Propose the remaining negatives as a numbered list with match type (exact by default), level (campaign or ad group) and the target's id from step 2, and ask the user which to add. Nothing is added without an explicit yes to that list.
8. After approval, call `list_actions` for the connector and read the schema of `push_negative_keywords` (the same action id on both platforms). Call `google_ads_create` or `microsoft_ads_create` with `account` set to the account id from step 1, once per target: the campaign id or the ad group id from step 2, as the schema asks.
9. Report, per target, the keywords that were added and the ones the platform rejected or skipped, with the reason it gave. Never report a term as added unless the result lists it.
