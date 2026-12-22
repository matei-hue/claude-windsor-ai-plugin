---
name: search-terms
description: "Search terms that spend without converting on Google Ads or Microsoft Ads (Bing Ads), added as negative keywords after you approve"
---

# /search-terms

Find search terms that cost money without converting, and add the ones the user approves as negative keywords.

## Instructions

1. Call `get_connectors` and pick the account (`google_ads` or `bing`; Yahoo! JAPAN Ads can be read but not changed). If there are several, ask which one.
2. Call `search_terms_report` with the connector and the range the user gave (default: the last 30 days). If it comes back pending, call it again with the same arguments.
3. List the terms with spend and no conversions, highest spend first: term, campaign, ad group, spend, clicks. Then the terms whose cost per conversion is more than twice the account average.
4. Mark terms that look like the brand or a product the user sells as "check first", not as negatives.
5. Propose negatives as a numbered list with match type (exact by default) and level (campaign or ad group), and ask the user which to add. Nothing is added without an explicit yes to that list.
6. After approval, call `list_actions` for the connector and read the schema of `push_negative_keywords` (the same action id on both platforms). Call `google_ads_create` or `microsoft_ads_create` once per target with the approved terms, and report what was added.
