---
name: pinterest-ads
description: Analyze and manage Pinterest Ads through Windsor.ai. Use when the user asks about their Pinterest Ads performance - spend, impressions, clicks, CTR, CPC, CPM, reach, frequency, conversions, checkouts, conversion value and ROAS by campaign, ad group or ad - or wants to pause or enable a campaign, ad group or ad, or set a campaign or ad group budget. Do not use for Pinterest organic (not served here) or other ad platforms.
---

# Pinterest Ads via Windsor.ai

Pinterest Ads data and write actions are on the `pinterest` connector.

## Fields
Always confirm field ids with `get_fields` before calling `get_data`. Common ones:
- Structure: `account_id`, `account_name`, `campaign_id`, `campaign_name`, `campaign_objective`, `campaign_status`, `ad_group_id`, `ad_group_name`, `ad_group_status`, `ad_group_budget`, `ad_group_budget_type`, `ad_id`, `pin_promotion_name`, `pin_promotion_status`, `currency`
- Delivery (paid only): `spend`, `impressions_paid`, `clickthrough_paid`, `outbound_clicks_paid`, `reach`, `frequency`
- Delivery that includes earned activity: `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, and `impressions_earned` (earned only)
- Results: `total_conversions`, `total_conversions_value`, `total_checkout`, `total_checkout_value`, `checkout_revenue`, `roas`, `roas_checkout`
- Budgets: `campaign_daily_spend_cap`, `campaign_lifetime_spend_cap`

The ad level is the promoted pin: its name is `pin_promotion_name` and its status `pin_promotion_status` (there is no `ad_name`). `impressions`, `clicks`, `ctr`, `cpc` and `cpm` also count earned activity (views and clicks after someone saved the pin to their own board), so for paid CTR, CPC and CPM compute from `spend`, `impressions_paid` and `clickthrough_paid`, and say which fields you used. `roas` is a percent-type field calculated as conversion value / spend; for a clear unit, compute ROAS as `total_conversions_value` / `spend` and state it as a ratio (2.5x) or a percent (250%).

Conversions come from the Pinterest tag. Zero conversions with steady spend can mean the tag is not set up, not poor performance. Reach and frequency are deduplicated over the period, so do not add daily reach.

## Write actions
Call `list_actions` for `pinterest` and build params from the returned schema. Today it offers:
- `pause_campaign`, `enable_campaign`, `pause_ad_group`, `enable_ad_group`, `pause_ad`, `enable_ad`
- `set_campaign_budget`: for a campaign with campaign budget optimization; the budget stays daily or lifetime
- `set_ad_group_budget`: for an ad group with its own budget; an ad group in a campaign with campaign budget optimization has none, so set the campaign budget instead

Amounts are in the ad account currency's major unit (100 means one hundred). Budgets are absolute: read the current value, compute the new amount and confirm it before calling `execute_action`. There are no create actions.

Any action can come back as a preview with a `confirmation_token` instead of running; `affects_spend` in `list_actions` marks the ones that can, such as budget changes (cuts included) and enabling a campaign, ad group or ad. Whenever a result carries a token, nothing has changed yet. Show the preview, and only after the user approves it call `execute_action` again with the same connector, action, account and params plus the token. The token is valid for 10 minutes and one call. Report a change as done only after the call that ran it, and report the result of that second call.

## Hand-offs
- Cross-platform reports -> /windsor-insights
- Confirmed changes -> /windsor-manage
- Connecting an account -> /windsor-connect
