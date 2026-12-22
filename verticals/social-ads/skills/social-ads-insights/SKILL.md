---
name: social-ads-insights
description: "Report, rank, compare, and trend paid social performance across Meta Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads and Snapchat Ads through Windsor.ai: spend, impressions, reach, frequency, clicks, CTR, CPM, CPC, conversions, CPA and ROAS by account, campaign, ad set or ad group, and ad, with age, gender, country and placement breakdowns where the platform has them. Use for cross-platform comparisons, best and worst campaigns and creatives, weekly reviews, and when the user asks what this plugin can do. Do not use to change anything; use social-ads-manage for that."
---

# Social ads insights

Read paid social data through Windsor.ai and turn it into a clear report, ranking, comparison, or trend. This plugin connects only paid social platforms: Meta Ads (`facebook`), TikTok Ads (`tiktok`), LinkedIn Ads (`linkedin`), Pinterest Ads (`pinterest`) and Snapchat Ads (`snapchat`). Every data and action tool takes one of these connector slugs.

## Resolve scope and time
- Call get_connectors first. It lists connected ad accounts per connector with their options and supported actions. If the platform is not connected, hand off to /social-ads-get-started instead of guessing. If several accounts match, ask which one, unless the user asked about all accounts, all clients, every brand, or more than five accounts. In that case delegate to the portfolio-analyst agent.
- Read field ids from get_fields for the chosen connector, and get_options for connector options such as attribution windows. Never guess connector slugs, account ids, field ids, or option ids.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d) and state which one you used. To include today, use a preset ending in T (last_7dT, this_monthT).

## Choose the smallest useful read
- Platform comparison -> one get_data call per connector with a small shared field set (date or campaign plus spend, impressions, clicks, and each platform's own conversion and value fields from the platform notes below), then compare in the answer and say the numbers are platform-reported.
- Best or worst item -> the entity field (campaign, ad set or ad group, ad) plus the ranking metric; name the metric used. If "best" or "worst" has no metric, ask which one.
- Trend -> date plus the metric over the preset; report direction and magnitude.
- Efficiency -> compute from the raw fields (CPA = spend / conversions; ROAS = conversion value / spend; CTR = clicks / impressions; CPM = spend / impressions x 1,000); never average a rate across rows, compute it from summed totals and say when a denominator is zero.
- Keep field sets small, request only the accounts you need, and check for truncated or paginated results before claiming complete coverage.

## Accuracy guardrails
- Money fields are in the account currency; state it. Never add amounts across currencies.
- Conversions can be fractional. Do not round them into integers silently.
- Each platform counts conversions with its own attribution window and model. Do not present cross-platform conversions or ROAS as like for like, and do not add platform-reported conversions together as if they were unique customers.
- Reach is deduplicated over the period it is read for. Never sum daily reach; read it over the whole period, or by `year_week_iso` or `year_month` for weekly or monthly reach.
- If a field the user wants is not in get_fields, say so rather than substituting a different metric.

## Platform notes
- Meta Ads: there is no single conversions field. Pick the action field for the result the user means (for example `actions_purchase` and `action_values_purchase`, or `actions_lead`) and name it.
- LinkedIn Ads: read `campaign_objective_type` and pick the result by objective: `oneclickleads` for lead generation, `externalwebsiteconversions` and `conversionvalueinlocalcurrency` for website conversions. `externalwebsiteconversions` counts post-click and post-view conversions; the generic `conversions` counts only post-view conversions, so do not use it. Website conversions depend on the Insight Tag or Conversions API setup; zero conversions with steady spend can mean tracking, not performance.
- TikTok Ads: `conversions` counts each ad group's own optimization event. Read `campaign_optimization_goal`, group results by it and never add conversions across goals. Use the goal's own metric where there is one: `complete_payment` and `total_complete_payment_rate` for purchases, `form` for website leads, `onsite_form` for instant form leads.
- Pinterest Ads: the ad level is the promoted pin: its name is `pin_promotion_name` and its status `pin_promotion_status` (there is no `ad_name`). `impressions`, `clicks`, `ctr` and `cpm` count paid and earned activity together; use the paid-only fields such as `impressions_paid` (confirm them in get_fields) for paid rates, and say which you used. `roas` is a percent field.
- Snapchat Ads: the ad set level is the ad squad. Budgets are readable only per ad squad (`ad_squad_daily_budget`, `ad_squad_lifetime_budget`), not per campaign.

## Answering "what can you do"
Call get_connectors with include_not_yet_connected=True and answer from it: which of the five platforms are connected, which can be connected, and per connector which write actions exist. Do not list capabilities the tool result does not show. For organic social, point the user to the Windsor.ai for Social Media plugin; for search ads, analytics, CRM and other sources, to the main Windsor.ai plugin or connector.

## Answer with evidence
Lead with the requested result, then state the platform and account, the time window, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
- Confirmed changes (pause, enable, budgets, bids, targeting, audiences, new campaigns or ads) -> /social-ads-manage
- Wasted spend and what to cut -> /social-ads-optimize
- Connecting, reconnecting, or adding an ad account -> /social-ads-get-started
- All clients, many accounts at once, or more than five accounts on a platform -> portfolio-analyst agent
After a report that surfaces an underperformer, offer once to open /social-ads-manage for it. Never offer plans, upgrades, or pricing.
