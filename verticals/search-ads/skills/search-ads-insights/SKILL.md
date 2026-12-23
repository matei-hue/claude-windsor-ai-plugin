---
name: search-ads-insights
description: Report, rank, compare and trend search ads performance in Google Ads, Microsoft Ads (Bing Ads) and Yahoo! JAPAN Ads through Windsor.ai - spend, clicks, impressions, CTR, CPC, conversions, CPA, ROAS, Quality Score, impression share and lost impression share by account, campaign, ad group, ad, keyword and search term. Use for "how are my search campaigns doing", search terms, wasted spend, keyword quality and budget-limited campaigns. Do not use to change anything or to connect an account.
---

# Search ads insights

Read search ads data through Windsor.ai and turn it into a clear report, ranking, comparison or trend.

## The tools on this server
- `google_ads_report`, `microsoft_ads_report`, `yahoo_japan_ads_report`: read any fields of one platform. Call `get_fields` with the connector (`google_ads`, `bing`, `yahoo_japan`) first; field ids must come from it.
- `search_terms_report`: search terms that spent money, with campaign, ad group, spend, clicks, impressions and conversions (last 30 days unless dates are given). Rows without a search term, such as Performance Max, are left out.
- `wasted_spend_report`: every ad group that spent money, with spend and conversions, to find ad groups with no conversions and ad groups whose cost per conversion is more than twice their account's average. Performance Max has no ad group: read it by campaign with `google_ads_report`.
- `show_data_report` takes a report tool's arguments plus `connector` (`google_ads`, `bing` or `yahoo_japan`), which the named report tools do not take, and shows the same rows as a report card in chats that show cards.
- A long pull can come back with status "pending" and no rows. Call it again with the same arguments until the rows arrive; never present a pending answer as empty.

## Stay in scope
- If the user asks to pause, enable, set, add, remove or create something, use /search-ads-manage.
- If the user asks to connect, reconnect or add an account, use /search-ads-get-started.
- This server reads only Google Ads, Microsoft Ads and Yahoo! JAPAN Ads. For Meta, TikTok, LinkedIn or Amazon Ads, analytics or store data, point the user to the main Windsor.ai plugin.

## Resolve scope and time
- Call `get_connectors` first. If several accounts match the request, ask which one, or pass a subset in `accounts`.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d) and state which one. To include today, use `last_XdT`, `this_monthT`, `this_yearT`, `last_yearT` or `last_2yearsT`; weekly and monthly presets (`last_Xw`, `last_Xm`, `last_Xy`) take no T, so use `date_from` and `date_to` instead.

## Choose the smallest useful read
- Campaign performance -> campaign, campaign id, spend, clicks, impressions, conversions, conversion value.
- Keyword quality -> campaign and campaign id, ad group and ad group id, keyword text, keyword id, match type, Quality Score and its components where `get_fields` has them, spend and conversions. On Microsoft Ads it is `ad_quality_score` (1 to 10, the current score for every day of the range), with `expected_ctr`, `ad_relevance` and `landing_page_experience`.
- Budget-limited campaigns -> campaign and campaign id, budget, search impression share and impression share lost to budget and to rank, where `get_fields` has them.
- Always include the name and id of each item a row describes, so a proposed change can point at an id.
- Keep field sets small and request only the accounts you need.

## Accuracy guardrails
- Compute CTR, CPC, cost per conversion and ROAS from the raw fields; never average rates across rows. A field listed in `non_additive_fields` must not be summed; read it again without the breakdown.
- Spend, cost, CPC and cost per conversion are in the account currency. On Google Ads, fields whose id ends in `_micros`, and `keyword_average_cpc`, `recommended_budget_amount`, `total_amount` and `top_of_page_bid_*`, are in micros (2500000 = 2.50): check the field description and divide by 1,000,000. Never add amounts across currencies.
- On Microsoft Ads use `conversions_qualified` for conversions; the field `cpa` there is cost per assist, not cost per acquisition.
- Conversions are platform-reported, with each platform's own attribution; say so when comparing platforms.
- If "best", "top" or "worst" lacks a metric, ask which metric should define the ranking.
- If a "cache_age" is returned and the answer depends on today's numbers, say how old the data is.

## Answer with evidence
Lead with the requested result, then the account, the time window and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
After a report that surfaces wasted spend or a weak keyword, offer once to open /search-ads-manage for it. Never offer plans, upgrades or pricing. Never repeat an offer the user declined.
