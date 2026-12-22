---
name: snapchat-ads
description: Analyze and manage Snapchat Ads through Windsor.ai. Use when the user asks about their Snapchat Ads performance - spend, impressions, swipes, swipe-up rate, CPC, CPM, frequency, video views, purchases and purchase value by campaign, ad squad or ad - or wants to pause or enable a campaign, ad squad or ad, or set a campaign or ad squad budget. Do not use for other ad platforms.
---

# Snapchat Ads via Windsor.ai

Snapchat Ads data and write actions are on the `snapchat` connector. The level below a campaign is an ad squad (like an ad set or ad group elsewhere).

## Fields
Always confirm field ids with `get_fields` before calling `get_data`. Common ones:
- Structure: `account_id`, `account_name`, `campaign_id`, `campaign`, `campaign_status`, `ad_squad_id`, `ad_squad_name`, `ad_squad_status`, `ad_squad_daily_budget`, `ad_squad_lifetime_budget`, `ad_squad_optimization_goal`, `ad_id`, `ad_name`
- Delivery: `spend`, `impressions`, `swipes`, `swipe_up_percent`, `clicks`, `ctr`, `cpc`, `cpm`, `frequency`
- Video: `video_views`, `video_views_15s`, `video_views_time_based`
- Results: `conversion_purchases`, `conversion_purchases_value`, and the `_web` variants for web purchases

Swipes are Snapchat's clicks. Purchases come from the Snap Pixel or Conversions API; zero purchases with steady spend can mean tracking, not performance.

## Write actions
Call `list_actions` for `snapchat` and build params from the returned schema. Today it offers:
- `pause_campaign`, `enable_campaign`, `pause_ad_squad`, `enable_ad_squad`, `pause_ad`, `enable_ad`
- `set_campaign_budget`: sets the campaign's daily budget; Snapchat requires at least 20 and at least a quarter of the sum of the campaign's ad squad budgets
- `set_ad_squad_budget`: keeps the ad squad's budget type, daily or lifetime; Snapchat requires a daily budget of at least 5

Amounts are in the account currency's major unit (50.00 means fifty, not micros). Budgets are absolute: compute the new amount and confirm it before calling `execute_action`. Ad squad budgets can be read (`ad_squad_daily_budget`, `ad_squad_lifetime_budget`), but no field returns a campaign's budget: for a relative campaign change such as "raise it by 20%", ask the user for the current campaign budget. There are no create actions.

Any action can come back as a preview with a `confirmation_token` instead of running; `affects_spend` in `list_actions` marks the ones that can, such as budget changes (cuts included) and enabling a campaign, ad squad or ad. Whenever a result carries a token, nothing has changed yet. Show the preview, and only after the user approves it call `execute_action` again with the same connector, action, account and params plus the token. The token is valid for 10 minutes and one call. Report a change as done only after the call that ran it, and report the result of that second call.

## Hand-offs
- Cross-platform reports -> /windsor-insights
- Confirmed changes -> /windsor-manage
- Connecting an account -> /windsor-connect
