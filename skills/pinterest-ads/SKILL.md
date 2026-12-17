---
name: pinterest-ads
description: Analyze and manage Pinterest Ads through Windsor.ai. Use when the user asks about their Pinterest Ads performance - spend, impressions, clicks, CTR, CPC, CPM, reach, frequency, conversions, checkouts, conversion value and ROAS by campaign, ad group or ad - or wants to pause or enable a campaign, ad group or ad, or set a campaign or ad group budget. Do not use for Pinterest organic (not served here) or other ad platforms.
---

# Pinterest Ads via Windsor.ai

Pinterest Ads data and write actions are on the `pinterest` connector.

## Fields
Always confirm field ids with `get_fields` before calling `get_data`. Common ones:
- Structure: `account_id`, `account_name`, `campaign_id`, `campaign_name`, `campaign_objective`, `campaign_status`, `ad_group_id`, `ad_group_name`, `ad_group_status`, `ad_group_budget`, `ad_group_budget_type`, `ad_id`
- Delivery: `spend`, `impressions`, `impressions_paid`, `impressions_earned`, `clicks`, `ctr`, `cpc`, `cpm`, `reach`, `frequency`
- Results: `total_conversions`, `total_conversions_value`, `total_checkout`, `total_checkout_value`, `checkout_revenue`, `roas`, `roas_checkout`
- Budgets: `campaign_daily_spend_cap`, `campaign_lifetime_spend_cap`

Conversions come from the Pinterest tag. Zero conversions with steady spend can mean the tag is not set up, not poor performance. Reach and frequency are deduplicated over the period, so do not add daily reach.

## Write actions
Call `list_actions` for `pinterest` and build params from the returned schema. Today it offers:
- `pause_campaign`, `enable_campaign`, `pause_ad_group`, `enable_ad_group`, `pause_ad`, `enable_ad`
- `set_campaign_budget`: for a campaign with campaign budget optimization; the budget stays daily or lifetime
- `set_ad_group_budget`: for an ad group with its own budget; an ad group in a campaign with campaign budget optimization has none, so set the campaign budget instead

Amounts are in the ad account currency's major unit (100 means one hundred). Budgets are absolute: read the current value, compute the new amount and confirm it before calling `execute_action`. There are no create actions.

## Hand-offs
- Cross-platform reports -> /windsor-insights
- Confirmed changes -> /windsor-manage
- Connecting an account -> /windsor-connect
