---
name: yahoo-japan-ads
description: Analyze Yahoo! JAPAN Ads (Search Ads and Display Ads) through Windsor.ai. Use when the user asks about their Yahoo! JAPAN Ads performance - cost, impressions, clicks, CTR, CPC, conversions, cost per conversion and conversion value by campaign, ad group, ad, keyword or search query, impression share lost to budget or rank, or Quality Score. Read-only; Windsor.ai has no write actions for Yahoo! JAPAN Ads. Do not use for Google Ads or Microsoft Ads.
---

# Yahoo! JAPAN Ads via Windsor.ai

Windsor.ai reads Yahoo! JAPAN Ads data on the `yahoo_japan` connector. It is read-only: there are no write actions, so give any change (pause, budget, bid, negative keyword) as a recommendation for the user to make in Yahoo! JAPAN Ads.

## Accounts
- Each connected account is either a Search Ads or a Display Ads account. Read the accounts from `get_connectors` and say which type you report on.
- Some fields exist only in one account type; `get_fields` marks them, for example "(Display Ads)". Do not request Display Ads fields on a Search Ads account.

## Fields
Always confirm field ids with `get_fields` before calling `get_data`. Common ones:
- Structure: `account_id`, `account_name`, `campaign_id`, `campaign_name`, `adgroup_id`, `adgroup_name`, `ad_id`, `ad_name`, `keyword_id`, `keyword`, `keyword_match_type`
- Search queries: `search_query`, `search_query_match_type`
- Performance: `cost`, `impressions`, `clicks`, `avg_cpc`, `conversions`, `conv_rate`, `conv_value`, `cost_per_conv`, `conv_value_per_cost`
- Search visibility: `impression_share`, `impression_share_budget_loss`, `impression_share_rank_loss`, `quality_index`

## Notes
- Money fields are in the account currency, usually JPY, which has no minor unit. Never add JPY to amounts in other currencies.
- Compute CTR, CPC, cost per conversion and ROAS from summed totals, not by averaging rates across rows.
- Conversions are as Yahoo! JAPAN Ads reports them and are not comparable one to one with Google Ads or Microsoft Ads conversions.

## Hand-offs
- Cross-platform reports -> /windsor-insights
- Wasted spend and search queries to exclude -> /windsor-optimize
- Connecting an account -> /windsor-connect
