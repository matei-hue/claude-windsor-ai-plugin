---
name: paid-media-insights
description: "Report, rank, compare, and trend paid media performance across Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Amazon Ads and ChatGPT Ads through Windsor.ai: spend, impressions, clicks, CTR, CPC, conversions, CPA, ROAS and ACoS by account, campaign, ad set or ad group, ad, keyword or search term. Use for cross-channel comparisons, best and worst campaigns, weekly reviews, and when the user asks what this plugin can do. Do not use to change anything; use paid-media-manage for that."
---

# Paid media insights

Read live ad platform data through Windsor.ai and turn it into a clear report, ranking, comparison, or trend. This plugin connects only ad platforms: Google Ads (`google_ads`), Meta Ads (`facebook`), TikTok Ads (`tiktok`), LinkedIn Ads (`linkedin`), Microsoft Ads (`bing`), Amazon Ads (`amazon_ads`) and ChatGPT Ads (`openai_ads`). Every data and action tool takes one of these connector slugs.

## Resolve scope and time
- Call get_connectors first. It lists connected ad accounts per connector with their options and supported actions. If the platform is not connected, hand off to /paid-media-get-started instead of guessing. If several accounts match, ask which one, unless the user asked about all accounts, all clients, every brand, or more than five accounts. In that case delegate to the portfolio-analyst agent.
- Read field ids from get_fields for the chosen connector, and get_options for connector options such as attribution windows. Never guess connector slugs, account ids, field ids, or option ids.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d) and state which one you used. To include today, use a preset ending in T (last_7dT, this_monthT, this_yearT, last_yearT, last_2yearsT), except on ChatGPT Ads, which only returns data up to yesterday.

## Choose the smallest useful read
- Channel comparison -> one get_data call per connector with a small shared field set (date or campaign plus spend, clicks, conversions, conversion value), then compare in the answer and say the numbers are platform-reported.
- Best or worst item -> the entity field (campaign, ad set, ad group, ad, keyword, search term) plus the ranking metric; name the metric used. If "best" or "worst" has no metric, ask which one.
- Trend -> date plus the metric over the preset; report direction and magnitude.
- Efficiency -> compute from the raw fields (CPA = spend / conversions; ROAS = conversion value / spend; ACoS = spend / ad-attributed sales; CTR = clicks / impressions); never average a rate across rows, compute it from summed totals and say when a denominator is zero.
- Keep field sets small, request only the accounts you need, and check for truncated or paginated results before claiming complete coverage.

## Accuracy guardrails
- Money fields are in the account currency; state it. Never add amounts across currencies.
- Conversions can be fractional. Do not round them into integers silently.
- Each platform counts conversions with its own attribution window and model. Do not present cross-platform conversions or ROAS as like for like, and do not add platform-reported conversions together as if they were unique customers.
- If a field the user wants is not in get_fields, say so rather than substituting a different metric.

## Platform notes
- Google Ads: `spend`, `cost`, `cpc`, `cost_per_conversion` and `budget_amount` are in the account currency; fields whose id ends in `_micros`, and `recommended_budget_amount`, `keyword_average_cpc` and `top_of_page_bid_low` / `top_of_page_bid_high`, are in micros (1,000,000 = 1.00), so convert those before showing. Search terms cannot be requested together with keyword fields, so read them in separate calls.
- Meta Ads: reach and frequency are deduplicated over the period; use `year_week_iso` or `year_month` for weekly or monthly reach instead of summing daily rows. Meta has no single conversions field: pick the action field for the result the user means (for example `actions_purchase` and `action_values_purchase`) and name it.
- LinkedIn Ads: conversions depend on the Insight Tag or conversion API setup; zero conversions with steady spend can mean tracking, not performance.
- ChatGPT Ads: conversions follow the `attribution_window` option; the default `legacy` counts click-through conversions only, and `30d_click_1d_view` matches OpenAI Ads Manager. Say which window you used; `order_created_roas` is attributed order sales over spend. See the chatgpt-ads skill.
- Amazon Ads: fields are grouped by report prefix (for example `sponsored_products_campaign__cost`); keep one report per call and pick one attribution window (1, 7, 14 or 30 days). See the amazon-ads skill.

## Answering "what can you do"
Call get_connectors with include_not_yet_connected=True and answer from it: which of the seven ad platforms are connected, which can be connected, and per connector which write actions exist. Do not list capabilities the tool result does not show. For analytics, CRM, e-commerce and other sources, point the user to the main Windsor.ai plugin or connector.

## Answer with evidence
Lead with the requested result, then state the platform and account, the time window, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
- Confirmed changes (pause, enable, budgets, bids, negatives, new campaigns or ads) -> /paid-media-manage
- Wasted spend and what to cut -> /paid-media-optimize
- Connecting, reconnecting, or adding an ad account -> /paid-media-get-started
- All clients, many accounts at once, or more than five accounts on a platform -> portfolio-analyst agent
After a report that surfaces an underperformer, offer once to open /paid-media-manage for it. Never offer plans, upgrades, or pricing.
