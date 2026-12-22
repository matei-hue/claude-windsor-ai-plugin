---
name: paid-media-insights
description: "Report, rank, compare, and trend paid media performance across Meta Ads, Google Ads, TikTok Ads, Amazon Ads, LinkedIn Ads, Microsoft Ads and ChatGPT Ads through Windsor.ai: spend, impressions, clicks, CTR, CPC, conversions, CPA, ROAS and ACoS by account, campaign, ad set or ad group, ad, keyword or search term. Use for cross-channel comparisons, best and worst campaigns, weekly reviews, and when the user asks what this plugin can do. Do not use to change anything; use paid-media-manage for that."
---

# Paid media insights

Read ad platform data through Windsor.ai and turn it into a clear report, ranking, comparison, or trend. This plugin connects only ad platforms: Meta Ads (`facebook`), Google Ads (`google_ads`), TikTok Ads (`tiktok`), Amazon Ads (`amazon_ads`), LinkedIn Ads (`linkedin`), Microsoft Ads (`bing`) and ChatGPT Ads (`openai_ads`). Every data and action tool takes one of these connector slugs.

## Resolve scope and time
- Call get_connectors first. It lists connected ad accounts per connector with their options and supported actions. If the platform is not connected, hand off to /paid-media-get-started instead of guessing. If several accounts match, ask which one, unless the user asked about all accounts, all clients, every brand, or more than five accounts. In that case delegate to the portfolio-analyst agent.
- Read field ids from get_fields for the chosen connector, and get_options for connector options such as attribution windows. Never guess connector slugs, account ids, field ids, or option ids.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d) and state which one you used. To include today, use a preset ending in T (last_7dT, this_monthT, this_yearT, last_yearT, last_2yearsT), except on ChatGPT Ads, which only returns data up to yesterday.

## Field map for cross-channel reads
Platforms name conversions differently, so use these ids (confirm each in get_fields). Keep conversions, conversion value, CPA and ROAS per goal (result type). Where you can only read a platform's aggregate field, label that row "all conversion goals (mixed)" and never compare it or add it to a single-goal row. Every read that covers more than one account includes the account and currency fields, so each row keeps its account and currency.
- Google Ads (`google_ads`): `account_id`, `account_name`, `currency_code`; `campaign`, `campaign_id`; `spend`, `clicks`, `impressions`, `conversions`, `conversions_value`. `conversions` adds up every primary conversion action (purchases, leads, calls and others), so read it with `conversion_action_name` and `conversion_action_category` to split it by goal, in a separate read from spend and clicks.
- Meta Ads (`facebook`): `account_id`, `account_name`, `account_currency`; `campaign`, `campaign_id`; `spend`, `clicks`, `impressions`. There is no generic conversions field: use the action pair for the result the user means, such as `actions_purchase` and `action_values_purchase` (or `actions_lead` for leads), and name it.
- TikTok Ads (`tiktok`): `account_id`, `account_name`, `currency`; `campaign`, `campaign_id`; `objective_type`, `campaign_optimization_goal`; `spend`, `clicks`, `impressions`, `conversions` (the optimization event each campaign selected, so it counts leads in one campaign and purchases in another), `complete_payment` and `total_complete_payment_rate` (website purchases and their value). Never add `conversions` across campaigns with different optimization goals: group by `campaign_optimization_goal`, or use `complete_payment` for purchases.
- LinkedIn Ads (`linkedin`): `account_id`, `account_name`, `currency`; `campaign`, `campaign_id`; `campaign_objective_type`; `spend`, `clicks`, `impressions`, `externalwebsiteconversions`, `conversionvalueinlocalcurrency`, `oneclickleads`. `externalwebsiteconversions` adds up every conversion rule on the campaign; read it with `conversion_name` (and `conversion_type`) to split it by goal. Pick the result field by the campaign objective: lead generation campaigns report lead form leads in `oneclickleads` and usually zero `externalwebsiteconversions`, website conversion campaigns report in `externalwebsiteconversions`. Its `conversions` field counts post-view conversions only.
- Microsoft Ads (`bing`): `account_id`, `account_name`, `currency_code`; `campaign`, `campaign_id`; `spend`, `clicks`, `impressions`, `conversions_qualified`, `revenue`. `conversions` is deprecated and can return zero. `conversions_qualified` and `revenue` add up every conversion goal; read them with `goal` and `goal_type` to split them by goal.
- Amazon Ads (`amazon_ads`): `account_id`, `account_name`, `marketplace` (the Sponsored Products campaign report has no currency field; money is in the profile's currency, so use the marketplace to tell currencies apart); from the Sponsored Products campaign report `sponsored_products_campaign__campaign`, `sponsored_products_campaign__campaignid`, `sponsored_products_campaign__cost`, `sponsored_products_campaign__clicks`, `sponsored_products_campaign__impressions`, and one attribution window, such as `sponsored_products_campaign__attributedconversions7d` and `sponsored_products_campaign__attributedsales7d`.
- ChatGPT Ads (`openai_ads`): `account_id`, `account_name`; `campaign`, `campaign_id`; `spend`, `clicks`, `impressions`, `conversions`, `order_created_attributed_sales` and `order_created_attributed_sales_currency`. No field returns the spend currency: take it from get_connectors if it shows one, otherwise ask. A `country`, `device` or `platform` breakdown takes two reads: one with the breakdown and spend, impressions and clicks, one without it for conversions and sales.
- Goal split on Google Ads, LinkedIn Ads and Microsoft Ads: spend cannot be read with the goal fields, so make two reads for each period. The performance read has the account, currency and campaign fields with spend, clicks and impressions. The goal read has the account and campaign fields, the goal fields and the conversion and value fields. Pass all accounts of the connector in each read, then match each goal row to its campaign by account and campaign id. A campaign with several goals has several goal rows: never copy its spend, clicks or impressions onto each one. Take those, and their totals per account and currency, from the performance read only, which has one row per campaign. Use the campaign's spend for one goal's CPA and ROAS only where the campaign optimizes for or reports that one goal. Otherwise show conversions per goal, and compute CPA and ROAS only on the campaign total, labelled "all conversion goals (mixed)".

## Choose the smallest useful read
- Channel comparison -> one get_data call per connector with the field map above (two for a ChatGPT Ads breakdown, and two per period for the goal split on Google Ads, LinkedIn Ads and Microsoft Ads), then compare in the answer and say the numbers are platform-reported.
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
- Google Ads: `spend`, `cost`, `cpc`, `cost_per_conversion` and `budget_amount` are in the account currency; fields whose id ends in `_micros`, and `recommended_budget_amount`, `total_amount`, `keyword_average_cpc` and `top_of_page_bid_low` / `top_of_page_bid_high`, are in micros (1,000,000 = 1.00), so convert those before showing. Search terms cannot be requested together with keyword fields, so read them in separate calls.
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
