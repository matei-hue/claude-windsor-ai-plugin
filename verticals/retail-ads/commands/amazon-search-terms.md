---
name: amazon-search-terms
description: "Amazon Sponsored Products search terms that spend without sales, added as negative keywords after you approve"
---

# /amazon-search-terms

Find Amazon Sponsored Products search terms that cost money without sales, and add the ones the user approves as negative keywords.

## Instructions

1. Call `get_connectors` and pick one `amazon_ads` account (advertising profile). If there are several, ask which one. Use `amazon_ads` and that account id on every call below.
2. Call `get_fields` for `amazon_ads`, then `get_data` on the Sponsored Products search term report for the range the user gave (default: the last 30 days): `sponsored_products_search_term__search_term`, `__campaign_id`, `__campaign_name`, `__ad_group_id`, `__ad_group_name`, `__keyword_text`, `__match_type`, `__cost`, `__clicks`, `__purchases_7d`, `__sales_7d` and `__campaign_budget_currency_code`.
3. In a second call, read the account totals from the Sponsored Products campaign report: `sponsored_products_campaign__cost` and `sponsored_products_campaign__attributedsales7d`. Account ACoS = total cost / total 7-day sales.
4. List the terms with spend and no 7-day purchases, highest spend first: term, campaign, ad group, spend, clicks. Then the terms whose ACoS is more than twice the account ACoS, with both numbers.
5. Leave out of the proposal, and list separately as "check first": terms that contain the brand or a product the user sells, terms that look like an ASIN (B0 followed by 8 characters), and terms from a campaign that targets competitors on purpose. A negative there can block sales the advertiser wants.
6. Propose the remaining negatives as a numbered list with match type (EXACT by default), level (campaign or ad group) and the campaign id, plus the ad group id for ad group level, and ask which to add. Nothing is added without an explicit yes to that list.
7. After approval, call `list_actions` for `amazon_ads`, read the schema of `add_negative_keywords`, and call `execute_action` once per campaign or ad group with the approved terms.
8. Report, per target, the terms that were added, skipped because they already existed, or rejected by Amazon with its message. Never report a term as added unless the result lists it.
